# vless-panel

Encrypted VLESS panel installer, for easy pull on another day.

## Files

- `VLESS4.0_2_5v1f.sh.enc` - the installer, encrypted with Filecrypt
- `filecrypt.sh` - the Filecrypt tool, from kennn05/filecrypt

## Decrypt

Use Filecrypt:

```
bash filecrypt.sh
```

Choose `[2] Decrypt a file`, enter `VLESS4.0_2_5v1f.sh.enc`, then enter the Filecrypt password.

Or with OpenSSL directly, using the same method Filecrypt uses:

```
openssl enc -aes-256-cbc -d -salt -in VLESS4.0_2_5v1f.sh.enc -out VLESS4.0_2_5v1f.sh
```

Do not add `-pbkdf2` when decrypting, Filecrypt does not use it, and adding it will fail to decrypt this file.

The decrypted file is the original installer. The password is not stored in this repo.
