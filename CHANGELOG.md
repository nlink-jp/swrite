# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.5.2] - 2026-12-31

### Changed

- `make vuln` — and so `make package` — scans every platform in `PLATFORMS`,
  with the environment `build-all` builds each with. It scanned the host's
  build alone, so an advisory in a Linux- or Windows-only package could not
  stop a release.

### Fixed

- Release archives no longer contain the absolute paths of the machine that built
  them (`go build -trimpath`), and `make verify-release` refuses an
  archive that does.
- Linux archives record `root:root` as the owner of every file. They named the
  account that built them.
- Built with Go 1.27.5, which `go.mod` now requires (it was 1.27.4). The
  published binaries were built with Go 1.27.4, whose standard library has
  GO-2026-7038, GO-2026-7049, GO-2026-7051 and GO-2026-7052.

## [0.5.1] - 2026-11-14

### Security

- **Rebuilt with Go 1.27.4, which `go.mod` now requires** (it was `go 1.23.0`).
  No code of the tool changed. v0.5.0 was built with Go 1.27.1; `govulncheck
  -mode binary` finds 10 standard-library advisories in its darwin-arm64
  binary, in `crypto/tls`, `crypto/x509`, `net/http` and `net/textproto`:
  GO-2026-6603, GO-2026-6605, GO-2026-6607, GO-2026-6608, GO-2026-6610,
  GO-2026-6611, GO-2026-6613, GO-2026-6617, GO-2026-6809, GO-2026-6859. All are
  fixed by Go 1.27.4. Binary mode shows that an affected function is linked
  into the binary, not that the tool calls it; each advisory is described at
  `https://pkg.go.dev/vuln/<ID>`.
- `golang.org/x/sys` is updated from v0.35.0 to v0.49.0 for GO-2026-5024, an
  integer overflow in `golang.org/x/sys/windows` (fixed in v0.44.0). It can
  concern only the Windows build.

### Changed

- `make package` runs `govulncheck ./...` first (`make vuln`) and stops on a
  finding, so a release cannot be built past one.

## [0.5.0] - 2026-09-23

### Added

- **`--version` flag and `version` subcommand.** Both print
  `swrite version <version>` and read no config file. swrite answered neither:
  the build injected its version into a variable nothing read, so the Homebrew
  formula's `brew test` (`swrite --version`) failed, and `make verify-release`
  would have refused the next release.

### Fixed

- **`make verify-release` now fails closed.** Its last block chained unzip, the
  packaged binary's `--version` and `spctl` with `&&` and ended the whole chain
  in `|| true`, so a zip that did not unpack or a binary that did not run exited
  0 and the upload proceeded. Each step is now judged on its own, the packaged
  binary's `--version` must contain the tag being released, and only the
  informational `spctl` line may be ignored. Matches the org template
  (CONVENTIONS.md §Code Signing → Verifying a release).
- **The Linux archives no longer carry macOS file metadata.** macOS `tar` wrote
  each bundled file's extended attributes (`com.apple.provenance`, and a Dropbox
  attribute where the tree is synced) into the `.tar.gz` twice: as AppleDouble
  `._` members, which GNU tar extracts as stray `._<name>` files beside the real
  ones, and as `LIBARCHIVE.xattr.*` / `SCHILY.xattr.*` pax headers, which it
  reports as unknown keywords. `make package` now archives with
  `COPYFILE_DISABLE=1 tar --no-xattrs`; each setting stops one of the two.
  Archives already published still carry them; the files themselves are
  unaffected.

### Internal

- `make verify-release` also judges each Linux archive: no AppleDouble or other
  macOS metadata members — listed with `--options 'tar:!mac-ext'`, because a
  plain macOS listing folds `._` members away — no extended attributes as pax
  headers, and exactly the canonical binary, `README.md` and `LICENSE`, compared
  in the C locale.
- The Linux-archive check in `make verify-release` reads each archive's pax
  headers with Python's `tarfile` instead of grepping the decompressed stream,
  which also matched file text that names the keywords (a bundled CHANGELOG,
  for one).

## [0.4.0] - 2026-07-12

### Added

- **`LICENSE` file (MIT).** The repository previously had no license file;
  it is now MIT-licensed and the license is bundled in every release archive.

### Removed

- **darwin/amd64 (Intel) pre-built binary.** macOS releases now ship
  **arm64 only**, per the org-wide policy (darwin is Apple-Silicon only; no
  universal binaries). Intel Mac users can build from source.

### Changed

- **Linux release archives are now `.tar.gz`** (darwin/windows remain `.zip`),
  per `nlink-jp/.github` CONVENTIONS.md §Release Archive Standard. Archives
  now bundle `README.md` + `LICENSE` alongside the canonical binary.
- **darwin code-signature identifier** is now the canonical `swrite`
  (was `swrite-darwin-arm64`), set via `codesign -i` so it stays stable after
  the archived binary is renamed to its canonical name.
- **Dropped the `-s -w` linker strip flags**, aligning `LDFLAGS` with the
  org-standard form; also avoids a false-positive antivirus quarantine of
  the stripped Windows binary during cross-build.

No change to the binary's behaviour — a packaging / build-config release.

## [0.3.4] - 2026-05-22

### Changed

- **Darwin releases are now Developer ID signed and Apple-notarized.**
  `swrite-v0.3.4-darwin-{amd64,arm64}.zip` carry full Apple Developer
  ID Application signatures and notarization tickets from Apple. End
  users on macOS no longer need to bypass Gatekeeper with right-click
  → Open or `xattr -d com.apple.quarantine` on first launch; local
  users who place `swrite` under Dropbox-synced (or any other
  FileProvider-managed) paths are no longer killed by macOS's
  ad-hoc + provenance distrust policy. Pipeline:
  `scripts/codesign-darwin.sh` + `scripts/notarize-darwin.sh`, driven
  by `make package`. Adopts the org-wide convention in
  `nlink-jp/.github` CONVENTIONS.md §Code Signing.
- **Release zips now include README.md** alongside the binary,
  aligning with the chatops-series CLAUDE.md release convention.

No behaviour change to the binary itself — feature-wise this is
identical to v0.3.3.

## [0.3.3] - 2026-03-31

### Fixed
- PostResult JSON parse failure now logs warning instead of silently swallowing error
- Test mock servers return ts/channel in responses for realistic testing

### Added
- Tests for ts stdout output after post
- Tests for upload --thread (thread_ts in API payload)

## [0.3.2] - 2026-03-31

### Added
- `upload --thread` flag for posting files as thread replies
- `PostFileOptions.ThreadTS` passes `thread_ts` to `files.completeUploadExternal`

## [0.3.1] - 2026-03-31

### Added
- `post` now outputs message timestamp (ts) to stdout for pipeline use
- Enables thread replies and file attachments to the posted message
- Human-readable confirmation on stderr (suppressible with `--quiet`)

## [0.3.0] - 2026-03-29

### Added

- **`--format payload`** — New message format that accepts a full Slack message JSON with `text`, `blocks`, and/or `attachments` fields. Enables colored sidebar panels via Slack attachments.
- **`--no-unfurl`** — Disable Slack link previews (`unfurl_links=false`, `unfurl_media=false`). Useful when posting messages with many URLs.
- **`unfurl_links` / `unfurl_media` in payload format** — When using `--format payload`, these fields are read from the JSON input and passed through to the Slack API.

## [0.2.0] - 2026-03-29

### Added

- **Channel list cache** — Channel name-to-ID resolution now caches `conversations.list` results on disk (TTL: 1 hour), avoiding repeated API calls on every invocation.
  - CLI mode: cache stored at `~/.config/swrite/cache/<profile>/channels.json`.
  - Server mode: cache enabled when `SWRITE_CACHE_DIR` is set (recommended for containers that run swrite repeatedly).
- **`swrite cache clear`** — Delete the cached channel data for the active profile.
- **Slack Setup Guide** — `docs/SLACK_SETUP.md` and `docs/SLACK_SETUP.ja.md` with step-by-step instructions for creating a Slack App.

## [0.1.0] - 2026-03-29

### Added

- **`swrite post`**: Post text or Block Kit messages to a Slack channel or DM.
  - Reads content from argument, `--from-file`, or stdin.
  - `--format blocks`: accepts a JSON array or `{"blocks":[...]}` wrapper.
  - `--stream`: batch-posts stdin lines every 3 seconds (for `tail -f` pipelines).
  - `--tee`: echoes stdin to stdout before posting.
  - `--channel` / `--user`: override destination per invocation.
  - `--username` / `--icon-emoji`: override bot display name and icon.
  - Auto-joins channel on `not_in_channel` error and retries.
- **`swrite upload`**: Upload a file to a Slack channel or DM.
  - Reads from a file path or stdin (`--file -`).
  - `--comment`: attach an initial comment.
  - `--filename`: override the filename shown in Slack.
  - Uses the Slack external upload API (3-step flow).
  - Auto-joins channel on `not_in_channel` error and retries.
- **`swrite config init`**: Create `~/.config/swrite/config.json` with a default profile.
- **`swrite profile add/list/use/set/remove`**: Manage named profiles (token, channel, username).
- **Server mode**: Set `SWRITE_MODE=server` to bypass config file and read `SWRITE_TOKEN`,
  `SWRITE_CHANNEL`, and `SWRITE_USERNAME` from environment variables.
  Designed for bot deployments (Docker, Kubernetes, slack-router).
- Profile config: `~/.config/swrite/config.json`, schema compatible with stail.
