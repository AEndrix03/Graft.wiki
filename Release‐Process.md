# Release Process

  Releases are **tag-driven**. Pushing a tag of the form `vX.Y.Z[-suffix]` triggers three workflows in parallel.

  ## Versioning

  - **Stable** — `vX.Y.Z` (e.g. `v0.1.0`). Triggers full release: GH Release with bottles + tarballs, formula and manifest patched on master.
  - **Pre-release** — `vX.Y.Z-suffix` (e.g. `v0.1.0-alpha.1`, `v0.2.0-rc.1`). Build validation only: no GH Release, no formula/manifest update.

  The shape is decided by regex `^[0-9]+\.[0-9]+\.[0-9]+$` in the workflows' `prep` job — anything with a `-` is pre-release.

  ## Workflows

  | Workflow | File | What it does |
  |---|---|---|
  | `homebrew-release` | `.github/workflows/homebrew-bottle.yml` | Builds the brew bottle on Linux (macOS disabled for now). On stable: GH Release + patches `Formula/graft.rb` on master. |
  | `scoop-bucket` | `.github/workflows/scoop-bucket.yml` | Builds `graft-windows-x86_64.zip` via MSYS2. On stable: GH Release + patches `bucket/graft.json` on master. |
  | `release` | `.github/workflows/release.yml` | Builds the generic `graft-linux-x86_64.tar.gz`. On stable: GH Release with the tarball, signed via cosign + SBOM. |

  The auto-patch commits use `GITHUB_TOKEN`, which by design **does not re-trigger workflows** — no loops.

  ## Cutting a release

  ```sh
  # 1. Bump VERSION on master
  echo "0.1.0" > VERSION
  git add VERSION
  git commit -m "chore(release): bump version to 0.1.0"
  git push

  # 2. Tag and push
  git tag v0.1.0
  git push origin v0.1.0

  # 3. Watch the workflows
  gh run list --limit 5

  For pre-release, same pattern with the suffix:

  echo "0.1.0-alpha.1" > VERSION
  git commit -am "chore(release): bump version to 0.1.0-alpha.1"
  git push
  git tag v0.1.0-alpha.1 && git push origin v0.1.0-alpha.1

  Force-rebuilding a tag (development)

  During pre-release iteration it's normal to amend the tag with git tag -f + git push --force. This re-triggers all workflows. Don't do it on stable tags — they're public.

  Stable release outputs

  On v0.1.0 push, after the workflows complete:

  - GitHub Release v0.1.0 with these assets:
    - graft-0.1.0.tar.gz (canonical source tarball, deterministic git-archive)
    - graft--0.1.0.x86_64_linux.bottle.tar.gz + .bottle.json (brew bottle)
    - graft-linux-x86_64.tar.gz + signatures (cosign) + SBOM (SPDX)
    - graft-windows-x86_64.zip (scoop)
  - Two auto-commits on master:
    - chore(release): publish v0.1.0 bottles and stable url [skip ci] (formula)
    - chore(release): publish v0.1.0 scoop manifest [skip ci] (scoop bucket)

  After that, brew install graft (no --HEAD) and scoop install graft both work end-to-end.

  Sanity checks before tagging

  ruby -c Formula/graft.rb                       # formula syntax
  brew install --HEAD ./Formula/graft.rb         # source build locally
  brew test graft

  For scoop:

  scoop install ./bucket/graft.json              # manifest sanity (won't work for placeholder)