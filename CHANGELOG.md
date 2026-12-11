# Changelog

## Unreleased

## 0.1.9 — 2026-12-11

### Changed

- **The catalogue now comes from the CCI 01-90-03 Command Reference** (MK-90RD7009-78): 192 commands (up from 178), 250 syntax forms and 622 examples. 97% of the manual's examples validate; the rest are typos in the manual.
  - New commands: `add`/`modify`/`delete`/`get local_copy_pair` (ShadowImage), `add`/`modify`/`delete`/`get remote_copy_pair` (TrueCopy, Universal Replicator, global-active device), `get`/`modify exctg`, `modify ctg`, `get pav_ldev`, `get`/`modify mainframe_system_function`.
  - New options, among them: `add ldev -virtual_ldev_id`, `add dp_pool -ldev_range`, `get ldev -ldev_range` and `-virtual_type`, `modify ldev -access_attribute`, `-alias_ldev_id`/`-alias_cnt` (PAV) and `-virtual_info`, `delete ldev -virtual_info`, `get snapshot -vclone`, `modify clpr -side_file_threshold`, `modify path -path_delay_block_mode`/`-path_delay_block_threshold`, `modify rcu -path_blocked_watch_sim`, `modify remote_replica_opt -pprc_opt`/`-scp_time`/`-service_sim`, and `-data_digest`/`-header_digest` on `add external_iscsi_name` and `add rcu_iscsi_port`.
- **Model limits:** new model **VSP One Block 85** (`vsp-one-b85`, alias `B85`): serials 900001 to 999999, LDEVs 0 to 65279, pools 0 to 127, LUNs 0 to 4095, ports CL1-A to CLG-R. **VSP 5000 series** ports now run to column G on every letter A to R (except I and O), as 01-90-03 states.
- Example questions for the new commands, so search finds them (for example "create a ShadowImage pair", "resync a Universal Replicator pair"). Search thresholds raised to match the better scores.

### Fixed

- **Dependencies:** updated the MCP SDK's transitive dependencies `hono`, `@hono/node-server` and `cross-spawn` (in the server and the plugin lockfiles) past newly published advisories. None is reachable from raidcom-mcp's own code: it doesn't use Hono's routing or middleware, or spawn processes.
- **Docker image:** the runtime stage runs `apk upgrade`, so Alpine security fixes released after the base image (OpenSSL, BusyBox) are included.
- Generator: typos in the manual's syntax lines are corrected before parsing (`modify ldev` was missing a `|` between `-ese` and `-access_attribute`; `modify spm_ldev` wrote `{y/n}`), examples whose option values wrap onto the next line are joined, "Supported storage system:" (singular) is recognised, and `-IH`/`-IM` from a table in `add copy_grp` are no longer taken for options.

## 0.1.8 — 2026-10-28

### Fixed

- **Scripts reset the asynchronous error status before each batch** (#28). The array keeps only the first error of a login session until `raidcom reset command_status` clears it, so `raidcom get command_status` could report an earlier failure and hide the error codes of a new one. Every batch of asynchronous commands now starts with `raidcom reset command_status`, and the notes for single commands say to run it.
- **Scripts now wait for asynchronous commands before every later step.** Before, a step only waited when its own command was synchronous, so `add ldev` followed by `add lun` (both asynchronous) ran without a `raidcom get command_status` in between, and `add lun` could fail on an LDEV still being created. The same applied to `add ldev` followed by `initialize ldev` in the mainframe pool recipe.

## 0.1.7 — 2026-10-28

### Changed

- **Every tool has a title, and `destructiveHint: false` alongside `readOnlyHint: true`**, as the Anthropic MCP directory requires of all applicable annotations.

## 0.1.6 — 2026-10-28

### Added

- **An endpoint for the mcprush marketplace gateway.** With `MCPRUSH_TOKEN` set, `/mcprush` (or `RAIDCOM_HTTP_MCPRUSH_PATH`) answers only requests carrying that token in the `x-mcprush-token` header, and answers others with 401 and "This endpoint answers mcprush only." It is exempt from the bearer token and the per-client limits, as all its traffic comes from mcprush. `/mcp` is unchanged.

## 0.1.5 — 2026-10-28

### Added

- **Startup diagnostics.** The server warns about any `RAIDCOM_` variable it doesn't recognise, quoting its name so stray spaces show and suggesting the closest real setting; such a variable used to be ignored without a word. Over HTTP it also logs one line describing how it finds the client address, the rate limit, allowed hosts, TLS and the debug setting. Neither ever includes a value or the token.

### Changed

- **`RAIDCOM_HTTP_DEBUG_CLIENT` is on by default**: `/healthz` shows the forwarding headers of the caller's own request, which is what's needed to choose the proxy settings. Set it to `false` to turn it off.

## 0.1.4 — 2026-10-28

### Fixed

- **Settings with a stray space or line break were silently ignored.** `RAIDCOM_HTTP_DEBUG_CLIENT="true "` (easy to enter in a hosting dashboard's multi-line value box) counted as off. Every `RAIDCOM_` value is now trimmed, true/false settings accept any case, and any other value for them stops the server with a message naming the setting.

## 0.1.3 — 2026-10-28

### Added

- **`RAIDCOM_HTTP_CLIENT_IP_HEADER`** reads the client's address from a header a trusted proxy sets, such as `cf-connecting-ip` behind Cloudflare. On Render, which sits behind Cloudflare, counting `X-Forwarded-For` entries gave a Cloudflare address, so every user shared the rate limit and the in-progress cap of their Cloudflare edge.
- **`RAIDCOM_HTTP_DEBUG_CLIENT=true`** makes `/healthz` show the forwarding headers it received, to choose the proxy settings.

## 0.1.2 — 2026-10-27

0.1.0 and 0.1.1 were withdrawn from npm and can't be published again there; this is the first version on npm since. 0.1.1's GitHub release and Docker image stay available.

### Security

- **Script text could carry shell commands through two global options.** `global.pair_type` was written into scripts without a check (`"pair_type": "$(id)"` produced `run raidcom lock resource -I$(id)0`), and `global.instance` was only checked when a step produced at least one command (`"instance": "0;id"` produced `export HORCMINST=0;id`). All global options are now checked once, before anything is written: `pair_type` must be H, M, TC or SI, `instance` and `unit` whole numbers from 0 to 9999, and unknown global options are refused.
- **A value starting with `#` was written unquoted,** so the shell treated the rest of the line as a comment and dropped options after it, including `-checkmode precheck`. Values containing `#` are now always quoted.
- **Values that start with `-` and a letter are refused,** so a value such as `"CL1-A-0 -IH9"` can't add options of its own.
- **LDEV IDs that aren't numbers** (`abc`, `1e+308`) are now errors rather than warnings.

### Fixed

- **A request could stop or slow the HTTP server.** A range with numbers above 2^53 made range expansion loop until the process ran out of memory; very long command names took seconds of CPU; large `foreach` and `zip` lists were expanded before the 500-command limit was checked. Ranges now only use exact numbers, lists stop at the limit while they are expanded, and names longer than 64 characters are refused before any matching.
- **Slow clients could take every HTTP slot.** Clients now have 10 seconds to send headers and 15 to send the whole request, and one address may have at most 8 requests in progress.
- **Behind a trusted proxy, the rate limit used the client-supplied X-Forwarded-For entry.** `RAIDCOM_HTTP_TRUST_PROXY` now takes the number of proxies in front of the server (`true` still means one), and the client address is the entry that many places from the right, as Express does it. With proxies configured, `/healthz` shows the address the server takes as the caller's, to check the number. The limiter remembers at most 10,000 addresses.
- **Empty `foreach` or `zip` lists, or a script with no commands,** are errors instead of an empty script reported as success.
- **`raidcom_check_command`:** the two words after `-login` are always dropped, even when the password starts with `-`; a bare `-I` and a repeated option are reported.
- **Names such as `constructor` or `__proto__`** in queries, recipe IDs, parameters and option names no longer crash a tool or slip past checks.
- **`create-dp-pool`:** giving only one of the two thresholds is an error instead of being ignored.
- **Search confidence:** a tie between the top results is now rated low, and the search evaluation checks that high-confidence results are right at least 85% of the time.
- **Release pipeline:**
  - the MCP Registry rejected `server.json` (description over 100 characters);
  - the plugin bump never started after automatic releases; Release now starts it once npm has the version;
  - plugin releases no longer become the repository's "latest" release;
  - the CHANGELOG heading checks match the exact version;
  - rebuilding an older release no longer moves the Docker `latest` tag back;
  - the Windows test uses the smoke test from the tag;
  - the Windows package tests run again (the job was missing from 0.1.1's Release workflow);
  - the plugin's lockfile is audited and watched by Dependabot.

## 0.1.1 — 2026-10-26

### Added

- **More release packages.** Every release now also has a Claude Desktop extension (`.mcpb`), standalone packages for macOS, Linux and Windows (x64 and arm64) with a Node.js runtime bundled, and a zip of the `raidcom-command-builder` skill, besides the npm package and the Docker image. `SHA256SUMS` covers them all. The Windows packages are tested on Windows x64 and arm64 machines. CI builds the Desktop extension, the skill zip and the Linux x64 standalone package on every pull request and smoke-tests them. INSTALL.md has a section for each.
- **Claude Code plugin `raidcom-community`** (`plugin/`, listed by `.claude-plugin/marketplace.json`; see README.plugin.md). It installs the server from a pinned npm version and adds the `raidcom-command-builder` skill. It needs no settings. The Plugin release workflow opens a pull request that moves the plugin to each new server release (including the lockfile), and tags `plugin-v<version>` and creates a GitHub release with the plugin zip when that pull request is merged.
- **Security scanning in CI.** CodeQL (security-extended queries) runs on every pull request, push to `main` and weekly. Dependency review fails a pull request that adds a vulnerable dependency. A Security audit workflow runs `npm audit` on the runtime dependencies and a Trivy scan of the Docker image on pull requests that touch dependencies or the Dockerfile, and weekly.
- **Recipe `create-mainframe-pool`:** creates a mainframe parity group (always `-emulation 3390-V`, not a parameter), assigns an SSID, creates and quick-formats 3390 LDEVs and makes them a DP pool, with `HORCC_DRIVEOPERATION=1` exported at the top of the script. Recipes can now export environment variables (`env`).
- **CU:LDEV notation** (`dd:0f`) is accepted for LDEV IDs and range-checked, and ranges such as `dd:00-dd:0f` expand in recipes and scripts.
- `add parity_grp` accepts `-emulation`, which the manual's syntax line leaves out but mainframe-capable systems use. The generator records it as an addition.
- **The Release workflow also pushes the image to Docker Hub** (`subramaniamv/raidcom-mcp`) when the `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` repository secrets are set; otherwise it pushes to ghcr.io only.
- **Build, CI and release pipeline.** CI now also builds the npm package and installs it into an empty folder to check it starts over stdio and HTTP (`npm run package`, `npm run smoke`). Merging a pull request that bumps `version` in `package.json` tags the commit (the Tag release workflow, which requires a matching `CHANGELOG.md` section) and starts the Release workflow: it re-runs the tests, attaches the package and `SHA256SUMS` to a GitHub release, publishes to npm with provenance, lists the version in the MCP Registry and pushes a multi-arch image to ghcr.io.

## 0.1.0

First version.

- Eight read-only MCP tools: `raidcom_list_commands`, `raidcom_describe_command`, `raidcom_build_command`, `raidcom_check_command`, `raidcom_build_script`, `raidcom_list_recipes`, `raidcom_build_recipe`, `raidcom_model_limits`.
- A catalogue of 178 commands (218 syntax forms, 562 examples) generated from the Command Reference, with per-model limits for VSP One Block 24/26/28, VSP 5000 series and VSP E series.
- Thirteen recipes: FC, iSCSI and NVMe/TCP provisioning, DP pools, extending and deleting volumes, command devices, zero-page reclaim, inventory, copy groups.
- Stdio and stateless Streamable HTTP transports (bearer token, TLS or proxy, host and origin checks, rate limit).
- Build-only by design: no tool connects to a storage system or runs a command.
