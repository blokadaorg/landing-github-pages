# Blocklist mirror scripts

These build the lists that every Blokada user's DNS filtering is based on. A wrong entry blocks or unblocks a site for all of them.

- `scripts/whitelist` is generated. Edit `whitelist-manual` instead, one domain per line:
  - `example.com` protects only that name, so `track.example.com` can still be blocked
  - `*.example.com` protects every subdomain; use it only when that is intended
- Checks, from `scripts/`: `make test`, then `SKIP_COMMIT=1 make sync` and `make gates` to see what would land. The gates check paths, new files, size changes and format.
- Plain `make sync` runs `git add .` and commits, so start from a clean tree. The weekly workflow normally does this and opens the PR.
- Do not run `sync-mirrors.sh` directly; it skips the tests.
- Entries are normalized (leading dots, trailing slashes, IDNs) in `hostname_normalizer.py` before filtering.
