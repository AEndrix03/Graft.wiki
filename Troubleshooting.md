# Troubleshooting

## "could not reach daemon"

The CLI couldn't connect to the socket. Common causes:

```sh
# 1. Socket file exists but is stale (previous daemon crashed)
ls -la /tmp/graft.sock              # POSIX
rm /tmp/graft.sock                   # remove if you're sure no daemon is running
graft stats                          # let the CLI re-spawn the daemon

# 2. Wrong profile
echo $GRAFT_PROFILE                  # is this what you expect?
graft profile list

# 3. SELinux / AppArmor blocking the socket on Linux
journalctl -u graftd 2>/dev/null || cat ~/.graft/profiles/<name>/graftd.log
```

## "model not found"

The BGE-M3 GGUF isn't where the config expects it.

```sh
# default expected path
ls -lh ~/.graft/profiles/default/models/bge-m3.gguf

# if missing, run the auto-download
graft stats                  # daemon downloads on first run

# or download manually
mkdir -p ~/.graft/profiles/default/models
curl -L -o ~/.graft/profiles/default/models/bge-m3.gguf \
  https://huggingface.co/lm-kit/bge-m3-gguf/resolve/9379ce497e8814b200f2dc0d18eb4045426dcb8c/bge-m3-Q8_0.gguf
```

## "yaml.h: No such file or directory"

You're building from source and pkg-config didn't find libyaml.

```sh
# Debian/Ubuntu
sudo apt-get install -y libyaml-dev

# macOS (Homebrew)
brew install libyaml

# MSYS2
pacman -S mingw-w64-x86_64-libyaml
```

If pkg-config finds yaml but the compile still fails to see `yaml.h`, that's the macOS arm64 `/opt/homebrew/include` issue — the project's CMakeLists explicitly passes the pkg-config include dirs as of v0.1.0-alpha.1.

## High memory at idle (~700 MB)

The daemon keeps BGE-M3 loaded. That's the design. To free it, stop the daemon:

```sh
pkill -f graftd
```

The next CLI call will re-spawn it (~5–10 s cold start).

## "did not build" during `brew install --HEAD graft`

llama.cpp + graft is a big build (~150 .cpp files). On Linux runners with 7 GB RAM, the parallel build can OOM. The brew formula caps llama.cpp at `-j2` to avoid this. If you're building manually:

```sh
cmake --build third_party/llama.cpp/build --parallel 2  # not unlimited
cmake --build build --parallel
```

## query always returns MISS

Two common causes:

1. The corpus is too small — there's nothing to match. Run `graft stats` to confirm.
2. The gate is too tight. Lower `lex_strong_min_vec` and `sem_strong_min_vec` by 0.05 and try again. See [Verify & Gating](Verify-and-Gating).

## `insert` returns `duplicate: true` for "different" content

Your content actually hashed to the same `content_hash`. Check that keywords are normalized identically. The hash is over `title || '\0' || body || '\0' || sorted_keywords`.

To force a new node, supersede the old:

```sh
graft insert ... --supersedes <existing_id_hex>
```

## viewer shows "no nodes"

```sh
# 1. confirm http is enabled
grep -A1 '^http:' ~/.graft/config.yaml

# 2. confirm endpoint_view is enabled
# 3. is `view_keyword_scope` set to a keyword nothing has?
# 4. try the raw endpoint
curl -s 127.0.0.1:9977/v1/view | jq '.nodes|length'
```

## I can't `brew install graft` on Windows native

You can't. Homebrew doesn't run on Windows. Use Scoop (`scoop install graft`) or run brew inside WSL2. See [Installation](Installation).
