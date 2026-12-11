# Kali Linux System Hardening

## Baseline
Kali Rolling 2025.4; UFW inactive; ModemManager and Docker running; regular user (UID 1000); Zsh umask 002.

## Improvements and validation
| Control | Change | Evidence / observed result |
|---|---|---|
| Firewall | Removed TCP 80 allow rule; default deny incoming, allow outgoing; logging enabled; UFW enabled | Active; HTTPS HTTP 200; inbound test skipped |
| Services | Disabled ModemManager, docker.service and docker.socket | Inactive and disabled |
| Updates | apt update and full-upgrade | Upgrade cancelled due to prolonged downloads; package integrity unverified |
| Sudo | Defaults timestamp_timeout=0 in /etc/sudoers.d/99-hardening; root ownership and mode 0440 | visudo parsed OK; successive sudo commands prompted |
| Permissions | umask 077 in user's .zshrc | New file 600 vs 664; directory 700 vs 775 |

## Recovery
VirtualBox snapshot named Kali snapshot, dated 11 December 2026, 1:14 AM, verified in screenshot. Timing relative to all changes not independently established. Restoration not performed. Snapshot is not an independent backup.

## Evidence
See [screenshots](screenshots/). Do not publish password hashes or credentials.
