# Android Agent — Plan 2: Agent binary and transport

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Ship `axis-agent`, a Tauri-free binary that runs inside Termux and serves the whole backend to the Axis Android app over one authenticated loopback WebSocket. Desktop Axis and the existing `src/bindings/api.ts` entries stay unchanged.

**Architecture:** The agent binds `127.0.0.1:47821`. `GET /health` answers with the SHA-256 of the running binary. `GET /rpc` upgrades to a WebSocket that first runs the spec's mutual HMAC challenge-response, then carries JSON calls, replies, events and `open_url` requests, plus binary `get_file_blob` replies. Calls go through Plan 1's `agent::dispatch`. Events reach the socket through an `AgentHost` that broadcasts what services emit. A `Lifecycle` counts foreground clients and pauses file watching and background fetch while there are none. On Android, startup registers the system CA certificates with libgit2 and puts `$PREFIX/bin` on `PATH`. The database, caches and token live in `~/.axis-agent/`.

**Tech Stack:** Rust 2021 (1.90+), tokio, tokio-tungstenite 0.30 (`handshake` only), futures-util, hmac 0.13 + sha2 0.11, rand 0.10, openssl 0.10 + libgit2-sys 0.18 (Android CA fix).

**Spec:** `docs/superpowers/specs/2026-11-04-android-termux-agent-design.md` (sections "Agent runtime", "Findings from the spike", "Termux-user verification", "Delivery shape" item 2). Builds on Plan 1 (`docs/superpowers/plans/2026-11-04-android-agent-plan-1-decouple-backend.md`). Plan 3 (Android app: proxy, event relay, setup dialog) consumes the wire protocol defined here.

## Global Constraints

- Desktop behavior unchanged. After `cargo test export_typescript_bindings --manifest-path src-tauri/Cargo.toml`, `git diff --exit-code src/bindings/api.ts` stays clean.
- Every new dependency is optional and enabled only by the `agent` feature, except the Android-only vendored OpenSSL features: the Android app build (Plan 3) links git2 too, so they apply to every Android build.
- The `agent` build (`--no-default-features --features agent`) stays Tauri-free (CI's `cargo tree` check). `--all-features` must keep compiling on Linux, macOS and Windows, so Android/Linux-only code is target-gated.
- Anti-goals: no wake lock, no unauthenticated access beyond `/health`, and the token is never sent on the wire.
- AGENTS.md: no `unwrap()` in production (`-D clippy::unwrap_used`), `expect()` only in tests, all `use` at file top, `"foo: {bar}"` format strings, never fail silently (log errors), 97%+ coverage.
- After Rust changes, run all of these:
  - `cargo clippy --manifest-path src-tauri/Cargo.toml --no-default-features --features agent --all-targets -- -D warnings -D clippy::unwrap_used`
  - the same clippy with `--all-targets --all-features`
  - `cargo fmt --manifest-path src-tauri/Cargo.toml`
  - `cargo test --manifest-path src-tauri/Cargo.toml --no-default-features --features agent --lib`

## Wire protocol (Plan 3 implements the client side)

| Step | Direction | Frame |
|---|---|---|
| 1 | app → agent | binary, 32 bytes: `nonce_app` |
| 2 | agent → app | binary, 64 bytes: `nonce_agent ‖ HMAC(token, "axis-agent" ‖ nonce_app ‖ nonce_agent)` |
| 3 | app → agent | binary, 32 bytes: `HMAC(token, "axis-app" ‖ nonce_app ‖ nonce_agent)`; a wrong proof closes with code 1008 |
| 4 | app → agent | text: `{"type":"call","id":7,"command":"get_branches","args":{…}}`, or `{"type":"lifecycle","foreground":false}` |
| 5 | agent → app | text: `{"type":"reply","id":7,"result":{"Ok":…}}` or `{"type":"reply","id":7,"result":{"Err":{"type":"NoRepositoryOpen"}}}` |
| 6 | agent → app | text: `{"type":"event","name":"ref-changed-event","payload":{"refName":"refs/heads/main"}}` and `{"type":"openUrl","url":"https://…"}` |
| 7 | agent → app | binary: a successful `get_file_blob` reply, 8-byte big-endian call id followed by the file bytes; its errors use step 5 |

Steps 1–3 must finish within 10 s. A new connection counts as a foreground client until it sends `lifecycle`.

## Review Focus

1. **Handshake:** each MAC binds the role label and both nonces. An agent proof replayed as an app proof fails. Comparison is constant-time (`verify_slice`). Test in Task 1 with an independently computed known answer.
2. **Pause/resume:** with no foreground client, no `notify` watcher and no fetch timer runs. That includes a repo opened by an in-flight call while paused. Resume must not fetch again when the last round is less than one interval old, and must not burst through missed rounds. Tests in Task 3.
3. **Desktop unchanged:** `BackgroundFetchService` still fetches at startup and when the interval setting changes, and `FileWatcher::new` still starts watching. Tests in Task 3.
4. **Reply parity:** agent replies carry the same JSON as Tauri: Plan 1's `dispatch` for results, and errors as `{"type":…}`. Test in Task 4.

---

### Task 1: Handshake auth

**Files:**
- Create: `src-tauri/src/agent/auth.rs`
- Modify: `src-tauri/src/agent/mod.rs` (`pub mod auth;`), `src-tauri/Cargo.toml` (`hmac = { version = "0.13", optional = true }`, `agent = ["dep:hmac"]`)

**Interfaces (produces):**
- `pub const NONCE_LEN: usize = 32; pub const MAC_LEN: usize = 32; pub type Nonce = [u8; NONCE_LEN];`
- `pub enum Role { Agent, App }`, with labels `b"axis-agent"` / `b"axis-app"`.
- `pub struct Token` (clonable), which holds a keyed `Hmac<Sha256>`:
  - `Token::parse(text: &str) -> Result<Token>`: hex, trimmed, exactly 32 bytes, otherwise `AxisError::Other`.
  - `proof(&self, role, nonce_app: &Nonce, nonce_agent: &Nonce) -> [u8; MAC_LEN]`
  - `verify(&self, role, nonce_app, nonce_agent, proof: &[u8]) -> bool`
- `pub fn new_nonce() -> Nonce`, using `rand::random()` (thread RNG, a CSPRNG).

- [ ] **Step 1: Write the tests:**
  - round trip for both roles;
  - a different token fails;
  - an agent proof fails as an app proof (reflection);
  - swapped nonces fail;
  - a truncated proof fails;
  - parse accepts surrounding whitespace and rejects non-hex and wrong lengths;
  - a known answer computed with Python's `hmac` module.
- [ ] **Step 2: Run** `cargo test --manifest-path src-tauri/Cargo.toml --no-default-features --features agent --lib agent::auth`. Expected: FAIL (module missing).
- [ ] **Step 3: Implement** the module.
- [ ] **Step 4: Run** the tests (PASS) plus both clippy commands.
- [ ] **Step 5: Commit** `feat(agent): add mutual HMAC handshake auth`

### Task 2: Wire messages and the agent host

**Files:**
- Create: `src-tauri/src/agent/protocol.rs`, `src-tauri/src/agent/host.rs`
- Modify: `src-tauri/src/agent/mod.rs`

**Interfaces (produces):**
- `ClientMessage` (Serialize + Deserialize, `#[serde(tag = "type", rename_all = "camelCase")]`), with variants:
  - `Call { id: u64, command: String, #[serde(default)] args: Value }`
  - `Lifecycle { foreground: bool }`
- `AgentMessage` (same derives and tagging, plus Clone), with variants:
  - `Reply { id: u64, result: Result<Value, Value> }`
  - `Event { name: String, payload: Value }`
  - `OpenUrl { url: String }`
- `pub fn blob_frame(id: u64, data: &[u8]) -> Vec<u8>` and `pub fn parse_blob_frame(frame: &[u8]) -> Option<(u64, &[u8])>`.
- `pub struct AgentHost` holds a `tokio::sync::broadcast::Sender<AgentMessage>` (capacity 1024). It offers `new()` and `subscribe()`, and implements `Host`:
  - `emit_json` broadcasts `Event`. With no receivers it logs at debug level and drops the event; the UI refreshes on reconnect anyway.
  - `open_url` broadcasts `OpenUrl`. With no receivers it returns `AxisError::Other("Cannot open URL: no Axis app is connected")`.

- [ ] **Step 1: Write the tests:**
  - the JSON shapes in the wire-protocol table;
  - a blob frame round trip, and a too-short frame returns `None`;
  - `emit` through `AgentHost` reaches a subscriber;
  - `open_url` with and without a subscriber.
- [ ] **Step 2–4:** Run (FAIL), implement, run (PASS) plus clippy.
- [ ] **Step 5: Commit** `feat(agent): add wire messages and broadcasting agent host`

### Task 3: Pause and resume watchers and background fetch

**Files:**
- Modify:
  - `src-tauri/src/services/file_watcher.rs`
  - `src-tauri/src/services/git_service.rs`
  - `src-tauri/src/state.rs`
  - `src-tauri/src/services/background_fetch.rs`
  - `src-tauri/src/agent/mod.rs`
- Create: `src-tauri/src/agent/lifecycle.rs`

**Interfaces (produces):**
- `FileWatcher` keeps `repo_path` and `ctx: Option<WatchContext>` (`None` for `dummy()`). It gains `pub fn start(&self) -> notify::Result<()>`, which is idempotent; `new` calls it, so desktop behaves as before. `stop()` already exists.
- `GitService::set_watching(&self, watching: bool) -> Result<()>` and `GitServiceHandle::set_watching`.
- `RepositoryCache` gains a `watching: Mutex<bool>` (initially true) and `pub fn set_watching(&self, watching: bool)`:
  - it holds the lock while it stores the flag and starts or stops every cached watcher, logging per-repo errors;
  - `get_or_open` inserts first, then reads the flag under the same lock and stops the new watcher if it is false. A concurrent pause or resume therefore either sees the new repo or finishes before the flag is read. (An `AtomicBool` would let a resume slip in between reading `false` and stopping the watcher.)
- `BackgroundFetchService` remembers when its last round started (`last_round`):
  - `start` schedules the first round at `max(last_round + interval, now)` via `tokio::time::interval_at`. With no previous round this is `now`, so desktop startup is unchanged.
  - `restart` (the interval setting changed) clears `last_round`, so it still fetches at once, as before.
  - A pure `fn first_round(last: Option<Instant>, period: Duration, now: Instant) -> Instant` holds the rule.
- `AppState::stop_background_fetch` is available under `cfg(any(test, feature = "agent"))`.
- `pub struct Lifecycle` (`agent/lifecycle.rs`) has `new(state: Arc<AppState>)` and `async fn set(&self, foreground: bool)`. It counts foreground clients under a `tokio::sync::Mutex<usize>`:
  - **0 → 1 (resume):**
    1. `set_watching(true)`.
    2. `start_background_fetch(settings.auto_fetch_interval)`. If settings cannot be read, log the error and use the `AppSettings::default()` interval.
    3. Invalidate the commit cache of every cached repo.
    4. Emit `HeadChangedEvent` plus `RefChangedEvent` for `refs/tags/` and `refs/stash` for the active repo, and `RepositoryDirtyEvent` for every other cached repo. Changes made in Termux while paused went unwatched.
  - **1 → 0 (pause):** `stop_background_fetch()` and `set_watching(false)`.

- [ ] **Step 1: Write the tests:**
  - `FileWatcher` emits again after `stop()` + `start()`, and `start()` twice is harmless;
  - `RepositoryCache::set_watching(false)`, then `get_or_open`, leaves the new repo unwatched;
  - `first_round` covers no previous round, a recent round, and an old round (no burst);
  - restart clears the last round;
  - `Lifecycle` with two clients: fetch runs until the last one leaves, and resume emits the dirty and head events and invalidates the commit cache.
- [ ] **Step 2–4:** Run (FAIL), implement, run (PASS). Also run `cargo test --manifest-path src-tauri/Cargo.toml --all-features --lib services::` (desktop paths) and clippy.
- [ ] **Step 5: Commit** `feat(agent): pause watchers and background fetch while no app is in the foreground`

### Task 4: Loopback server

**Files:**
- Create: `src-tauri/src/agent/server.rs`
- Modify:
  - `src-tauri/src/commands/diff.rs`: extract `pub async fn file_blob(state: &AppState, path: &str, commit_oid: Option<&str>) -> Result<Vec<u8>>`, used by the Tauri command and the agent.
  - `src-tauri/src/agent/mod.rs`
  - `src-tauri/Cargo.toml`: add `tokio-tungstenite = { version = "0.30", default-features = false, features = ["handshake"], optional = true }` and `futures-util = { version = "0.3", default-features = false, features = ["sink"], optional = true }`, both added to `agent`.

**Interfaces (produces):**
- `pub struct Server` holds `state: Arc<AppState>`, `host: Arc<AgentHost>`, `lifecycle`, `token` and `build_hash`.
  - `Server::new(state, host, token, build_hash) -> Arc<Self>`.
  - `async fn serve(self: Arc<Self>, listener: TcpListener)` loops forever. It spawns one task per connection. An accept error is logged, followed by a 100 ms back-off.
- Per connection:
  1. Read the HTTP head through a `BufReader` (up to `\r\n\r\n`, 8 KiB cap, 10 s timeout).
  2. Route it:
     - `GET /health` → `200` `text/plain` with the build hash, `Connection: close`.
     - `GET /rpc` → `tokio_tungstenite::accept_async(tokio::io::join(Cursor::new(head).chain(reader), write_half))`.
     - Anything else → `404`.
- RPC loop: one `tokio::select!` over three sources:
  - incoming frames;
  - an mpsc channel of outgoing frames, fed by call tasks;
  - the host's broadcast receiver. A lag is logged at warn level.
- Each call runs in its own task:
  - `get_file_blob` parses `{path, commitOid?}` and calls `file_blob`, replying with a blob frame or an error reply;
  - everything else goes through `dispatch`.
- Malformed text is logged and ignored. On disconnect, a foreground connection leaves the lifecycle.

- [ ] **Step 1: Write the tests**, using a real listener on `127.0.0.1:0` and a `client_async` client:
  - `/health` returns the hash; an unknown path returns 404;
  - handshake, then a successful call, then an error call with the Tauri error shape;
  - a wrong app proof gets a close with code 1008;
  - an event and `open_url` reach the client;
  - `get_file_blob` arrives as a binary frame;
  - `lifecycle` background → foreground toggles background fetch, and disconnecting pauses.
- [ ] **Step 2–4:** Run (FAIL), implement, run (PASS), then the bindings export plus `git diff --exit-code src/bindings/api.ts`, and clippy.
- [ ] **Step 5: Commit** `feat(agent): serve health and authenticated RPC WebSocket on loopback`

### Task 5: Startup, Android CA certificates and the `axis-agent` binary

**Files:**
- Create: `src-tauri/src/agent/ca_certs.rs` (`cfg(any(target_os = "android", target_os = "linux"))`), `src-tauri/src/bin/axis-agent.rs`
- Modify: `src-tauri/src/agent/mod.rs`, `src-tauri/Cargo.toml`, which gets:
  - `[[bin]] name = "axis-agent" required-features = ["agent"]`;
  - android/linux target deps `openssl = "0.10"`, `foreign-types = "0.3"`, `libgit2-sys = "0.18"`, all optional and added to `agent`;
  - android target deps `openssl-sys = { version = "0.9", features = ["vendored"] }` and `libssh2-sys = { version = "0.3", features = ["vendored-openssl"] }`.

**Interfaces (produces):**
- `ca_certs::load_dir(dir: &Path) -> Vec<X509>`: every parsable PEM in the directory. Unreadable or unparsable files are logged at warn level and skipped.
- `ca_certs::register(certs: &[X509]) -> Result<usize>`:
  - calls `libgit2_sys::init()`, then `git_libgit2_opts(GIT_OPT_ADD_SSL_X509_CERT, cert.as_ptr())` per cert;
  - `GIT_OPT_ADD_SSL_X509_CERT = 45`, which libgit2-sys 0.18.5 does not export. Re-check it on libgit2-sys upgrades.
- `ca_certs::register_system()` (Android only) tries `/apex/com.android.conscrypt/cacerts`, then `/system/etc/security/cacerts`, and logs the count.
- `pub const PORT: u16 = 47821;`
- `pub fn path_with_bin(path: Option<&OsStr>, bin: &Path) -> Option<OsString>`: prepends `bin` unless it is already listed. On Android it is applied with `$PREFIX/bin`, where `PREFIX` defaults to `/data/data/com.termux/files/usr`.
- `pub fn build_hash() -> Result<String>`: hex SHA-256 of `/proc/self/exe` on Linux and Android, so a binary replaced on disk is still detected, or of `current_exe()` elsewhere. Hashed in 64 KiB chunks.
- `pub async fn start(data_dir: &Path, token: Token, build_hash: String, port: u16) -> Result<(Arc<Server>, TcpListener)>` runs four steps:
  1. `Database::new(data_dir)`
  2. `AppState::new`
  3. `attach_host(AgentHost, data_dir)`
  4. bind `127.0.0.1:port`, with an error that names the port.
- `pub fn run() -> Result<()>`:
  1. Android env (PATH, CA certs).
  2. `data_dir = ~/.axis-agent`.
  3. Token from `data_dir/token`, with an error that points to the setup dialog.
  4. `build_hash`, a tokio runtime, `start(…, PORT)`, `serve`.
- `src/bin/axis-agent.rs`: `env_logger` (default `info`), and returns `ExitCode::FAILURE` after logging a failed `run()`.

- [ ] **Step 1: Write the tests:**
  - `path_with_bin` with absent, missing and present entries;
  - `build_hash` is 64 hex characters and stable across calls;
  - `start` on port 0 serves `/health`; `start` on a busy port errors with the port number;
  - the token file is missing or bad;
  - `ca_certs::load_dir` keeps a generated self-signed PEM and skips a junk file, and `register` accepts it.
- [ ] **Step 2–4:** Run (FAIL), implement, run (PASS), then clippy for agent and all-features, and `cargo build --manifest-path src-tauri/Cargo.toml --no-default-features --features agent --bin axis-agent`. Smoke test the built binary: run it with `HOME` set to a temp dir and a token file, then `curl 127.0.0.1:47821/health`.
- [ ] **Step 5: Commit** `feat(agent): add axis-agent binary with Termux startup and Android CA fix`

### Task 6: CI

**Files:**
- Modify: `.github/workflows/checks.yml`, `.github/workflows/tests.yml`

- [ ] **Step 1:** Agent clippy goes from `--lib` to `--all-targets`.
- [ ] **Step 2:** Add an `agent-android` job on `ubuntu-latest`:
  - `rustup target add aarch64-linux-android`;
  - set `CC_aarch64_linux_android`, `AR_aarch64_linux_android` and `CARGO_TARGET_AARCH64_LINUX_ANDROID_LINKER` from `$ANDROID_NDK_LATEST_HOME/toolchains/llvm/prebuilt/linux-x86_64/bin` (`aarch64-linux-android24-clang`, `llvm-ar`);
  - `cargo build --release --target aarch64-linux-android --no-default-features --features agent --bin axis-agent`.
  - If an NDK is available locally, run the same build before committing.
- [ ] **Step 3: Commit** `ci: lint all agent targets and cross-build axis-agent for Android`

## Left for Plan 3

- The Android app side: the client handshake (`auth::Token` with `Role::App`), the proxy, the event relay, `openUrl` handling, the setup script and handoff, and token generation.
- Serving avatar bytes through the agent (the spec's frontend item 4).
- Large blobs: tungstenite's default 64 MiB message limit on the client.
