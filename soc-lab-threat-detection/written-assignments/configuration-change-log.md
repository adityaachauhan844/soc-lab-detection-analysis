# Configuration Change Log

| No. | Change made | Reason | Implementation | How verified |
|---|---|---|---|---|
| 1 | UFW firewall | Reduce network exposure | Removed TCP 80 allow rule; set default deny incoming, allow outgoing; enabled logging and firewall | ufw status verbose; HTTPS HTTP 200; inbound test skipped |
| 2 | Disabled unnecessary services | Reduce attack surface | systemctl disable --now ModemManager.service docker.service docker.socket | is-active and is-enabled returned inactive and disabled |
| 3 | Package upgrade | Patch outdated software | apt update; apt full-upgrade | User reports completion; post-upgrade checks pending |
| 4 | Sudo authentication timeout | Prevent reuse of cached authentication | visudo drop-in with timestamp_timeout=0; root ownership and mode 0440 | visudo -c parsed OK; successive password prompts |
| 5 | Private default permissions | Restrict access to newly created files | Backed up .zshrc; added umask 077 | New files 600 and directories 700 compared with 664 and 775 |
| 6 | Recovery snapshot | Provide recovery point | VirtualBox snapshot Kali snapshot | Screenshot dated 11 December 2026; restoration not tested |

