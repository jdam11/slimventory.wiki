# Field Encryption

SLIM encrypts sensitive field values at rest using Fernet symmetric encryption from the `cryptography` library.

## What gets encrypted

| Data | Encryption |
|------|------------|
| User passwords | Argon2 hash (irreversible) |
| Proxmox credentials (tokens, passwords) | Fernet symmetric |
| App/role/status field values marked as secret | Fernet symmetric |
| Other inventory data | Plaintext |

## Encryption key

By default, the encryption key is derived from `SECRET_KEY`. For production, set a dedicated `PROXMOX_ENCRYPTION_KEY`:

```bash
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
```

Add the generated key to your `.env`:

```env
PROXMOX_ENCRYPTION_KEY=<your-fernet-key>
```

## How it works

- Fields marked with `is_secret=true` are automatically encrypted before storage
- Values are decrypted on read when returned through the API
- The Ansible inventory endpoint returns decrypted values so Ansible can use them directly
- Fernet encryption is symmetric — the same key encrypts and decrypts

## Key rotation

Changing the encryption key will make previously encrypted values unreadable. If you need to rotate keys:

1. Decrypt all values with the old key
2. Update the key in `.env`
3. Re-encrypt all values with the new key
