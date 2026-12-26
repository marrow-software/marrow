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

## import

Bringing a readable export into an empty library, giving back the same content.
_Avoid_: restore (that is for bringing pages back from the trash), upload

## library

The set of a person's content that is locked and shared as one unit. Each person has exactly one for now.
_Avoid_: vault, workspace

## page

A titled piece of writing that can hold subpages. Pages are the only way content is organised.
_Avoid_: folder, node, note

## subpage

A page that sits under another page.
_Avoid_: child node

## attachment

A file added to a page. It belongs to that page alone and goes where the page goes.
_Avoid_: asset, upload

## version

An earlier or current state of a page's body, kept unaltered. Renaming or moving a page does not make one.
_Avoid_: revision, snapshot

## conflict

Two different bodies for one page, written on devices that had not seen each other's change. The user decides which to keep.
_Avoid_: merge

## page link

A pointer in a page's body to another page. It keeps pointing at that page when it is renamed or moved.
_Avoid_: wiki link, mention

## backlink

A page link seen from the other end: the list of pages that link to this one.
_Avoid_: reference

## favorite

A page the user marked to find again quickly.
_Avoid_: star, bookmark, pin

## trash

Where pages the user has removed wait, with their subpages, until the user restores them or empties it.
_Avoid_: archive

## permanent delete

Removing a page and all its versions, or a single attachment, for good.
_Avoid_: purge, hard delete
