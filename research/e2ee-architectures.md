# Research: E2EE note/wiki architectures — key hierarchy, sync, search, recovery

Issue: marrow-software/marrow#346 (part of #344). Date: 2026-12-20.
Scope: how shipped server-blind products work, to inform a **solo-first, hosted-only, server-sees-nothing** Marrow.

**Method and caveats.** Every claim below was read from a vendor-owned page (docs, help center, security white paper, spec in the vendor repo) or a standards body, and the URL is cited. Pages were read through a summarising fetch tool, so exact numbers should be re-checked against the linked page before they go into an ADR. Items I could not confirm from a primary source are listed under **Gaps**. I did not cover Skiff: it is no longer operating, and I found no primary source I could read. Audit PDFs were not opened. I only confirmed that the audits exist and their scope.

---

## 1. Key hierarchy and rotation

| Product | Root secret → keys | Per-item keys | Rotation cost on password change |
|---|---|---|---|
| **Standard Notes (protocol 004)** | Argon2id(password, salt) → 512 bits, split into `masterKey` (stays local) and `serverPassword` (sent for auth). Items keys (random 256-bit) are encrypted by `masterKey`. | Each item gets a random 256-bit key, encrypted by the default items key and stored with the item. | Only the items keys (a few KB) are re-wrapped. Protocol upgrades create a new items key, and old data is re-encrypted lazily. |
| **Notesnook** | Password → master key (Argon2). The master key wraps a random data-encryption key (DEK). Attachments use a sub-key derived from the DEK. | Each item is encrypted separately with XChaCha20-Poly1305, with a random salt and nonce stored in the item. | Re-wrap the DEK under the new master key. Data is untouched. |
| **Bitwarden** | Master key (PBKDF2, or Argon2id for v2 accounts) → HKDF-stretched key → decrypts the random User Symmetric Key. The user also has an RSA key pair. | Each vault item has a 64-byte key, under the user key or the org key. | The account key can be rotated optionally, which re-encrypts items and keys. Org keys and RSA pairs *cannot* be rotated. |
| **Proton Drive** | The user's address key (itself wrapped by the password). Each share has a random passphrase and key. | Each file or folder is its own node with a key and passphrase, wrapped by the parent node's key. Content uses a PGP session key, in blocks of up to 4 MB. | Not covered on the page I read. |
| **Anytype** | A seed phrase generates the account key on the device. | Each object change has two key layers. Layer 1 ties changes to an object ID. Layer 2 encrypts the content, using AES-CFB. | Not documented on the pages I could read. |

Sources:
- Standard Notes: <https://standardnotes.com/help/security/encryption> and <https://github.com/standardnotes/app/blob/main/packages/snjs/specification.md>
- Notesnook: <https://notesnook.com/help/how-is-my-data-encrypted> and <https://notesnook.com/help/faqs/login-to-restore-attachments-in-backup> via search result summary (attachment sub-key)
- Bitwarden: <https://bitwarden.com/help/bitwarden-security-white-paper/>
- Proton Drive: <https://proton.me/blog/protondrive-security>. The article is dated Sept 2022.
- Anytype: <https://doc.anytype.io/anytype-docs/advanced/data-and-security/how-we-keep-your-data-safe>

**Pattern.** Every product separates the password-derived key from the data keys. A random key encrypts the data, and the password-derived key only wraps that random key. A password change therefore re-wraps a small number of keys and never re-encrypts the corpus. Rotating the data key itself is the expensive operation. Standard Notes does it lazily on item write, and Bitwarden does it only as an explicit action.

**Per-item keys.** Standard Notes, Bitwarden and Proton all give each item or node its own key. The benefit is that sharing one item means handing over one key. That matters later, but it is not needed for solo-only.

**Authenticated data.** Standard Notes binds the ciphertext to the item UUID and protocol version through AEAD authenticated data (`{u, v}`), encoded as sorted JSON in base64. This stops the server from swapping ciphertexts between items.

**Server integrity.** Proton signs passphrases and chains and signs block hashes with the uploader's address key. This is so a malicious server cannot forge folder structure or file content (Proton Drive blog, above).

## 2. Passphrase and recovery design

- **Auth/encryption split.** Standard Notes and Notesnook both derive from one KDF run and send the server only a value that cannot recover the encryption key. In Standard Notes this is the second half of the Argon2id output. Notesnook hashes client-side and the server hashes again. Proton verifies recovery secrets via SRP verifiers, so the server never learns them (<https://proton.me/blog/data-recovery-end-to-end-encryption>).
- **No server-side reset.** Bitwarden, Anytype and Notesnook all state that the vendor cannot recover data without a user-held secret. Anytype: "no master recovery key", and losing the key means losing the data. Notesnook: "clear data & reset" wipes everything if you have neither recovery key nor backup (<https://help.notesnook.com/recovering-your-account>, via search summary).
- **Recovery key (Notesnook).** The user saves a recovery key. It decrypts the data under the old key and re-encrypts it under a new password.
- **Proton's three layers, a useful model.**
  1. *Recovery phrase*: 12 words encoding random bytes. The bytes encrypt a backup copy of the account key, and the server stores that backup plus an SRP verifier. A password reset re-wraps the same account key, so **no new keys are created and old recovery methods keep working**.
  2. *Recovery file*: a local file encrypted with a random secret, plus a signed secret the server holds. Both halves are needed.
  3. *Device data backup*: a trusted, signed-in browser can decrypt.
  Without any of these, a password reset leaves the data permanently locked, and Proton support cannot help. Source: <https://proton.me/support/recover-encrypted-messages-files> and the blog above.
- **Admin recovery (Bitwarden).** For orgs, the user key is wrapped to an org RSA key so an admin can re-wrap it after reset. This does not fit server-sees-nothing and is out of scope for solo.
- **KDF parameters seen in the wild.**
  - Standard Notes: Argon2id, 64 MiB, 5 iterations, parallelism 1, 128-bit salt (derived from email and a random seed).
  - Bitwarden: PBKDF2 600,000 iterations (v1) or Argon2id 6 iterations and 32 MiB (v2).
  - Reference guidance: RFC 9106 §4 recommends Argon2id with t=1, p=4, m=2 GiB first, or t=3, p=4, m=64 MiB when memory is limited, with a 128-bit salt (<https://datatracker.ietf.org/doc/html/rfc9106>). The OWASP minimum is m=19 MiB, t=2, p=1, and PBKDF2-HMAC-SHA256 at 600,000 iterations (<https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html>). libsodium's own presets run 64 MiB / 256 MiB / 1 GiB (interactive/moderate/sensitive) and advise storing the algorithm and parameters with each derived value so they can be raised later (<https://libsodium.gitbook.io/doc/password_hashing/default_phf>).

## 3. Primitives and libraries

- **XChaCha20-Poly1305** (256-bit key, 192-bit random nonce) is the AEAD for Standard Notes and Notesnook, both via libsodium. The 192-bit nonce is why random nonces are safe per item. Bitwarden uses AES-256-CBC with HMAC (v1) and XAES-GCM (v2). Anytype uses AES-CFB for object content.
- **Argon2id** is available in libsodium (default since 1.0.15). **WebCrypto does not list Argon2.** Its algorithm list includes PBKDF2 and HKDF, AES-GCM, and Ed25519/X25519, and support varies by browser (<https://w3c.github.io/webcrypto/>, first 100 KB read only). In the browser you therefore need a WASM Argon2 (such as libsodium.js), or you fall back to PBKDF2.
- **Non-extractable `CryptoKey`.** WebCrypto lets a key be marked non-extractable so script cannot export it. Notesnook web/desktop stores keys that way in IndexedDB. `crypto.subtle` requires a secure context.
- **Audits.** Standard Notes lists Cure53 (2019 ecosystem, 2022 server), Trail of Bits (2020, client protocol and encryption including Argon2 and XChaCha20), and Shackle Labs (2017 design review): <https://standardnotes.com/help/2/has-standard-notes-completed-a-third-party-security-audit>. any-sync says it was audited by Cure53 and the report is available on request (<https://sync.any.org/>). I found no Notesnook audit through search.

## 4. Client-side search

- **Anytype**: indexes are built locally by decrypting objects, stored separately **unencrypted**, and never synced, so each device keeps its own. Their model assumes the device is not compromised (Anytype security page above). The sync page also says indexes and queries run on user devices.
- **Standard Notes / Notesnook / Bitwarden / Proton**: I found no primary page describing the search design. All keep content only as ciphertext on the server, which implies the search is client-side after decrypt or sync. That is an inference, not a documented fact.
- Searchable-encryption schemes (blind indexes and the like) were not covered by any product page I read.

## 5. Sync and versioning of encrypted blobs

- **Unit of sync is the encrypted item.** Notesnook: the server "moves encrypted blobs between devices". Standard Notes stores the items key id, the wrapped item key and the content in each payload. The server treats content as opaque.
- **Conflicts.** Notesnook never merges text. Edits less than 60 seconds apart resolve to newest-wins. Edits more than 60 seconds apart flag the note as *conflicted* for the user to pick or keep both (<https://notesnook.com/help/sync/how-sync-works>). That is a workable choice for a solo user across several devices.
- **CRDT/DAG alternative.** Anytype/any-sync keeps a signed DAG of encrypted changes, and each device verifies and applies CRDT updates. Backup nodes see the layer-1 key (which ties changes to an object ID) and the timing and grouping of changes, but not content. Sources: any-sync README <https://github.com/anyproto/any-sync>, Anytype security page. This is heavier machinery, and only needed for real-time collaboration. Proton Docs encrypts even keystrokes and cursor movements (<https://proton.me/blog/docs-proton-drive>).
- **Key-version mismatch.** Standard Notes handles a client that cannot decrypt a newer items key by fetching current key params, refusing params older than its own, prompting for the password, and offering a recovery flow with the old password. Notesnook documents a "ciphertext cannot be decrypted using this key" error that only an account reset fixes. This is a warning about partial re-encryption.
- **History.** Marrow's existing append-only `revisions` table maps cleanly onto "one encrypted blob per revision". I found no vendor page on encrypted version history. Notesnook links one but it was not read.

## 6. Attachments

- **Bitwarden**: a per-attachment key encrypts the file. A cipher key encrypts both that attachment key and the file name and size.
- **Proton Drive**: files are split into blocks of up to 4 MB, each encrypted with the file's node key. Names are encrypted with the parent key.
- **Notesnook**: an attachment sub-key derived from the DEK. Attachments need a signed-in session to restore from backup. Source: Notesnook help search result, not read in full.
- **Standard Notes**: the release notes say files are encrypted chunk by chunk with the same XChaCha20-Poly1305. I found no official spec for chunk size or per-file keys, so do not assume one.
- **Takeaway:** per-file random key, wrapped by a higher key, chunked, with filename and size encrypted. Marrow's storage adapter (`StorageAdapter`) can stay as is and just store ciphertext.

## 7. Metadata leakage (what the server still sees)

| Product | Visible to the server (per primary source) |
|---|---|
| Standard Notes | Account email; key params (identifier, seed, version), retrievable pre-auth unless 2FA is on; per payload the item UUID, version, items-key id. I could not confirm timestamps or item types from the page read. |
| Notesnook | `alg` and `id` of each item; note content, titles, notebooks, tags, colours, reminders and attachments are all encrypted. Other fields not stated. |
| Bitwarden | Email (used as the salt), admin and device data, IP addresses. Whether folder names and URIs are encrypted was not stated on the pages read. |
| Proton Drive | Link structure (parent references), node type, size, and created/modified times. Names and contents are encrypted. Proton Docs claims metadata such as file names is not accessible to Proton, but the Drive page of 2022 lists size and times. |
| Anytype | IP addresses; timing and grouping of changes; the layer-1 key. |

Observations:
- **Tree shape and sizes leak in nearly every design.** Hiding structure would mean uploading the tree itself as one encrypted blob, which no product page I read does.
- **Email as KDF identifier** means the server sees the email. For a hosted product with OIDC login the email is known anyway.
- Standard Notes' pre-auth key-params endpoint is a known trade-off: anyone can fetch the KDF salt and params for an email.

## Gaps (could not confirm from a primary source)

- Notesnook attachment format and recovery-key cryptography (help pages 404 or not read in full); Notesnook server-side metadata beyond `id`/`alg`.
- Standard Notes file-encryption spec.
- Anytype's key derivation from the seed phrase, per-space keys, and rotation on member removal. The pages that should say so (`/access-control/`) were not reached.
- Any vendor description of client-side search internals other than Anytype.
- Proton key rotation, and the contents of every audit PDF.
- WebCrypto text beyond the first 100 KB; whether Argon2 appears in a newer draft. Check the WICG "modern algorithms" proposal before relying on its absence.

---

## Implications for Marrow (solo-first, hosted-only, server-sees-nothing)

1. **Copy the three-layer pattern**: Argon2id(passphrase) → key-encryption key (KEK) → random 256-bit root/user key → per-page random keys, each wrapping the page's revisions and attachments. A passphrase change re-wraps only the root key. This is what Standard Notes, Notesnook and Bitwarden all converge on.
2. **Stored KDF parameters and a version tag with every wrapped key** (libsodium guidance; Standard Notes' version byte), so the work factor can be raised without a flag day.
3. **XChaCha20-Poly1305 via libsodium (WASM) in the browser.** Random 192-bit nonces remove nonce-management risk. Bind each ciphertext to `(page_id, revision_id, key_version)` with authenticated data, as Standard Notes does with its UUID. Argon2id needs WASM because WebCrypto has no Argon2.
4. **Recovery is the product decision, not a feature.** Since the operator can never reset it, ship a Proton-style *recovery phrase* that wraps the same root key from day one. Re-wrapping rather than re-keying keeps old backups valid. Make the user acknowledge it at onboarding, because "lose both and lose everything" is the design.
5. **Authentication must not be the encryption secret.** Use the existing OIDC login for identity and keep the passphrase for keys only, so the server never sees anything derived from the passphrase that could decrypt (the Standard Notes split, or a separate unlock step). Using OIDC alone cannot unlock the vault.
6. **Search becomes client-side.** `search_vector`, FTS triggers, the `/search` endpoint, node property values in search, and `links.json` backlink parsing all assume server-readable text. Expect a local index (Anytype's approach, with the same trade-off that the index sits unencrypted on the device unless encrypted at rest separately) and client-side backlink reconciliation.
7. **Revisions map well.** The append-only `revisions` table can hold ciphertext blobs with an AEAD tag. The Postgres immutability trigger still works. What breaks is anything the server computes from content.
8. **Restore guarantee and the export format.** A server-side export can no longer produce readable Markdown. Export becomes client-side: decrypt in the browser and write the zip (a bundle v5 candidate). The restore path should accept a decrypted bundle and re-encrypt on the client. The "transparent, human-readable export" constraint then becomes "readable after the owner decrypts", and this needs an explicit decision.
9. **Metadata budget.** Accept that the server will see tree shape (parent ids), sizes, timestamps and the email, as Proton and others do. Encrypt names, content, properties and attachment filenames. Decide deliberately whether `nodes.name`/`slug` move into the encrypted payload. Slug uniqueness indexes then cannot be enforced server-side.
10. **Conflict handling: copy Notesnook.** Newest-wins under a short window, otherwise flag a conflict and ask. Full CRDT/DAG sync is only worth it once real-time or multi-user comes in.
11. **Leave sharing out.** Per-member key distribution (Bitwarden's RSA-wrapped org key, Proton's per-node keys and share URLs with the password in the `#` fragment) is where the complexity lives. Solo-first can defer it, but choose per-page keys now so a later share is "wrap this page key for another party".
12. **Open questions for the ADR:** whether slugs and names are encrypted; PBKDF2 fallback if Argon2 WASM is too heavy on low-end mobile; whether to require a recovery phrase before the first save; whether the share-link feature (#40) is disabled or becomes a fragment-key link.
