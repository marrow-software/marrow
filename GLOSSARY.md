# Marrow domain glossary

Shared vocabulary for architecture and product work. Prefer these names in code, reviews, and ADRs.

## page revision persistence

The module (`api/marrow/page_revisions.py`, `persist_page_revision`) that appends an immutable page revision and reconciles derived indexes on every content save:

- `node_links` via `reconcile_node_links`
- `@`-mention Inbox notifications (delta vs previous revision)
- `watch_event` fan-out (best-effort, nested savepoint)

Caller owns the DB transaction (flush in the module; commit in the router). Both page create and page update content paths go through this module so save side effects stay in one place.

Related constraints: append-only revisions (DB trigger); restore guarantee (user-scoped notifications/watches are never exported).

## sign-in

The user shows the server that the account is theirs. Sign-in does not open any content.
_Avoid_: login, unlock

## unlock

The user's device opens the encrypted content. The server takes no part.
_Avoid_: sign-in, decrypt

## passphrase

The secret the user remembers. One passphrase serves both sign-in and unlock.
_Avoid_: password

## master key

The random key that protects all of a user's content. The user never sees it.
_Avoid_: vault key, account key

## recovery key

The code the user saves at sign-up to set a new passphrase when the old one is lost.
_Avoid_: recovery phrase, backup code

## trusted device

A device the user chose to keep unlocked. It can rescue an account whose passphrase is lost.
_Avoid_: remembered browser

## readable export

A copy of the user's content that opens without Marrow and without any secret.
_Avoid_: backup, dump
