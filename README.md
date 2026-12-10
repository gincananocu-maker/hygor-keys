# Hygor Spoofer - license keys

Public key list consumed by the spoofer at launch.

It contains **SHA-256 digests only**, never a usable key. Format:

```
<sha256-of-key> | exp=never | hwid=* | note=joao
```

| field | meaning |
|---|---|
| `exp` | `never`, `2027-01-31`, `2027-01-31 14:30`, or unix seconds |
| `hwid` | `*` for any machine, or the Windows SID the key is bound to |
| `note` | free text, shown in the app after login |

Revoking a key means deleting its row and committing.
