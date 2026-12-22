# VLESS Panel

Encrypted single-file installer for the VLESS panel. Public repo, contents
encrypted with FileCrypt (https://github.com/kennn05/filecrypt) —
OpenSSL AES-256-CBC, salted.

## Current build (2026-12-22)

`vless-4.1.sh.enc` — decrypts to `vless-4.1.sh`, one self-contained
installer that installs everything at once on a fresh Ubuntu/Debian VPS:
Xray, HAProxy, panel helpers (`menu`, `vless-limit-check`,
`vless-usage-reset`, `vless-stats`, `vless-ips`, `vless-limit`,
`vless-limit-devices`), configs and cron entries.

Manager v4.1: boxed main page, WS-only (HTTPUpgrade removed), stealth
mode, expiry auto-delete, extend-only-before-expiry, monthly usage reset.
HAProxy ports 80, 2052, 2082, 2086, 2095 -> Xray 127.0.0.1:10000 (WS `/ws`).

Sanitized before encryption: no users, no real UUIDs, no usage data, no
passwords/keys/certs. Real domain/IP replaced with example placeholders.
Existing `users.json` on the target is never overwritten.

## Install

Decrypt with FileCrypt: run `filecrypt.sh`, choose decrypt (option 2),
enter the `.enc` filename, enter the password. Do not add `-pbkdf2`.

Or directly:

```
openssl enc -aes-256-cbc -d -salt -in vless-4.1.sh.enc -out vless-4.1.sh
chmod +x vless-4.1.sh
sudo ./vless-4.1.sh your.domain.com
```

Then run `menu` and add your first account.
Preview without writing anything: `./vless-4.1.sh --dry-run your.domain.com`

## Older build

`VLESS4.0_2_5v1f.sh.enc` — original encrypted installer (2026-10-31),
kept for history.

Password is not in this repo. Keep it safe — there is no recovery.
