# NTTF License Status (Read-Only Allowlist)

Edit `status.json` to approve, bind, expire, or revoke POC and Test tokens.
Never store source code, passwords, or plaintext tokens in this repository.

Example `status.json`:
```json
{
  "revoked_token_ids": ["POC-1"],
  "bound_machines": {
    "POC-2": "ABCD-1234-EF56"
  },
  "expires_overrides": {
    "POC-2": "2026-12-25T17:00:00Z"
  }
}
```
