# Security and Privacy Guidance

This repository documents a disposable cloud lab. It must not contain live credentials or sensitive Azure account data.

## Never Commit

- Passwords or password hints
- Private keys or SSH keys
- `.rdp` connection files
- Azure access tokens or exported credentials
- Subscription or tenant identifiers unless explicitly required and approved
- Packet captures containing unrelated or sensitive traffic
- Public IP addresses that remain assigned to active systems
- `.env` files
- Browser session data

## Packet Capture Guidance

Raw `.pcap` and `.pcapng` files can contain more information than expected. This project excludes them through `.gitignore`. Use sanitized screenshots or a deliberately filtered, reviewed sample only when an instructor explicitly requires packet files.

## Reporting a Problem

If sensitive information is committed:

1. Remove the affected file from the current branch.
2. Rotate exposed credentials immediately.
3. Remove the secret from Git history using an approved history-rewrite process.
4. Review GitHub secret-scanning alerts.
5. Confirm the secret is no longer valid before republishing.
