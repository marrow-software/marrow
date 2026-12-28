# Marrow: key and record formats

Status: Draft, not yet reviewed

## 1. Inventory

| Item | Origin | Locked By | Stored |
| --- | --- | --- | --- |
| Passphrase | User | Not Stored | Nowhere |
| Passphrase salt | Random at signup | Not secret | Server |
| Sign-in value | Derived from Passphrase | Hashed by Server | Server (hash only) |
| Session token | Random, made by server at sign-in | Hashed by Server | Device (HttpOnly cookie); Server (hash only) |
| Device key | Random per Trusted Device | Browser (non-extractable) | Trusted Device Only |
| Unlock value | Derived from Passphrase | Not Stored | Device Memory Only |
| Recovery key | Random at signup | Not stored by app | User's printout |
| Recovery sign-in value | Derived from Recovery key | Hashed by Server | Server |
| One-time email code | Random made by the server at request | Not Stored | Server (hashed), short expiry, single use; user's email |
| Master key (server) | Random at signup | Unlock value; Recovery key | Server (two locked copies) |
| Master key (trusted device) | Copy of Master key | Device key | Trusted Device Only |
| Library key | Random per Library | Master key | Server (locked) |
| Page key | Random per Page | Library key | Server (locked) |
| File key | Random per File | Page key | Server (locked) |
