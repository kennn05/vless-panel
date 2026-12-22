# VLESS Panel

Encrypted backup of the VLESS panel. Public repo, contents encrypted with FileCrypt
(https://github.com/kennn05/filecrypt) — OpenSSL AES-256-CBC, salted.

## Current build (2026-12-22)

`vless-panel-current-20261222.tar.enc` — snapshot pulled read-only from the live
Linode VPS on 2026-12-22. Manager v4.1: boxed main page, WS-only (HTTPUpgrade
removed), stealth mode, expiry auto-delete, extend-only-before-expiry,
monthly usage reset.

Inside the tar: `vless-panel-current/` with `bin/` (menu, vless-limit-check,
vless-usage-reset, vless-stats, vless-ips, vless-limit, vless-limit-devices),
`config/` (haproxy.cfg, xray-config.example.json, crontab-vless.txt) and README.txt.

Sanitized before encryption: no users.json, no real UUIDs, no usage data, no
passwords/keys/certs. Real domain/IP replaced with example placeholders.
Runtime state (/etc/vless-manager/) is not included.

## Older build

`VLESS4.0_2_5v1f.sh.enc` — original encrypted installer (2026-10-31), kept for history.

## Decrypt

With FileCrypt: run `filecrypt.sh`, choose decrypt (option 2), enter the `.enc`
filename, enter the password. Do not add `-pbkdf2`.

Or directly:

```
openssl enc -aes-256-cbc -d -salt -in vless-panel-current-20261222.tar.enc -out vless-panel-current.tar
tar -xf vless-panel-current.tar
```

Password is not in this repo. Keep it safe — there is no recovery.
