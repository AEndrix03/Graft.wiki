graft runs on Linux x86_64, macOS (Intel + Apple Silicon), and Windows (native via MSYS2 or via WSL2).

## Homebrew (macOS, Linux)

The tap lives in this repo. There is no tagged stable release yet, so install with `--HEAD`:

```sh
brew tap AEndrix03/graft https://github.com/AEndrix03/Graft.git
brew install --HEAD graft
graft stats
```

To pull a newer master commit after install:

```sh
brew upgrade --fetch-HEAD graft
```

On macOS the formula currently builds from source (no bottle attached to pre-release tags). The build takes ~15–25 min on Apple Silicon (llama.cpp dominates) and ~10 min on Intel.

For stable releases (when v0.1.0 is tagged), bottles will be attached on Linux x86_64; macOS still source-builds for now.

Details: see [docs/Homebrew.md](https://github.com/AEndrix03/Graft/blob/master/docs/Homebrew.md).

## Scoop (Windows)

```sh
scoop bucket add graft https://github.com/AEndrix03/Graft
scoop install graft
```

The first install also downloads the BGE-M3 model (~671 MB) into `$(scoop prefix graft)\share\graft\models\bge-m3.gguf` via the manifest's `post_install`.

Details: see [docs/Scoop.md](https://github.com/AEndrix03/Graft/blob/master/docs/Scoop.md).

## WSL2 (Windows, alternative)

```sh
# inside WSL Ubuntu
git clone --recurse-submodules https://github.com/AEndrix03/Graft.git
cd Graft && bash scripts/install.sh
```

Or use Linuxbrew inside WSL: identical to the macOS path.

## From source (any platform)

POSIX:

```sh
git clone --recurse-submodules https://github.com/AEndrix03/Graft.git
cd Graft
bash scripts/install.sh
```

Windows native (PowerShell + MSYS2):

```sh
git clone --recurse-submodules https://github.com/AEndrix03/Graft.git
cd Graft
pwsh scripts/install.ps1
```

The installer:

1. Detects MSYS2 (offers `winget install MSYS2.MSYS2` if absent).
2. Inside MinGW64 shell, runs the POSIX `install.sh`.
3. Installs deps (cmake, sqlite3, libyaml), builds llama.cpp (shared libs), builds graft, runs a smoke test, drops binaries in `~/.graft/bin/`.

## GPU support (optional)

```sh
# CUDA (Linux + NVIDIA)
GRAFT_GPU=cuda bash scripts/install.sh
# ROCm (Linux + AMD)
GRAFT_GPU=hip  bash scripts/install.sh
```

On Windows: `pwsh scripts/install.ps1 -Gpu cuda` or `-Gpu hip`.

Enable in `config.yaml` after install:

```yaml
embedding:
  hardware_accel: true
```

CPU is the default and works fine; GPU is a 2–5× speedup on first inserts.

## What the installer leaves on disk

- `~/.graft/bin/graft`, `~/.graft/bin/graftd` (CLI + daemon).
- `~/.graft/config.yaml` — copy of the default, edit as needed.
- `~/.graft/profiles/default/graft.db` — the SQLite database (per profile).
- `~/.graft/profiles/default/models/bge-m3.gguf` — the embedding model.

These survive a `graft upgrade` and a `brew upgrade`; Homebrew and Scoop both place their own copies in their respective prefixes but read user data from `~/.graft/`.

## Verifying the install

```sh
graft stats
```

A fresh install reports zero nodes/edges/keywords. Anything else means the install pointed at an existing database.
