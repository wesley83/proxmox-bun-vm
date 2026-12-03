# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/). Releases before 1.4.0 were not
tagged; their entries are reconstructed from the commit history.

## [Unreleased]

## [1.4.1] - 2026-12-03

### Changed
- Bun is installed from `https://bun.com/install` (the current canonical URL;
  `bun.sh/install` still works). Verified against Bun 1.4.5.
- Documentation reflects Proxmox VE 9.3 as the current release line and PVE 8
  as end of life (mid-2026). PVE 7 remains best effort.
- README no longer relies on emoji.

## [1.4.0] - 2026-12-02

Hardening release based on a code review. Not yet field-tested on a live
Proxmox node; please report issues.

### Fixed
- Ctrl-C / SIGTERM now terminates the script, so rollback always runs
  (previously it resumed after an interrupt).
- Disk import works on directory storage: the imported volume name is read back
  from the VM config instead of being assumed.
- Storage auto-detection only considers active storages that support disk images.
- Bun install is confirmed through the QEMU Guest Agent instead of SSH, so an
  expired initial password or a non-default `--ssh-key` can no longer stall the wait.
- VM IP detection uses the Guest Agent first, then the bridge neighbour table
  matched by MAC.
- The summary no longer reports success when the Bun install failed; it shows
  `Bun install : OK/FAIL/PENDING`.
- Latest-LTS auto-detect ignores in-development Ubuntu series.
- `--memory`, `--cores` and `--disk` no longer break on leading zeros (octal
  parsing); `--user root` is rejected; `--ssh-key` with a missing value gives
  the proper error.

### Security
- The cloud-init snippet stores only a SHA-512 password hash (uses the
  `chpasswd: users:` format).
- The plaintext initial password is shown on the terminal only and never
  written to the log.
- Log and snippet files are mode 600; the snippet is removed if provisioning fails.
- The Ubuntu cloud image is verified against the published `SHA256SUMS` before use.

### Changed
- New required commands: `sha256sum`, `openssl`.
- Removed the unused `DEBUG()` helper.

## [1.3.1] - 2026-06-05

### Fixed
- Start `qemu-guest-agent` via `runcmd` (it does not auto-start on Ubuntu 26.04+).
- Corrected the guest agent query command used for IP detection.

## [1.3.0] - 2026-06-04

### Added
- QEMU Guest Agent support for reliable IP detection.
- IP detection diagnostics in the log file.

### Fixed
- Bun install: `su -` triggered a PAM password change; now uses `sudo -i`.
- Quieter IP detection output.

### Changed
- Dropped PVE 6.4 from the requirements table.

## [1.2.0] - 2026-06-04

### Added
- Production hardening pass.
- Bun install safeguards: `unzip`, `set -o pipefail`, a two-step install, and
  installer errors captured to `/var/log/bun-install-err.log`.
- Username shown in the console login summary.

### Fixed
- SIGPIPE (exit 141) in the password generation pipeline.

### Changed
- Initial password shortened to 8 characters, excluding confusable `l`/`I`.

## [1.1.0] - 2025-12-06

### Added
- Hardened script version with auto-detection of storage, snippet storage,
  bridge and SSH key, plus enhanced troubleshooting logs.

### Fixed
- Snippet storage auto-detection.

## [1.0.0] - 2025-12-06

### Added
- Initial release: cloud-init based Ubuntu VM with Bun, logging, and README.

[Unreleased]: https://github.com/wesley83/proxmox-bun-vm/compare/v1.4.1...HEAD
[1.4.1]: https://github.com/wesley83/proxmox-bun-vm/compare/v1.4.0...v1.4.1
[1.4.0]: https://github.com/wesley83/proxmox-bun-vm/compare/v1.3.1...v1.4.0
