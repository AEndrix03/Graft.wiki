# Profiles

  A profile is an isolated graph: its own SQLite file, its own daemon socket, its own model copy. Use profiles to keep work, personal, and project-specific memory separate.

  ## Selecting a profile

  ```sh
  export GRAFT_PROFILE=work
  graft stats             # talks to ~/.graft/profiles/work/graft.db

  If GRAFT_PROFILE is unset, default is used.

  Paths

  ┌───────────────┬───────────────────────────┬───────────────────────────────┐
  │               │           POSIX           │            Windows            │
  ├───────────────┼───────────────────────────┼───────────────────────────────┤
  │ Profile root  │ ~/.graft/profiles/<name>/ │ %GRAFT_HOME%\profiles\<name>\ │
  ├───────────────┼───────────────────────────┼───────────────────────────────┤
  │ DB            │ <root>/graft.db           │ <root>\graft.db               │
  ├───────────────┼───────────────────────────┼───────────────────────────────┤
  │ Model         │ <root>/models/bge-m3.gguf │ <root>\models\bge-m3.gguf     │
  ├───────────────┼───────────────────────────┼───────────────────────────────┤
  │ Daemon socket │ /tmp/graft-<name>.sock    │ \\.\pipe\graft-<name>         │
  └───────────────┴───────────────────────────┴───────────────────────────────┘

  Lifecycle commands

  graft profile list             # all profiles + sizes
  graft profile current          # echoes $GRAFT_PROFILE
  graft profile add <name>       # create empty profile
  graft profile remove <name>    # delete (refuses if daemon is running)
  graft profile import <name> --from /path/to/source.db
  graft profile export <name> --to   /path/to/dest.db
  graft profile merge <src> <dst>

  merge walks every node in src and inserts it into dst. Content-hash dedup makes the result the union with no duplicates.

  Remote sync (file-based, idempotent)

  graft profile remote sync --url /path/to/team-shared.db

  Pipeline:

  1. Open the remote SQLite (apply migrations).
  2. PULL: upsert remote nodes into local (origin=REMOTE).
  3. Detect remote deletions: rows with origin=REMOTE not in remote snapshot → delete locally.
  4. PUSH: copy local-only nodes (origin=LOCAL) into remote, flip to origin=PUSHED.

  Returns counts: {pulled, deleted, pushed}. Refuses if a daemon is running on the affected profile.

  Conflict policy

  - Insert wins client: content_hash UNIQUE makes the same content idempotent — both sides converge.
  - Delete wins remote: gated by origin != LOCAL. New local inserts you haven't pushed yet are immune to "delete-wins-remote" until you push (then they flip to PUSHED).
  - Detach keeps tags: detaching from a remote keeps the origin column intact, so re-binding the same URL later realigns cleanly.

  HTTP remote sync

  Not available in this build. The --url argument accepts only a SQLite file path. HTTP-based remote sync is on the roadmap; the error message "HTTP remote sync is not available in this build; bind a SQLite
  profile file path" makes this explicit.

  For team replication today, share a file on Dropbox / S3 / a NAS and point all clients at the same path.

  When to use multiple profiles

  ┌────────────────────────────────────┬───────────────┬────────────────────────┐
  │                                    │ Use a profile │ Use one shared profile │
  ├────────────────────────────────────┼───────────────┼────────────────────────┤
  │ Personal vs work memory            │ ✓             │                        │
  ├────────────────────────────────────┼───────────────┼────────────────────────┤
  │ Per-client (consulting)            │ ✓             │                        │
  ├────────────────────────────────────┼───────────────┼────────────────────────┤
  │ Per-project                        │ ✓             │                        │
  ├────────────────────────────────────┼───────────────┼────────────────────────┤
  │ Daily working memory (single user) │               │ ✓                      │
  ├────────────────────────────────────┼───────────────┼────────────────────────┤
  │ Team-shared knowledge              │               │ ✓ + remote sync        │
  └────────────────────────────────────┴───────────────┴────────────────────────┘
