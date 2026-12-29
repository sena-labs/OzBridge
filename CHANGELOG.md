# Changelog

All notable changes to **OzBridge for VS Code** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed
- **MCP Registry job waits for npm.** npm accepts a publish a few minutes
  before it serves the version, and the registry job checked the package
  seconds after the npm job finished, so the v2.0.0 release failed that step
  and had to be re-run. The ownership check now polls npm for up to ~5 minutes
  before failing.

### Security
- Overrode `minimatch` to `^11.0.10` to patch two advisories
  (GHSA-c859-jr93-m5j4, GHSA-g3hv-75wg-m249). OzBridge uses it only
  through `@vscode/vsce`, a development dependency, so it is not part of the
  packaged extension.
- Updated `parse5` to 8.1.1 (GHSA-wp8c-jm64-5g84) and `semver` to 7.8.6
  (GHSA-rfgr-cjwv-66j6). OzBridge uses both only through development
  dependencies, so they are not part of the packaged extension.

## [2.0.0] — 2026-10-26

### Added
- **Quick start for every editor.** The README opens with three short paths —
  Cursor / Windsurf / VSCodium over MCP stdio, VS Code + Copilot Chat, and
  Claude Code / Codex — with the prerequisites (`oz` on `PATH`, `oz login`)
  stated once. Most installs come from Open VSX, where Copilot Chat is not
  available, so MCP is now the documented way in for those editors.
- **Remediation hints in MCP tool errors.** A failed tool call now ends with
  the same hint the Copilot tools already showed (for example
  `Hint: Run \`oz login\` …`), so an MCP client can tell the user what to do.
- **Streamable HTTP transport (`POST /mcp`).** The MCP specification has
  called HTTP+SSE (`GET /sse` + `POST /messages?sessionId=`) a deprecated
  transport since `2025-03-26` and formally reclassified it as Deprecated in
  `2026-07-28`; new clients increasingly ship Streamable HTTP only. `/mcp`
  takes one JSON-RPC request per POST and answers it in the same HTTP
  response — no session to register first, no SSE stream to correlate
  against. It reuses the existing transport-agnostic `dispatch()`, so the two
  transports cannot drift apart. Verified end to end against the official MCP
  SDK's `StreamableHTTPClientTransport`, which connects, negotiates
  `2025-03-26`, lists tools and calls one with no SSE fallback configured.

  Because `dispatch()` keeps no per-connection state, a client may POST
  `tools/list` or `tools/call` straight away without an `initialize`
  handshake, which is what `2026-07-28`'s stateless core expects.

  The reply is `application/json` whenever the client accepts it, and an
  SSE-framed body only when the client asked for `text/event-stream` without
  also offering JSON. A notification is acknowledged with `202 Accepted` and
  an empty body; an unimplemented RPC method returns HTTP `404` carrying a
  JSON-RPC `-32601`, which is how the spec lets a client tell "modern
  endpoint, no such method" from "legacy server with no `/mcp` at all". A
  `-32601` raised *inside* an implemented method — `tools/call` for an
  unregistered tool — stays a `200`.

  `GET /sse` and `POST /messages` are untouched, and their end-to-end tests
  pass unchanged.
- **Request-metadata header validation on `/mcp`.** `MCP-Protocol-Version`,
  `Mcp-Method` and `Mcp-Name` are the headers MCP mirrors from the JSON-RPC
  body so intermediaries can route without parsing it. Any that is present is
  now validated against the body and a disagreement is rejected with `400` +
  `-32020` (`HeaderMismatch`), including decoding the `=?base64?…?=` sentinel
  used for values that are not plain ASCII. Omitting them is accepted: they
  are only REQUIRED of `2026-07-28` clients and this endpoint also serves the
  older revisions that never sent them.
- **`server/discover`.** The RPC `2026-07-28` uses in place of the
  `initialize` handshake, answered on every transport so a newer client can
  probe for compatibility and negotiate down instead of failing blind. It
  reports `supportedVersions`, `capabilities` and `serverInfo`, and the
  version list names only the revisions `dispatch()` really honours — it never
  claims conformance OzBridge does not have. Requesting a revision the server
  does not implement now returns `400` + `-32022`
  (`UnsupportedProtocolVersion`) with the list to choose from, instead of
  silently answering as an older version.
- **`Origin` validation on `/mcp`** (`allowedOrigins` option). The spec
  requires a Streamable HTTP server to check `Origin`, because a web page the
  user visits cannot read a loopback response but *can* fire a cross-origin
  POST at one. The endpoint accepts a missing `Origin` (native MCP clients are
  not browsers and send none) plus any loopback origin, and answers everything
  else with `403`.
- `server.json` advertises the `streamable-http` transport alongside `sse`, so
  registry clients can pick the modern endpoint. Validated against the
  `2025-12-11` registry schema the file declares.
- **MCP `2026-07-28` support.** OzBridge is now a dual-era server: a request
  that declares `2026-07-28` in `params._meta` is served statelessly under
  that revision on stdio and `POST /mcp`, and `server/discover` lists it. The
  revision's MUSTs are met rather than assumed: every result carries
  `resultType: "complete"` and `_meta["io.modelcontextprotocol/serverInfo"]`;
  `tools/list` is a `CacheableResult` (`ttlMs`, `cacheScope: "public"`);
  `initialize` and `ping` are gone (`-32601`, HTTP `404`); an unknown tool is
  `-32602`; a request id that is not a string or an integer (`null`
  included) is `-32600`; a request missing the required `_meta` fields
  (`protocolVersion`, `clientCapabilities`) is `-32602`; over HTTP a missing
  `MCP-Protocol-Version`, `Mcp-Method` or (on `tools/call`) `Mcp-Name` header
  is `400` + `-32020`; an unrecognised per-request `logLevel` is `-32602`.
  `subscriptions/listen` — a message pattern every implementation must
  support — is acknowledged with an empty honoured set (the tool list never
  changes and there are no resources or prompts) and closed gracefully, the
  acknowledgement travelling on a request-scoped SSE stream. MRTR needs no
  code: the server sends no server-to-client requests, so it never returns
  `input_required`. Requests on `2025-03-26` / `2024-11-05` — including every
  request with no version at all — are answered byte-identically to before.

### Changed
- **Client registration writes Streamable HTTP (`/mcp`).** Registered Claude
  Code and Cursor entries use `"type": "http"` and the `/mcp` URL, and every
  URL shown to the user points at `/mcp`. The server still serves `/sse`, so
  existing configurations keep working.
- **Codex registration uses the current config format.** OzBridge wrote a
  `[[mcp.servers]]` block with `bearer_token`, which current Codex ignores. It
  now writes `[mcp_servers.<name>]` with `url` and, when a token is set,
  `http_headers`. Registering or unregistering removes the legacy block for the
  same name, so existing users are migrated in place.
- **Minimum VS Code 1.101 and Node.js 22.12 (breaking).** Node.js 20 reached
  end-of-life on 2026-04-30, and the toolchain has moved on: Vitest 5 and
  `@vscode/vsce` 4 require Node 22. The extension runs on the Node.js bundled
  with VS Code, which is Node 20 up to VS Code 1.100 and Node 22.15 from 1.101,
  so the floor moves together:
  - `engines.vscode` `^1.96.0` → `^1.101.0`, `@types/vscode` 1.101.0;
  - `engines.node` `>=20.19` → `>=22.12` for the extension, the standalone
    `@sena-labs/oz-mcp-server` package and the MCPB bundle;
  - esbuild targets `node22`; the Docker image builds and runs on
    `node:22-alpine`;
  - the CI matrix runs Node 22.12 and 24 on Linux, Windows and macOS.

  Users on VS Code 1.96–1.100, or running the MCP server on Node 20, should
  stay on the previous release.
- Vitest 4 → 5 (`vitest`, `@vitest/coverage-v8`) and `@types/node` 20 → 22.
- The bundle-budget CI check is now named `Bundle budget (dist/extension.js)`
  instead of carrying the budget value, so changing the budget no longer
  renames a required status check.
- The release version-consistency gate now collapses the version of **every**
  `server.json` `packages[]` entry instead of reading `packages[0]` alone, so
  the second (streamable-http) entry cannot silently drift out of step with
  the extension manifest.
- **HTTP+SSE serves the handshake-based revisions only.** `2026-07-28`
  deprecates the transport and does not list it among its bindings, so
  `/messages` answers a `2026-07-28` request with `-32022` naming
  `2025-03-26` / `2024-11-05`, and its `server/discover` lists only those.
  Existing SSE clients never send `2026-07-28` and are unaffected.
- **Bundle budget raised from 165 KB to 170 KB.** `dist/extension.js` is
  167.2 KB with `2026-07-28` support (164.5 KB before); 170 KB keeps ~3 KB of
  headroom. The required CI check keeps its name,
  `Bundle budget (dist/extension.js)`, and `CONTRIBUTING.md`, which still
  quoted a stale 145 KB, now states the enforced value.

### Fixed
- **`oz_agent_run` ran in the wrong directory.** The MCP tool did not pass the
  workspace as the working directory, so the agent worked wherever the server
  process was started. It now runs in the workspace root.
- **Release jobs run on Node 22.** The Marketplace and Open VSX jobs fetch the
  latest `@vscode/vsce` and `ovsx` through `npx`, and both now require Node 22
  (vsce 4.0.0, ovsx 1.2.0), while every `publish.yml` job still ran on Node 20
  (end-of-life). The next tag would have been the first release on that
  combination. All jobs now use Node 22, like CI, CodeQL and the npm job.
- **Idempotency guard for the MCP Registry job.** The registry answers a
  re-publish with `cannot publish duplicate version`, so the job failed on any
  re-run — which is precisely how a partially completed release is finished.
  It now queries the registry first and skips when the version is already
  served, matching the contract the Marketplace, Open VSX and npm jobs already
  had: only an explicit match skips, and a failed or empty query falls through
  to the publish attempt so a genuine first release is never suppressed.

### Security
- **Untrusted workspaces can no longer override sensitive settings.**
  `ozBridge.ozPath`, `mcpEnabled`, `mcpBindAddress`, `mcpBearerToken`,
  `mcpPort` and `telemetry.connectionString` are listed in
  `restrictedConfigurations`. Before, a cloned repository's
  `.vscode/settings.json` could point `ozPath` at its own binary or expose the
  MCP server on `0.0.0.0`.
- **No shell metacharacters through `cmd.exe`.** When `oz` cannot be resolved
  to an `.exe` on Windows, the CLI runs through `cmd.exe`; an argument
  containing `& | < > ^ % ! "` or a newline is now refused, with a message to
  pin `ozBridge.ozPath` / `OZ_PATH` to the `.exe`. The default Warp install
  resolves to `warp.exe` and is unaffected.
- **No option injection.** CLI values such as model or profile names are
  rejected when they start with `-`.
- **`Origin` validation on the HTTP+SSE transport.** `GET /sse` and
  `POST /messages` now apply the same DNS-rebinding guard as `/mcp` — the
  HTTP+SSE transport's own `2024-11-05` security warning already required it.
  A page the user visits cannot read a loopback response, but it could open a
  stream or fire a cross-origin `POST /messages` once it guessed a session id.
  A missing `Origin` (native MCP clients send none) and loopback origins are
  accepted, `allowedOrigins` is honoured, and everything else gets `403` — on
  `/sse` before any session is opened, on `/messages` even with a valid
  session id.

## [1.4.0] — 2026-07-25

### Added
- **Automated npm and MCP Registry publishing.** `publish.yml` gained a
  `publish-npm` job for `@sena-labs/oz-mcp-server` (scoped, so `--access public`
  is explicit) and a `publish-mcp-registry` job that pushes `server.json`. Both
  steps were manual before, which is why the registry served 1.2.1 while npm was
  on 1.3.1.

  Both authenticate with GitHub OIDC, so the release pipeline holds no
  long-lived credential. On the npm side this is [trusted
  publishing](https://docs.npmjs.com/trusted-publishers): the publisher is bound
  to this repository and workflow filename on npmjs.com, and npm generates
  provenance attestations automatically. The job pins Node 22 and upgrades npm
  to `^11.5.1`, the two version floors trusted publishing requires.
- **npm ownership pre-check** before the registry publish. The registry fetches
  the published npm package and matches its `mcpName` against the server name, so
  a rename that has not yet shipped to npm is rejected with an opaque ownership
  error. The job now fails with the actual mismatch, and the constraint it
  encodes: a renamed server needs a version bump so npm ships the new `mcpName`.
- **Version-consistency gate** in the release build. The extension manifest,
  `packages/oz-mcp-server/package.json` and both version fields in `server.json`
  must agree, and `mcpName` must match the `server.json` name (the registry
  verifies npm ownership through it). Version skew now fails the release
  instead of stranding the registry manifest.
- `AI` category on the VS Code Marketplace listing, alongside `Chat`.

### Fixed
- `dist-mcpb/` no longer ships inside the VSIX. The MCPB bundle is a
  distribution artefact for Smithery that the extension never loads; with no
  `.vscodeignore` rule covering it, `npm run build:mcpb` output was adding
  ~69 KB of dead weight to every package.

### Changed
- **MCP Registry server renamed** to `io.github.sena-labs/warp-ozbridge` (was
  `io.github.sena-labs/oz-mcp-server`). Registry search matches substrings of the
  server *name* only — it does not index the description or the keyword list —
  and the old name contained neither `warp` nor `ozbridge`, so the server was
  reachable only by querying `sena-labs` or `oz-mcp`. The new name covers `warp`,
  `warp-oz`, `ozbridge`, `oz` and `bridge`, all of which had no competing entry.
  `mcpName` in `packages/oz-mcp-server/package.json` moves with it, since the
  registry verifies npm ownership through that field.

  The npm package keeps its published name, `@sena-labs/oz-mcp-server`: the
  registry's `identifier` and `name` are independent, so no existing client
  configuration breaks. The old registry entry stays live until it is marked
  deprecated with `mcp-publisher status`.
- MCP Registry description rewritten to lead with `OzBridge`, and keywords
  extended with `ozbridge`, `warp-terminal` and `vscode`. Cosmetic for registry
  search — neither field is indexed — but both are shown to readers browsing the
  registry and are picked up by aggregators such as Smithery and Glama. The
  independence disclaimer is unaffected: it lives in `_meta` and in
  [DISCLAIMER.md](DISCLAIMER.md).

- **Smithery listing.** `@sena-labs/oz-mcp-server` is published to the Smithery
  registry as [`ozbridge/oz-mcp-server`](https://smithery.ai/servers/ozbridge/oz-mcp-server).
  `npm run build:mcpb` (`scripts/build-mcpb.mjs`) produces the MCPB bundle;
  Smithery's URL flow needs Streamable HTTP, which a stdio server spawned by
  `npx` does not provide, so a bundle is the supported route. The manifest is
  generated from `packages/oz-mcp-server/package.json` and the tool surface is
  read out of the built server at build time, so neither can drift.

## [1.3.1] — 2026-07-25

### Added
- **Stdio transport for the standalone MCP server.** `@sena-labs/oz-mcp-server`
  can now be spawned directly by a host (Claude Code, Cursor, Codex) and speak
  MCP over stdin/stdout, in addition to the existing loopback SSE endpoint.
- Container image (`Dockerfile`), `glama.json` metadata and a Smithery manifest
  for `oz-mcp-server`, plus longer MCP tool descriptions for registry listings.
- OCR baked-text compliance gate (`scripts/verify_baked_text.py`,
  `scripts/asset-compliance.json`) that fails closed when a promo asset does
  not carry the independence disclaimer in its rendered pixels.

### Changed
- Release workflow is idempotent: the Marketplace and Open VSX jobs check
  whether the version is already served and skip instead of failing, so a
  re-run after a partial failure completes the remaining jobs.
- `.vscode/tasks.json` declares the compile/build/watch/test tasks explicitly
  rather than relying on npm task auto-detection, which a contributor can have
  disabled. The file was previously empty, and therefore invalid JSON.
- `CODEOWNERS` assigns every path to the actual maintainer; it previously named
  a non-existent account and requested review from nobody.
- The beginner guide and its GIF production notes are now in English, matching
  the rest of the repository: `docs/GUIDA-RAPIDA.html` → `docs/QUICK-START.html`
  and `docs/COME-CREARE-GIF.md` → `docs/CREATING-GIFS.md`. The guide had been
  present since the first commit without a single inbound link; the README now
  points to it.
- Security contact in `SECURITY.md` is the project address, matching
  `PRIVACY.md`.

### Fixed
- Dead imports and locals removed across `src/`, `test/` and the standalone
  package; `noUnusedLocals`/`noUnusedParameters` now fail the build so they
  cannot accumulate again. `scaffoldSelected` dropped an `askBeforeOverwrite`
  flag whose only caller always passed `true`.
- Stdout/stderr memory cap now counts UTF-16 code units consistently, so the
  cap is enforced at the intended size for non-ASCII output.
- CodeQL never analysed anything: the availability probe treated the HTTP 404
  "no analysis found" bootstrap state as "code scanning disabled" and skipped
  the scan on every run, reporting success. It now scans on every push and PR.
- `AGENTS.md` documented a 155 KB bundle budget; the enforced budget is 165 KB.

### Security
- Overrode `js-yaml` to `^4.3.0` to patch the ReDoS advisory
  GHSA-52cp-r559-cp3m.
- Removed a polynomial-ReDoS backtracking path from the MCP server's
  `Authorization` header parsing, which ran before authentication on a
  fully attacker-controlled header.
- The MCP server no longer echoes internal error messages to unauthenticated
  callers; the HTTP 500 body is now opaque and detail goes to stderr.
- Markdown table cells escape backslashes before pipes, so a crafted schedule
  or server name can no longer break out of its cell.

### Removed
- Internal working documents (launch playbooks, competitive positioning,
  per-release PR checklists) are no longer part of the published tree.

### Dependencies
- Routine Dependabot updates across the vitest, typescript-toolchain,
  vscode-platform and gh-actions-core groups, plus `esbuild`, `undici`,
  `markdown-it`, `form-data`, `linkify-it`, `fast-uri`, `brace-expansion`
  and `@playwright/test`.

## [1.2.2] — 2026-06-06

### Fixed
- README hero image now renders on the Marketplace and Open VSX listings. It
  used a non-rendering `/blob/` GitHub URL; switched to a repo-relative path
  (like the feature-gallery images), which the packager rewrites to a raw URL.

## [1.2.1] — 2026-06-06

### Changed
- Marketplace and Open VSX listing descriptions now carry the full
  independence disclaimer — "not affiliated with, endorsed by, **or
  sponsored by** Warp" — across all six locales (`package.nls.*.json`).

### Added
- Standalone `@sena-labs/oz-mcp-server` package gains a `README.md` and an
  `mcpName` field for Model Context Protocol registry listing; repository
  `server.json` registry manifest added.

## [1.2.0] — 2026-06-01

### Added
- **One-click model selection across every surface.** Pick the Oz model
  without hand-typing an id into settings: the `OzBridge: Select Model`
  QuickPick (`ozBridge.selectModel`), a `$(sparkle)` status-bar model
  indicator, and `@oz /models <id>` (the `/models` chat command now *sets*
  the default in addition to listing it). Agents switch the model via two new
  MCP tools, `oz_list_models` and `oz_set_default_model`; the setter persists
  `defaultModel` into the workspace `.warp/warp-bridge.yaml`, so a model
  chosen on any surface applies to every client (the embedded server and the
  standalone `@sena-labs/oz-mcp-server`).
- **Schedule editing.** New `cli.scheduleGet` / `cli.scheduleUpdate`
  service methods plus `/schedule get <id>` and
  `/schedule update <id> [--name "x"] [--cron "y"] [--prompt "z"]`
  chat sub-commands. The runs tree now exposes an
  **Edit Schedule…** action on running and paused schedule nodes
  (`ozBridge.tree.editSchedule`). Only the fields the user actually
  changes are sent to the CLI.
- **Artifact download.** `cli.artifactGet` / `cli.artifactDownload`
  wrap `oz artifact get` and `oz artifact download -o`. A new
  **Download Artifact…** command (`ozBridge.tree.downloadArtifact`)
  prompts for the destination via `showSaveDialog`, pre-fills the
  filename from the artifact metadata, and offers
  *Reveal in Explorer* on success. Output paths are validated to
  reject empty values and NUL bytes before reaching the CLI.
- **Secrets management.** Full CRUD on Warp secrets via
  `cli.secretList` / `secretCreate` / `secretUpdate` /
  `secretDelete`. A new **Secrets** category in the runs tree lists
  every secret (icon `key`); per-item context actions cover create
  (`ozBridge.tree.createSecret`), update
  (`ozBridge.tree.updateSecret`), delete (with modal confirmation,
  `ozBridge.tree.deleteSecret`) and copy-name
  (`ozBridge.tree.copySecretName`). On older Warp CLIs that do not
  expose the `secret` subcommand the category degrades to an
  informational message instead of breaking the tree.
- **Empty-state guidance.** Both sidebar views (`ozBridge.runsView`
  and `ozBridge.driveView`) now show a `viewsWelcome` message with a
  direct link to `@oz /run` when they contain no items, instead of
  rendering a blank tree.
- **`getParent()` on tree providers.** Both `OzRunsTreeProvider` and
  `DriveTreeProvider` now implement `getParent()`, enabling
  `treeView.reveal()` to work correctly (required for future
  "reveal run" deep-links from chat responses).
- **Marketplace capabilities metadata.** Added
  `capabilities.untrustedWorkspaces` and
  `capabilities.virtualWorkspaces` to `package.json`, preventing
  the "Limited Mode" badge on the Marketplace and ensuring correct
  behavior in restricted workspaces.

### Changed
- **`oz agent run --continue` → `--conversation`.** The upstream Oz
  CLI exposes the resume flag as `--conversation <ID>`, not
  `--continue`. Calling `agentContinue()` now passes the correct
  flag; the previous invocation always failed with an unrecognized
  argument error. (`RunSteerer` fallback still activates for CLIs
  that do not support the flag.)
- **Tree category collapse state persisted.** Each sidebar category
  (active runs, history, schedules, secrets, environments, MCP) now
  remembers its expanded/collapsed state across window reloads via
  `globalState`.
- **Chat handler top-level error boundary.** Any uncaught exception
  thrown by a sub-command handler now surfaces as a friendly
  `❌ /command failed: …` markdown message in the chat stream instead
  of VS Code's red error banner. `CancellationError` is re-thrown
  unchanged so the host can react correctly.
- **Status bar tooltip fully localised.** All strings in
  `buildTooltip()` are now wrapped in `vscode.l10n.t()` and present
  in all six locale bundles (en, de, es, fr, it, zh-cn).
- **LM tools input validation.** `oz_list_runs` now rejects
  non-integer or non-positive `limit` values with a user-friendly
  message before calling the CLI.
- **Environment variable blocklist extended.** Added
  `GITLAB_TOKEN`, `JIRA_API_TOKEN`, `SLACK_TOKEN`, `STRIPE_SECRET_KEY`,
  `STRIPE_PUBLISHABLE_KEY`, `TWILIO_AUTH_TOKEN`, `TWILIO_ACCOUNT_SID`
  to the list of variables redacted before passing the environment
  to child processes.
- **Windows process-tree termination.** On Windows, when the CLI
  subprocess was started with `shell: true`, SIGTERM does not
  propagate to child processes. The termination path now invokes
  `taskkill /T /F /PID` to reliably reap the entire process tree.
- **Activation events trimmed.** Removed all redundant
  `onCommand:*` activation events (auto-handled by VS Code 1.74+);
  only participant, view, and LM-tool events are retained, reducing
  the manifest and startup log noise.
- **Messaging repositioned around MCP.** The Marketplace description and
  README now lead with *"Bring Warp Oz to any IDE or agent via MCP"* — the
  embedded MCP server (and the standalone `@sena-labs/oz-mcp-server`) is the
  headline capability, with the `@oz` Copilot Chat experience presented as
  the native VS Code surface. Repositioned across all six locale bundles.

### Security
- Secret values are piped through **stdin only** when invoking
  `oz secret create` and `oz secret update --value` — they never
  appear in `argv` (visible in `ps`/Task Manager) nor in the
  environment block. The new `OzCliService.exec({ stdin })` option
  performs the write and immediately closes the stream; failures are
  swallowed with a warning so the spawn lifecycle remains
  deterministic.
- Status bar tooltip no longer sets `MarkdownString.isTrusted = true`,
  eliminating the risk of a crafted CLI run ID injecting trusted
  command links into the tooltip.
- Bumped transitive dev dependencies `tmp` (→ 0.2.7) and `qs` (→ 6.15.2),
  pulled in via `@vscode/vsce`, to clear two Dependabot advisories
  (GHSA-ph9p-34f9-6g65 path traversal, GHSA-q8mj-m7cp-5q26 DoS). Neither
  package ships in the VSIX; `npm audit` now reports 0 vulnerabilities.

### Fixed
- `/schedule update <id> --name "…"` now correctly skips the schedule
  id when parsing flag arguments. The previous implementation passed
  the id into the flag parser and always fell through to the
  *Usage:* banner.
- **`ozBridge.mcpSseMaxLifetimeMs` is now configurable.** The SSE session
  lifetime was read and validated by the MCP lifecycle but never declared
  in `contributes.configuration`, so it was undiscoverable in the Settings
  UI and warned as an "Unknown Configuration Setting" when set manually.
  Declared in the manifest with bounds `[60000, 86400000]`.
- **Standalone MCP server honours `0` values.** `OZ_IDLE_TIMEOUT_MS=0`
  (documented "disable") and `OZ_MCP_PORT=0` (OS-assigned ephemeral port)
  were silently rewritten to their defaults by a `|| fallback` that treated
  a valid `0` as missing. They are now preserved.
- **`oz_run_list` tool description** corrected: the `completed` filter
  returns `SUCCEEDED|FAILED` (matching the implementation), not the longer
  set previously advertised.
- **Local `@oz` runs no longer hang / time out.** `agent run` requested
  `WARP_OUTPUT_FORMAT=ndjson` when streaming progress; in ndjson mode the Warp
  CLI *follows* the run and never exits on piped (non-TTY) stdout, so the call
  waited out the 90s idle timeout ("Starting local Oz agent…" then STALLED).
  It now uses `json` (same incremental events streamed via `onLine`, clean
  process exit).
- **Read-only queries no longer hang.** `run list` / `run get` (and the other
  list commands) print their full JSON then keep the process alive on piped
  stdout; the bridge now resolves as soon as a complete JSON value is received
  and reaps the lingering child — fixing the dashboard "no output for 90s"
  failure and the "OzBridge: unavailable" status bar.
- **`run get` status + auth fail-fast.** Run detail derived `status` from a
  `status` field only, but Warp payloads carry it under `state` — completed
  runs were mis-reported as `UNKNOWN`; it now reads `status ?? state`. A fatal
  authentication error on stderr now fails fast with a clear "authentication
  failed — run `oz login`" in ~1s instead of waiting the full 90s idle timeout.

### Internal
- Added branch-coverage tests for `runLocalTool` / `runCloudTool` so the CI
  coverage gate stays comfortably above its 78% branch threshold.

## [1.1.0] — 2026-04-21

### Changed (BREAKING)
- **Rebranding: Warp Bridge → OzBridge.** The extension has been
  renamed end-to-end:
  - npm/marketplace identifier: `sena-labs.warp-vsc-bridge` →
    `sena-labs.ozbridge`
  - Chat participant: `@warp` → `@oz` (all `/run`, `/cloud`, `/status`,
    `/history`, `/schedule`, `/models`, `/mcp`, `/config`, `/init`
    sub-commands work the same way under the new mention)
  - VS Code settings namespace: `warpBridge.*` → `ozBridge.*` (any
    user-level setting like `warpBridge.ozPath`, `warpBridge.timeoutMs`
    must be migrated manually — VS Code will silently ignore the old
    keys)
  - Activity bar container: `warpBridgeSidebar` → `ozBridgeSidebar`
  - All command IDs (`warpBridge.tree.refresh`, `warpBridge.mcp.start`,
    …) renamed under the `ozBridge.` prefix; any custom keybindings or
    `tasks.json` references must be updated
  - Language-model tool names: `warp_run_local`, `warp_run_cloud`,
    `warp_get_run`, `warp_list_runs` → `oz_run_local`, `oz_run_cloud`,
    `oz_get_run`, `oz_list_runs`
  - Display name everywhere: "Warp Bridge" → "OzBridge"
  - VSIX filename: `warp-vsc-bridge-X.Y.Z.vsix` → `ozbridge-X.Y.Z.vsix`

  The upstream Warp product (Warp.dev terminal, Warp Cloud, Warp Oz CLI,
  Warp Drive) is **not** renamed — only this extension changes. The
  existing GitHub repo URL (`sena-labs/warp-vsc-bridge`) is retained
  to preserve issue/PR/commit history.

### Fixed
- **Duplicate `stderr` block in CLI errors.** When `OzCliError` was
  thrown with `message = stderr` (the typical non-zero-exit path), the
  default formatter printed the same payload twice — once under
  `❌ CLI Error` and again under `**stderr:**`. The formatter now
  compares the trimmed strings and skips the second block when they
  match.
- **Credit detection for `Quota limit reached.`** Warp Cloud emits
  `Error: Quota limit reached.` on out-of-credits runs, but the
  classifier only matched `quota exceeded`. Added `quota limit` and
  `quota reached` to the keyword list so the error is now correctly
  surfaced as `INSUFFICIENT_CREDITS` with the actionable billing
  button instead of a generic CLI error.

## [1.0.1] — 2026-04-21

### Fixed
- **Out-of-credits detection.** When a Warp account has no credits
  left, the Oz CLI used to hang waiting for a backend response that
  never arrived, and the extension surfaced only a generic
  `⏰ Timeout. Operation exceeded the 300s limit.` after five minutes.
  The error pipeline now classifies stderr/stdout containing credit /
  quota / billing keywords (and HTTP 402/429 exit codes) as a new
  `INSUFFICIENT_CREDITS` error kind, surfaced in chat with an
  actionable “Open Warp billing” button instead of the timeout. The
  `TIMEOUT` message itself was also rewritten to call out
  out-of-credits as the most common cause when the CLI hangs without
  output. (`@oz /run` regression spotted in v1.0.0 GA.)

### Added
- New `OzCliErrorKind.INSUFFICIENT_CREDITS` enum value (re-exported
  from `copilot-chat-toolkit`).
- `isInsufficientCreditsError(stderr, exitCode)` helper exported from
  `src/services/ozCliService.ts` for unit testing and reuse.
- 18 unit tests covering the keyword detector, exit-code 402/429
  reclassification, and the end-to-end `agentRun` path.
- **Idle-timeout fail-fast.** New `OzCliErrorKind.STALLED` kind +
  `ozBridge.idleTimeoutMs` setting (default `90000` ms, also
  overridable per-workspace via `.warp/config.yaml`). When the Oz CLI
  produces no stdout/stderr for the configured window, the process is
  terminated and the error is raised immediately instead of waiting
  for the global `timeoutMs`. If the captured output matches the
  credit-keyword heuristic the error is reclassified as
  `INSUFFICIENT_CREDITS`; otherwise it surfaces as `STALLED` with an
  actionable hint. Set `idleTimeoutMs` to `0` to disable. Covered by
  4 new unit tests in `test/services/ozCliServiceIdleTimeout.test.ts`.

### Docs
- Updated `docs/DESIGN.md` `OzCliErrorKind` enum sample (now lists all
  8 kinds including `INSUFFICIENT_CREDITS` and `STALLED`).
- Fixed obsolete `5000 char` truncation note in `docs/DESIGN.md` risk
  matrix (actual cap is `15000`).
- Removed an accidental duplicated copy of `CONTRIBUTING.md` that
  appended an older generic guide after the canonical playbook.

## [1.0.0] — 2026-04-20
"GA" milestone. Promotes deliverables **P · Q · R · S · T** to the
v1.0.0 stable line: opt-in telemetry pipeline (doubly gated by
`vscode.env.isTelemetryEnabled` AND a configured connection string,
with a hard-coded deny-list that makes prompt content / run IDs /
output / paths / workspace paths untransmittable), supply-chain
security gates (CodeQL `security-extended`, npm audit blocking on
high/critical, full-history gitleaks, Dependabot on three ecosystems),
activation performance budget enforced in CI (p50 ≤ 800 ms, p95 ≤
1500 ms in the harness — ~5× faster on a real editor), WCAG 2.1 AA
accessibility pass on every UI surface (tree views + status bar +
walkthrough images, locked in by an invariant test), and an operator
kill-switch + formal 18-month LTS policy with `release/v<major>.<minor>.x`
maintenance branches. Bundle 104.46 KB / 125 KB; **1089 / 1089 tests
green**; **0 production CVEs**. Full deliverable list in
`docs/MILESTONE-v1.0.md`; release notes in
`docs/RELEASE-NOTES-v1.0.0.md`.

### Added
- **WCAG 2.1 AA accessibility pass (v1.0 deliverable S).** Every
  `TreeItem` produced by `WarpRunsTreeProvider` and
  `WarpDriveTreeProvider` now carries an explicit
  `accessibilityInformation` (label + `treeitem` role) so screen
  readers announce a meaningful semantic value instead of the raw
  display string (e.g. `"Run my-prompt, status INPROGRESS, active"`
  rather than `"my-prompt"`). Categories that previously lacked a
  hover tooltip now declare one. The status bar item exposes a
  plain-language label in both steady and error states (codicon
  glyphs like `$(cloud)` are not narrated by AT) with role
  `'button'` to match its click-to-focus behaviour. New
  `test/accessibility.test.ts` (13 tests) hard-blocks regressions:
  every node kind across both providers must carry a non-empty
  a11y label, walkthrough markdown files must declare alt text on
  every embedded image and contain at least one heading for the
  document outline. Pure-metadata change — zero runtime cost.
- **Kill-switch + LTS policy (v1.0 deliverable T).** Two new
  `machine-overridable` settings ship the operator escape hatch:
  `ozBridge.killSwitch.enabled` (boolean, default `false`) and
  `ozBridge.killSwitch.reason` (string, default `""`). When the
  switch is on, `activate()` short-circuits before any wiring step
  (no commands, tools, MCP server, chat participant or trees are
  registered) and surfaces a single warning notification including
  the optional reason text. The extension stays installed; flipping
  the boolean back to `false` re-enables it for new windows without
  a reload. `SECURITY.md` now documents the kill-switch playbook
  and a formal LTS policy table (18-month active LTS, 6-month
  critical-only window, `release/v<major>.<minor>.x` maintenance
  branches, 14-day patch cadence for confirmed vulnerabilities,
  one-minor-release deprecation notice). 6 new tests in
  `test/killSwitchLts.test.ts` cover both activation paths
  (short-circuit vs full wiring), the package.json contributions and
  the SECURITY.md doc invariants.
- **Activation performance budget (v1.0 deliverable R).** New
  `test/activationPerf.test.ts` measures `activate()` over 25
  iterations on a fresh state (warm-up excluded), prints a
  `[perf] activate()` summary line and asserts both p50 and p95
  against the published budget (`BUDGETS.p50Ms = 800`,
  `BUDGETS.p95Ms = 1500`). The envelope is calibrated for the
  vitest harness with the mocked `vscode` host — real editor
  activation is ~5× faster — so the gate trips on a 2× regression of
  the synchronous path. New CI workflow
  `.github/workflows/perf.yml` (`activation-budget` job) runs the
  perf suite in isolation on every PR + main push, with a 60 s test
  timeout and concurrency cancellation.
- **Security gates (v1.0 deliverable Q).** New CI workflows
  `.github/workflows/codeql.yml` (CodeQL `security-extended` +
  `security-and-quality` query suites for JavaScript/TypeScript, weekly
  Monday cron, results published to the Security tab) and
  `.github/workflows/security.yml` (two jobs: `npm audit
  --omit=dev --audit-level=high` blocks PRs on high/critical CVEs in
  the production closure; `gitleaks` scans full git history for
  committed credentials). New `.github/dependabot.yml` watches root
  npm, the `packages/copilot-chat-toolkit` workspace and GitHub
  Actions on a weekly cadence with grouped updates and reviewer
  auto-assignment. `SECURITY.md` rewritten with the v0.9 LTS support
  matrix, a documented opt-out path linking to `PRIVACY.md`, and a
  dedicated "Automated Security Gates" section enumerating the new
  CI invariants. 15 new tests in `test/securityGates.test.ts` parse
  the actual workflow / dependabot YAMLs and `SECURITY.md` to assert
  the gates remain wired (CodeQL languages + suites + permissions,
  npm-audit flags, gitleaks job + full-history checkout, weekly
  cadence on every ecosystem, supported-versions table refresh).
- **Telemetry opt-in pipeline (v1.0 deliverable P).** New
  `src/services/telemetry.ts` ships an `ITelemetryReporter` contract
  with two implementations: a default `NoopReporter` (zero network
  code path) and an `HttpAppInsightsReporter` that batches events to
  the AppInsights ingestion endpoint via the host's global `fetch`
  (no new runtime dependency). The reporter is **doubly gated**:
  active only when **both** `vscode.env.isTelemetryEnabled === true`
  **and** the new setting `ozBridge.telemetry.connectionString`
  carries a valid `InstrumentationKey=...;IngestionEndpoint=...`
  string; either gate closed ⇒ noop. A hard-coded deny-list
  (`prompt|content|output|path|workspace|runid|message|stack|email|user|token`)
  is enforced both at the type level (closed `TelemetryEventMap`) and
  at runtime, so prompt content, run IDs, output, file paths and
  workspace paths can never be transmitted. The activation flow now
  emits a single `extensionActivated { version }` event; availability
  failures emit `errorRaised { kind: 'availabilityCheck' }`. The
  privacy contract is documented in the new `PRIVACY.md` at the repo
  root and linked from the Get-Started walkthrough's MCP step. 18
  new tests in `test/services/telemetry.test.ts` cover the deny-list
  invariant, both opt-in gates, the malformed-connection-string
  fallback, the AppInsights envelope shape, transport-failure
  resilience and the dispose-flushes-pending-batch contract.
  `test/mocks/vscode.ts` now exposes `env.isTelemetryEnabled` (false
  by default in tests) so suites can exercise both code paths.

### Changed
- **v1.0 bootstrap.** Documented the "GA" milestone (deliverables
  P–T: telemetry opt-in, security gates, performance budgets,
  accessibility, kill-switch + LTS) in `docs/MILESTONE-v1.0.md` and
  `docs/NEXT-STEPS-v1.0.md`. 8 new tests
  (`test/milestoneV1Bootstrap.test.ts`) guard the planning invariants
  (deliverable list, telemetry deny-list, performance budgets,
  release-ceremony playbook).

## [0.9.0] — 2026-04-20
"Reach" milestone. Ships the official `vscode.l10n` localization
pipeline (en/it/es), a four-step Get-Started walkthrough, dual-registry
publishing (Marketplace + Open VSX) with soft-fail on missing secrets,
a 2 × 3 cross-platform CI matrix (Node `20.19` / `22.12` × ubuntu /
windows / macos) plus a dedicated 125 KB bundle-budget workflow, and
a contributor-docs rewrite around the deliverable-PR playbook.
Delivers the full v0.9 scope (deliverables K–O) defined in
`docs/MILESTONE-v0.9.md`.
### Changed
- **Contributor docs rewrite (`v0.9` deliverable O).** Rewrote
  `CONTRIBUTING.md` around the **deliverable-PR playbook** used by the
  maintainers: branch naming, Conventional Commits squash title, the
  three-section PR body template (**What / Verification / Next**),
  `gh pr merge --squash --delete-branch --auto` flow, the 2 × 3 CI
  matrix baseline (Node `20.19` / `22.12`), the 125 KB bundle budget,
  and the l10n bundle layout. 8 new tests
  (`test/contributingDocs.test.ts`) guard these invariants so the doc
  cannot silently drift from the pipeline.

### Added
- **CI matrix + bundle budget (`v0.9` deliverable N).** Rewrote
  `.github/workflows/ci.yml` as a 2 × 3 matrix (Node **20.19** / **22.12**
  × **ubuntu-latest** / **windows-latest** / **macos-latest**) with
  `fail-fast: false` and cancel-in-progress concurrency, so a single
  flaky platform no longer aborts the entire run. Added
  `.github/workflows/bundle-budget.yml` that fails the PR whenever
  `dist/extension.js` exceeds **125 KB** and renders a size summary in
  the GitHub job summary. 9 new tests
  (`test/ciMatrix.test.ts`) assert the matrix shape, concurrency
  policy, test invocation and budget enforcement.
- **Open VSX publishing & release pipeline (`v0.9` deliverable M).**
  Refactored `.github/workflows/publish.yml` into four stages with a
  shared VSIX artifact:
  1. `build` — install, type-check, test, package.
  2. `publish-marketplace` — `@vscode/vsce publish` using `VSCE_PAT`.
  3. `publish-openvsx` — `ovsx publish` using `OVSX_PAT`.
  4. `github-release` — attaches the VSIX to the tagged release.
  Each publish job soft-fails when the corresponding secret is missing
  (`::warning::`), so partial registry access never blocks the release.
  README gains install snippets and direct links for both registries;
  7 new tests (`test/publishingReadiness.test.ts`) guard manifest
  fields, icon existence, workflow job graph, secret wiring and README
  copy.
- **Get-Started walkthrough (`v0.9` deliverable L).** Contributes a
  four-step `ozBridge.gettingStarted` walkthrough (install Warp CLI,
  run `@oz`, explore the Warp views, enable the MCP bridge) under
  `media/walkthrough/*.md`. The walkthrough opens automatically on the
  first activation, gated by the `ozBridge.walkthrough.shown` key in
  `context.globalState`; users can re-open it anytime from
  **Help → Get Started**. Titles/descriptions are fully localised via
  `package.nls{,.it,.es}.json`. 12 new tests
  (`test/ui/walkthroughGating.test.ts`,
  `test/ui/walkthroughManifest.test.ts`) assert gating behaviour, step
  ids, completion events, markdown asset existence and sanitisation.
- **Localization pipeline (`v0.9` deliverable K).** Wired the official
  `vscode.l10n` API end-to-end:
  - `l10n/bundle.l10n{,.it,.es}.json` — 51 runtime message keys (English
    source as identity map, Italian, Spanish).
  - `package.nls{,.it,.es}.json` — 32 manifest keys (display name,
    description, command palette categories and titles).
  - `package.json` declares `"l10n": "./l10n"` and references commands
    via `%key%` placeholders.
  - All 43 `vscode.window.show*Message` call sites across nine source
    files now go through `vscode.l10n.t(...)` with positional `{N}`
    placeholders.
  - 15 new tests (`test/l10n/bundleConsistency.test.ts`,
    `test/l10n/manifestConsistency.test.ts`) validate key parity,
    placeholder counts, manifest references, and bundle declaration.
  - Bundle: **99.58 KB** (well under the 125 KB budget).
### Changed
- **v0.9 bootstrap.** Documented the "Reach" milestone (deliverables
  K–O) in `docs/MILESTONE-v0.9.md` and `docs/NEXT-STEPS-v0.9.md`.
- **Bundle budget raised to 125 KB.** v0.8 burned 99 % of the previous
  100 KB cap; the v0.9 l10n bundle migration needs the headroom. Per-PR
  size reporting remains mandatory.

## [0.8.0] — 2026-04-20
"Observability" milestone. Adds run steering, statistics aggregation, a
dashboard webview, AI-assisted failure triage, and dataset export.
Delivers the full v0.8 scope (deliverables F–J) defined in
`docs/MILESTONE-v0.8.md`.
### Added
- **Run dataset export (`v0.8` deliverable J, stretch).** New
  `DatasetExportService` + `ozBridge.exportDataset` command (`Warp:
  Export Run Dataset…`) that serialises terminal runs to **JSON
  Lines** or **RFC 4180 CSV**:
  - Pure helpers `csvQuote` (correct quoting of comma/quote/newline),
    `toCsv`, `toJsonl`, `truncateOutput` (line-boundary aware).
  - `terminalOnly` filter on by default; configurable `limit` (default
    200) and `maxOutputChars` (default 4 KB) caps keep the export
    bounded.
  - QuickPick prompt for format selection; result rendered as a
    non-preview text document tagged with the right language id.
  - 16 new tests (`test/services/datasetExport.test.ts`).
- **Failure triage (`v0.8` deliverable I).** New
  `FailureTriageService` + `ozBridge.triageFailure` command (`Warp:
  Triage Failed Run…`):
  - Pure helpers `extractStackFrames` (Node, Python, generic
    file:line:col), `tailLines` (line-boundary aware), `buildTriagePrompt`,
    `parseTriageResponse` (`SUMMARY:` / `ACTIONS:` protocol, ≤3
    bullets, tolerant of missing markers).
  - Pluggable `ILanguageModelClient` abstraction; default adapter wires
    `vscode.lm.selectChatModels({ vendor: 'copilot' })` with graceful
    fallback when the host lacks the language-model API.
  - Output cap (4 KB tail) + cancellation-token honoured before model
    request to keep cost predictable.
  - Result rendered as a markdown preview tab (run id, summary,
    actionable bullet list).
  - 21 new tests (`test/services/failureTriage.test.ts`).
- **Observability dashboard (`v0.8` deliverable H).** New webview panel
  surfaced via the `ozBridge.dashboard.open` command (`Warp: Open
  Dashboard`):
  - Default 14-day window, summary cards (total runs, success rate),
    inline SVG sparkline, and per-day breakdown table.
  - Strict CSP (`default-src 'none'`) with per-render nonce; refresh
    button posts a message that invalidates the `RunStatsService`
    cache and recomputes.
  - Singleton panel (`createOrShow` reveals the existing tab); error
    page rendered when `computeSummary()` fails.
  - 20 new tests (`test/ui/dashboardPanel.test.ts`); the shared
    `vscode` mock now supports `createWebviewPanel` and `ViewColumn`.
- **Run statistics aggregator (`v0.8` deliverable G).** New
  `RunStatsService` + pure helpers (`bucketByDate`, `successRate`,
  `extractCreatedAt`, `formatLocalDate`, `isTerminalStatus`) that
  produce a dashboard-ready `RunStatsSummary` from `runList()` +
  `runGet()` payloads:
  - In-memory cache keyed by `runId` for **terminal** runs only;
    non-terminal runs are always re-fetched so status transitions are
    picked up on the next `computeSummary()` call.
  - Public `invalidate(runId?)` for explicit cache busting.
  - Local-time bucketing with TZ-safe day boundaries; pre-seeded zero
    buckets for the full window so missing days render as gaps in the
    upcoming dashboard.
  - 27 new tests (`test/services/runStats.test.ts`).
- **Run steering abstraction (`v0.8` deliverable F).** New
  `IRunSteerer` contract + `ProgressiveRunSteerer` implementation with
  the documented progressive fallback (decision log 2026-04-20):
  primary path uses `oz agent run --continue <runId> --prompt <text>`
  when the CLI exposes the flag, otherwise inlines the run id into a
  fresh `oz agent run-cloud` prompt. Capability probe via
  `oz agent run --help` is cached per-instance.
  - New `OzCliService.agentContinue()` and `helpAgentRun()`.
  - New module `src/services/runSteerer.ts` with exported
    `hasContinueFlag()` helper for unit tests.
  - `IOzCliService` extended with the two methods; `createMockCli()`
    updated.
- **Roadmap docs.** `docs/MILESTONE-v0.8.md` + `docs/NEXT-STEPS-v0.8.md`
  bootstrap the v0.8 "Observability" milestone (deliverables F-J).

## [0.7.1] — 2026-04-20
Hardening release on top of v0.7.0. Wires the Warp Drive sidebar to the
Oz CLI behind a graceful filesystem fallback and adds the first MCP
HTTP+SSE end-to-end smoke tests.
### Added
- **Warp Drive — Oz CLI source wired (`v0.7.1` RF-5).** The
  `WarpDriveTreeProvider` now consumes a `CompositeDriveSource` that
  prefers the Oz CLI and transparently falls back to the existing
  filesystem source when the binary lacks the `drive` subcommand. No
  user-visible change until the CLI ships the endpoints — the fallback
  path is identical to v0.7.0 production behaviour.
  - New `OzCliService.driveList(category)` and `driveGet(id)` methods
    (sanitised id, JSON parsing, raw markdown body).
  - New module `src/drive/ozCliDriveRunner.ts` — thin adapter
    implementing `CliDriveRunner` over `IOzCliService`. Errors propagate
    unchanged so `CliDriveSource.isNotAvailableError` can convert
    "unknown command" stderr into the graceful filesystem fallback.
- **MCP HTTP+SSE end-to-end smoke** (`test/mcp/integration.test.ts`):
  3 new tests walking the full client handshake (open `/sse` →
  consume the `endpoint` frame → POST a `tools/call` JSON-RPC
  request → assert the SSE `message` frame carries the response),
  plus rejection of unknown sessionId and malformed JSON body.
### Changed
- `IOzCliService` extended with `driveList` / `driveGet`. All test
  helpers (`createMockCli()`) updated accordingly.
### Metrics
- 58 test files, **868** unit tests, all green.
- `dist/extension.js` bundled at **86.22 KB** (esbuild, minified,
  `vscode` external) — within the 90 KB performance budget.
- VSIX packaged at **60.67 KB**.

## [0.7.0] — 2026-04-20
Third public release under the `sena-labs` publisher. Ships the
**Team & Drive** milestone: a navigable Warp Drive sidebar, a built-in
skill / rule editor, an interactive `/init` v2 QuickPick, team-shared
per-workspace YAML overrides, and one-command MCP auto-registration
for Claude Code, Cursor and Codex.
### Added
- **Warp Drive sidebar** (`v0.7` deliverable A):
  - Backend abstraction `src/drive/warpDriveSource.ts`
    (`IWarpDriveSource` contract, `parseDriveEntry` / `…Strict` type
    guards) with two implementations:
    `src/drive/cliDriveSource.ts` (wraps a future Oz CLI `drive`
    subcommand via the `CliDriveRunner` abstraction, surfacing
    `CliDriveNotAvailableError` as a soft fallback; enforces a
    `LIST_SOFT_LIMIT = 200` per category) and
    `src/drive/fileSystemDriveSource.ts` (reads `~/.warp/drive/`,
    `~/.agents/rules/`, `~/.agents/skills/*/SKILL.md` with YAML
    frontmatter parsing and a path-traversal guard).
  - `src/drive/driveSourceFactory.ts` composes both into a
    `CompositeDriveSource` that falls back only on
    `CliDriveNotAvailableError`; every other error bubbles up.
  - `src/ui/driveTreeProvider.ts` — `WarpDriveTreeProvider` with 3
    categories (Prompts / Rules / Skills), per-category cache that
    drops on `refresh()`, error branches surfaced as message nodes.
  - `src/ui/driveCommands.ts` — four new commands
    (`ozBridge.drive.refresh`, `.insertIntoChat`, `.copyContent`,
    `.openInEditor`). Filesystem entries open via `Uri.file`; CLI
    entries open as untitled markdown documents.
  - New view container entry `ozBridge.driveView` contributed under
    the existing `ozBridgeSidebar` Activity Bar container.
  - Context-menu entries gated on the `warpDrive(Prompt|Rule|Skill)`
    `viewItem` kinds.
  - **67 backend tests** (drive/ source, factory, filesystem,
    CLI wrapper) plus **15 UI tests** (tree provider + commands).
- **Built-in skill & rule editor** (`v0.7` deliverable B):
  - `src/ui/skillEditor.ts` with four commands:
    `ozBridge.skill.edit` (opens any skill / rule in the built-in
    VS Code editor), `.skill.new` (prompts for a name and target —
    Project or Global — then scaffolds `SKILL.md`),
    `.skill.saveGlobal` / `.skill.saveWorkspace` (save the active
    editor's content into `~/.agents/skills/<name>/SKILL.md` or
    `<workspace>/.agents/skills/<name>/SKILL.md` respectively).
  - Scoped to the native VS Code editor (Markdown preview via
    `Ctrl+K V` is first-class there); a richer Monaco + webview
    editor remains a v0.8 stretch item.
  - Shared `atomicWrite` helper (`.tmp` + `fs.renameSync`) and a
    strict `^[a-z0-9][a-z0-9-]*$` skill-name validator.
  - Overwrite protection via a modal confirmation prompt.
  - 11 new tests in `test/ui/skillEditor.test.ts`.
- **`/init` v2** (`v0.7` deliverable C):
  - New `src/scaffold/skillTemplates.ts` registry of 8 templates
    (7 `AGENT_SKILL_MAP` skills + `.warp/rules/PROJECT.md`) with a
    data-only layout shared with future editors.
  - New `src/commands/initV2Command.ts` drives a QuickPick that marks
    each item as `[new]` or `[exists]`, pre-picks only missing
    templates, and asks for per-file confirmation before overwriting.
    Reports a rich `created / overwritten / skipped / errored` summary
    in the chat transcript. `@oz /init all` preserves the legacy
    bulk behaviour (never overwrites).
  - All writes go through the shared `atomicWrite` helper.
  - 19 new tests in `test/commands/initV2Command.test.ts`.
  - Legacy `src/commands/initCommand.ts` and its two test files
    removed; router swapped to the v2 factory.
- **Per-workspace YAML config** (`v0.7` deliverable D) — an optional
  `.warp/warp-bridge.yaml` file committed to the repo overrides the
  `ozBridge.*` VS Code settings for every contributor. The override is
  reloaded automatically via `vscode.workspace.createFileSystemWatcher`
  on create/change/delete and fires `onConfigChanged` so downstream
  services (MCP lifecycle, status bar, tree view) pick it up without
  requiring a reload.
  - New module `src/services/yamlParser.ts` — hand-rolled, safe,
    flat-only YAML reader (scalars, quoted strings, comments, null/~).
    Zero runtime dependencies.
  - New module `src/services/workspaceConfigResolver.ts` — typed
    resolver with an allow-list of 10 overridable keys. Rejects unknown
    keys and type mismatches with a warning. Deliberately excludes
    `ozPath` (platform-specific) and `mcpBearerToken` (secret).
  - `ConfigManager` accepts an optional `WorkspaceConfigResolver` and
    merges `overrides > VS Code settings > compiled-in defaults` on
    every `getConfig()` call.
  - `vscode` mock extended with `RelativePattern` and
    `createFileSystemWatcher` surfaces.
  - 29 new unit tests across `yamlParser`, `workspaceConfigResolver`
    and `configManagerPrecedence` suites.
- **MCP auto-registration** (`v0.7` deliverable E):
  - New module `src/mcp/clientRegistration.ts` defining
    `IMcpClientRegistrar`, `McpClientEndpoint`, `McpRegistrationStatus`
    — a narrow, uniform contract for register / unregister / status.
  - `src/mcp/registrars/jsonRegistrarBase.ts` — shared base class +
    `atomicWriteJson` helper for the two JSON-backed clients.
    Preserves every unrelated top-level key in the target file.
  - `src/mcp/registrars/claudeCodeRegistrar.ts` writes to
    `~/.claude.json`.
  - `src/mcp/registrars/cursorRegistrar.ts` writes to
    `~/.cursor/mcp.json`.
  - `src/mcp/registrars/codexRegistrar.ts` — minimal line-based TOML
    writer targeting only `[[mcp.servers]]` array-of-tables; every
    other byte of `~/.codex/config.toml` is preserved verbatim.
  - Two new commands (`ozBridge.mcp.registerClient`,
    `.unregisterClient`) QuickPick among the three registrars and
    call the selected one with an endpoint derived from the running
    MCP server (or the user's configured bind address / port when
    stopped).
  - **38 new tests** across `test/mcp/{claudeCode, cursor, codex,
    clientRegistrationOrchestration}.test.ts`.
### Changed
- `package.json` version bumped to `0.7.0`.
- `EXTENSION_VERSION` in `src/extension.ts` bumped to `0.7.0`; it is
  now baked into every MCP `serverInfo.version` payload.
- `CommandRouter` routes `/init` to the new v2 factory.
### Compatibility
- Requires **VS Code ≥ 1.96.0** (same floor as v0.5 / v0.6).
- All v0.2.0-era settings, slash commands and Language Model Tools
  remain supported.
- MCP server is still **opt-in** via `ozBridge.mcpEnabled`; MCP
  client auto-registration is a manual command (never runs on
  activation) and is idempotent + reversible.
- Zero new runtime dependencies; `dist/extension.js` stays within
  the v0.7 bundle budget.
### Metrics
- 57 test files, **860** unit tests, all green.
- `dist/extension.js` bundled at **≈ 85 KB** (esbuild, minified,
  `vscode` external; v0.7 budget: 90 KB).
## [0.6.0] — 2026-04-20
Second public release under the `sena-labs` publisher. Ships the
**MCP Server Export** milestone: any Model Context Protocol client
(Claude Code, Cursor, Codex…) can now drive Warp Oz through the same
tool surface Copilot sees inside VS Code.
### Added
- **MCP server export** (opt-in):
  - New module `src/mcp/server.ts` implementing the MCP JSON-RPC 2.0 protocol (protocol versions `2025-03-26` and `2024-11-05`) with `initialize`, `ping`, `tools/list`, `tools/call`. Transport layout: `GET /sse`, `POST /messages?sessionId=<uuid>`, plus `GET /health`. Zero third-party dependencies — uses Node's built-in `http` / `crypto` modules only.
  - New module `src/mcp/tools.ts` exposing 4 tools (`oz_agent_run`, `oz_agent_run_cloud`, `oz_run_get`, `oz_run_list`) with strict JSON input schemas and structured text results. Tool handlers route errors as `{ isError: true }` content blocks per the MCP spec.
  - New lifecycle controller `src/mcp/lifecycle.ts` (`McpLifecycle`) with idempotent `start()` / `stop()`, optional config-driven auto-start, and graceful disposal on `deactivate()`.
  - Four new commands: `ozBridge.mcp.start`, `ozBridge.mcp.stop`, `ozBridge.mcp.status`, `ozBridge.mcp.copyEndpointUrl`, under the `Warp MCP` Command Palette category.
  - Four new settings: `ozBridge.mcpEnabled` (opt-in, default `false`), `ozBridge.mcpPort` (default `3847`, `0` = ephemeral), `ozBridge.mcpBindAddress` (default `127.0.0.1` — loopback), `ozBridge.mcpBearerToken` (default empty; when set, every request must carry `Authorization: Bearer <token>`, validated in constant time via `crypto.timingSafeEqual`).
  - New documentation `docs/MCP.md` covering quick start, endpoints, protocol, tool surface, bearer auth, per-client integration examples (`~/.claude.json`, `~/.cursor/mcp.json`, `~/.codex/config.toml`), raw `curl` cheatsheet, troubleshooting, security posture and known limitations.
  - 34 new unit tests across `test/mcp/{server,tools,lifecycle}.test.ts` covering JSON-RPC dispatch, initialize/version negotiation, `tools/list`, `tools/call` happy and error paths, malformed requests, bearer auth match/mismatch, `/health` response, lifecycle `start`/`stop`/`restart` idempotency, and command-palette wiring.
### Changed
- `package.json` version bumped to `0.6.0`.
### Compatibility
- Requires **VS Code ≥ 1.96.0** (same as v0.5.0).
- MCP server is **opt-in**; existing users upgrading from v0.5.0 see no behavioural change until they flip `ozBridge.mcpEnabled = true`.
- Zero new runtime dependencies; `dist/extension.js` remains under the 100 KB performance budget.
### Metrics
- 44 test files, **694** unit tests, all green.
- `dist/extension.js` bundled at **≈ 59 KB** (esbuild, minified, `vscode` external).
## [0.5.0] — 2026-04-20
First public release cycle under the `sena-labs` publisher. Combines the
work originally scoped across the v0.3 / v0.4 / v0.5 milestones into a
single ship.
### Added
#### Agent-Native integration (originally v0.3)
- Four **Language Model Tools** registered via `vscode.lm.registerTool`, so GitHub Copilot **Agent mode** can invoke Warp Oz directly without typing `@oz`:
  - `oz_run_local` (`#ozRunLocal`) — runs an Oz agent locally with IDE context injection.
  - `oz_run_cloud` (`#ozRunCloud`) — launches a cloud Oz agent with a credit-consumption confirmation dialog; polls to terminal state unless `wait: false` is passed.
  - `oz_get_run` (`#ozGetRun`) — fetches status/output of a run by id (read-only).
  - `oz_list_runs` (`#ozListRuns`) — lists recent runs with `all` / `active` / `completed` / raw `OzRunStatus` filters and an optional `limit`.
- Each tool declares a strict JSON `inputSchema`, `modelDescription`, `userDescription`, `tags`, `canBeReferencedInPrompt: true` and `toolReferenceName` under `contributes.languageModelTools` in `package.json`.
- Graceful fallback in `activate()` when running on a VS Code build that does not expose `vscode.lm.registerTool`: the `@oz` Chat Participant keeps working, only the LM tools are skipped.
- 39 new unit tests under `test/tools/` covering each tool's `prepareInvocation`, happy paths, missing-input validation, CLI-unavailable fallback, error hints (`NOT_FOUND`, `NOT_AUTHENTICATED`, `TIMEOUT`), polling and filter semantics.
#### UI Surfaces (originally v0.4)
- Dedicated **Activity Bar view** `ozBridge.runsView` with five categories (`ActiveRuns`, `History`, `Schedules`, `Environments`, `MCP Servers`). Each category renders live data from the Oz CLI via the new `ActiveRunsTracker` (Active Runs / History) or direct CLI calls (Schedules / Environments / MCP).
- **Status Bar indicator** `$(cloud) Warp: N active` (right-aligned, priority 100) that colour-codes the active-run count (default / `warningBackground` for 1–2 / `errorBackground` for 3+) and falls back to `$(cloud-outline) Warp: unavailable` when the tracker fires an error. Clicking focuses the OzBridge sidebar.
- Context-menu commands on tree nodes: `ozBridge.tree.refresh`, `.copyId`, `.openInBrowser` (run nodes → `app.warp.dev/agents/<id>`), `.pauseSchedule`, `.unpauseSchedule`, `.deleteSchedule` (with modal confirmation), plus `.showRun` to pre-fill `@oz /status <runId>` in Copilot chat.
- `contributes.viewsContainers`, `contributes.views`, `contributes.commands`, `contributes.menus` entries in `package.json` wiring the sidebar and its context menus.
- New service `ActiveRunsTracker` (10 s default cadence) with `onDidChange` / `onDidError` events, consumed by both the status bar and the tree provider.
- 32 new unit tests across `test/services/activeRunsTracker.test.ts` and `test/ui/*` covering the tracker lifecycle (start/stop/dispose/idempotency), status bar rendering & colour thresholds, tree categories and every context-menu command.
#### Context & Handoff (v0.5)
- **Prompt-variable expander** (`src/participant/promptExpander.ts`) resolves `#warp.env`, `#warp.profile`, `#warp.model`, `#oz.history` and `#oz.run/<id>` before the prompt is sent to the Oz CLI. Tokens not recognised are passed through unchanged; CLI failures during resolution are inlined as `_error resolving <token>: <msg>_` so the user's intent is never dropped. Each unique token is resolved at most once per expansion.
- Integrated `expandPromptVariables` into the `/run` and `/cloud` command handlers. When at least one token is substituted the chat stream emits `_Expanded N prompt variables_` before the run starts.
- Commands `ozBridge.handoff` (Command Palette) and `ozBridge.tree.handoff` (sidebar context menu on run nodes) open a real Warp terminal via the `warp://action/new_tab?path=…&command=…` URI scheme. POSIX-safe shell quoting for all embedded strings (`"`, `\`, `$`, `` ` ``). Graceful fallback modal with a Copy button when the URL scheme isn't registered on the platform.
- 28 new unit tests: `test/ui/handoff.test.ts` (15) and `test/participant/promptExpander.test.ts` (13) covering URI building, shell quoting, the palette/tree command flows, fallback modal, static token resolution, dynamic history/run tokens, empty-list fallback, output truncation, CLI error handling and token deduplication.
#### Test infrastructure
- `vscode` mock extended with: `lm`, `MarkdownString`, `LanguageModelTextPart`, `LanguageModelToolResult`, `StatusBarAlignment`, `StatusBarItem`, `ThemeColor`, `ThemeIcon`, `TreeItem`, `TreeItemCollapsibleState`, `window.createStatusBarItem`, `window.registerTreeDataProvider`, `window.createTreeView`, `window.showInputBox`, `env.clipboard`, and a functional `commands.executeCommand` that dispatches to registered handlers.
#### Publishing infrastructure
- `docs/PUBLISHING.md` documents the publisher setup (VS Code Marketplace + Open VSX), token management, and manual / CI publishing flows.
- `.github/workflows/publish.yml` publishes the VSIX to both registries on every tag matching `v*.*.*`.
- `scripts/publish.ps1` and `scripts/publish.sh` cover manual publishing on Windows and Unix shells.
### Changed
- `RunCloudTool` normalises an empty `ozBridge.defaultEnvironment` to `undefined` before calling the CLI, so a misconfigured default cannot yield a bogus `--environment ''` argument.
- `.vscodeignore` excludes `scripts/**` from VSIX packaging (publishing helpers are not shipped to end-users).
### Fixed
- Tree view `when`-clauses now use `viewItem =~ /^warp(Run|Schedule|Environment|Mcp)/` so generic commands (copy id, open in browser) only appear on the right node kinds.
### Compatibility
- Requires **VS Code ≥ 1.96.0** (stable Chat Participant API). Language Model Tools additionally require `vscode.lm.registerTool` which ships with VS Code 1.96+; older hosts degrade gracefully to Chat Participant only.
- Runs on macOS, Linux and Windows. Warp handoff requires Warp ≥ 0.2024.x (or a shell fallback via the Copy-command modal).
### Metrics
- 41 test files, **660** unit tests, all green.
- `dist/extension.js` bundled at **≈ 50 KB** (esbuild, minified, `vscode` external).
## [0.2.0] — 2026-04-19

### Added

- **`/history` slash command** — lists completed runs (SUCCEEDED / FAILED) with optional filter (`succeeded`, `failed`, `all`) and run-ID detail lookup
- `bugs.url` and `homepage` fields in `package.json`

### Changed

- **Differentiated `/status` vs `/history`**:
  - `/status` now focuses on **active** runs only (`QUEUED` / `INPROGRESS`) and points to `/history` when none are active
  - `/history` focuses on **completed** runs and accepts a status filter
- `DEFAULT_CONFIG.maxOutputChars` aligned to `15000` to match `package.json` declared default (was `5000` in code only)
- `publisher` updated to `sena-labs` and `repository.url` to `https://github.com/sena-labs/warp-vsc-bridge`
- `dependencies.copilot-chat-toolkit` pinned to the bundled workspace package via `file:./packages/copilot-chat-toolkit`
- `package.json` bumped to `0.2.0`

### Removed

- **DevForge plugin-system infrastructure** (`src/core/`, `test/core/`): `HierarchicalRouter`, `PluginRegistry`, `AggregatedFollowupProvider`, `/plugins` / `/help` / `/config` core handlers and 10 locale catalogs. None of this code was wired into the live `@oz` Chat Participant and it carried dead-code risk for the release.
- **i18n subsystem** (`I18nService`, `MessageCatalog`, `LocaleBundle` and `src/core/locales/`): the extension is now shipped in English only with hard-coded strings, simplifying maintenance. The toolkit (`copilot-chat-toolkit`) no longer exports i18n symbols or `IPlugin`/`PluginContext` plugin types.
- `docs/ARCHITECTURE-DEVFORGE.md`, `docs/SPEC-DEVFORGE.md`, `docs/IMPLEMENTATION-PLAN.md`, `docs/BRIEFING-IMPLEMENT-AGENT.md` — stale design documents no longer relevant to the shipped product.
- Stale VSIX artifacts checked into the working tree (`*.vsix` already in `.gitignore`; release VSIX is now a build artifact, not a commit).

### Fixed

- JSDoc typo `per-commandC` → `per-command` in `OzCliService`
- Stale `decisione Q3 = 5000` comment in `OutputFormatter.truncate()`

### Notes on publishing

- First publish to the VS Code Marketplace requires creating the `sena-labs` publisher (`vsce create-publisher sena-labs`) and an Azure DevOps Personal Access Token with Marketplace “Manage” scope. See [publishing docs](https://code.visualstudio.com/api/working-with-extensions/publishing-extension).

## [0.1.1-unreleased] — superseded by 0.2.0

### Added

- `CONTRIBUTING.md` with development setup, coding standards, and PR guidelines
- `CODE_OF_CONDUCT.md` (Contributor Covenant v2.0)
- `SECURITY.md` with vulnerability reporting policy and security practices
- GitHub Issue Templates (Bug Report, Feature Request)
- Pull Request template with checklist
- `CODEOWNERS` and `FUNDING.yml` for repository governance
- Comprehensive JSDoc on all exported functions, classes, and interfaces
- Shared `skillDetector.ts` module used by both `/run` and `/cloud` commands

### Changed

- Refactored skill detection logic from inline duplicated code to shared `detectSkill()` utility
- `OutputFormatter` refactored to lazy-load config via `IConfigManager` instead of snapshot
- Logger now writes to both `OutputChannel` and developer console for all log levels
- Logger buffers pre-`initLogger()` messages and flushes them on initialization
- `.vscodeignore` updated to exclude `.github/**`, `test/**`, and `vitest.config.ts` from VSIX

### Fixed

- `OzCliService.exec()` double-reject race condition — added `settled` flag guard
- `/cloud` command now performs skill detection (was missing, unlike `/run`)
- Test helpers use `as unknown as IOzCliService` instead of `as any` for type safety
- `parseOrThrow()` error messages now include first 200 chars of raw output for debugging

## [0.1.0] — 2026-02-25

### Added

- **Chat Participant**: `@oz` Chat Participant for VS Code Copilot Chat, fully registered via the stable `vscode.chat` API
- **Slash Commands**:
  - `/run` — execute a local Warp Oz agent in the current workspace with IDE context injection
  - `/cloud` — start a cloud agent run with interactive credit confirmation and async polling
  - `/status` — display run list or single run detail by ID
  - `/schedule` — manage Warp cron jobs (create, list, pause, unpause, delete) with regex validation
  - `/models` — list available AI models in the Oz platform
  - `/mcp` — list configured MCP servers
  - `/config` — show active OzBridge configuration, Oz CLI status, profiles, environments, and integrations
  - `/init` — scaffold `.agents/skills/<skill>/SKILL.md` (7 files) and `.warp/rules/PROJECT.md`
- **Oz CLI Integration**: `OzCliService` wraps `child_process.spawn` with `--output-format json`, per-command timeout, VS Code `CancellationToken` support, and input sanitization (`sanitizeId()`)
- **Context Injection**: `ContextCollector` gathers workspace path, active file, selection (capped at 2000 chars), and diagnostics; formats as `[CONTEXT]...[/CONTEXT]` block
- **Agent Skill Detection**: Automatic skill mapping from prompt keywords to 7 agent skills via `AGENT_SKILL_MAP`
- **Cloud Polling**: `RunPoller` implements exponential backoff (5s → 30s, ×1.5 factor) with 30-minute timeout and `AbortController` integration
- **JSON Parsing**: 5-level robust parser (`parse<T>`, `parseOrThrow<T>`) handles plain text, direct JSON, multi-line JSON blocks, and single-line JSON extraction
- **Output Formatting**: `OutputFormatter` renders Markdown with truncation (configurable `maxOutputChars`), action buttons, and error-specific guidance (install, login, syntax)
- **Configuration**: `ConfigManager` wraps `vscode.workspace.getConfiguration('ozBridge')` with in-memory cache, `onConfigChanged` event, and 8 configurable settings
- **Contextual Follow-ups**: `FollowupProvider` suggests relevant next commands based on the command just executed
- **Logging**: Centralized `logger.ts` with `initLogger()`, `logInfo()`, `logWarn()`, `logError()` — all write to `OutputChannel` and developer console
- **Test Suite**: 256 tests across 17 files (1.5:1 test-to-code ratio), using Vitest with interface-based mocks
- **CI/CD**: GitHub Actions workflow with Node.js 18/20/22 matrix — type-check, test, and build on every push/PR
- **Build**: esbuild CJS bundle with tree-shaking, external `vscode`, minified output in `dist/extension.js`

## [0.0.2] — 2026-02-20

### Added

- Cloud-run polling implementation (`RunPoller`) with exponential backoff
- Agent skill auto-detection from prompt keywords (`AGENT_SKILL_MAP`)
- `/cloud` slash command with credit warning confirmation dialog
- `/schedule` command with 5 sub-commands and cron expression validation
- `ContextCollector` with selection + diagnostics gathering

### Fixed

- JSON parser now handles multi-line JSON blocks spanning multiple lines
- `OzCliService.exec()` properly rejects on spawn error events

## [0.0.1] — 2026-02-15

### Added

- Initial project scaffolding with TypeScript strict mode and esbuild
- `@oz` Chat Participant registration via `vscode.chat` API
- `/run` slash command for local agent execution
- `/status`, `/models`, `/mcp`, `/config` read-only commands
- `OzCliService` wrapping `child_process.spawn` with JSON output parsing
- 5-level robust JSON parser (`parse<T>`, `parseOrThrow<T>`)
- `OutputFormatter` with Markdown rendering and truncation
- `ConfigManager` with caching and `onConfigChanged` event
- Vitest test suite with vscode module mock
