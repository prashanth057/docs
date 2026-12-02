# `agentic-stage` Architecture and Implementation Specification

**Target Repository:** `prashanth057/agentic-stage`  
**Verified Source Commit:** `69fa6df4925782af6579b5f25f9268140e3b5b17` (`main`, Package version `0.1.0`)  
**Purpose:** Complete, rewrite-grade technical specification covering runtime invariants, repository/module inventory, directory and file formats, SQLite schema and migrations, supervisor and worker adapters, context continuity and compaction, memory/journal/learning/skills/curator/routing, bot personas/wake/notifications, native engine plugins, environment variables, full CLI contracts, test/CI inventory, and exact source-state quirks at `69fa6df`.

---

## 1. System Overview & Architectural Invariants

`agentic-stage` (CLI binary: `stage`) is a local-first orchestration control plane for coding agents. It separates a **thin conversational orchestrator ("bot")** running inside an interactive engine TUI (OpenCode v2, Claude Code, Codex) from **isolated worker attempts** executing in dedicated git worktrees.

### 1.1 Runtime & Packaging Constraints
- **Package (`package.json`):**
  - `"name": "agentic-stage"`, `"version": "0.1.0"`, `"type": "module"`, `"engines": { "node": ">=22" }`.
  - **Zero runtime npm dependencies** (`devDependencies` only: `@types/node`, `tsx`, `typescript`).
  - `"bin": { "stage": "./bin/stage.js" }`.
  - Published `"files"`: `["bin", "dist", "schemas", "plugins", "src/home-template", "README.md", "LICENSE"]`.
  - Build script (`npm run build`): `tsc && mkdir -p dist/home-template/prompts dist/db && cp -R src/home-template/. dist/home-template/ && cp src/db/schema.sql dist/db/`.
  - `prepublishOnly`: `npm run build && npm run test:pack`.
  - `stage` script: `node bin/stage.js`.
  - `typecheck` script: `tsc --noEmit`.
- **TypeScript (`tsconfig.json`):**
  - `target: "ES2022"`, `module: "NodeNext"`, `moduleResolution: "NodeNext"`, `strict: true`, `esModuleInterop: true`, `resolveJsonModule: true`, `outDir: "dist"`, `rootDir: "src"`, `declaration: true`, `sourceMap: true`, `skipLibCheck: true`, `include: ["src/**/*"]`, `exclude: ["node_modules", "dist"]`.
- **CLI Entry Shim (`bin/stage.js`):**
  - Node 22 emits `ExperimentalWarning: SQLite is an experimental feature` on `node:sqlite` imports, which breaks chat UIs / hook JSON consumers.
  - Unless `process.env.STAGE_NODE_WARNINGS_SILENCED === "1"`, `bin/stage.js` synchronously re-execs itself via `spawnSync(process.execPath, ["--no-warnings", ...process.execArgv, ...process.argv.slice(1)], { stdio: "inherit", windowsHide: true, env: { ...process.env, NODE_NO_WARNINGS: "1", STAGE_NODE_WARNINGS_SILENCED: "1" } })` and exits with `child.status ?? 1` (or `128 + signal` / `1` on signal).
  - Once silenced, `bin/stage.js` resolves `dist/cli.js` (relative to package root) and dynamically imports it via `pathToFileURL(distCli).href`.
  - If `dist/cli.js` does not exist (unbuilt checkout), it resolves `join(root, "node_modules", "tsx", "dist", "cli.mjs")` (or falls back to `"tsx"` on `PATH`) and spawns `process.execPath` (or `"tsx"`) with `["--no-warnings", tsxCli, join(root, "src", "cli.ts"), ...process.argv.slice(2)]` and `STAGE_NODE_WARNINGS_SILENCED: "1"`.
- **CI (`.github/workflows/pack-smoke.yml`):**
  - Triggers on `push` (`main`, `cursor/**`) and `pull_request` (`main`), `ubuntu-latest`, Node `22`.
  - Runs: `npm ci`, `npm run build`, `npm run test:pack`, `npm run test:codex-skills`, `npm run test:setup`, `npm run test:compact`, `npm run test:skill-adoption`, `npm run test:continuity`.

### 1.2 Hard Control-Plane Invariants
1. **Single-writer SQLite control plane:** Only the `stage` supervisor/CLI writes to `$STAGE_HOME/stage.db`. Workers operate inside isolated git worktrees and communicate solely by writing a result JSON file to `$STAGE_RESULT_PATH` (`$STAGE_HOME/internal/results/<attemptId>.json`).
2. **Generation fencing:** Each task carries an incrementing `active_generation` integer (`0` on creation, incremented on spawn and cancel). Every attempt captures its `generation` at spawn. Terminal completion (`finishAttemptFenced`) updates the attempt row only `WHERE id = ? AND generation = ? AND status IN ('pending', 'running')` and mutates the parent `tasks` row only if `tasks.active_generation === expectedGeneration`. Stale completions are tagged `status = 'rejected'`, `failure_class = 'stale_generation'` and never mutate the task.
3. **Worktree isolation:** Every attempt checks out branch `attempt/<attemptId>` in `$STAGE_HOME/worktrees/<attemptId>` from the target repo's `default_branch` (or `HEAD` when no `baseRef` is passed). Application code must never be written into `$STAGE_HOME`.
4. **Bot session non-blocking & nesting prevention:** When `STAGE_BOT_SESSION=1` or `$STAGE_HOME/internal/bot-session.json` is active:
   - `stage start` detects nesting (`STAGE_BOT_SESSION=1` or `isBotSessionActive(home) && !process.stdin.isTTY`) and switches to `--configure-only` mode (never spawning a nested TUI).
   - `stage spawn` defaults to `--background` (detached cold worker children with `STAGE_*_WARM=0`) so the bot chat remains free; `--foreground` opts into blocking/warm execution.
5. **Model-private vs chat-visible separation:** Engine hooks inject persona rules, work snapshots, compact packets, and rotation advice into model-private system context or hook stdout (`SessionStart`) — never into persisted user chat messages. Visible strings and hook outputs pass through `scrubVisibleOutput()` to strip `<system_reminder>`, `<reasoning_effort>`, and Node SQLite `ExperimentalWarning` text.
6. **Non-blocking post-terminal side effects:** Experience journaling (`experience_events`), learning reviewer scheduling (`setImmediate`), skill usage finalization (`skill_usage`), unread user notification ledger updates (`attempt_user_notify`), desktop notifications, and async wake deliveries (`wake_deliveries`) are best-effort; failures never fail or block attempt completion.
7. **No silent auto-promotion:** The learning reviewer only emits `learning_candidates` with `status = 'candidate'`. Neither `manual-compact`, `soft-compact`, `engine-compact`, nor the learning reviewer ever auto-writes `memory_records` or auto-approves `skill_packages`.
8. **Help exits 0:** `stage --help`, `stage -h`, `stage help`, unknown top-level commands (`default: usage()`), and `stage <cmd> --help` / `-h` (when throwing an error whose message starts with `Usage:`) print usage to stdout and exit `0` so agent shell tools do not treat help probes as errors.

### 1.3 Repository Module Inventory (`src/` — 137 files)
- **Entry & Home:** `src/cli.ts`, `src/home.ts`, `src/home-template/{config.json,handoff.md,preferences.md,principles.md,workflows.md,prompts/bot.md,prompts/worker.md}`
- **Commands (`src/commands/`, 27 files):** `bot.ts`, `cancel.ts`, `compact.ts`, `continue.ts`, `correct.ts`, `curator.ts`, `decide.ts`, `digest.ts`, `doctor.ts`, `init.ts`, `journal.ts`, `learn.ts`, `memory.ts`, `merge.ts`, `notify-status.ts`, `plugin.ts`, `poll.ts`, `prefer.ts`, `repo.ts`, `result.ts`, `resume.ts`, `retry.ts`, `review.ts`, `rotate.ts`, `route.ts`, `search.ts`, `setup.ts`, `skill.ts`, `spawn.ts`, `start.ts`, `status.ts`, `task.ts`, `wait.ts`, `wake.ts` (34 command files total under `src/commands/`).
- **Database (`src/db/`, 3 files):** `client.ts`, `migrate.ts`, `schema.sql`.
- **Git (`src/git/`, 1 file):** `default-branch.ts`.
- **Tasks (`src/tasks/`, 3 files):** `active.ts`, `deps.ts`, `review.ts`.
- **Supervisor (`src/supervisor/`, 15 files):** `acceptance.ts`, `completion.ts`, `continue-queue.ts`, `failure-reason.ts`, `fencing.ts`, `index.ts`, `leases.ts`, `merge-queue.ts`, `process.ts`, `reconcile.ts`, `spawn-result.ts`, `validate.ts`, `warm-continue.ts`, `worktree.ts`.
- **Adapters (`src/adapters/`, 13 files):** `claude-warm-worker.ts`, `claude.ts`, `codex-warm-worker.ts`, `codex.ts`, `index.ts`, `mock-warm-worker.ts`, `mock.ts`, `model.ts`, `opencode-session-id.ts`, `opencode-warm-worker.ts`, `opencode.ts`, `prompt.ts`, `run.ts`, `types.ts` (14 files total).
- **Context (`src/context/`, 6 files):** `bootstrap.ts`, `caps.ts`, `config.ts`, `digest.ts`, `handoff.ts`, `result-view.ts`.
- **Session (`src/session/`, 11 files):** `bot-contract.ts`, `bot-persona.ts`, `bot-session.ts`, `compact-advice.ts`, `compaction.ts`, `default-bot-persona.ts`, `engine-compact.ts`, `manual-compact.ts`, `rotate.ts`, `soft-compact.ts`.
- **Memory (`src/memory/`, 7 files):** `curate.ts`, `ids.ts`, `index.ts`, `markdown.ts`, `search.ts`, `store.ts`, `types.ts`.
- **Journal (`src/journal/`, 4 files):** `record.ts`, `session-boundary.ts`, `tail.ts`, `types.ts`.
- **Learning (`src/learning/`, 8 files):** `candidates.ts`, `curator-cadence.ts`, `curator-config.ts`, `curator.ts`, `redact.ts`, `reviewer.ts`, `stats.ts`, `types.ts`.
- **Skills (`src/skills/`, 8 files):** `config.ts`, `ids.ts`, `kickoff.ts`, `paths.ts`, `search.ts`, `stats.ts`, `store.ts`, `types.ts`, `usage.ts` (9 files total).
- **Routing (`src/routing/`, 1 file):** `suggest.ts`.
- **Persona & Notify & Wake:** `src/persona/pick.ts`, `src/notify/{index.ts,user-status.ts}`, `src/wake/{index.ts,noop-adapter.ts,opencode-adapter.ts,types.ts}`.
- **Distribution & Util:** `src/distribution/{engine-paths.ts,engine-plugins.ts,json-merge.ts,package-root.ts,plugin-stubs.ts,stage-cli.ts}`, `src/util/scrub-visible.ts`.

---

## 2. Filesystem Layout, Home Resolution, and Config

### 2.1 Home Resolution (`src/home.ts`)
`resolveHome(explicit?)` checks in strict priority order:
1. `explicit` argument: if truthy, immediately returns `resolve(explicit)` **without** checking `isStageHomeDir(explicit)`.
2. `process.env.STAGE_HOME`: if truthy, immediately returns `resolve(process.env.STAGE_HOME)` **without** checking `isStageHomeDir(...)`.
3. Ancestor walk from `process.cwd()` up to filesystem root checking `isStageHomeDir(dir)` (`existsSync(join(dir, "config.json")) && existsSync(join(dir, "stage.db"))`).
4. User-level pointer file `~/.stage/config.json` (`userStageConfigPath()`): JSON `{ "version": 1, "default_home": "<abs-path>" }`. If `default_home` is set and `isStageHomeDir(default_home)` is true, return `resolve(default_home)`.
5. Otherwise throws: `"Not inside a stage home. Run \`stage plugin install\` (writes ~/.stage/config.json), set STAGE_HOME, or cd into a home from \`stage init\`."`

Default path for `stage setup` when no home exists (`defaultStageHomePath()`): `join(homedir(), "stage-homes", "default")`.

### 2.2 `$STAGE_HOME` Directory & Artifact Map
Created by `ensureHomeDirs(home)` (`internal`, `worktrees`, `internal/results`, `internal/logs`, `prompts`, `memory`, `skills`, `internal/hooks`, `internal/continue`) and runtime subsystems:

```
$STAGE_HOME/
├── config.json                              # Home config (version, default_engine, continuity, skills, optional curator)
├── stage.db                                 # SQLite database (WAL mode)
├── preferences.md                           # Human-readable preferences header/notes
├── principles.md                            # 4 numbered engineering principles
├── workflows.md                             # Workflows guide
├── handoff.md                               # ## Operational (ledger) between markers + ## Narrative
├── decisions.md                             # Append-only log updated on memory type="decision"
├── AGENTS.md                                # Thin landing note written by OpenCode plugin install
├── prompts/
│   ├── bot.md                               # Orchestrator CLI reference (on-disk; not auto-injected)
│   └── worker.md                            # Worker system prompt template
├── memory/
│   ├── <ID>.md                              # Active/superseded/invalidated memory markdown w/ YAML frontmatter
│   └── archive/
│       └── <ID>.md                          # Moved here by curator memory_archive
├── skills/
│   ├── <SKILL-ID>/
│   │   ├── SKILL.md                         # YAML frontmatter + procedure markdown
│   │   └── metadata.json                    # SkillMetadataFile (status, lifecycle, pinned, locked, etc.)
│   └── archive/
│       └── <SKILL-ID>/                      # Moved here by curator skill_archive
├── worktrees/
│   └── <ATTEMPT-ID>/                        # Git worktree on branch attempt/<attemptId>
└── internal/
    ├── results/
    │   └── <ATTEMPT-ID>.json                # Worker result JSON (STAGE_RESULT_PATH)
    ├── logs/
    │   ├── <ATTEMPT-ID>.log                 # Combined worker stdout/stderr log
    │   ├── <ATTEMPT-ID>.acceptance.log      # Captured stdout+stderr from task.acceptance shell check
    │   └── bg-spawn-<TASK-ID>-<ts>.log      # Detached background spawn wrapper log
    ├── continue/
    │   └── <ATTEMPT-ID>.jsonl               # Warm-worker continue/finalize queue (STAGE_CONTINUE_QUEUE)
    ├── hooks/
    │   ├── turn-start.sh                    # Bash fallback turn-start digest script (0o755)
    │   ├── turn-start.mjs                   # Cross-platform Node SessionStart hook (baked DEFAULT_STAGE_HOME/JS)
    │   ├── claude-settings.hooks.json       # Optional SessionStart snippet written by ensureCompactionHooks()
    │   ├── codex-compaction.md              # Codex fallback note written by ensureCompactionHooks()
    │   └── opencode-compaction.md           # OpenCode fallback note written by ensureCompactionHooks()
    ├── plugins/
    │   ├── manifest.json                    # Stub manifest written by ensureEnginePluginStubs()
    │   ├── native-install.json              # NativeInstallManifest written by installEnginePlugin()
    │   └── {claude,codex,opencode}/         # Copied doc/hook stubs
    ├── personas/
    │   ├── default.json                     # Built-in "Primary bot" persona (product-lead)
    │   ├── default.md                       # Built-in persona markdown
    │   ├── <slug>.json                      # BotPersonaRecord (version: 1)
    │   └── <slug>.md                        # Rendered persona summary markdown
    ├── curator/
    │   └── runs/
    │       └── <RUN-ID>/                    # CUR-YYYYMMDDHHMMSS (or <base>-dry)
    │           ├── ledger.json              # CuratorRunPlan (dry-run or pre-apply plan)
    │           ├── ledger-applied.json      # CuratorRunPlan written after apply succeeds
    │           └── rollback.json            # CuratorRollbackSnapshot (pre-mutation rows/files/bodies)
    ├── transcript-archive/
    │   └── <cmp-id>/                        # cmp-YYYYMMDDTHHMMSSmmmZ-<6hex>
    │       ├── meta.json                    # CompactMeta (schema_version: 1)
    │       ├── handoff.md                   # Pre-compact handoff snapshot
    │       ├── digest.md                    # Pre-compact digest snapshot (if present)
    │       ├── bootstrap-manifest.json      # Pre-compact manifest snapshot (if present)
    │       └── transcript<ext>              # Copied transcript file (optional, <= 16 MiB)
    ├── bootstrap-manifest.json              # Frozen session bootstrap metadata & SHA-256 hashes
    ├── digest.md                            # Frozen bootstrap packet written on init/resume/start/rotate/compact
    ├── digest-preview.md                    # Live non-mutating preview written by `stage digest` when manifest exists
    ├── checkpoint-<ISO-dashes>.md           # e.g. checkpoint-2026-12-02T12-00-00-000Z.md (colons/dots -> `-`)
    ├── compact-packet.md                    # Latest WS-A2 soft auto-compact reinject/in-place packet
    ├── auto-compact-state.json              # Sticky boundary state for OpenCode in-place compact
    ├── bot-session.json                     # BotSessionState (version: 5, bots: Record<string, NamedBotRecord>)
    ├── bot-instructions.md                  # Private model instructions rendered for active persona
    ├── bot-contract.md                      # Shared short private bot contract (BOT_CONTRACT_VERSION = 5)
    ├── persona-pick.json                    # Pending OpenCode Form picker state { formId, sessionID, created_at }
    └── notifications.log                    # Append-only TSV human notification log
```

### 2.3 `config.json` Schema & Defaults
`src/home-template/config.json` includes `"curator"`, whereas `cmdInit` (`src/commands/init.ts`) overwrites `paths.config` with:

```json
{
  "version": 0,
  "created_at": "<ISO-8601>",
  "default_engine": "codex",
  "continuity": {
    "digest_max_chars": 4000,
    "status_max_chars": 8000,
    "result_max_chars": 6000,
    "memory_max_chars": 2000,
    "search_max_chars": 4000,
    "rotation_budget_chars": 12000,
    "rotation_threshold": 0.6,
    "notify": true
  },
  "skills": {
    "require_approval": true,
    "auto_approve_repo_scoped": false,
    "kickoff_max_chars": 3000
  }
}
```

Optional extended keys supported on `config.json` (read with built-in defaults if omitted):
- Under `continuity`:
  - `auto_compact`: `boolean` (default `true`)
  - `auto_compact_soft_ratio`: `number` in `(0, 1]` (default `0.5`)
  - `auto_compact_hard_ratio`: `number` in `(0, 1]` (default `0.85`)
  - `compact_thread_budget_chars`: `number > 0` (default `400000`)
  - `auto_compact_cooldown_ms`: `number >= 0` (default `600000`, i.e., 10 min)
  - `compact_keep_user_turns`: `number > 0`, clamped `<= 50` (default `8`)
  - `compact_packet_max_chars`: `number > 0` (default `7000`)
- Under `curator` (present in `src/home-template/config.json`, defaulted in `readCuratorPolicy()`):
  - `stale_days`: `number` (default `14`)
  - `archive_days`: `number` (default `30`)
  - `young_skill_grace_days`: `number` (default `7`)
  - `memory_unused_days`: `number` (default `90`)

### 2.4 Home Template Contents (`src/home-template/`)
- **`handoff.md`**:
  ```markdown
  # Handoff

  Operational section is regenerated from the SQLite ledger by `stage resume` / `stage rotate`.
  Do not edit between the STAGE_OPERATIONAL markers — those lines are overwritten.
  Append narrative / decisions below.

  ## Operational (ledger)

  <!-- STAGE_OPERATIONAL_BEGIN -->
  _Run `stage resume` to refresh._
  <!-- STAGE_OPERATIONAL_END -->

  ## Narrative

  _Model or human notes (decisions, open questions) go here._
  ```
- **`preferences.md`**:
  ```markdown
  # Preferences

  Curated workspace preferences. Scope-tag corrections before promoting them.

  - Prefer structured JSON worker results over free-text completion claims.
  - Coordinator never writes application code in target repos.
  ```
- **`principles.md`**:
  1. Durable intelligence lives in SQLite + markdown + artifacts — not chat history.
  2. Workers are disposable; attempts are immutable.
  3. The supervisor owns bookkeeping; models are not trusted to close tasks.
  4. Fresh git worktree per attempt; leave failed worktrees for inspection.
- **`workflows.md`**: Documents the thin loop (`task create`, `spawn`, `poll`/`status`, result validation, `wait` only when asked) and multi-repo/parallel workflows (`repo add`, `--depends-on`, `--tasks`, `--risk high`/`--review`, `merge enqueue` + `merge drain`).
- **`prompts/bot.md`**: 12-line CLI reference (`# Bot CLI reference (on-disk; not auto-injected)`): lists status, work, review/merge, memory, personas, and session rotation commands, reminding the bot to stay free after spawn, that warm continue needs `--foreground`, and that async wake is a result notification only.
- **`prompts/worker.md`**: 3-line guide telling the worker to work only in its worktree, never write SQLite, and write result JSON to `$STAGE_RESULT_PATH` with `task_id`, `attempt_id`, `status` (`succeeded`|`failed`|`needs_input`), `summary`, `changed_files`, `commits`, `evidence`, `known_issues`, `decisions_required`.

---

## 3. SQLite Database Schema, Migrations & Transactions

### 3.1 Connection & Transaction Mechanics (`src/db/client.ts`)
- Driver: `DatabaseSync` from `"node:sqlite"`.
- Pragmas executed on every `openDb(dbPath)`:
  - `PRAGMA journal_mode = WAL;`
  - `PRAGMA busy_timeout = 5000;`
  - `PRAGMA foreign_keys = ON;`
- Schema loading: checks `join(__dirname, "schema.sql")` (`dist/db/schema.sql`), then `join(__dirname, "../../src/db/schema.sql")`, falling back to `EMBEDDED_SCHEMA` in `src/db/client.ts`, executes `db.exec(schemaSql)`, then immediately executes `migrateDb(db)`.
  - *Note on `EMBEDDED_SCHEMA` vs `schema.sql`:* `EMBEDDED_SCHEMA` in `src/db/client.ts` contains only the Phase 1–3 core tables with older `CHECK` constraints; `migrateDb(db)` upgrades any database created from `EMBEDDED_SCHEMA` so the final schema matches `schema.sql` + FTS5 tables.
- Transactions: `withTransaction(db, fn)` runs `db.exec("BEGIN IMMEDIATE")`, executes `fn()`, runs `db.exec("COMMIT")`, and runs `db.exec("ROLLBACK")` on throw.
- Timestamp helper: `nowIso()` returns `new Date().toISOString()`.
- ID allocation helpers:
  - `nextTaskId(db)`: `TASK-001` (`max` of integer suffix where `id GLOB 'TASK-[0-9]*'` + 1, zero-padded to 3 digits).
  - `nextAttemptId(db, taskId)`: `${taskId}-ATT-001` (`max` of suffix after `${taskId}-ATT-` + 1, zero-padded to 3 digits).

### 3.2 Complete DDL (`src/db/schema.sql` + `src/db/migrate.ts`)

1. **`repos`**
   - `id TEXT PRIMARY KEY`
   - `path TEXT NOT NULL UNIQUE`
   - `default_branch TEXT NOT NULL DEFAULT 'main'`
   - `created_at TEXT NOT NULL`

2. **`tasks`**
   - `id TEXT PRIMARY KEY`
   - `repo_id TEXT NOT NULL REFERENCES repos(id)`
   - `title TEXT NOT NULL`
   - `acceptance TEXT`
   - `status TEXT NOT NULL DEFAULT 'open' CHECK (status IN ('open', 'in_progress', 'done', 'failed', 'blocked'))`
   - `active_generation INTEGER NOT NULL DEFAULT 0`
   - `risk TEXT NOT NULL DEFAULT 'low' CHECK (risk IN ('low', 'medium', 'high'))`
   - `review_required INTEGER NOT NULL DEFAULT 0`
   - `review_status TEXT CHECK (review_status IS NULL OR review_status IN ('pending', 'approved', 'rejected'))`
   - `review_of_attempt TEXT`
   - `created_at TEXT NOT NULL`
   - `updated_at TEXT NOT NULL`
   - Index: `idx_tasks_repo ON tasks(repo_id)`

3. **`task_deps`**
   - `task_id TEXT NOT NULL REFERENCES tasks(id)`
   - `depends_on TEXT NOT NULL REFERENCES tasks(id)`
   - `PRIMARY KEY (task_id, depends_on)`
   - `CHECK (task_id != depends_on)`
   - Index: `idx_task_deps_on ON task_deps(depends_on)`

4. **`attempts`**
   - `id TEXT PRIMARY KEY`
   - `task_id TEXT NOT NULL REFERENCES tasks(id)`
   - `engine TEXT NOT NULL CHECK (engine IN ('claude', 'codex', 'opencode', 'mock'))`
   - `status TEXT NOT NULL DEFAULT 'pending' CHECK (status IN ('pending', 'running', 'succeeded', 'failed', 'rejected', 'cancelled'))`
   - `generation INTEGER NOT NULL DEFAULT 1`
   - `worktree_path TEXT`
   - `result_path TEXT`
   - `log_path TEXT`
   - `exit_code INTEGER`
   - `summary TEXT`
   - `acceptance_passed INTEGER` (`0` | `1` | `NULL`)
   - `failure_class TEXT`
   - `model TEXT`
   - `kickoff_hash TEXT`
   - `pid INTEGER`
   - `pgid INTEGER`
   - `retry_of TEXT` (no FK)
   - `started_at TEXT`
   - `finished_at TEXT`
   - `created_at TEXT NOT NULL`
   - `warm_state TEXT NOT NULL DEFAULT 'cold'` (no CHECK constraint; runtime writes `'cold'`, `'warm'`, or `'terminal'`)
   - `continue_count INTEGER NOT NULL DEFAULT 0`
   - `last_continue_at TEXT`
   - `engine_session_id TEXT`
   - Indexes: `idx_attempts_task ON attempts(task_id)`, `idx_attempts_status ON attempts(status)`

5. **`continue_deliveries`**
   - `idempotency_key TEXT PRIMARY KEY`
   - `attempt_id TEXT NOT NULL REFERENCES attempts(id)`
   - `delivered_at TEXT NOT NULL`

6. **`leases`**
   - `attempt_id TEXT PRIMARY KEY REFERENCES attempts(id)`
   - `owner TEXT NOT NULL`
   - `generation INTEGER NOT NULL`
   - `heartbeat_at TEXT NOT NULL`
   - `expires_at TEXT NOT NULL`
   - `pid INTEGER`
   - `pgid INTEGER`
   - Index: `idx_leases_expires ON leases(expires_at)`

7. **`events`**
   - `id INTEGER PRIMARY KEY AUTOINCREMENT`
   - `ts TEXT NOT NULL`
   - `kind TEXT NOT NULL`
   - `task_id TEXT`
   - `attempt_id TEXT`
   - `payload TEXT` (JSON string or `NULL`)
   - Index: `idx_events_task ON events(task_id)`

8. **`memory_records`**
   - `id TEXT PRIMARY KEY` (`PREF-001`, `DEC-001`, `CORR-001`, `FACT-001`, `PRIN-001`)
   - `type TEXT NOT NULL CHECK (type IN ('preference', 'decision', 'correction', 'fact', 'principle'))`
   - `content TEXT NOT NULL`
   - `scope TEXT NOT NULL CHECK (scope IN ('task', 'repo', 'workspace', 'user'))`
   - `scope_ref TEXT`
   - `source TEXT NOT NULL`
   - `status TEXT NOT NULL DEFAULT 'active' CHECK (status IN ('active', 'superseded', 'invalidated', 'archived'))`
   - `supersedes TEXT` (no FK)
   - `last_verified_at TEXT`
   - `source_artifact TEXT`
   - `path TEXT`
   - `created_at TEXT NOT NULL`
   - `updated_at TEXT NOT NULL`
   - `pinned INTEGER NOT NULL DEFAULT 0`
   - Indexes: `idx_memory_type ON memory_records(type)`, `idx_memory_scope ON memory_records(scope)`, `idx_memory_status ON memory_records(status)`, `idx_memory_scope_ref ON memory_records(scope_ref)`

9. **`merge_queue`**
   - `id INTEGER PRIMARY KEY AUTOINCREMENT`
   - `repo_id TEXT NOT NULL REFERENCES repos(id)`
   - `attempt_id TEXT NOT NULL UNIQUE REFERENCES attempts(id)`
   - `task_id TEXT NOT NULL REFERENCES tasks(id)`
   - `status TEXT NOT NULL DEFAULT 'queued' CHECK (status IN ('queued', 'merging', 'merged', 'conflict', 'cancelled'))`
   - `enqueued_at TEXT NOT NULL`
   - `started_at TEXT`
   - `finished_at TEXT`
   - `error TEXT`
   - `merge_commit TEXT`
   - Index: `idx_merge_queue_repo_status ON merge_queue(repo_id, status)`

10. **`experience_events`** (append-only journal)
    - `idempotency_key TEXT PRIMARY KEY`
    - `kind TEXT NOT NULL CHECK (kind IN ('task_terminal', 'user_correction', 'decision_recorded', 'verification_outcome', 'worker_result_accepted', 'session_compacted'))`
    - `ts TEXT NOT NULL`
    - `task_id TEXT`
    - `attempt_id TEXT`
    - `memory_id TEXT`
    - `payload TEXT NOT NULL`
    - Indexes: `idx_experience_events_ts ON experience_events(ts)`, `idx_experience_events_task ON experience_events(task_id)`, `idx_experience_events_attempt ON experience_events(attempt_id)`

11. **`learning_reviews`**
    - `idempotency_key TEXT PRIMARY KEY` (`review:<attemptId>:1`)
    - `attempt_id TEXT NOT NULL` (no FK)
    - `reviewer_version TEXT NOT NULL`
    - `ts TEXT NOT NULL`
    - `status TEXT NOT NULL CHECK (status IN ('success', 'failed', 'noop'))`
    - `candidate_count INTEGER NOT NULL DEFAULT 0`
    - `error TEXT`
    - `payload TEXT`
    - Index: `idx_learning_reviews_attempt ON learning_reviews(attempt_id)`

12. **`learning_candidates`**
    - `id TEXT PRIMARY KEY` (`LCAND-001`)
    - `review_idempotency_key TEXT NOT NULL REFERENCES learning_reviews(idempotency_key)`
    - `attempt_id TEXT NOT NULL` (no FK)
    - `kind TEXT NOT NULL CHECK (kind IN ('fact', 'decision_patch', 'skill_draft', 'strategy_note'))`
    - `status TEXT NOT NULL DEFAULT 'candidate' CHECK (status IN ('candidate', 'approved', 'rejected'))`
    - `content TEXT NOT NULL`
    - `evidence_strength TEXT NOT NULL DEFAULT 'weak' CHECK (evidence_strength IN ('weak', 'strong'))`
    - `scope TEXT`
    - `scope_ref TEXT`
    - `source_artifact TEXT`
    - `created_at TEXT NOT NULL`
    - Index: `idx_learning_candidates_attempt ON learning_candidates(attempt_id)`

13. **`wake_deliveries`**
    - `idempotency_key TEXT PRIMARY KEY` (runtime uses `req.attemptId` directly)
    - `attempt_id TEXT NOT NULL` (no FK)
    - `task_id TEXT NOT NULL` (no FK)
    - `status TEXT NOT NULL`
    - `adapter TEXT NOT NULL`
    - `owner TEXT NOT NULL`
    - `state TEXT NOT NULL DEFAULT 'claimed' CHECK (state IN ('claimed', 'delivered', 'failed', 'skipped'))`
    - `created_at TEXT NOT NULL`
    - `delivered_at TEXT`
    - `detail TEXT`
    - Index: `idx_wake_deliveries_attempt ON wake_deliveries(attempt_id)`

14. **`wake_writer_leases`**
    - `scope TEXT PRIMARY KEY` (`${home}\n${engine}\n${sessionId}`)
    - `owner TEXT NOT NULL`
    - `acquired_at TEXT NOT NULL`
    - `expires_at TEXT NOT NULL`
    - `last_attempt_id TEXT`
    - `last_delivered_at TEXT`
    - Index: `idx_wake_writer_leases_expires ON wake_writer_leases(expires_at)`

15. **`attempt_user_notify`**
    - `attempt_id TEXT PRIMARY KEY REFERENCES attempts(id)`
    - `task_id TEXT NOT NULL` (no FK)
    - `outcome TEXT NOT NULL`
    - `summary TEXT`
    - `state TEXT NOT NULL DEFAULT 'pending_notify' CHECK (state IN ('pending_notify', 'notified'))`
    - `created_at TEXT NOT NULL`
    - `notified_at TEXT`
    - `notified_via TEXT` (`'bind'` | `'wake'` | `'poll'` | `'ack'` | `NULL`)
    - Indexes: `idx_attempt_user_notify_state ON attempt_user_notify(state)`, `idx_attempt_user_notify_task ON attempt_user_notify(task_id)`

16. **`skill_packages`**
    - `id TEXT PRIMARY KEY` (`SKILL-001`)
    - `title TEXT NOT NULL`
    - `description TEXT`
    - `scope TEXT NOT NULL CHECK (scope IN ('task', 'repo', 'workspace', 'user'))`
    - `scope_ref TEXT`
    - `status TEXT NOT NULL DEFAULT 'draft' CHECK (status IN ('draft', 'approved', 'archived'))`
    - `version INTEGER NOT NULL DEFAULT 1`
    - `source TEXT NOT NULL DEFAULT 'cli' CHECK (source IN ('manual', 'reviewer', 'cli'))`
    - `source_attempt TEXT`
    - `source_candidate TEXT` (no FK)
    - `pinned INTEGER NOT NULL DEFAULT 0`
    - `locked INTEGER NOT NULL DEFAULT 0`
    - `use_count INTEGER NOT NULL DEFAULT 0`
    - `path TEXT NOT NULL` (`skills/<id>` or `skills/archive/<id>`)
    - `created_at TEXT NOT NULL`
    - `updated_at TEXT NOT NULL`
    - `approved_at TEXT`
    - `last_used_at TEXT`
    - Indexes: `idx_skill_packages_status ON skill_packages(status)`, `idx_skill_packages_scope ON skill_packages(scope, scope_ref)`

17. **`skill_usage`**
    - `attempt_id TEXT NOT NULL` (no FK)
    - `skill_id TEXT NOT NULL` (no FK)
    - `task_id TEXT NOT NULL` (no FK)
    - `injected_at TEXT NOT NULL`
    - `outcome TEXT` (no CHECK constraint)
    - `verified INTEGER`
    - `failure_class TEXT`
    - `terminal_at TEXT`
    - `PRIMARY KEY (attempt_id, skill_id)`
    - Indexes: `idx_skill_usage_skill ON skill_usage(skill_id, injected_at)`, `idx_skill_usage_task ON skill_usage(task_id)`

#### FTS5 Virtual Tables (created in `src/db/migrate.ts`)
18. **`memory_fts`**: `CREATE VIRTUAL TABLE IF NOT EXISTS memory_fts USING fts5(id UNINDEXED, type, scope, content, tokenize = 'porter unicode61');`
19. **`skill_fts`**: `CREATE VIRTUAL TABLE IF NOT EXISTS skill_fts USING fts5(id UNINDEXED, title, description, body, scope, tokenize = 'porter unicode61');`

### 3.3 Migrations (`src/db/migrate.ts`)
`migrateDb(db)` executes in order:
1. Additive `ensureColumn` calls (via `PRAGMA table_info(<table>)`):
   - `tasks`: `risk TEXT NOT NULL DEFAULT 'low'`, `review_required INTEGER NOT NULL DEFAULT 0`, `review_status TEXT`, `review_of_attempt TEXT`
   - `attempts`: `retry_of TEXT`, `failure_class TEXT`, `warm_state TEXT NOT NULL DEFAULT 'cold'`, `continue_count INTEGER NOT NULL DEFAULT 0`, `last_continue_at TEXT`, `engine_session_id TEXT`, `model TEXT`, `kickoff_hash TEXT`
   - `memory_records`: `last_verified_at TEXT`, `source_artifact TEXT`, `path TEXT`
2. Creates missing tables/indexes: `task_deps`, `merge_queue`, `continue_deliveries`, `experience_events`, `learning_reviews`, `learning_candidates`, `wake_deliveries`, `wake_writer_leases`, `attempt_user_notify`, `skill_packages`, `skill_usage`, `memory_fts`, `skill_fts`.
   - *Quirk at `69fa6df`:* Neither `ensureMemoryTables()` nor `ensureSkillRegistry()` backfills `memory_fts` / `skill_fts` from existing `memory_records` / `skill_packages` rows when the virtual tables are first created.
3. Table rebuild migrations (`BEGIN ... COMMIT`, **without** `PRAGMA foreign_keys = OFF` and without `IMMEDIATE`):
   - `ensureAttemptStatusAllowsCancelled`: if `attempts` DDL lacks `'cancelled'`, rebuilds via `attempts_new` -> `DROP TABLE attempts` -> `ALTER TABLE attempts_new RENAME TO attempts`. *Quirk:* `attempts_new` omits `model` and `kickoff_hash` columns even though `ensureColumn` added them immediately prior.
   - `ensureMemoryStatusAllowsArchived`: if `memory_records` DDL lacks `'archived'`, rebuilds via `memory_records_new` -> `DROP TABLE memory_records` -> `ALTER TABLE memory_records_new RENAME TO memory_records`, and then runs `ensureColumn(..., "pinned", "INTEGER NOT NULL DEFAULT 0")` afterward (`memory_records_new` omits `pinned`).
   - `ensureExperienceJournalAllowsSessionCompacted`: if `experience_events` DDL lacks `'session_compacted'`, rebuilds via `experience_events_new` -> `DROP TABLE experience_events` -> `ALTER TABLE experience_events_new RENAME TO experience_events` (recreating its 3 indexes).
   - `ensureMergeQueueTable`: creates `merge_queue` and `idx_merge_queue_repo_status` if absent.

---

## 4. Complete Environment Variables Reference

All `STAGE_*` environment variables (plus fallback provider env vars) verified across `bin/`, `src/`, and `plugins/`:

| Variable | Subsystem | Default / Behavior |
| --- | --- | --- |
| `STAGE_HOME` | Core home & hooks | Overrides home discovery (`resolveHome()`, `turn-start.mjs`, `turn-start.sh`, `stage-turn-start.ts`). |
| `STAGE_NODE_WARNINGS_SILENCED` | `bin/stage.js` | Internal guard (`"1"`) preventing infinite re-exec loop. |
| `NODE_NO_WARNINGS` | `bin/stage.js`, hooks, workers | Set `"1"` when silencing Node 22 SQLite `ExperimentalWarning`. |
| `STAGE_DIGEST_MAX_CHARS` | Context caps | Integer > 0; overrides `config.continuity.digest_max_chars` (`4000`). |
| `STAGE_STATUS_MAX_CHARS` | Context caps | Integer > 0; overrides `config.continuity.status_max_chars` (`8000`). |
| `STAGE_RESULT_MAX_CHARS` | Context caps | Integer > 0; overrides `config.continuity.result_max_chars` (`6000`). |
| `STAGE_MEMORY_MAX_CHARS` | Context caps | Integer > 0; overrides `config.continuity.memory_max_chars` (`2000`). |
| `STAGE_SEARCH_MAX_CHARS` | Context caps | Integer > 0; overrides `config.continuity.search_max_chars` (`4000`). |
| `STAGE_JOURNAL_MAX_CHARS` | `stage journal tail` | Integer; overrides `search_max_chars` (`4000`) for `journal tail` text output. |
| `STAGE_ROTATION_BUDGET_CHARS` | Context caps | Integer > 0; overrides `config.continuity.rotation_budget_chars` (`12000`). |
| `STAGE_ROTATION_THRESHOLD` | Context caps | Float in `(0, 1]`; overrides `config.continuity.rotation_threshold` (`0.6`). |
| `STAGE_NOTIFY` | Notifications | `"0"` or `"false"` disables `notifyHuman()` (`notifications.log`, stdout, OS notify). Does not skip `attempt_user_notify` ledger enqueue. |
| `STAGE_COMPACT_NARRATIVE_KEEP_CHARS` | Manual/auto compact | Integer >= 0; tail chars preserved in `handoff.md` narrative (default `4000`). |
| `STAGE_AUTO_COMPACT` | Soft auto-compact | `/^(0|false|off|no)$/i` disables; `/^(1|true|on|yes)$/i` forces enabled (default `true`). |
| `STAGE_AUTO_COMPACT_SOFT_RATIO` | Soft auto-compact | Float in `(0, 1]`; default `0.5`. |
| `STAGE_AUTO_COMPACT_HARD_RATIO` | Soft auto-compact | Float in `(0, 1]`; default `0.85`. |
| `STAGE_COMPACT_THREAD_BUDGET_CHARS` | Soft auto-compact | Integer > 0; default `400000`. |
| `STAGE_AUTO_COMPACT_COOLDOWN_MS` | Soft auto-compact | Integer >= 0; default `600000` (10 min). |
| `STAGE_COMPACT_KEEP_USER_TURNS` | Soft auto-compact | Integer > 0 (clamped `<= 50`); default `8`. |
| `STAGE_COMPACT_PACKET_MAX_CHARS` | Soft auto-compact | Integer > 0; default `7000`. |
| `STAGE_BOT_SESSION` | Bot session | `"1"`/`"true"`/`"yes"` marks process inside an active bot session (blocks nested `stage start`). |
| `STAGE_BOT_NAME` | Bot session / OpenCode | Overrides active persona name (default `"default"`). |
| `STAGE_DIGEST_PATH` | `stage start` | Exported to interactive bot child pointing to `internal/digest.md`. |
| `STAGE_DIGEST_INJECT` | OpenCode plugin | `"1"`/`"true"`/`"yes"` injects work snapshot (`turn-start.sh` or `digest-preview.md`/`digest.md`) on every ordinary turn (default off). |
| `STAGE_WAKE` | Async wake | `"0"`/`"false"`/`"no"`/`"off"` disables async wake; default enabled. |
| `STAGE_WAKE_ADAPTER` | Async wake | `"noop"`, `"opencode"`, or registered test adapter name. |
| `STAGE_WAKE_LEASE_MS` | Async wake | Integer > 0; single-writer lease/coalescing window in ms (default `15000`). |
| `STAGE_MOCK_WARM` | Mock adapter | `"0"` forces cold one-shot execution (warm is default). |
| `STAGE_MOCK_WARM_POLL_MS` | Mock warm worker | Continue queue poll interval in ms (default `150`). |
| `STAGE_MOCK_SLEEP_MS` | Mock adapter | Sleep duration in ms; if `> 0`, forces cold execution via child `sh -c "sleep ..."`. |
| `STAGE_MOCK_BAD_JSON` | Mock adapter | `"1"` writes malformed JSON (`{not-json`) to `STAGE_RESULT_PATH`; forces cold. |
| `STAGE_MOCK_SKIP_MARKER` | Mock adapter | `"1"` skips creating `MOCK_WORKER.txt`; forces cold. |
| `STAGE_CLAUDE_WARM` | Claude adapter | `"0"` forces cold `claude -p ... --output-format text`. |
| `STAGE_CLAUDE_WARM_DRY` | Claude adapter | `"1"` skips real `claude` CLI calls and writes simulated results (auto-enabled when `STAGE_CLAUDE_WARM_DRY !== "0"` and `claude` not on PATH). |
| `STAGE_CLAUDE_WARM_POLL_MS` | Claude warm worker | Queue poll interval in ms (default `200`). |
| `STAGE_CLAUDE_WARM_TIMEOUT_MS` | Claude warm worker | `claude -p` timeout in ms (default `600000`). |
| `STAGE_CLAUDE_PERMISSION_MODE` | Claude warm worker | `--permission-mode` value (default `"acceptEdits"`). |
| `STAGE_CLAUDE_MODEL` / `ANTHROPIC_MODEL` | Claude model & warm | Explicit Claude `--model` and `resolveWorkerModel("claude")`. |
| `STAGE_CODEX_WARM` | Codex adapter | `"0"` forces cold `codex exec <prompt>`. |
| `STAGE_CODEX_WARM_DRY` | Codex adapter | `"1"` skips real `codex` CLI calls (auto-enabled when `!== "0"` and `codex` not on PATH). |
| `STAGE_CODEX_WARM_POLL_MS` | Codex warm worker | Queue poll interval in ms (default `200`). |
| `STAGE_CODEX_WARM_TIMEOUT_MS` | Codex warm worker | `codex exec` timeout in ms (default `600000`). |
| `STAGE_CODEX_MODEL` / `OPENAI_MODEL` | Codex model | `resolveWorkerModel("codex")` label for telemetry (note: `codex-warm-worker` does not pass `--model` to `codex exec`). |
| `STAGE_OPENCODE_WARM` | OpenCode adapter | `"0"` forces cold `opencode --standalone run --auto --archived`. |
| `STAGE_OPENCODE_WARM_DRY` | OpenCode warm worker | `"1"` skips real `opencode` CLI calls (note: `opencodeAdapter.isAvailable()` checks `which("opencode")` regardless of `STAGE_OPENCODE_WARM_DRY`, and `opencode.ts` does NOT auto-enable dry mode). |
| `STAGE_OPENCODE_WARM_FORCE_REJECT` | OpenCode warm worker | `"1"` fails immediately on kickoff (writing failed result JSON and exiting `1`). |
| `STAGE_OPENCODE_WARM_POLL_MS` | OpenCode warm worker | Queue poll interval in ms (default `200`). |
| `STAGE_OPENCODE_WARM_TIMEOUT_MS` | OpenCode warm worker | `opencode` timeout in ms (default `600000`). |
| `STAGE_OPENCODE_MODEL` | OpenCode model | Explicit `--model` for cold/warm OpenCode and `resolveWorkerModel("opencode")`. |
| `STAGE_CLAUDE_SETTINGS` | Engine paths | Override path to Claude `settings.json` (also infers `claudeConfigDir` parent). |
| `STAGE_CLAUDE_CONFIG_DIR` / `CLAUDE_CONFIG_DIR` | Engine paths | Override `~/.claude`. |
| `STAGE_CODEX_HOME` / `CODEX_HOME` | Engine paths / hook | Override `~/.codex`. |
| `STAGE_OPENCODE_CONFIG` / `XDG_CONFIG_HOME` | Engine paths | Override `~/.config/opencode`. |
| `OPENCODE_SERVER` / `OPENCODE_BASE_URL` | OpenCode plugin | Override OpenCode HTTP server base URL (used for Forms in `stage-turn-start.ts`). |
| `STAGE_BIN_JS` | OpenCode plugin | Override path to `bin/stage.js`. |
| `STAGE_HOOK_ENGINE` | `turn-start.mjs` | Override `--engine` detection in SessionStart hook. |
| `STAGE_HOOK_SOURCE` / `STAGE_HOOK_TRANSCRIPT` | `turn-start.mjs` | Test overrides for SessionStart stdin payload (`source`, `transcript_path`). |
| `STAGE_BIN` | `turn-start.sh` | Optional path to `stage.js` used by `turn-start.sh` fallback. |

Worker child environment variables set by `workerEnv()` (`src/adapters/run.ts`) and detached warm adapters:
- Always set by `workerEnv()`: `STAGE_HOME`, `STAGE_TASK_ID`, `STAGE_ATTEMPT_ID`, `STAGE_RESULT_PATH`, `NODE_NO_WARNINGS="1"`, and `STAGE_GENERATION` (when provided). (Note: `NO_COLOR`/`TERM` are not set by `workerEnv()`.)
- Set by warm detached adapters (`mock`, `claude`, `codex`, `opencode`): `STAGE_WORKTREE_PATH`, `STAGE_CONTINUE_QUEUE`, `STAGE_LOG_PATH`, `STAGE_TASK_TITLE`, plus `STAGE_{CLAUDE,CODEX,OPENCODE}_SESSION` and `STAGE_{CLAUDE,CODEX,OPENCODE}_KICKOFF` (and `STAGE_{CLAUDE,CODEX}_WARM_DRY="1"` when auto-enabled).

---

## 5. Supervisor, Task DAG, Fencing, Warm Continue, and Merge Queue

### 5.1 Task Lifecycle, Dependencies & Risk (`src/tasks/`)
- **`isLiveTaskStatus(status)`** (`src/tasks/active.ts`): true for `'open' | 'in_progress' | 'blocked'`; false for `'done' | 'failed'`.
- **Dependencies (`src/tasks/deps.ts`):**
  - `addDependency(db, taskId, dependsOn)`: verifies both tasks exist, forbids `taskId === dependsOn`, runs iterative DFS cycle check `wouldCreateCycle(db, taskId, dependsOn)` walking `task_deps.depends_on` from `dependsOn` to ensure `taskId` is not reachable, then `INSERT OR IGNORE INTO task_deps (task_id, depends_on)`.
  - `unsatisfiedDeps(db, taskId)`: returns deps whose `status !== 'done'` (treating missing tasks as `'failed'`).
  - `listReadyTasks(db)`: returns tasks with `status IN ('open', 'failed')` ordered by `created_at ASC` where `depsSatisfied(db, t.id)` is true.
- **Risk & Review (`src/tasks/review.ts`):**
  - `parseRisk(raw)`: defaults to `'low'`; validates `low | medium | high`.
  - `resolveReviewRequired({ risk, review, noReview })`: `noReview` forces `0`; `review` forces `1`; otherwise `risk === 'high'` sets `1`, else `0`.
  - When a `review_required=1` task passes acceptance, `completion.ts` calls `markReviewPending(db, taskId, attemptId)` setting `review_status = 'pending'`, `review_of_attempt = COALESCE(review_of_attempt, attemptId)`, `status = 'blocked'`, and emits `review.pending` (`{ selective: true }`).
  - `approveReview(db, taskId, { note, source })`: requires `review_required === 1` (idempotent if already `approved` & `done`); sets `review_status = 'approved'`, `status = 'done'`, emits `review.approved`.
  - `rejectReview(db, taskId, { note, source })`: requires `review_required === 1`; sets `review_status = 'rejected'`, `status = 'failed'`, emits `review.rejected`.

### 5.2 Spawn Pipeline (`src/supervisor/index.ts`)
`spawnAttempt({ db, home, taskId, engine, retryOf?, force?, skipDepsCheck? })`:
1. Validates task and repo exist (`getTask`, `getRepo`); checks `unsatisfiedDeps` unless `skipDepsCheck=true`.
2. Checks `findRunningAttemptForTask(db, taskId)` (status `pending` or `running`): throws unless `force=true`.
3. Under `withTransaction(db)`:
   - Allocates `attemptId = nextAttemptId(db, taskId)`, increments `generation = task.active_generation + 1`.
   - Sets `worktreePath = join(paths.worktrees, attemptId)`, `resultPath = join(paths.results, `${attemptId}.json`)`, `logPath = join(paths.logs, `${attemptId}.log`)`.
   - Inserts `attempts` row (`status = 'pending'`, `generation`, `worktree_path`, `result_path`, `log_path`, `retry_of`).
   - Updates `tasks SET status = 'in_progress', active_generation = ?, updated_at = ?`.
   - Calls `acquireLease(db, { attemptId, generation, owner, ttlMs: 30_000 })` (`owner = sup-<pid>-<8hex>`).
   - Emits `attempt.created`.
4. Creates git worktree (`createWorktree` in `src/supervisor/worktree.ts`):
   - Only falls back to `git rev-parse --abbrev-ref HEAD` when `opts.baseRef` is `undefined`; uses `repo.default_branch` directly without falling back to `HEAD` on `git worktree add` failure.
   - Runs `git -C <repoPath> worktree add -b attempt/<attemptId> <worktreePath> <baseRef>`.
   - On failure: runs `finishAttemptFenced(..., status: 'failed', failure_class: 'worktree', taskStatus: 'failed')`, releases lease, emits `attempt.worktree_failed`, records experience journal + finalizes skill usage + schedules reviewer, and **rethrows** the error.
5. Builds kickoff prompt & starts worker:
   - Calls `buildWorkerSkillBlock(db, home, { taskId, repoId, title, attemptId })` (also increments skill `use_count` and inserts `skill_usage` rows).
   - Calls `buildWorkerPrompt(...)` (`src/adapters/prompt.ts`), reading `prompts/worker.md` + optional skills block + `## Task` (`task_id`, `attempt_id`, `title`, result path / CWD instruction).
   - Computes `kickoffHash = kickoffPromptHash(prompt)` (`sha256(prompt).slice(0, 16)`), resolves `model = resolveWorkerModel(engine)`.
   - Checks `adapter.isAvailable()`; if unavailable, fails attempt (`failure_class: 'adapter_unavailable'`) and throws.
   - Updates `attempts SET status = 'running', started_at = ?, model = ?, kickoff_hash = ?`, emits `attempt.started`.
   - Starts lease heartbeat interval (`10_000 ms`, `.unref()`).
6. Invokes `adapter.runWorker(ctx)`:
   - **If `adapterResult.warmDetached === true`:**
     - Clears heartbeat timer.
     - Updates `attempts SET warm_state = 'warm'[, engine_session_id = ?] WHERE id = ?`.
     - Updates `leases SET expires_at = ?` to `now + 3_600_000` (1 hour) and updates `attempts.heartbeat` via `recordHeartbeatEvent`.
     - Emits `attempt.warm_attached` (`{ engine_session_id }`).
     - Returns `{ task, attempt, verified: false, warm: true, message: "Warm worker live (pid=..., session=...) — steer with stage continue ... --message \"...\"" }`.
   - **If cold / finished synchronously:**
     - Clears heartbeat timer and calls `completeAttemptAfterWorker(...)`.

### 5.3 Completion, Validation, Failure Classification & Acceptance (`src/supervisor/`)
- **Schema (`schemas/worker-result.schema.json` vs `src/supervisor/validate.ts`):**
  - `schemas/worker-result.schema.json` defines `additionalProperties: false` and required fields: `task_id` (non-empty string), `attempt_id` (non-empty string), `status` (`"succeeded" | "failed" | "needs_input"`), `summary` (string), `changed_files` (`string[]`), `commits` (`string[]`), `evidence` (`string[]`), `known_issues` (`string[]`), `decisions_required` (`string[]`).
  - `validateWorkerResultFile()` validates those required fields, validates optional `kind` (`"intermediate" | "final"`), and checks `task_id`/`attempt_id` match (`failure_class: "missing_result" | "bad_json" | "schema" | "mismatch"`). *Quirk at `69fa6df`:* `validateWorkerResultFile()` does not enforce `additionalProperties: false` at runtime.
- **Missing Result Stubbing & Classification (`src/supervisor/failure-reason.ts`):**
  - `completion.ts` calls `ensureFailedResultStub(...)` **before** `validateWorkerResultFile(...)`.
  - If `resultPath` does not exist, `classifyMissingHandoff({ exitCode, logPath })` reads the last **`24_000`** chars of `logPath` (`readLogTail`):
    - `/ECONNRESET|Transport:\s*ECONNRESET|socket connection was closed/i` -> `failure_class = "transport"` (`retryable: true`).
    - `/shutdown started.*signal=SIGTERM|received SIGTERM|signal=SIGTERM/i` or `(/SIGTERM/i && exitCode !== 0)` -> `failure_class = "interrupted"` (`retryable: true`).
    - Otherwise -> `failure_class = "missing_result"` (`retryable: false`).
  - Writes a `"failed"` stub JSON (`kind: "final"`) to `resultPath`. When `stub.wrote && validation.result.status === "failed"`, `completion.ts` marks the attempt `failed` (with `stub.failure_class`), `taskStatus = "failed"`, and emits `attempt.failed`.
  - Complete set of `failure_class` values written across the codebase: `missing_result`, `transport`, `interrupted`, `bad_json`, `schema`, `mismatch`, `acceptance`, `needs_input`, `worker_failed`, `cancelled`, `stale_generation`, `orphan`, `worktree`, `adapter_unavailable`.
  - `RETRYABLE_FAILURE_CLASSES`: `Set(["transport", "interrupted"])`.
- **Intermediate Warm Turn (`kind === "intermediate"`):**
  - Skips acceptance; executes `UPDATE attempts SET summary = ?, warm_state = 'warm' WHERE id = ? AND status = 'running'`; returns `{ verified: false, warm: true, message: "Intermediate result recorded (no acceptance)" }`.
- **Acceptance (`src/supervisor/acceptance.ts`):**
  - Runs whenever `task.acceptance` is truthy (even if `validation.result.status` is `"failed"` or `"needs_input"`, unless stubbed or invalid/intermediate).
  - Executes `spawnSync("sh", ["-c", command], { cwd: worktreePath, encoding: "utf8", env: process.env })` (no `timeout` or `maxBuffer` override; Node defaults apply). Writes combined output to `internal/logs/<attemptId>.acceptance.log`.
  - On failure: fences attempt `status = 'failed'`, `failure_class = 'acceptance'`, `acceptance_passed = 0`, `taskStatus = 'failed'`, emits `attempt.acceptance_failed`.
- **Fenced Finalization (`src/supervisor/fencing.ts`) & Warm Terminal:**
  - `finishAttemptFenced` runs inside `withTransaction`:
    - Checks `attempts` current `generation` and `status IN ('pending', 'running')`. If `attempt.generation !== expectedGeneration`, sets `status = 'rejected'`, `failure_class = 'stale_generation'`, returns `{ attemptUpdated: false, taskUpdated: false, stale: true }`.
    - Otherwise updates `attempts` (`status`, `summary`, `exit_code`, `result_path`, `acceptance_passed`, `failure_class`, `finished_at`).
    - Updates `tasks` only if `task.active_generation === expectedGeneration`.
  - `completion.ts` calls `markWarmTerminal(db, attemptId)`, which sets `attempts.warm_state = 'terminal'` (not `'cold'`).
- **Post-Terminal Hooks (`completion.ts`):**
  1. `recordAttemptJournal(...)` (`task_terminal`, plus `worker_result_accepted` and/or `verification_outcome`).
  2. `finalizeSkillUsage(...)` (`skill_usage`).
  3. `scheduleAttemptReviewer(...)` (`setImmediate` non-blocking).
  4. `notifyForSpawnOutcome(...)` (enqueues `attempt_user_notify` `pending_notify`, logs `notifications.log`, sends OS notification unless `STAGE_NOTIFY=0/false`).
  5. `await wakeBotOnTerminal(...)` (async wake into live OpenCode bot session).

### 5.4 Process Scanning & Orphan Reconciliation (`src/supervisor/process.ts`, `reconcile.ts`)
- **`findProcessesByAttemptId(attemptId?)`:**
  - On Linux (`process.platform === "linux"`): reads `/proc/<pid>/environ` (split by `\0`) for `STAGE_ATTEMPT_ID=...` and reads `/proc/<pid>/stat` to extract `pgrp` (`rest[2]`, falling back to `pid`). (Does not parse `ppid`, `comm`, or zombie `'Z'` state.)
  - On non-Linux: `scanPsEnviron()` returns `[]`, so reconciliation falls back to `attempt.pid` checks (`processAlive(pid)`).
- **`killProcessTree({ pid, pgid })`:** Sends `SIGTERM` to `-pgid` and `pid`, polls up to `1500 ms` (`50 ms` step), then sends `SIGKILL` to `-pgid` and `pid`.
- **`reconcileOpenAttempts(db)`** (called on `stage resume` and `stage start`):
  - Scans `attempts` with `status IN ('pending', 'running')`.
  - If live via `STAGE_ATTEMPT_ID` scan or `processAlive(attempt.pid)`: adopts `pid`/`pgid` if needed and leaves running.
  - If dead AND `result_path` exists on disk: records diagnostic message (`result exists on disk (ready to validate)`), does **not** mark orphan.
  - If dead AND no result file: directly `UPDATE attempts` with `status = 'failed'`, `failure_class = 'orphan'`, `summary = 'Orphaned after reconcile (<leaseNote>)'`, updates `tasks SET status = 'failed' WHERE id = ? AND active_generation = ? AND status = 'in_progress'`, releases lease, emits `attempt.orphaned`.

### 5.5 Warm Continue Protocol (`src/supervisor/continue-queue.ts`, `warm-continue.ts`)
- **Queue File:** `$STAGE_HOME/internal/continue/<attemptId>.jsonl` (JSON lines `{ id, message, finalize, ts }`).
- **Preconditions (`assertContinueAllowed`):**
  Throws `ContinueRejectedError(code, message)` with `ContinueRejectCode`:
  - `"not_found"`: unknown `attemptId`.
  - `"missing_message"`: empty/whitespace-only message and `!opts.finalize`.
  - `"terminal"`: `attempt.status` not `'pending' | 'running'`.
  - `"generation_mismatch"`: `attempt.generation !== task.active_generation`.
  - `"not_warm"`: `attempt.warm_state !== 'warm'` (includes `STAGE_MOCK_WARM=0` hint for mock).
  - `"lease_expired"`: lease missing or `Date.parse(lease.expires_at) <= Date.now()`.
  - `"process_dead"`: neither `attempt.pid` nor `STAGE_ATTEMPT_ID` scan shows a live worker process.
- **Deduplication (`continue_deliveries`):**
  - `continue_deliveries` PK is `(idempotency_key)` (`attempt_id`, `delivered_at`).
  - Checked/inserted **only** when `--idempotency-key` is supplied (`opts.idempotencyKey?.trim()`). Otherwise `randomUUID()` is generated as the JSONL entry `id` and nothing is inserted into `continue_deliveries`.
  - Reusing an existing key returns `{ accepted: true, attempt_id, task_id, finalize, deduped: true, message_preview }`.
- **Finalize & Wait (`--finalize --wait`):** Polls DB every `200 ms` up to `30_000 ms` (`waitWarmFinalize`) until `attempt.status` leaves `running|pending` or the worker process exits (calling `completeAttemptAfterWorker` directly when the worker exits and `attempt` is still `running|pending`).

### 5.6 Merge Queue (`src/supervisor/merge-queue.ts`)
- **`enqueueMerge(db, attemptId)`:**
  - Requires `attempt.status === 'succeeded'` (does not check `acceptance_passed`).
  - Rejects if `task.review_required && task.review_status !== 'approved' && task.status !== 'done'`.
  - Idempotent for active `'queued' | 'merging'` entries; re-queues `'conflict' | 'cancelled'` rows; rejects `'merged'`.
- **`runNextMerge(db, { repoId? })`:**
  - Atomically claims oldest `status = 'queued'` entry (`status = 'merging'`, `started_at = nowIso()`) inside `withTransaction(db)`.
  - Does not check `git status --porcelain`; checks out `repo.default_branch`, runs `git fetch <worktreePath> +HEAD:attempt/<attemptId>`, runs `git merge --no-ff -m "stage: merge <attemptId> (<taskId>)" attempt/<attemptId>` as `stage-merge <stage@local>`.
  - On merge failure: runs `git merge --abort`, marks row `status = 'conflict'` (even for non-conflict git errors), emits `merge.conflict`.
  - On success: records `merge_commit = git rev-parse HEAD`, marks row `status = 'merged'`, emits `merge.merged`.
- **`drainMergeQueue(db, { repoId? })`:** Loops `runNextMerge` until `"empty"` or stops on `"conflict"`.

---

## 6. Worker Adapters (`src/adapters/`)

All adapters implement `EngineAdapter { name, isAvailable(), runWorker(ctx): Promise<AdapterRunResult> }`.

### 6.1 Model Resolution (`src/adapters/model.ts`)
`resolveWorkerModel(engine)` returns a non-null telemetry label for all known engines:
- `opencode`: `STAGE_OPENCODE_MODEL?.trim() || "opencode/default"`
- `claude`: `STAGE_CLAUDE_MODEL?.trim() || ANTHROPIC_MODEL?.trim() || "claude/default"`
- `codex`: `STAGE_CODEX_MODEL?.trim() || OPENAI_MODEL?.trim() || "codex/default"`
- `mock`: `"mock"`

### 6.2 Executable Resolution & Process Runner (`src/adapters/run.ts`)
- `resolveExecutable(bin)`: if absolute or contains `/` or `\`, returns `bin` if `existsSync(bin)`. On Unix runs `sh -c 'command -v -- ...'`; on Windows tries `where.exe` then walks `PATH`/`Path` + `PATHEXT`, preferring `.exe`, then `.cmd`, then `.bat`, then `.com`/`.msi`/`.ps1` (skipping extensionless npm bash shims).
- `which(bin)`: returns `Boolean(resolveExecutable(bin))`.
- `spawnExecutable(bin, args, opts)`: resolves executable via `resolveExecutable(bin) ?? bin`, and on Windows sets `shell: true` when `/\.(cmd|bat)$/i.test(resolved)` and `windowsHide: opts.windowsHide ?? true`.
- `runProcess(...)`: spawns detached child (`detached: true`, `stdio: ["ignore", "pipe", "pipe"]`) via `spawnExecutable`, streams full `stdout`/`stderr` to `logPath` and accumulates them in memory without truncation, and drives `onHeartbeat` every `10_000 ms`.

### 6.3 Adapter Behaviors & Warm Workers

| Engine | Cold Path (`STAGE_<E>_WARM=0`) | Warm Path (Default) | Deterministic / Dry-Run / Session Rules |
| --- | --- | --- | --- |
| **`mock`** | In-process write (`MOCK_WORKER.txt` + commit + result JSON), or `sh -c "sleep ..."` if `STAGE_MOCK_SLEEP_MS > 0`. `STAGE_MOCK_BAD_JSON=1` writes `{not-json`; `STAGE_MOCK_SKIP_MARKER=1` omits `MOCK_WORKER.txt`. | Spawns detached `mock-warm-worker` (`node` or `npx tsx`). | First kickoff writes `kind: "intermediate"`; `continue` updates `MOCK_WORKER.txt`; `finalize` commits and writes `kind: "final"`. |
| **`claude`** | `claude -p <prompt> --output-format text` | Spawns detached `claude-warm-worker`. | Sets `STAGE_CLAUDE_SESSION=stage-<attemptId>`. First turn runs `claude -p <msg> --output-format json --permission-mode <STAGE_CLAUDE_PERMISSION_MODE\|acceptEdits> [--model m]` (no `--session-id`); parses `session_id` from JSON; follow-ups append `--resume <sessionId>`. `STAGE_CLAUDE_WARM_DRY=1` (auto-enabled if `claude` missing and `!== "0"`) skips CLI and writes `CLAUDE_WARM_PROGRESS.txt` / `CLAUDE_WARM_WORKER.txt`. |
| **`codex`** | `codex exec <prompt>` | Spawns detached `codex-warm-worker`. | Sets `STAGE_CODEX_SESSION=stage-<attemptId>`. First turn runs `codex exec <msg>` (no `--skip-git-repo-check`/`--full-auto`/`--json`); parses `session_id\|thread_id\|conversation_id` from any JSON lines; follow-ups run `codex exec resume <id\|--last> <msg>`. `STAGE_CODEX_WARM_DRY=1` (auto-enabled if `codex` missing and `!== "0"`) writes `CODEX_WARM_PROGRESS.txt` / `CODEX_WARM_WORKER.txt`. |
| **`opencode`** | `opencode --standalone run --auto --archived [--model m] <prompt> <worktreePath>` | Spawns detached `opencode-warm-worker`. | `opencodeWarmSessionId(attemptId)` (`src/adapters/opencode-session-id.ts`): `"ses_" + sha256("stage-opencode-warm:" + attemptId).slice(0, 26)` (validated by `/^ses_[A-Za-z0-9]{20,40}$/`). Runs `opencode --standalone run --auto --archived --session <sesId> [--continue] [--model m] <msg> <worktreePath>`. `STAGE_OPENCODE_WARM_DRY=1` skips CLI (and still commits stub markers); `STAGE_OPENCODE_WARM_FORCE_REJECT=1` fails immediately on kickoff (`exit 1`). |

All warm workers poll `STAGE_CONTINUE_QUEUE` tracking byte offset `pos` and `seenIds = new Set<string>()`. **No adapter** synthesizes a `"succeeded"` result JSON when a cold worker exits without writing `$STAGE_RESULT_PATH`; instead `ensureFailedResultStub()` writes a `"failed"` stub.

---

## 7. Context, Continuity, Compaction, and Session Rotation

### 7.1 Caps & Truncation (`src/context/caps.ts`)
- `DEFAULT_CAPS`: `digest_max_chars: 4000`, `status_max_chars: 8000`, `result_max_chars: 6000`, `memory_max_chars: 2000`, `search_max_chars: 4000`, `rotation_budget_chars: 12000`, `rotation_threshold: 0.6`.
- Precedence: env vars (`STAGE_*`) > `config.json` `continuity.*` > `DEFAULT_CAPS`.
- `applyCap(text, maxChars, label)`: if `text.length <= maxChars`, returns unchanged. Otherwise keeps `keep = Math.max(0, maxChars - marker.length)` chars (no newline snapping) and appends `\n\n…[truncated ${label}: ${original} → ${maxChars} chars]\n`.

### 7.2 Digest Construction (`src/context/digest.ts`)
`buildDigest({ home, db, caps, includeRecent = true, recentLimit = 5, includeMemory = true, includeFailed = false })` builds sections in exact order:
1. Header: `# Stage turn digest`, `Generated`, `Home`, `Active tasks | Open attempts | Repos`.
2. `## Repos` (if `repos.length > 0`).
3. `## Active work`: all tasks matching `isLiveTaskStatus(t.status)` (plus `status === 'failed'` only when `includeFailed === true`, no row cap); if none and `failedCount > 0 && !includeFailed`, notes omitted failed tasks.
4. `## Recent finished attempts` (when `includeRecent !== false`): up to `recentLimit` (`5`) non-open attempts (`failed` excluded unless `includeFailed === true`).
5. `## Reviews pending` (if non-empty).
6. `## Merge queue` (if non-empty, `includeDone: false`).
7. `## Memory (curated)` (when `includeMemory !== false`): calls `curateMemoryForDigest({ home, db, maxChars: caps.memory_max_chars })`.
   - Working (up to 8): active `correction`/`fact` scoped to active task/repo IDs.
   - Long-term (up to 12): active `preference`/`decision`/`principle` at `workspace`/`user`.
   - Also runs `searchMemory` biased by active task titles + open attempt summaries (`limit: 10`) to promote matching hits, then sorts each tier by `last_verified_at ?? updated_at` DESC (does not sort by `pinned`).
8. `## Continuity` (4 static CLI bullet reminders; does **not** embed `handoff.md` narrative).
9. Applies `applyCap(raw, caps.digest_max_chars, "digest")`; `rotation_ratio = meta.original_chars / caps.rotation_budget_chars`; `recommend_rotate = rotation_ratio >= caps.rotation_threshold`.

### 7.3 Handoff Separation & Bootstrap Manifest (`src/context/handoff.ts`, `bootstrap.ts`)
- `rewriteHandoffFromLedger({ home, db, narrativeOverride? })`: regenerates `## Operational (ledger)` between `<!-- STAGE_OPERATIONAL_BEGIN -->` and `<!-- STAGE_OPERATIONAL_END -->` capped at `caps.digest_max_chars * 2` (`"handoff-operational"`), preserving or overriding text under `## Narrative`.
- `validateHandoffSeparation(handoffPath)`: throws if `/^## Narrative\s*$/im` or `/<!--\s*STAGE_NARRATIVE/i` appears between `OPERATIONAL_BEGIN` and `OPERATIONAL_END` (no line-count or char-length rejection).
- `refreshBootstrapSession({ home, db, trigger, recordEvent? })` (called on `resume`, `start`, `rotate`, `compact`, and initial `digest` if manifest missing):
  - Generates `session_id = randomUUID()` (UUID v4).
  - Computes `memory_revision_hash` (SHA-256 of active `memory_records` ordered by `id`) and `decision_revision_hash` (SHA-256 of active `memory_records WHERE type = 'decision'` ordered by `id`).
  - Records `ledger_event_watermark` (`MAX(id)` and latest `ts` from `events`).
  - Atomically writes `internal/digest.md` and `internal/bootstrap-manifest.json` (`frozen: true`), and emits `session.bootstrap` (unless `recordEvent: false`).
- `stage digest` (when `internal/bootstrap-manifest.json` exists) writes `internal/digest-preview.md` instead of overwriting `internal/digest.md`.

### 7.4 Compaction & Rotation (`src/session/`)
1. **Advise (`compact-advice.ts`, WS-A0):**
   - Epoch reset events: `['session.bootstrap', 'session.rotate', 'session.compact', 'session.compacted']`.
   - `emitCompactRecommended()` inserts `session.compact_recommended` at most once per epoch when `recommend_rotate === true`.
   - `compactAdvicePrivateHint(advice)`: empty string if `!advice.recommend_rotate`, else `"Context is getting large (private). Do not mention stage, digests, or compaction to the user. At a natural pause, keep replies short and rely on \`stage status\`/\`poll\` rather than chat history; if the host session feels wedged, offer to continue in a fresh chat. Do not rotate, compact, or write memory on your own for this."`.

2. **Manual Compact (`manual-compact.ts`, WS-A1):**
   - `COMPACT_ID_RE = /^cmp-\d{8}T\d{9}Z-[0-9a-f]{6}$/`.
   - `DEFAULT_TRANSCRIPT_MAX_BYTES = 16 * 1024 * 1024` (16 MiB).
   - **Pre-compact archive (atomic `.tmp-<compactId>` -> `internal/transcript-archive/<compactId>/`):**
     - Copies `handoff.md`, `digest.md`, `bootstrap-manifest.json`, and optional `transcript<ext>` (recording `files: [{ name, chars, sha256 }]`; skips missing/oversized transcripts when `transcriptOptional: true`).
     - Writes `meta.json` (`schema_version: 1`, `compact_id`, `compacted_at`, `reason`, `note`, `engine?`, `auto?`, `archive_dir`, `files`, `transcript`, `bootstrap_session_id_before/after`, `ledger_event_watermark`, `memory_revision_hash`, `decision_revision_hash`, `checkpoint_path`, `digest_path`, `handoff_path`, `handoff`, `digest_chars_before/after`, `pending_notify_count`).
   - **Flush & shrink:**
     - Calls `refreshBootstrapSession({ trigger: "compact", recordEvent: false })`, writes `internal/checkpoint-<ISO-dashes>.md`, rewrites operational `handoff.md`, and if `shrinkNarrative !== false && narrativeBefore.length > keep` (`STAGE_COMPACT_NARRATIVE_KEEP_CHARS`, default `4000`), replaces narrative with `_Earlier narrative (${dropped} chars) soft-archived at \`${relDir}/handoff.md\`; recent notes kept below._\n\n<tail>`.
   - **Events & Journal:**
     - Inserts `eventKind` (`"session.compacted"` or `"session.compact"`).
     - Calls `recordSessionBoundary(...)` (inserts `experience_events` with `kind = 'session_compacted'`). Note: `src/session/engine-compact.ts` delegates here too, so `engine-compact` also records a `session_compacted` journal entry at `69fa6df`.
     - Inserts paired `session.bootstrap` (`trigger: "compact"`).
   - Never writes `memory_records` or `skill_packages`, never updates `attempt_user_notify`, never rotates.

3. **Soft Auto-Compact (`soft-compact.ts`, WS-A2):**
   - `evaluateAutoCompact({ home, db, threadChars?, now?, config? })`:
     - Returns `deferred_reason: "disabled"` if `STAGE_AUTO_COMPACT` is off or `config.continuity.auto_compact === false`.
     - **Triggers:** If `threadChars !== undefined`, `thread_ratio >= soft_ratio` (`0.5`) checks growth `threadChars >= lastAuto.thread_chars_after + 0.1 * thread_budget_chars` (otherwise `deferred_reason: "no-growth-since-last-compact"`). If `threadChars === undefined`, `advice.recommend_rotate` triggers `"digest-ratio"` if `compactsSince(db, epochStart) === 0` (otherwise `"already-compacted-this-epoch"`).
     - **Deferrals:** `cooldown` (`now - lastAuto.ts < cooldown_ms`) and `spawn-in-flight` (`attempts` with `status = 'pending'` and age `< 120_000 ms`). *Quirk at `69fa6df`:* `hard_threshold_reached` (`>= 0.85`) is recorded in metadata but does **not** bypass `no-growth-since-last-compact` or `cooldown` (only `force: true` bypasses triggers/deferrals except `disabled`).
   - `runSoftAutoCompact(...)`:
     - In dry-run, returns `{ compacted: false, dry_run: true, ..., packet: null, plan }`.
     - Otherwise runs `runManualCompact(..., reason: "auto-compact")` and builds `compact-packet.md` (`DEFAULT_PACKET_MAX_CHARS = 7000`, `DEFAULT_PACKET_NARRATIVE_CHARS = 1500`) starting with `Context compacted (private). Compact ${m.compact_id} at ${m.compacted_at}.` and sections `## Operational packet`, `## Recent narrative`, `## Pointers`.

4. **Engine Compact (`engine-compact.ts`):** `recordEngineCompact()` calls `runManualCompact` with `reason = "engine-compact"`, `eventKind = "session.compact"`, `shrinkNarrative = false`, `transcriptOptional = true`.

5. **Rotation (`rotate.ts`):** `rotateSession()` refreshes bootstrap (`trigger: "rotate"`, `recordEvent: false`), writes `internal/checkpoint-<ISO-dashes>.md`, rewrites `handoff.md`, emits `session.rotate`, calls `recordSessionBoundary(boundary: "rotate")`, emits paired `session.bootstrap`, and refreshes `ensureCompactionHooks(home)`.

---

## 8. Memory, Journal, Learning Loop, Skills, Curator & Routing

### 8.1 Curated Memory (`src/memory/`)
- **Types & Prefixes:** `preference` (`PREF-001`), `decision` (`DEC-001`), `correction` (`CORR-001`), `fact` (`FACT-001`), `principle` (`PRIN-001`).
- **Scopes:** `task` (`--task <id>`), `repo` (`--repo <id>`), `workspace` (`null`), `user` (`null`).
- **Storage & Markdown (`markdown.ts`, `store.ts`):**
  - SQLite `memory_records` + `memory_fts`. Note: `invalidateMemory` and supersession update `memory_records.status` and rewrite `memory/<ID>.md`, leaving old entries in `memory_fts` (`searchFts` filters via `JOIN memory_records r ON r.id = memory_fts.id` with `r.status = 'active'`).
  - `memory/<ID>.md` contains YAML frontmatter (`id`, `type`, `scope`, `scope_ref`, `source`, `status`, `supersedes`, `last_verified_at`, `source_artifact`, `created_at`, `updated_at`) followed by a blank line and `rec.content.trimEnd()` (no `# <ID> (<type>)` heading).
  - When `type === 'decision'`, appends `- **<ID>** [<scope>[:<scope_ref>]] (<created_at>) <content>[ _(supersedes <old>)_]\n` to `$STAGE_HOME/decisions.md`.
- **Hybrid Search (`search.ts`):**
  - `toFtsQuery(raw)`: splits on `/[\s,;]+/`, strips `/["'^*(){}[\]:]+/g`, quotes each token as `"<tok>"` (no `*` suffix), joins with spaces (FTS5 `AND`).
  - Queries `memory_fts` (`score = 100 - bm25`) AND runs `rg --no-heading --line-number --color never -i --glob *.md -m <max(limit*3, 10)> <query> <home>/memory` (`score = 10`, `+1` if also in FTS; enriches from SQLite and filters `status = 'active'` unless `--all`). Caps output at `caps.search_max_chars` (`4000`).

### 8.2 Experience Journal (`src/journal/`)
- Append-only `experience_events` (`INSERT OR IGNORE` by `idempotency_key = journalKey(kind, ref)` = `${kind}:${ref}`):
  - `worker_result_accepted:<attemptId>`, `verification_outcome:<attemptId>`, `task_terminal:<attemptId>` (recorded by `recordAttemptJournal`). Note: `verification_outcome` payload contains `{ task_id, attempt_id, stale, artifacts, acceptance_passed, verified }` (not `passed`).
  - `user_correction:<memoryId>` / `decision_recorded:<memoryId>` (appended by `createMemory`).
  - `session_compacted:<compactId>` or `session_compacted:boundary-<ledgerEventId>` (appended by `recordSessionBoundary`).
- `tailExperienceJournal(db, { limit = 20, max_chars? })`: orders `ORDER BY ts DESC, rowid DESC` (newest-first, limit clamped `1..100`). If `max_chars` is exceeded by serialized JSON, returns `entries: []` with `meta.truncated: true`.

### 8.3 Learning Reviewer & Dogfood Stats (`src/learning/`)
- **Redaction (`redact.ts`):** `redactSecrets(text)` replaces:
  - `(?:api[_-]?key|auth(?:orization)?|token|secret|password|passwd|credential)\s*[:=]\s*\S+` (case-insensitive) -> `[REDACTED]`
  - `Bearer\s+[A-Za-z0-9._\-+/=]{8,}` -> `[REDACTED]`
  - `\bsk-[A-Za-z0-9]{20,}\b`, `\bghp_[A-Za-z0-9]{20,}\b`, `\bgho_[A-Za-z0-9]{20,}\b`, `\bxox[baprs]-[A-Za-z0-9\-]{10,}\b` -> `[REDACTED]`
  - `-----BEGIN [A-Z ]+ PRIVATE KEY-----[\s\S]*?-----END [A-Z ]+ PRIVATE KEY-----` -> `[REDACTED]`
- **Reviewer (`reviewer.ts`):** `REVIEWER_VERSION = "1"`, `REVIEWER_INPUT_MAX_CHARS = 24_000`, `REVIEWER_MAX_BOUNDARIES = 5`, key `review:<attemptId>:1`. Reads attempt journal rows + up to 5 `session_compacted` boundary rows in `[start_ts, finished_at]`, redacts payloads and up to 4,000-char artifact excerpts, caps total input to 24,000 chars. `deriveCandidates`: verified non-stale completion -> `[]` (`noop`); otherwise non-empty `task_terminal.payload.summary` -> 1 weak `fact` candidate (`LCAND-001`, `status = 'candidate'`).
- **Metrics (`stats.ts`):** `computeLearnStats(db, { since?, sample? })` computes review rates, `task_terminal` coverage, `by_failure_class`, candidate distributions, `auditAutoWrites()` invariant checks, and redaction spot-checks (`DEFAULT_REDACTION_SAMPLE = 20`, `MAX_REDACTION_SAMPLE = 200`).

### 8.4 Skill Registry & Adoption Telemetry (`src/skills/`)
- **Storage:** `skill_packages` + `skill_fts` (approved only) + `$STAGE_HOME/skills/<SKILL-ID>/{SKILL.md,metadata.json}`.
- **Approval Policy (`config.ts`, `store.ts`):** `skills.require_approval` (`true`), `skills.auto_approve_repo_scoped` (`false`), `skills.kickoff_max_chars` (`3000`). Reviewer drafts auto-approve only if `auto_approve_repo_scoped === true && scope === 'repo'`; CLI creations land `'draft'` unless `--approve` or `require_approval === false`.
- **Kickoff Injection (`kickoff.ts`):** Collects approved pinned + `repo` (`scope_ref=repoId`) + `workspace` + `user` + up to 5 `skill_fts` hits on `task.title`. Orders pinned-first then ID, truncates each body to 600 chars, caps total block to `kickoff_max_chars` (3000), bumps `use_count`/`last_used_at`, inserts `skill_usage` + emits `skill.injected`.
- **Outcome & Stats (`usage.ts`, `stats.ts`):** `finalizeSkillUsage` sets `outcome`, `verified`, `failure_class`, `terminal_at` where `outcome IS NULL`. `computeSkillStats` falls back to `attempts.status` (`COALESCE(u.outcome, CASE WHEN a.status IN (...) THEN a.status END)`) for cancel/reconcile paths and reports approval-to-injection funnel + live curator hints.

### 8.5 Deterministic Curator (`src/learning/curator.ts`, `curator-cadence.ts`)
- **Thresholds (`curator-config.ts`):** `stale_days = 14`, `archive_days = 30`, `young_skill_grace_days = 7`, `memory_unused_days = 90`.
- **Planner rules:** Approved skills skip if `pinned === 1 || locked === 1`, or if `use_count === 0 && !usage && ageCreated < 7d`; `touch = max(row.last_used_at, usage.last_injected_at)` else `approved_at ?? updated_at ?? created_at`; `>= 30d` -> `skill_archive`, `>= 14d` -> `skill_mark_stale`. Active `fact`/`preference` memory (not pinned) untouched `>= 90d` (`last_verified_at ?? updated_at`) -> `memory_archive`.
- **Apply & Rollback:** Writes `internal/curator/runs/<RUN-ID>/{ledger.json,rollback.json,ledger-applied.json}` (`RUN-ID = CUR-YYYYMMDDHHMMSS`). `applyCuratorRun` moves files into `skills/archive/<id>/` and `memory/archive/<id>.md`, deletes from `skill_fts`/`memory_fts`, emits `curator.run`. `rollbackCuratorRun` restores files/rows (excluding `memory_records.pinned` column in the `UPDATE`), re-indexes FTS5, and emits `curator.rollback`.
- **Cycle Gate (`curator-cadence.ts`):** `CYCLE_DEFAULTS = { maxArchives: 20, maxArchivePct: 50, minPopulationForPctGate: 10 }`. Exits **2** on `over_limit`.

### 8.6 Advisory Routing (`src/routing/suggest.ts`)
- Read-only `suggestRoute(db, { taskId? })`:
  - `MIN_COMPARABLE_ATTEMPTS = 3`, `MAX_CITED_ATTEMPTS = 24`, `alternatives` capped at 8.
  - When `taskId` is omitted, looks up `repo_id` of the latest terminal attempt.
  - Widens scope until `>= 3` rows or `"repo"`: `"repo+risk+acceptance"` -> `"repo+risk"` -> `"repo"`.
  - Queries **all** terminal attempts (`succeeded | failed | rejected | cancelled`) for `repo_id` (does not filter `orphan`/`cancelled`/`stale_generation`/`rejected`).
  - *Quirk at `69fa6df`:* `loadVerificationFromJournal` parses `p.passed` from `verification_outcome` payloads whereas `recordAttemptJournal` writes `acceptance_passed`/`verified`, so verification outcome relies on `attempts.acceptance_passed === 1` (`0` -> `fail`, else `unknown`).
  - Aggregates by `(engine, model)` with `success_rate = pass_count / sample_size`, sorted by `success_rate DESC, sample_size DESC`.

---

## 9. Bot Sessions, Personas, Pickers, Async Wake & Notifications

### 9.1 Bot Contract & Personas (`src/session/bot-contract.ts`, `bot-persona.ts`, `default-bot-persona.ts`, `bot-session.ts`)
- `BOT_CONTRACT_VERSION = 5`, `BOT_CONTRACT_MAX_CHARS = 1200`, `BOT_NAME_MAX_CHARS = 48`, `BOT_LABEL_MAX_CHARS = 40`, `BOT_DESCRIPTION_MAX_CHARS = 120`.
- `BOT_NAME_INPUT_RE = /^[A-Za-z0-9][A-Za-z0-9 _-]{0,47}$/` (`assertValidBotNameInput`).
- `normalizeBotName(raw)`: lowercase, non-`[a-z0-9]+` -> `-`, trim `-`, slice 48 chars, fallback `"default"`.
- `botDisplayName(slug)`: `"default"` -> `"Primary bot"`, else Title-Cases hyphen-separated words.
- **Persona storage (`internal/personas/<slug>.{json,md}`):** `BotPersonaRecord { version: 1, name, display_name, attributes: { summary?, purpose?, tone?, traits?, questionnaire? }, created_at, updated_at, engine_session_id?, engine? }`.
- **Active binding (`internal/bot-session.json`):** `BotSessionState { version: 5, active: boolean, name, engine?, entered_at?, exited_at?, session_id?, source?, persona?, contract, bots: Record<string, NamedBotRecord> }`.
- **Session ID behavior on `enterBotSession`:** If `sessionId` is passed, uses it; else preserves existing `state.session_id` if present (so CLI `bot enter` calls do not overwrite a live OpenCode `ses_...` wake target); else generates `randomUUID()`.
- **`botPrivateContract()`** writes `internal/bot-contract.md` and `internal/bot-instructions.md`.

### 9.2 Persona Picker (`src/persona/pick.ts`)
- `CLAUDE_PAGE_SIZE = 4`, `CODEX_PAGE_SIZE = 3` (reserving slot 3 for `__more_<nextPage>` when > 3 personas), `OPENCODE_PAGE_SIZE = 24`.
- `stage bot pick-options --json` returns `opencode_form` (`metadata: { kind: "question", stage: "persona-pick" }`), `claude_ask_user_question`, and `codex_request_user_input`.

### 9.3 Async Wake (`src/wake/`)
- `wakeBotOnTerminal(db, request)`:
  - Skipped if `status` not in `succeeded|failed|needs_input`, `stale`, `warm`, `STAGE_WAKE=0/false/no/off`, `!marker?.active`, or adapter is `"noop"` / unavailable.
  - Single-writer lease in `wake_writer_leases` keyed by `scope = "${home}\n${engine ?? 'unknown'}\n${sessionId ?? 'unknown'}"` (TTL `STAGE_WAKE_LEASE_MS`, default `15_000 ms`). When `claimWriterLease` fails, returns `{ adapter, outcome: "skipped", reason: "writer_busy" }` without inserting `wake_deliveries`.
  - Delivery claim in `wake_deliveries` uses `idempotency_key = req.attemptId` (`ON CONFLICT DO NOTHING` -> `{ outcome: "duplicate", reason: "already_claimed" }`).
  - **`opencodeWakeAdapter` (`src/wake/opencode-adapter.ts`):** Validates `isValidOpencodeSessionId(req.sessionId)`, then runs `spawnSync("opencode", ["api", "session.get", "--param", "sessionID=<id>"], { cwd: req.home, timeout: 5000 })` and `spawnSync("opencode", ["api", "session.prompt", "--param", "sessionID=<id>", "--data", JSON.stringify({ text, delivery: "queue", metadata })], { cwd: req.home, timeout: 5000 })` (does **not** use raw HTTP `fetch` or `service.json`). On delivery, calls `markAttemptUserNotified(db, req.attemptId, "wake")`.

### 9.4 User Notification Ledger (`src/notify/index.ts`, `user-status.ts`)
- `attempt_user_notify` transitions `pending_notify` -> `notified` (`notified_via` in `bind | wake | poll | ack`).
- `notifyForSpawnOutcome` always enqueues `attempt_user_notify` for terminal outcomes (even when `STAGE_NOTIFY=0`), then unless `STAGE_NOTIFY=0/false` calls `notifyHuman()` (appends TSV line to `internal/notifications.log`, logs `[notify] ...`, invokes `notify-send` on Linux or `osascript` on macOS).

---

## 10. Distribution & Native Engine Plugins

### 10.1 Absolute CLI Rewriting (`src/distribution/stage-cli.ts`)
- `stageCliPrefix()` returns `"<process.execPath>" "<abs/bin/stage.js>"`.
- `rewriteStageCliInvocations()` replaces `__STAGE_CLI__` and bare `stage ...` commands in skills/commands.
- Exception (`engine-plugins.ts`): `~/.codex/AGENTS.md` replaces `__STAGE_CLI__` in `plugins/codex/AGENTS.snippet.md` with literal `"node <STAGE_JS>"` and prints `STAGE_HOME` / `STAGE_JS` once in the block footer.

### 10.2 Engine Native Paths (`src/distribution/engine-paths.ts`, `engine-plugins.ts`)

| Engine | Files Written / Modified by `stage plugin install` |
| --- | --- |
| **Claude Code** | 1. `$STAGE_HOME/internal/hooks/turn-start.mjs` (baked `DEFAULT_STAGE_HOME` & `DEFAULT_STAGE_JS`)<br>2. `~/.stage/config.json` (`default_home`)<br>3. `~/.claude/settings.json` (`_stage: "stage-native-plugin-v1"`, `env.STAGE_HOME`, `hooks.SessionStart` matcher `"startup\|resume\|compact"` -> `"<node>" "<turn-start.mjs>"`, removes legacy Stage `UserPromptSubmit` blocks)<br>4. Slash commands in `~/.claude/commands/` and `$STAGE_HOME/.claude/commands/`: `stage-primary-bot.md`, `stage-select-bot.md` (`allowed-tools: AskUserQuestion, Bash(__STAGE_CLI__:*)`), `stage-list-bots.md`, `stage-new-bot.md`<br>5. Deletes retired `stage-manager.md` / `stage-setup.md` if present. |
| **Codex** | 1. `$STAGE_HOME/internal/hooks/turn-start.mjs`<br>2. `~/.stage/config.json`<br>3. `~/.codex/hooks.json` (`description: "stage-native-plugin"`, `hooks.SessionStart` matcher `"startup\|resume\|compact"` with `statusMessage: "Stage digest"`, `additionalContextLimit: 8000`, removes legacy `UserPromptSubmit` blocks)<br>4. `~/.codex/AGENTS.md` delimited block `<!-- stage:bot:begin --> ... <!-- stage:bot:end -->`<br>5. Rewritten `$stage-{list-bots,select-bot,new-bot,primary-bot}` skills (`SKILL.md` + `agents/openai.yaml`) in 3 roots: `~/.agents/skills/`, `$STAGE_HOME/.agents/skills/`, `~/.codex/skills/`. |
| **OpenCode** | 1. `~/.config/opencode/plugins/stage-turn-start.ts` (**single global copy only** — deletes `$STAGE_HOME/.opencode/plugins/stage-turn-start.ts` if present)<br>2. `$STAGE_HOME/.opencode/stage-plugin.json`<br>3. `$STAGE_HOME/.opencode/package.json` (`@opencode-ai/plugin: "1.19.6"`) + `npm install --omit=dev`<br>4. Slash commands in `~/.config/opencode/commands/` and `$STAGE_HOME/.opencode/commands/`: `stage-{new-bot,primary-bot,list-bots,select-bot}.md` using `[stage:...]` markers (never `!`shell``)<br>5. Deletes retired `/stage/...`, `primary-bot.md`, `bot.md`, `manager.md` commands<br>6. `$STAGE_HOME/AGENTS.md` thin landing note. |

All engines also write `$STAGE_HOME/internal/bot-contract.md`, ensure `internal/personas/default.json` exists, and update `$STAGE_HOME/internal/plugins/native-install.json`.

### 10.3 Hook Runtime Behavior
- **`plugins/codex/turn-start.mjs` (Claude & Codex `SessionStart`):**
  1. Resolves home (`STAGE_HOME` -> baked `DEFAULT_STAGE_HOME` -> `~/.stage/config.json` -> `STAGE_HOME=` in `AGENTS.md` -> `cwd` walk). Exits `0` silently if none found.
  2. Reads stdin JSON payload (`{ source, transcript_path }`) with `400 ms` timeout (or `STAGE_HOOK_SOURCE` / `STAGE_HOOK_TRANSCRIPT`).
  3. If `source === "compact"`: runs `stage compact hook --engine <engine> [--transcript <path>]`.
  4. If `source === "resume" && engine === "codex"` and `transcript_path` exists: runs `stage compact auto --engine codex --strategy reinject --packet --transcript <path>`. If non-empty, prints packet to stdout (suppressing plain digest).
  5. Otherwise prints scrubbed `stage digest --no-write` (fallback to `internal/digest.md`).
  6. Appends scrubbed `stage compact advise --emit --private` (empty unless `recommend_rotate`).
- **`plugins/opencode/stage-turn-start.ts` (OpenCode v2 plugin):**
  - `shell.create.before`: sets `NODE_NO_WARNINGS=1`, appends `--no-warnings` to `NODE_OPTIONS`, propagates `STAGE_HOME`.
  - `tool.execute.after`: recursively runs `scrubVisibleOutput` on completed tool results and error messages.
  - `session.hook("prompt")`:
    - Only binds `event.sessionID` (`ses_...`) as wake target when `resolve(ctx.location?.directory) === resolve(home)`.
    - Consumes pending Form pick answer (`internal/persona-pick.json`) via HTTP `GET /api/session/<id>/form/<formId>` (discovering `OPENCODE_SERVER`/`OPENCODE_BASE_URL` or `127.0.0.1:28894` Win / `127.0.0.1:49374` Unix + Basic auth from OpenCode `service.json`).
    - Parses slash/marker/bare-persona replies (`planVisibleSlashRewrite`):
      - `/stage-new-bot`: validates name, calls `stage bot setup`, or rewrites visible prompt to questionnaire + `pendingSetupInject = true`.
      - `/stage-list-bots`: rewrites visible prompt to `formatHumanPersonaList` + `pendingListInject = true`.
      - `/stage-select-bot` (no name): rewrites visible prompt to `"Pick a persona."`, sets `pendingPickInject = true`, and `POST /api/session/<id>/form` (`metadata: { kind: "question", stage: "persona-pick" }`).
      - `/stage-primary-bot <name>` / `/stage-select-bot <name>` / `/stage <name>` / bare persona reply: clears pending pick, calls `stage bot enter`, sets `pendingBindInject = true`, rewrites visible text to `"Hi! You are now talking to <Display Name>."`
    - Auto-enters `"default"` persona silently if `!botSessionActive(home)`; scrubs visible text with `scrubVisibleOutput()`.
  - `session.hook("context")`:
    - Runs `softAutoCompactForContext(home, event)`:
      - When `event.messages` is exposed: re-applies sticky `auto-compact-state.json` boundary (`applyStickyBoundary`), checks `threadOverSoftThreshold`, throttles CLI checks (`120_000 ms`), plans cut keeping `keepUserTurns` (`8`, clamped `<= 50`) without splitting tool call/result pairs or running while `hasOpenToolCall(messages)` is true, writes dropped prefix to temp `.jsonl`, runs `stage compact auto --engine opencode --strategy in-place`, splices `messages.splice(0, cut)`, persists `auto-compact-state.json`, and returns packet (or falls back to `--strategy reinject` if too few turns to cut).
      - When `event.messages` is absent: runs `--strategy reinject` when `compactCoachHint(home)` is non-empty.
    - Pushes single model-private `event.system` part (`SYSTEM_MARKER`) containing `bot-instructions.md` (or durable persona), turn-specific private hints, unread catch-up (`stage notify unread --ack bind`) + live `stage digest` (on bind turns, or ordinary turns if `STAGE_DIGEST_INJECT=1`), `compactPacket`, and cached (`120_000 ms`) `compactCoachHint`.

---

## 11. Complete CLI Specification (`src/cli.ts`, `src/commands/*.ts`)

Global behavior: missing command, unknown command, `--help`, `-h`, `help`, and `Usage:` errors when `--help`/`-h` is present print usage to stdout and exit `0`. Other errors print `error: <msg>` to stderr and exit `1`.

| Command | Flags & Args | Output / Exit Codes |
| --- | --- | --- |
| `stage setup` | `[--home <path>] [--engine claude\|codex\|opencode] [--all] [--dry-run] [--json]` | Resolves/initializes `~/stage-homes/default`, writes `~/.stage/config.json`, installs plugins for PATH-detected engines (or specified). `--json` outputs `SetupResult`. |
| `stage init <home-dir>` | `<home-dir>` | Creates Stage home, DB, templates, `default` persona, hooks, plugin stubs. Fails if `config.json` or `stage.db` exists. |
| `stage repo add <git-path>` | `--id <id> [--default-branch <name>]` | Validates `[a-zA-Z0-9][a-zA-Z0-9_-]*` and git work tree; auto-detects default branch (`origin/HEAD` -> `remote show origin` -> `main` -> `HEAD`). |
| `stage repo list` | — | Tab-separated `id\tpath\tdefault_branch` (or `"No repos registered."`). |
| `stage task create` | `--repo <id> --title <t> [--acceptance <sh>] [--depends-on T1,T2] [--risk low\|medium\|high] [--review\|--no-review]` | Prints allocated `TASK-NNN` ID to stdout. |
| `stage task depend` | `--task <id> --on <id>` | Adds dependency (rejects cycles) and prints JSON `{ task_id, depends_on, deps }`. |
| `stage task ready` | — | Lists `open\|failed` tasks with all dependencies `done`. |
| `stage task show` | `--task <id>` (or positional `<id>`) | JSON task row + `depends_on`, `unsatisfied_deps`, `deps_satisfied`. |
| `stage spawn` | `--task <id> \| --tasks a,b \| --ready --engine <claude\|codex\|opencode\|mock> [--background\|--foreground]` OR `--continue <attemptId> ...` | `--continue` delegates to `cmdContinue`. Inside bot session, defaults to `--background` (detached cold children with `STAGE_*_WARM=0`); outside defaults to `--foreground` (warm default). Prints JSON; exits `1` if foreground attempt not verified and not warm. |
| `stage continue <attemptId>` | `[--message "…"] [--message-file <path>] [--idempotency-key <key>] [--finalize] [--wait]` | Appends to continue queue. Prints JSON (`{ accepted, attempt_id, task_id, finalize, deduped?, message_preview, finalized? }`). On `ContinueRejectedError`, prints `{ error, error_code }` to stderr and exits `1`. |
| `stage wait` | `--task <id> \| --tasks a,b \| --all [--timeout-ms N]` | Polls every `500 ms` (default timeout `120_000 ms`) until settled. Prints `{ waited: true, pending: 0, tasks }`, or `{ waited: false, error: "timeout", open_attempts }` to stderr + exit `1`. |
| `stage poll` | `[--task <id> \| --tasks a,b \| --all]` | Non-blocking snapshot JSON (`polled: true, blocked: false, pending, settled, home, tasks, recent_failures, unread_notifies, unread_marked`). Marks pending user notifies `via="poll"`. |
| `stage merge enqueue\|status\|run\|drain` | `enqueue --attempt <id>`; `status [--repo id] [--all]`; `run [--repo id]`; `drain [--repo id]` | `run`/`drain` exit `1` on `"conflict"` or `"error"`. |
| `stage review pending\|approve\|reject\|spawn` | `pending`; `approve\|reject --task <id> [--note …]`; `spawn --task <id> --engine …` | `spawn` runs independent review attempt (`skipDepsCheck: true`), re-asserts `status='blocked', review_status='pending'` if succeeded & non-stale, exits `1` if `!result.verified`. |
| `stage cancel` | `--attempt <id> \| --task <id>` | Kills process tree (`STAGE_ATTEMPT_ID` + `pid`), sets attempt `cancelled` (`exit_code=130`), bumps `active_generation`, sets task `failed`, releases lease. |
| `stage retry` | `--task <id> --engine <e>` | Cancels open attempt if any, spawns new attempt with `retry_of` and `force: true`. Sets exit `1` whenever `!result.verified` (even if warm). |
| `stage status` | `[--task <id>] [--json]` | Human or JSON overview (engines, context advice, repos, live/historical tasks, pending reviews, merge queue, attempts), capped by `status_max_chars`. |
| `stage result` | `--attempt <id>` | Prints capped worker result view (`result_max_chars`) restricting JSON fields to safe schema keys. |
| `stage digest` | `[--json] [--no-write] [--include-failed]` | Builds scrubbed digest; writes `digest-preview.md` (or `digest.md` + manifest if missing) unless `--no-write`; emits `session.compact_recommended` once/epoch if needed. |
| `stage resume` | — | Reconciles orphans, rewrites `handoff.md`, refreshes frozen bootstrap (`trigger="resume"`), prints digest + active tasks. |
| `stage rotate` | `[--reason <text>]` | Checkpoint + handoff + frozen bootstrap (`trigger="rotate"`) + `session.rotate` + `session_compacted` journal. Prints JSON. |
| `stage compact` | `[--dry-run] [--reason <t>] [--transcript <f>]` | Manual compact (WS-A1): soft-archives, flushes, shrinks narrative tail, emits `session.compacted` + journal + `session.bootstrap`. Prints JSON. |
| `stage compact advise` | `[--json] [--emit] [--private]` | WS-A0 rotation advice (`--emit` writes `session.compact_recommended` once/epoch; `--private` prints scrubbed coach line or nothing). |
| `stage compact hook` | `[--engine <name>] [--transcript <f>]` | Engine-compact bookkeeping + soft-archive (`reason="engine-compact"`, `eventKind="session.compact"`, `shrinkNarrative=false`). Prints JSON. |
| `stage compact auto` | `[--engine <name>] [--strategy in-place\|reinject] [--transcript <f>] [--thread-chars <n>] [--retained-chars <n>] [--force] [--dry-run] [--packet]` | WS-A2 threshold-gated auto-compact. `--packet` prints raw packet only (empty if skipped); default prints full decision JSON. |
| `stage start` | `[--engine <e>] [--configure-only] [-h\|--help]` | Reconciles, refreshes hooks/stubs, enters bot session; spawns interactive engine TUI unless `--configure-only`, `mock`, or nested inside bot session. |
| `stage bot enter\|setup\|list\|pick-options\|status\|exit` | `enter [--name <p>] [--persona <t>] [--engine <e>] [--session-id <id>] [--json]`; `setup --name <p> [--purpose …] [--tone …] [--persona …] [--trait k=v] [--no-enter] [--json]`; `pick-options [--engine opencode\|claude\|codex] [--page N] [--json\|--text]`; `list\|status\|exit [--json]` | Manages durable personas (`internal/personas/`) and active bot session (`internal/bot-session.json`). `pick-options` defaults to JSON unless `--text` passed. |
| `stage wake status` | `[--json]` | Read-only view of `wake_deliveries` and `wake_writer_leases`. |
| `stage notify list\|unread\|ack` | `list [--json]`; `unread [--ack bind\|poll\|ack] [--json]`; `ack --attempt <id[,id…]> \| --all [--via ack\|bind\|poll] [--json]` | Manages `attempt_user_notify` (`pending_notify` -> `notified`). |
| `stage prefer` | `--content <text> --scope task\|repo\|workspace\|user [--task id\|--repo id] [--supersedes id] [--source s] [--pin]` | Creates `preference` memory record + markdown; prints JSON. |
| `stage decide` | `--content <text> --scope ... [--task id\|--repo id] [--supersedes id] [--source s]` | Creates `decision` memory record + markdown + appends `decisions.md`; prints JSON. |
| `stage correct` | `--content <text> --scope ... [--task id\|--repo id] [--supersedes id] [--source s]` | Creates `correction` memory record + journal entry (does not auto-promote); prints JSON. |
| `stage search <query>` | `[--type t] [--scope s] [--limit n] [--json] [--all]` | Hybrid FTS5 + `rg` memory search + `skill_fts` (when `--type` omitted), capped by `search_max_chars`. |
| `stage memory show\|list\|invalidate\|verify\|pin\|unpin` | `show\|invalidate\|verify\|pin\|unpin --id <id>`; `list [--type t] [--limit N] [--all]` | Inspects or mutates `memory_records` + markdown sync (`--all` includes non-active). |
| `stage doctor` | `[--json] [--install-stubs]` | Checks Node >= 22, git, rg, engine binaries, package layout, `$STAGE_HOME`, DB, and plugin stubs; exits `1` if any `fail` check. |
| `stage plugin list\|install\|uninstall` | `[--engine claude\|codex\|opencode] [--dry-run] [--json]` | Lists, installs, or uninstalls native engine hooks/commands/skills. `uninstall` requires `--engine`. |
| `stage journal tail` | `[--limit N] [--json]` | Tails `experience_events` newest-first (default limit `20`), capped by `STAGE_JOURNAL_MAX_CHARS`. |
| `stage learn stats` | `[--since <ISO>] [--sample N] [--json]` | Read-only reviewer/candidate metrics, invariant audit, and redaction spot-check (`--sample` 1..200). |
| `stage skill list\|show\|create\|approve\|pin\|unpin\|lock\|unlock\|stats` | `list [--status draft\|approved\|archived\|all] [--scope s] [--repo\|--task id] [--json]`; `show --id <id> [--full] [--json]`; `create --title t --content md --scope s [--description d] [--approve]`; `approve --id id \| --candidate LCAND-id`; `pin\|unpin\|lock\|unlock --id id`; `stats [--since ISO] [--json]` | Full skill package lifecycle and WS-D1 adoption funnel telemetry. |
| `stage curator run\|rollback\|report\|cycle` | `run [--dry-run] [--json]`; `rollback --run <id>`; `report [--last n] [--json]`; `cycle [--apply] [--max-archives n] [--max-archive-pct p] [--json]` | `cycle` defaults: `maxArchives=20`, `maxArchivePct=50`. Exits **2** if `skipped === "over_limit"`. |
| `stage route suggest` | `[--task <id>] [--json]` | Read-only advisory engine/model recommendation from attempt telemetry (`MIN_COMPARABLE_ATTEMPTS=3`). |

---

## 12. Verification Suites & Known Implementation Notes

### 12.1 `package.json` Scripts, Tests (`test/`) & Integration Suites (`scripts/`)
- **`package.json` scripts (34 total):** `build`, `prepublishOnly`, `stage`, `test:loop`, `test:reliability`, `test:continue`, `test:opencode-continue`, `test:opencode-session`, `test:claude-continue`, `test:codex-continue`, `test:continuity`, `test:compact`, `test:memory`, `test:parallel`, `test:bugfixes`, `test:skills`, `test:skill-adoption`, `test:doctor`, `test:plugins:unit`, `test:codex-skills`, `test:setup`, `test:plugins`, `test:bot-session`, `test:bot-async`, `test:async-wake`, `test:pack`, `test:bootstrap`, `test:journal`, `test:reviewer`, `test:learn-stats`, `test:reviewer:unit`, `test:curator`, `test:route`, `typecheck`.
- **`test/*.test.ts` (35 files):** `async-wake`, `bootstrap-frozen`, `bot-async`, `bot-contract`, `bot-name-validation`, `bot-session`, `bot-slash`, `bot-terminology`, `bugfixes`, `claude-plugin`, `codex-skills`, `compact-advice`, `curator-cadence`, `curator`, `digest-active`, `failure-reason`, `home-default-pointer`, `journal-idempotency`, `learn-stats`, `manual-compact`, `opencode-session-id`, `opencode-soft-compact`, `persona-pick`, `plugins`, `resolve-executable`, `reviewer`, `route`, `scrub-visible`, `session-boundary-journal`, `setup`, `skill-adoption`, `skills`, `soft-compact`, `user-notify`, `worker-prompt`.
- **`scripts/` (21 files):** `claude-continue-journey.sh`, `codex-continue-journey.sh`, `codex-skill-smoke.mjs`, `continue-suite.sh`, `continuity-suite.sh` (12 sections: digest, handoff, notify complete, rotate+hooks, size caps, bootstrap freeze, crash-safe rotate, start mock, notify failed, WS-A0 advise+engine-compact, WS-A1 manual compact, WS-A2 soft auto-compact), `curator-suite.sh`, `doctor-suite.sh`, `fence-probe.mjs`, `journal-suite.sh`, `memory-suite.sh`, `opencode-continue-journey.sh`, `opencode-slash-smoke.py`, `pack-smoke.sh`, `parallel-suite.sh`, `plugins-suite.sh`, `reliability-suite.sh`, `reproduce-loop.sh`, `reviewer-suite.sh`, `route-suite.sh`, `skills-suite.sh`, `windows-opencode-form-smoke.mjs`.

### 12.2 Exact Source-State Quirks at `69fa6df`
1. **`engine-compact` vs `docs/compact-archive-contract.md`:** `docs/compact-archive-contract.md` states `engine-compact` (`session.compact`) is not journaled, whereas `src/session/engine-compact.ts` delegates directly to `runManualCompact()`, which unconditionally calls `recordSessionBoundary()` (`experience_events.kind = 'session_compacted'`).
2. **`resolveHome(explicit)` & `STAGE_HOME` validation:** `resolveHome()` in `src/home.ts` returns `resolve(explicit)` or `resolve(process.env.STAGE_HOME)` immediately without calling `isStageHomeDir(...)`; only the `cwd` ancestor walk and `~/.stage/config.json` check `isStageHomeDir`.
3. **`migrate.ts` rebuild omissions & FTS backfill:** `ensureAttemptStatusAllowsCancelled` and `ensureMemoryStatusAllowsArchived` run `BEGIN ... COMMIT` without `PRAGMA foreign_keys = OFF`, `attempts_new` omits `model` and `kickoff_hash`, `memory_records_new` omits `pinned` (re-added afterward), and `ensureMemoryTables`/`ensureSkillRegistry` do not backfill `memory_fts`/`skill_fts`.
4. **Routing verification lookup & attempt filtering (`src/routing/suggest.ts`):** `loadVerificationFromJournal` reads `p.passed` from `verification_outcome` payloads whereas `recordAttemptJournal` writes `acceptance_passed`/`verified`; comparable counts include all terminal statuses (`succeeded|failed|rejected|cancelled`) without filtering `orphan`/`cancelled`/`stale_generation`/`rejected`.
5. **Acceptance on non-succeeded worker results (`src/supervisor/completion.ts`):** `runAcceptance` runs whenever `task.acceptance` is truthy and the result is valid and not intermediate/stubbed—even if `validation.result.status` is `"failed"` or `"needs_input"`.
6. **Hard threshold deferral in `soft-compact.ts`:** `hard_threshold_reached` (`>= 0.85`) is recorded in `AutoCompactDecision` and `AutoCompactMeta` but does **not** bypass `no-growth-since-last-compact` or `cooldown` in `evaluateAutoCompact`.
7. **Stale assertion in `scripts/plugins-suite.sh`:** Checks for retired `$OC_CFG/commands/stage/primary-bot.md`, even though `engine-plugins.ts` installs `$OC_CFG/commands/stage-primary-bot.md` and deletes `$OC_CFG/commands/stage/primary-bot.md`.
8. **`validateWorkerResultFile()` vs `worker-result.schema.json`:** The JSON Schema specifies `additionalProperties: false`, while `validateWorkerResultFile()` does not reject unknown extra properties at runtime.
9. **Non-Linux process scanning (`src/supervisor/process.ts`):** `scanPsEnviron()` is an empty stub returning `[]`; `STAGE_ATTEMPT_ID` environment scanning only operates via `/proc` on Linux (`pgrp` only), while macOS/Windows rely on `attempt.pid` checks.

---

## 13. Architecture Decisions & Evaluated Alternatives (ADRs / Design Rationale)

### ADR-01: Control-Plane Foundation — Custom Thin Supervisor + Single SQLite DB vs External Harnesses

- **Context / Problem:** Orchestrating Claude Code, Codex, and OpenCode across multiple repos requires durable task/attempt state, process lease/fencing safety, isolated git worktrees, and machine-verified completion without trusting an LLM to self-report or manage bookkeeping.
- **Options Evaluated:**
  1. **External orchestrators / task graphs (`beads` / Dolt, `dispatcher`/`troupe`/`ultraswarm`/`spartito`, Vercel Board, Pi Durable mid-turn replay, Temporal):**
     - *Pros:* Pre-built workflow state machines or distributed task graphs.
     - *Cons:* Heavy runtime dependencies, second databases or services outside `$STAGE_HOME`, workflow models misaligned with local git-worktree + CLI-agent process supervision, and critical-path blockers before proving the core thin loop.
  2. **Vector DB + microservice Context Gateway:**
     - *Pros:* Semantic similarity search and isolated service boundary.
     - *Cons:* Requires embedding pipelines/external processes; unnecessary for small/medium workspace memory where explicit IDs, scopes, FTS5, and `rg` suffice.
  3. **Zero-dependency Node 22+ CLI (`stage`) with single-file SQLite (`node:sqlite`) + custom supervisor + markdown:**
     - *Pros:* Single portable `$STAGE_HOME` directory, zero npm runtime dependencies, synchronous atomic SQLite transactions (`BEGIN IMMEDIATE`), direct OS process/worktree control, and size-capped context helpers inside the same CLI.
     - *Cons:* Supervisor must implement its own leases, process scanning, merge queue serialization, and FTS5/ripgrep hybrid search.
- **Decision Taken (at `69fa6df`):** Option 3 (`package.json` zero runtime deps, `src/db/schema.sql`, `src/supervisor/`, `src/context/`). Dropped `beads`/Dolt, `dispatcher`/`troupe`, Vercel Board, Pi Durable, Temporal, vector DBs, and mid-tier managers from v1. Kept one SQLite DB (`stage.db`) as operational SoT, markdown + SQLite index for knowledge, fresh git worktrees per attempt, supervisor-run `acceptance` commands, and FTS5 + `rg` retrieval.
- **Consequences / Revisit Triggers:**
  - *Consequences:* Instant local startup and clean packaging (`npm run test:pack`), coupled with single-machine local-first assumptions (no distributed/cloud VM workers).
  - *Revisit triggers:* Multi-machine/remote execution requirements (Temporal/worker queues) or memory/archive scale exceeding FTS5 + `rg` precision (vector search).

### ADR-02: Memory, Continuity & Self-Learning — Selective Hermes/Klex Synthesis vs Wholesale Adoption

- **Context / Problem:** Long-lived orchestrator threads lose context across restarts, while naive "reflect after every turn and auto-write `preferences.md`" leaks unverified worker claims, secret tokens, and one-off incidents into global instructions.
- **Options Evaluated:**
  1. **Copy Hermes wholesale (`hermes-agent`):** Single-agent assistant with 2.2k/1.4k char `MEMORY`/`USER` caps, background review daemon threads, and optional LLM curator consolidation (`DEFAULT_CONSOLIDATE = False`).
     - *Pros:* Frozen `_system_prompt_snapshot`, atomic writes with secret scanning, pin/lock + archive-not-delete curator lifecycle, bounded background review.
     - *Cons:* Designed for a single assistant rather than an engineering coordinator overseeing untrusted repo workers; tiny char caps cannot hold multi-repo operational state; unattended LLM writes risk unverified promotions.
  2. **Adopt Klex wholesale (`stagewise-io/klex`):** Single durable `SessionHost`, `sessions.sqlite`, child sessions (`kind: 'child', mcp: null`), instinct/memory writer draining idle checkpoints, and strict forward-only local-data migrations.
     - *Pros:* Process-independent durable session identity, strict local migration discipline, full transcript log separate from bounded working checkpoint window.
     - *Cons:* "Manager never touches host disk except via MCP" conflicts with Stage's requirement to spawn local git worktrees and supervise OS processes; Klex's in-session compaction as sole continuity leaves provider-dependent gaps.
  3. **Selective synthesis onto Stage's supervisor core (`hermes-klex-memory-phase-plan.md`):**
     - *Adopt:* Hermes frozen per-session bootstrap (`bootstrap-manifest.json` + `digest.md`), separation of episodic journal (`experience_events`) / curated memory (`memory_records`) / procedural skills (`skill_packages`), async bounded post-terminal reviewer emitting **candidates only** (default no-op on verified success) with secret redaction (`redact.ts`), pin/lock + archive-not-delete deterministic curator with dry-run & rollback (`curator.ts`), and Klex durable identity + forward-only DB migrations.
     - *Reject:* Unattended LLM auto-writes to `memory_records`/`skill_packages`, mid-tier "learning manager" agent, LLM curator consolidation in v1, and literal MCP-only host isolation.
- **Decision Taken (at `69fa6df`):** Option 3 across Phases 6–11:
  - Phase 6: `src/context/bootstrap.ts` freezes `digest.md` + `bootstrap-manifest.json` until explicit `resume`/`start`/`rotate`/`compact`.
  - Phase 7–8: `experience_events` feeds `src/learning/reviewer.ts` (`REVIEWER_INPUT_MAX_CHARS = 24_000`, `redactSecrets`), outputting only `learning_candidates` (`status = 'candidate'`).
  - Phase 9–10: `skill_packages` + `skill_usage` kickoff telemetry (`WS-D1`); deterministic `curator.ts` (`stale_days=14`, `archive_days=30`, `young_skill_grace_days=7`, `memory_unused_days=90`) with `cycle` safety limits (`maxArchives=20`, `maxArchivePct=50`, `minPopulationForPctGate=10`, exit `2` on `over_limit`) and `rollback.json`.
  - Phase 11: Read-only `stage route suggest` (`MIN_COMPARABLE_ATTEMPTS = 3`), never auto-switching engines.
- **Consequences / Revisit Triggers:**
  - *Consequences:* Zero silent memory corruption and safe automated curator runs via `cycle --apply`; human/CLI approval remains required to promote candidates (`stage skill approve --candidate` / `stage prefer`).
  - *Revisit triggers:* Once `stage learn stats` and `stage skill stats` prove clean candidate quality and rollback stability in dogfood, evaluate flagged LLM consolidator (`WS-D3`, `DEFAULT_CONSOLIDATE=false` analogue) and stronger citation gates (`WS-C3`).

### ADR-03: Context Control & Auto-Compaction — Rotation-First + Ledger-First Soft Compact vs LLM-Summarized Window SoT

- **Context / Problem:** Primary-bot sessions degrade or hit context limits over multi-hour work, yet different host engines expose incompatible compaction surfaces (Claude has native auto-compact + `SessionStart` `compact` matcher; OpenCode exposes message arrays/system injection; Codex historically lacks a portable programmatic compact API).
- **Options Evaluated:**
  1. **Rely solely on provider native compaction or LLM middle-thread summaries as SoT:**
     - *Pros:* Zero custom working-set code.
     - *Cons:* Native compressors can drop operational truth (open attempts, unread notifications, active decisions), vary wildly by engine, and tempt treating lossy chat prose as SoT.
  2. **Manual `stage rotate` only:**
     - *Pros:* Cleanest fresh context window with deterministic operational handoff (`handoff.md` + `digest.md`).
     - *Cons:* Forces user to stop work, exit TUI, and run `stage start` manually once context grows.
  3. **Phased hybrid (`auto-compaction-strategy.md`, `next-steps-memory-compaction.md`, `compact-archive-contract.md`):**
     - Keep **size caps + explicit `stage rotate`** as baseline/escape hatch.
     - Add **WS-A0** (`stage compact advise`, `session.compact_recommended` once per epoch), **WS-A1** (`stage compact`, atomic `cmp-...` archive <= 16 MiB + handoff narrative tail trim `4000` + `session.compacted`), and **WS-A2** (`stage compact auto` with `in-place` vs `reinject` strategies), strictly enforcing **`compact !== learn`** (never mutates `memory_records` or `attempt_user_notify.pending_notify`).
- **Decision Taken (at `69fa6df`):** Option 3 (`src/session/{compact-advice,manual-compact,engine-compact,soft-compact,rotate}.ts`, `src/context/caps.ts`):
  - **OpenCode:** `session.hook("context")` uses `in-place` boundary cutting (`keepUserTurns=8`, clamped `<= 50`, never splitting tool-call/result pairs or running with open tool calls, persisted in `auto-compact-state.json`) + `compact-packet.md` (`<= 7000` chars), falling back to `reinject` when `event.messages` is absent or too short.
  - **Claude Code:** Rides Claude's native auto-compressor; `SessionStart` (`startup|resume|compact`) invokes `stage compact hook --engine claude`, writing soft-archive bookkeeping + refreshing bootstrap without fighting Claude's window.
  - **Codex:** Uses `reinject` on `SessionStart` (`resume` when transcript available) and `compact advise` toward manual `stage rotate` until a native compact API exists.
  - **Archive FTS & LLM middle-summary (`WS-A4`):** Explicitly deferred.
- **Consequences / Revisit Triggers:**
  - *Consequences:* Multi-hour OpenCode/Claude sessions survive without losing SQLite tasks, unread notifications, or curated memory; full pre-compact snapshots stay preserved on disk (`internal/transcript-archive/<cmp-id>/`).
  - *Revisit triggers:* Codex shipping a first-class compact hook/API, or user demand for searching old `transcript-archive/` text (`WS-A4` archive FTS) and handling `hard_threshold_reached` bypasses in `evaluateAutoCompact()`.

### ADR-04: Worker Execution Lifecycle — Within-Attempt Warm Continuation Default vs Always-Cold Spawns

- **Context / Problem:** Early Phases 0–4 spawned a fresh cold worker, worktree, and full kickoff prompt for every steer. While ideal at attempt boundaries (new task, retry, or cancel), pure cold spawning causes "cold worker explosion" during tight iterate–fix–fix loops on a single task.
- **Options Evaluated:**
  1. **Always-cold one-shot workers only:**
     - *Pros:* Maximum simplicity; every process exit immediately validates `STAGE_RESULT_PATH` and runs `acceptance`.
     - *Cons:* Each follow-up steer forces a new attempt, new worktree, and full context re-discovery.
  2. **Long-lived cross-task / cross-repo worker pool:**
     - *Pros:* Reuses warm agent state across tasks.
     - *Cons:* Violates worktree/repo isolation, breaks generation fencing, and leaks stale context across unrelated tasks.
  3. **Within-attempt warm continuation (`warm-continuation.md`, `warm-default-change.md`, `claude-codex-warm-resume-report.md`):**
     - Keep workers disposable **at attempt boundaries** (cold worktree/generation per attempt), but allow a detached warm worker (`*-warm-worker`) to poll `internal/continue/<attemptId>.jsonl` within one live attempt.
     - Gate every `stage continue` on same task, same generation, `warm_state === 'warm'`, live lease, live OS process, and optional `continue_deliveries` idempotency key.
     - Defer `task.acceptance` strictly until `--finalize` (`kind === "final"`), using `kind === "intermediate"` for progress turns.
- **Decision Taken (at `69fa6df`):** Option 3 is **default-on** for foreground spawns across all 4 engines (`mock`, `opencode`, `claude`, `codex`), with explicit `STAGE_<ENGINE>_WARM=0` opt-out to cold one-shot. Engine-specific constraints resolved during rollout:
  - **OpenCode (`opencode-tui-stage-plugin-demo.md`):** OpenCode v2.4.2 rejects `stage-<attemptId>` (`HTTP 400` expecting `^ses`), and early warm-finalize masked engine non-execution as acceptance failure. Fixed via deterministic `opencodeWarmSessionId(attemptId)` -> `ses_<26hex>` and immediate failure reporting (`STAGE_OPENCODE_WARM_FORCE_REJECT` test hook).
  - **Claude & Codex (`claude-codex-warm-resume-report.md`):** Serialized single-worker subprocess loop using `claude -p ... --output-format json` -> `--resume <session_id>`, and `codex exec` -> `codex exec resume <id|--last>`, avoiding competing writers on the same attempt.
  - **Bot-session interaction (`manager-async-status.md`):** Inside active bot sessions, `stage spawn` still defaults to `--background` (forcing `STAGE_*_WARM=0` cold detached children) so the conversational bot returns immediately instead of hanging; `--foreground` opts into warm mode.
- **Consequences / Revisit Triggers:**
  - *Consequences:* Tight follow-up iteration reuses the same worktree/session without losing generation fencing; cold `STAGE_*_WARM=0` remains cleanly testable and powers non-blocking bot `--background` spawns.
  - *Revisit triggers:* If a live background-warm hybrid is needed inside bot sessions (detached warm attach without blocking the initial `stage spawn` CLI call, i.e., Phase 12 `stage attach` in `next-steps-memory-compaction.md`).

### ADR-05: Engine Hook & Distribution Architecture — `SessionStart`-Only, Absolute CLI Paths, Single Global OpenCode Plugin

- **Context / Problem:** Early plugin installs (`engine-plugins-plan.md`) hit severe real-world failure modes in cloud and Windows laptop testing (`codex-cloud-smoke.md`, `claude-code-cloud-smoke.md`, `codex-laptop-plugin-setup.md`, `opencode-laptop-plugin-setup.md`, `opencode-tui-plugin-test.md`, `opencode-tui-stage-plugin-demo.md`):
  1. Registering `UserPromptSubmit` hooks running `turn-start.sh` caused per-prompt `"Working… Stage digest"` stalls/hangs and broke when bash/PATH was unavailable on Windows.
  2. Bare `stage ...` commands in skills/commands failed when `stage` wasn't on PATH (`npx` installs) and triggered Windows Codex elevated sandbox UAC prompts (`ShellExecuteExW 1223`).
  3. `spawn("codex")` on Windows threw `ENOENT` because npm installs `codex.cmd`.
  4. Installing OpenCode `stage-turn-start.ts` in both `~/.config/opencode/plugins/` and `$STAGE_HOME/.opencode/plugins/` crashed OpenCode with duplicate plugin ID `stage.turn-start`; additionally OpenCode v2.4.2 removed `Plugin.define` in favor of `PluginModule` (`@opencode-ai/plugin@1.19.6`), required `metadata.kind: "question"` for Desktop Forms (port `28894` Win / `49374` Unix), and needed `NODE_NO_WARNINGS=1` to hide Node 22 SQLite warnings.
  5. Users had to manually `stage init` and `setx STAGE_HOME` before opening any engine.
- **Options Evaluated:**
  1. Keep `UserPromptSubmit` + `turn-start.sh` + bare `stage` + dual global/project OpenCode plugin files + manual `STAGE_HOME` env setup. (*Rejected:* caused all 5 real-world failures above.)
  2. Build engine-specific native marketplace packages first (`opencode-agentic-stage`, `.codex-plugin`, `.claude-plugin`). (*Deferred:* `one-click-plugin-install.md` chose shared Stage CLI installer core `stage setup` first, keeping marketplace bundles as Phase 1–3 follow-ups.)
  3. **Hardened shared installer (`stage setup` + `stage plugin install`) with engine-tailored native surfaces.**
- **Decision Taken (at `69fa6df`):** Option 3 (`src/commands/setup.ts`, `src/distribution/{engine-plugins,engine-paths,stage-cli}.ts`, `src/adapters/run.ts`, `src/home.ts`):
  - **Hooks:** Claude & Codex use **`SessionStart`-only** (`matcher: "startup|resume|compact"`) invoking cross-platform Node `internal/hooks/turn-start.mjs` (removing legacy `UserPromptSubmit` / `turn-start.sh` hook entries). OpenCode uses `session.hook("prompt" | "context")` + `shell.create.before` + `tool.execute.after`, keeping ordinary prompt digest injection off (`STAGE_DIGEST_INJECT=0` default).
  - **Absolute CLI invocations:** Skills/commands rewrite `__STAGE_CLI__` to `"<process.execPath>" "<abs/bin/stage.js>"` (and `~/.codex/AGENTS.md` uses `"node <STAGE_JS>"`), bypassing PATH gaps, Windows UAC elevation, and matching Claude `Bash(<abs>:*)` allow rules.
  - **Windows `.cmd`/`.bat` spawn:** `resolveExecutable()` uses `where.exe` + `PATHEXT` (preferring `.exe`, `.cmd`, `.bat` over extensionless npm shims) and `spawnExecutable()` sets `shell: true` for `.cmd`/`.bat`.
  - **Single OpenCode plugin + marker commands:** Installer writes **only** `~/.config/opencode/plugins/stage-turn-start.ts`, deletes any `$STAGE_HOME/.opencode/plugins/stage-turn-start.ts`, pins `@opencode-ai/plugin: "1.19.6"` in `$STAGE_HOME/.opencode/package.json`, and uses `[stage:...]` prompt markers instead of `!`shell`` in OpenCode command markdown.
  - **One-click home pointer:** `stage setup` initializes `~/stage-homes/default`, writes `~/.stage/config.json` (`default_home`), and installs plugins for detected engines so users need zero `STAGE_HOME` env vars.
- **Consequences / Revisit Triggers:**
  - *Consequences:* Idempotent installs across Linux/macOS/Windows without UAC or duplicate-plugin errors; Codex first-time users still click through Codex's one-time hook trust prompt (`Trust all and continue`), and Codex's `request_user_input` form requires `codex features enable default_mode_request_user_input` (falling back to a numbered text list when disabled).
  - *Revisit triggers:* Packaging standalone marketplace plugins (`opencode plugin add`, `codex plugin add`, `claude plugin install`) per `one-click-plugin-install.md` Phases 1–3.

### ADR-06: Conversational Bot UX, Async Wake & User Catch-Up — Invisible Named Personas + Non-Blocking Spawn + `attempt_user_notify`

- **Context / Problem:** Live OpenCode pairing (`opencode-session-ux-review.md`, `coding-session-review.md`, `invisible-named-managers.md`, `manager-session-ux.md`, `manager-async-status.md`) exposed four UX breakdowns:
  1. Landing in stock OpenCode chat with raw digest text prepended to user prompts felt like a "generic coding agent with noisy prompt dumps" — models paraphrased stale `TASK-001`/`failed` history, ran recursive `stage start`, or wrote app code directly into `$STAGE_HOME`.
  2. Calling `stage spawn` synchronously inside a bot turn blocked the chat until the worker finished.
  3. Multiple terminal workers waking the same OpenCode session concurrently risked racy writes, and silently failing wakes (or non-OpenCode sessions) caused users to miss completed/failed attempts.
  4. Users wanted normal named conversational personas ("Primary bot", "Cody", "Vivien") without Stage leaking its plumbing ("invisible named bots").
- **Options Evaluated:**
  1. **Web chat UI or dedicated Stage TUI wrapper:** (*Rejected in `manager-session-ux.md`:* engine TUIs are the front door; no custom web chat.)
  2. **Blocking `stage spawn` + prompt-prepended full digests + raw desktop `notifications.log` only:** (*Rejected:* blocks chat, leaks stale/failed history, no unread tracking.)
  3. **Explicit bot contract + invisible named personas + non-blocking background default + single-writer wake + unread ledger.**
- **Decision Taken (at `69fa6df`):** Option 3 (`src/session/{bot-session,bot-persona,bot-contract,default-bot-persona}.ts`, `src/persona/pick.ts`, `src/wake/`, `src/notify/user-status.ts`):
  - **Terminology & Persona State:** Renamed user-facing "manager" concepts to "bot" (`Primary bot` for `default`, `internal/bot-session.json` v5 with `bots` map, `internal/personas/<slug>.{json,md}`), auto-entering `default` silently in OpenCode and routing `/stage-*` / `$stage-*` slash/skill flows through `stage bot` commands.
  - **Private Context & Live-Only Filtering:** Digest and `status` omit `failed` tasks by default (`includeFailed = false`); OpenCode injects private instructions via `event.system` (`SYSTEM_MARKER`), keeps ordinary-turn digest injection off by default (`STAGE_DIGEST_INJECT=0`), and runs `scrubVisibleOutput()` on hook/tool outputs.
  - **Nesting & Non-Blocking Guards:** `stage start` switches to `--configure-only` if `STAGE_BOT_SESSION=1` or active in non-TTY; `stage spawn` defaults to `--background` (cold detached) inside bot sessions while `stage poll` provides instant non-blocking status (`stage wait` only when asked).
  - **Cross-Engine Persona Pickers:** Shared `stage bot pick-options --json` drives OpenCode Form (`metadata.kind: "question"`), Claude `AskUserQuestion` (page size 4), and Codex `request_user_input` (page size 3 with `__more_<next>` pagination and text fallback).
  - **Wake & Catch-Up:** OpenCode plugin binds `ses_...` only when `cwd === home`. Terminal attempts always record `attempt_user_notify` (`pending_notify`) and attempt async wake via `opencode api session.get`/`session.prompt` serialized by `wake_writer_leases` (`STAGE_WAKE_LEASE_MS = 15_000`) and deduped by `wake_deliveries`. Delivered wakes mark `notified_via = 'wake'`; missed/offline wakes remain `pending_notify` until `bind` (`stage notify unread --ack bind`), `poll`, or `ack`.
- **Consequences / Revisit Triggers:**
  - *Consequences:* Conversational threads stay responsive and free of Stage jargon while never dropping terminal worker notifications; persona switching works uniformly across OpenCode, Claude, and Codex.
  - *Revisit triggers:* Per-persona task isolation (currently tasks are home-scoped and separated only by live-only filtering + private contract) and async wake adapters for Claude Code / Codex if headless session-prompt APIs become available.

