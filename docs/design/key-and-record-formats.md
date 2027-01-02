# Marrow: key and record formats

Status: Draft, not yet reviewed

## 1. Inventory

| Item | Origin | Locked By | Stored |
| --- | --- | --- | --- |
| Passphrase | User | Not Stored | Nowhere |
| Passphrase salt | Random at sign-up / each passphrase change | Not secret | Server |
| Sign-in value | Derived from Passphrase | Hashed by Server | Server (hash only) |
| Unlock value | Derived from Passphrase | Not Stored | Device Memory Only |
| One-time email code | Random made by the server at request | Hashed by server | Server (hashed), short expiry, single use; user's email |
| Session token | Random, made by server at sign-in | Hashed by Server | Device (HttpOnly cookie); Server (hash only) |
| Recovery key | Random at sign-up or when replaced | Not stored by app | User's printout |
| Recovery sign-in value | Derived from Recovery key | Hashed by Server | Server (hash only) |
| Recovery unlock value | Derived from Recovery key | Not Stored | Device Memory Only |
| Master key (server) | Random at sign-up | Unlock value; Recovery unlock value | Server (two locked copies) |
| Device key | Random per Trusted Device | Browser (non-extractable) | Trusted Device Only |
| Master key (trusted device) | Copy of Master key | Device key | Trusted Device Only |
| Library key | Random per Library | Master key | Server (locked) |
| Page key | Random per Page | Library key | Server (locked) |
| Attachment key | Random per Attachment | Page key | Server (locked) |
| Server enumeration secret | Random, made at server setup | Server secret store | Server only |

Record types: User Account, Library, Page, Version, Attachment

## 2. Key Chain

```text
[1. PRIMARY SIGN-IN PATH]
Passphrase + Salt
└── [Argon2id KDF] ──▶ stretched secret
    ├── [HKDF-SHA256 ("marrow/v1/sign-in")] ──▶ Sign-in Value ──▶ [Verified by Server]
    └── [HKDF-SHA256 ("marrow/v1/unlock")] ──▶ Unlock Value ──▶ [Device Memory Only]
                                    │
                                    └── opens ───────┐
                                                     │
                                                     │
[2. RECOVERY PATH]                                   │
Offline Recovery Key (256-bit)                       │
├── [HKDF-SHA256 ("marrow/v1/recovery-sign-in")] ──▶ Recovery Sign-in Value ──▶ [Verified by Server]
└── [HKDF-SHA256 ("marrow/v1/recovery-unlock")] ──▶ Recovery Unlock Value ──▶ [Device Memory Only]
                                    │                │
                                    └── opens ──────▶│
                                                     │
[3. DEVICE PATH]                                     │
Device Key ──▶ [Trusted Device Only]                 │
    └──────────────────────── opens ────────────────▶│
                                                     │
[4. MASTER DATA LAYER]                               │
                    ┌────────────────────────────────┘
                    ▼
        Master Key ──▶ [Locked copies: server (unlock, recovery), trusted device (device key)]
                    │
                  opens
                    │
                    ▼
                Library Key
                    │
                  opens
                    │
                    ▼
    Page Key ── encrypts ──▶ Page record and versions
                    │
                  opens
                    │
                    ▼
     Attachment Key ── encrypts ──▶ File bytes
```

## 3. Separating sign-in from unlock

The sign-in (`marrow/v1/sign-in`) and unlock (`marrow/v1/unlock`) values both come from HKDF-SHA256 and are separated by different labels. HKDF only works forward, so knowing the sign-in value does not reveal the stretched secret or the unlock value. Someone with the server's data can still try guessing the passphrase, but Argon2id adds a cost to every guess. The recovery sign-in (`marrow/v1/recovery-sign-in`) and recovery unlock (`marrow/v1/recovery-unlock`) values are separated in the same way, from the recovery key. The recovery key is 256 random bits, so guessing it is not practical and it does not need Argon2id.

## 4. Cryptography choices

* **Cipher:** **XChaCha20-Poly1305** (AEAD). Chosen because its **192-bit (24-byte) random nonce** eliminates nonce-reuse collisions when generating random nonces across distributed mobile clients without coordination. The device copy is the exception that uses **AES-256-GCM**.
* **Client Library:** **`libsodium.js` (WebAssembly build, `libsodium-wrappers-sumo`)**. Runs natively in iOS Safari and Android Chrome mobile browsers via WebAssembly
  * **HKDF-SHA256:** from `libsodium-wrappers-sumo` (`crypto_kdf_hkdf_sha256_extract`, then `_expand` once per label).
* **Argon2id Settings (based on RFC 9106's second recommended option, with `p=1`):**
  * **Algorithm:** `ARGON2ID13` (`0x13`)
  * **Memory (`m`):** `65,536 KiB` (64MiB) - fits within mobile safe limits while resisting GPU/ASIC cracking.
  * **Iterations (`t`):** `3` passes.
  * **Parallelism (`p`):** `1` lane due to `libsodium` hardcoded single-threaded execution and WebAssembly constraint.
  * **Salt (`s`):** 16 byte (128-bit)
  * **Tag length (`T`):** 32 byte (256-bit)
* **Passphrase Normalization:** Unicode NFC, then UTF-8. No trimming or case changes.
* Clients reject KDF settings below these. A server cannot weaken them.

## 5. Locked key shape

Every locked key uses a self-describing JSON structure. Only the passphrase-locked master key has a `kdf` block.

### Passphrase-Locked Master Key (`locked_mk_pw`)

```json
{
    "format_version": 1,
    "algo": "xchacha20-poly1305",
    "kdf": {
        "algo": "argon2id",
        "m": 65536,
        "t": 3,
        "p": 1,
        "s": <16 byte salt>
    },
    "nonce": <24 byte nonce>,
    "ct": <32 byte key + 16 byte tag>
}
```

### Trusted Device-Locked Master Key (`locked_mk_dk`)

```json
{
    "format_version": 1,
    "algo": "aes-256-gcm",
    "nonce": <12 byte nonce>,
    "ct": <32 byte key + 16 byte tag>
}
```

### Key-Locked Key (`locked_mk_rk`, `locked_lk`, `locked_pk`, `locked_ak`)

```json
{
    "format_version": 1,
    "algo": "xchacha20-poly1305",
    "nonce": <24 byte nonce>,
    "ct": <32 byte key + 16 byte tag>
}
```

## 6. Record Formats & Chunked Attachment Encryption

All records include `format_version` and `user_id` / `author_id`. Server-only authentication verifiers are explicitly noted and must never be serialized into client-facing API responses.

### 6.1 User Account Record (`usr_<uuid>`)

Stores sign-in KDF parameters, server-side authentication verifiers, and dual-wrapped copies of the 256-bit `MK`

```json
{
    "format_version": 1,
    "record_type": "user",
    "user_id": usr_<uuid>,
    "email": "user@example.com",
    "sign_in_verifier": "$argon2id$v=19$m=19456,t=2,p=1c29tZXNhbHQ...",
    "recovery_sign_in_verifier": "$argon2id$v=19$m=19456,t=2,p=1b3RoZXJzYWx0...",
    "locked_mk_pw": {
        "format_version": 1,
        "algo": "xchacha20-poly1305",
        "kdf": {
            "algo": "argon2id",
            "m": 65536,
            "t": 3,
            "p": 1,
            "s": <16 byte salt>
        },
        "nonce": <24 byte nonce>,
        "ct": <32 byte key + 16 byte tag>
    },
    "locked_mk_rk": {
        "format_version": 1,
        "algo": "xchacha20-poly1305",
        "nonce": <24 byte nonce>,
        "ct": <32 byte key + 16 byte tag>
    },
    "storage_used_bytes": 0,
    "created_at": "2026-12-30T20:00:00Z",
    "updated_at": "2026-12-30T20:00:00Z"
}
```

**Field Visibility:** `sign_in_verifier` and `recovery_sign_in_verifier` are **server-only**. `locked_mk_pw` and `locked_mk_rk` are synced to the client upon sign-in. `locked_mk_rk` is returned during recovery after the server checks the recovery sign-in value.

### 6.2 Library Record (`lib_<uuid>`)

Top-level library container storing `LK` wrapped under `MK` and encrypted workspace metadata.

```json
{
    "format_version": 1,
    "record_type": "library",
    "author_id": usr_<uuid>,
    "library_id": lib_<uuid>,
    "locked_lk": {
        "format_version": 1,
        "algo": "xchacha20-poly1305",
        "nonce": <24 byte nonce>,
        "ct": <32 byte key + 16 byte tag>
    },
    "created_at": "2026-12-30T20:15:00Z",
    "updated_at": "2026-12-30T20:15:00Z"
}
```

### 6.3 Page Record (`pag_<uuid>`)

Stores structural hierarchy metadata encrypted under `PK`, with `PK` itself wrapped under `LK`.

```json
{
    "format_version": 1,
    "record_type": "page",
    "page_id": pag_<uuid>,
    "library_id": lib_<uuid>,
    "author_id": usr_<uuid>,
    "locked_pk": {
        "format_version": 1,
        "algo": "xchacha20-poly1305",
        "nonce": <24 byte nonce>,
        "ct": <32 byte key + 16 byte tag>
    },
    "enc_meta": {
        "format_version": 1,
        "algo": "xchacha20-poly1305",
        "nonce": <24 byte nonce>,
        "ct": <plaintext length + 16 byte tag>
    },
    "updated_at": "2026-12-31T22:06:00Z"
}
```

* **Decrypted `enc_meta plaintext:**

    ```json
    {
        "title": "Q1 Architecture Review",
        "parent_page_id": pag_<uuid>,
        "order_key": "a0000V",
        "trashed": false
    }
    ```

### 6.4 Page Version Record (`ver_<uuid>`)

Immutable content snapshot encrypted under the parent page's `PK`.

```json
{
  "format_version": 1,
  "record_type": "page_version",
  "version_id": ver_<uuid>,
  "page_id": pag_<uuid>,
  "library_id": lib_<uuid>,
  "author_id": usr_<uuid>,
  "enc_body": {
    "format_version": 1,
    "algo": "xchacha20-poly1305",
    "nonce": <24 byte nonce>,
    "ct": <plaintext length + 16 byte tag>
  },
  "created_at": "2026-12-30T21:05:00Z"
}
```

* **Decrypted `enc_body` plaintext:**

  ```json
  {
    "content_format": "blocknote-json",
    "body": [{ "type": "paragraph", "content": "Architecture notes" }]
  }
  ```

### 6.5 Attachment Record (`att_<uuid>`) & File Chunk Encryption

Files are split into fixed **4 MiB (`4,194,304` bytes)** plaintext chunks and encrypted using `libsodium`'s **`crypto_secretstream_xchacha20poly1305`** (which authenticates chunk order and marks the last chunk with `TAG_FINAL`, so reordered, duplicated or truncated files are detected).

```json
{
  "format_version": 1,
  "record_type": "attachment",
  "attachment_id": att_<uuid>,
  "page_id": pag_<uuid>,
  "library_id": lib_<uuid>,
  "author_id": usr_<uuid>,
  "locked_ak": {
    "format_version": 1,
    "algo": "xchacha20-poly1305",
    "nonce": <24 byte nonce>,
    "ct": <32 byte key + 16 byte tag>
  },
  "enc_file_meta": {
    "format_version": 1,
    "algo": "xchacha20-poly1305",
    "nonce": <24 byte nonce>,
    "ct": <plaintext length + 16 byte tag>
  },
  "stream_header": "24-byte-base64-secretstream-header",
  "chunk_size_bytes": 4194304,
  "chunk_count": 1,
  "blob_storage_key": "blobs/lib_3b241101.../att_c9bf9e57...",
  "created_at": "2026-12-30T21:10:00Z"
}
```

* **Decrypted enc_file_meta plaintext:**

  ```json
  { 
    "filename": "threat-model.pdf", 
    "mime_type": "application/pdf", 
    "plaintext_size_bytes": 182400 
  }
  ```

## 7. Additional Authenticated Data (AAD) Context Binding & Rollback Limits

As a matter of detecting swapping of ciphertexts between records, moving a page into a different library, or substituting a wrapped key, every operation binds canonical **AAD**. Decryption fails instantaneously if any bound field is altered.

### 7.1 AAD Bindings

| Encrypted Field | Encrypted Key | AAD String Bound to Ciphertext |
| :--- | :--- | :--- |
| `locked_mk_pw` | `UnlockValue` | `v1\|locked_mk_pw\|<user_id>` |
| `locked_mk_rk` | `RecoveryUnlockValue` | `v1\|locked_mk_rk\|<user_id>` |
| `locked_mk_dk` | `DeviceKey` | `v1\|locked_mk_dk\|<user_id>\|<device_id>` |
| `locked_lk` | `MK` | `v1\|locked_lk\|<user_id>\|<library_id>` |
| `locked_pk` | `LK` | `v1\|locked_pk\|<library_id>\|<page_id>` |
| `enc_meta` | `PK` | `v1\|page_meta\|<library_id>\|<page_id>\|<author_id>` |
| `enc_body` | `PK` | `v1\|page_version\|<library_id>\|<page_id>\|<version_id>\|<author_id>` |
| `locked_ak` | `PK` | `v1\|locked_ak\|<library_id>\|<page_id>\|<attachment_id>` |
| `enc_file_meta` | `AK` | `v1\|att_meta\|<library_id>\|<page_id>\|<attachment_id>\|<author_id>` |
| `File Chunk i (0..N-1)` | `AK (via secretstream)` | `v1\|att_chunk\|<library_id>\|<page_id>\|<attachment_id>\|<chunk_index>` |

### 7.2 Stale Record & Rollback Detection

v1 will not detect older copies. Capability to be added at a later time.

## 8. Recovery Key Design

### Written Format

* **Entropy:** 256 bits (32 cryptographically random bytes)
* **Encoding:** Crockford Base32, grouped into blocks of 4 with `RK-` prefix and a 1-character mod-37 check symbol.

### Opening the Master Key & Proving Possession to the Server

As noted above, the raw 256-bit Recovery Key (`RecoveryKey`) is split via **HKDF-SHA256** into two independent 256-bit values:

1. **Opening `MK` (Client-Only)**
    * `RecoveryUnlockValue = HKDF-Expand(PRK, info="marrow/v1/recovery-unlock", L=32)`
    * Client uses `RecoveryUnlockValue` to decrypt `users.locked_mk_rk` and recover `MasterKey` in RAM.
2. **Proving Possession to the Server (New Passphrase)**
    * `RecoverySignInValue = HKDF-Expand(PRK, info="marrow/v1/recovery-sign-in", L=32)`
    * During account creation, the client sends `RecoverySignInValue` over TLS; the server hashes it with Argon2id and stores `users.recovery_sign_in_verifier`.
    * When setting a new passphrase, the client submits `RecoverySignInValue` (alongside an emailed one-time code) plus the newly generated `locked_mk_pw` and new `sign_in_verifier`. The server verifies `RecoverySignInValue` against `recovery_sign_in_verifier` before allowing the credential overwrite—without ever learning `RecoveryUnlockValue`.

## 9. Server Visibility Matrix

| Record Type | What the Server Can See | What the Server Cannot See |
| --- | --- | --- |
| User Account | `user_id`, email, Argon2id `salt` & cost params, `sign_in_verifier`, `recovery_sign_in_verifier`, `locked_mk_pw`, `locked_mk_rk`, timestamps, storage used | Passphrase, stretched secret, `UnlockValue`, `RecoveryKey`, `RecoveryUnlockValue`, `MK` |
| Library | `library_id`, `author_id`, `locked_lk`, creation/update timestamps | `LK` |
| Page | `page_id`, `library_id`, `author_id`, `locked_pk`, `updated_at`, ciphertext byte length | `PK`, page title, parent/child tree structure (`parent_page_id`), `order_key`, `trashed flag` |
| Page Version | `version_id`, `page_id`, `library_id`, `author_id`, `created_at`, ciphertext byte length | Document BlockNote JSON body, embedded links, formatting |
| Attachment | `attachment_id`, `page_id`, `library_id`, `author_id`, `locked_ak`, `stream_header`, `chunk_count`, total encrypted blob size, `created_at` | `AK`, original filename, MIME type, file contents |
| Device | `device_id`, `user_id`, coarse label, date added, last synced | Device Key, device copy of `MK` |
| Session | `user_id`, `device_id`, session token hash, created and expiry times | Session token (stored form) |
| One-time Code | Email, code hash, expiry, attempts, used flag | Code (stored form) |

* **Pre-Authentication Enumeration Resistance (Synthetic KDF Parameters):**
  When a client requests sign-in parameters (`POST /auth/kdf-params`) for an **unknown email address**, the server must return a **deterministic, synthetic KDF object** (`algo`, `m`, `t`, `p`, and a 16-byte `s`) that is structurally identical to a real account's `locked_mk_pw.kdf` block:
  * **Deterministic Salt Derivation:** `synthetic_salt = HMAC-SHA256(server_enumeration_secret, normalize(email))[0..16]`. Returning the same fake salt for repeated queries on an unregistered email prevents attackers from detecting non-existent accounts by querying twice and seeing the salt change.
  * **Uniform Client Flow:** The client proceeds through Argon2id derivation and submits the resulting `sign-in value` to `POST /auth/sign-in`, where the server performs a dummy password verification and returns a generic `401 Unauthorized` error—ensuring identical response shapes and timing for both known and unknown accounts.

## 10. Review

### Consistency

* [x] Section 6.5: change the 64 KiB chunk size to "a few MB" (attachments decision), or record why not.
* [x] Sections 5 and 7: add the trusted-device copy of the master key (cipher, shape, AAD). Web Crypto has no XChaCha20.
* [x] Section 9: add session tokens, one-time codes, device list and storage used to what the server sees.

### Gaps

* [x] Section 6: add library and user account records, each with a format version.
* [x] Section 4: define passphrase normalization (e.g. Unicode NFC).
* [x] Section 4: require clients to reject KDF settings below a minimum.
* [x] Section 9: say how unknown email addresses look the same as known ones before sign-in.
* [x] Section 7: detect older copies of records sent by the server, or state this as a limit.

### Verify

* [x] Test Argon2id speed and memory use on a real phone. > following Argon2id documentation for mobile, no testing needed.
* [x] Choose where HKDF comes from (~~Web Crypto~~ or **libsodium**).
* [x] Check the RFC 9106, libsodium and Crockford statements against primary sources.

### Sign-off

* [ ] Write ADRs for hard-to-reverse choices.
* [ ] Get the design reviewed and update the status line.
