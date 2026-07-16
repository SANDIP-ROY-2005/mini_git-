# MiniGit — Technical Documentation

This document describes the architecture, object model, and code flow of MiniGit, a from-scratch reimplementation of Git's plumbing layer in C++23.

## Table of Contents
1. [Overview](#overview)
2. [Installation & Setup](#installation--setup)
3. [High-Level Architecture](#high-level-architecture)
4. [Repository Layout on Disk](#repository-layout-on-disk)
5. [Object Model](#object-model)
6. [Command Reference & Code Flow](#command-reference--code-flow)
7. [Module Reference](#module-reference)
8. [Known Limitations](#known-limitations)

---

## Overview

MiniGit implements six of Git's plumbing commands: `init`, `hash-object`, `cat-file`, `ls-tree`, `write-tree`, and `commit-tree`. Every command ultimately reads or writes objects in `.git/objects`, using the same content-addressable, zlib-compressed storage format as real Git (SHA-1 digest of a `<type> <size>\0<content>` header+body).

The codebase is a single executable built from `src/`, dispatched by command name in `src/Server.cpp`.

---

## Installation & Setup

### Prerequisites

| Tool | Why it's needed |
|---|---|
| C++23-capable compiler (GCC 13+, Clang 16+, or MSVC 19.3+) | `CMakeLists.txt` sets `CMAKE_CXX_STANDARD 23` |
| [CMake](https://cmake.org/download/) ≥ 3.13 | Build system generator |
| [vcpkg](https://github.com/microsoft/vcpkg) | Dependency manager (used for `zlib`) |
| zlib | Object compression (`compressData` in [compress.cpp](src/utils/compress.cpp)), linked via `-lz` |
| Git | To clone the repo |

### 1. Clone the repository

```sh
git clone <this-repo-url>
cd mini git
```

### 2. Set up vcpkg (if not already installed)

```sh
git clone https://github.com/microsoft/vcpkg.git
./vcpkg/bootstrap-vcpkg.sh   # or bootstrap-vcpkg.bat on Windows
export VCPKG_ROOT=$(pwd)/vcpkg   # PowerShell: $env:VCPKG_ROOT = "$PWD\vcpkg"
```

`VCPKG_ROOT` must be set — both `your_program.sh` and `.codecrafters/compile.sh` pass `-DCMAKE_TOOLCHAIN_FILE=${VCPKG_ROOT}/scripts/buildsystems/vcpkg.cmake` to CMake.

### 3. Build & run

The simplest path is the provided wrapper script, which configures, builds, and then executes the binary in one step:

```sh
./your_program.sh init
./your_program.sh hash-object -w somefile.txt
```

Equivalent manual steps:

```sh
cmake -B build -S . -DCMAKE_TOOLCHAIN_FILE=${VCPKG_ROOT}/scripts/buildsystems/vcpkg.cmake
cmake --build ./build
./build/git init
```

> On Windows without a Unix shell, run the manual CMake commands from PowerShell and invoke `.\build\git.exe` directly instead of `your_program.sh` (which is a POSIX shell script).

### Troubleshooting

- **`Could not find toolchain file`** — `VCPKG_ROOT` is unset or points to the wrong directory.
- **`undefined reference to deflate...`** — zlib isn't installed/found; confirm `vcpkg install zlib` succeeded or that a system zlib dev package is available.
- **`fatal error: filesystem: No such file or directory`** — compiler doesn't support C++23 `<filesystem>`; upgrade GCC/Clang.

---

## High-Level Architecture

```mermaid
flowchart TD
    A["main() — Server.cpp"] -->|argv 1 = command| B{Command dispatch}
    B -->|init| C[handle_init]
    B -->|hash-object| D[handle_hash_object]
    B -->|cat-file| E[handle_cat_file]
    B -->|ls-tree| F[handle_ls_tree]
    B -->|write-tree| G[handle_write_tree]
    B -->|commit-tree| H[handle_commit_tree]

    D --> WB[write_blob]
    G --> WT[write_tree]
    WT --> WB
    WT -->|recurses into subdirs| WT
    H --> UC["create_commit_content (utils.cpp)"]
    H --> WCO[write_commit_object]

    WB --> SHA[SHA1 checksum]
    WT --> SHA
    WCO --> SHA
    WB --> ZC[compressData / zlib deflate]
    WT --> ZC
    WCO --> ZC
    ZC --> DISK[(.git/objects/xx/yyyy...)]

    E --> ZD[zstr::ifstream — zlib inflate]
    F --> ZD
    ZD --> DISK
```

**Dispatch layer** (`Server.cpp`) — parses `argv[1]`, routes to one `handle_*` function per command. No shared state; each handler is self-contained.

**Command layer** (`src/commands/*`) — one file per subcommand. Validates flags/arg count, does I/O, prints results, returns an exit code.

**Utility layer** (`src/utils/*`) — the actual object-database logic shared across commands: hashing content, zlib compression, writing objects to `.git/objects`, building tree/commit bodies, and locating the repo root.

**Externals** (`src/externals/*`) — vendored single-header libraries: `sha1.hpp` (SHA-1 implementation), `zstr.hpp`/`strict_fstream.hpp` (zlib-backed iostream wrappers used to transparently inflate compressed objects on read).

---

## Repository Layout on Disk

`handle_init` (in [init.cpp](src/commands/init.cpp)) creates the minimum structure Git needs:

```
.git/
├── objects/          # content-addressable object store (created empty)
├── refs/             # created empty (no ref-writing commands implemented yet)
└── HEAD              # contains "ref: refs/heads/main\n"
```

Every subsequent write (`hash-object -w`, `write-tree`, `commit-tree`) adds files under `.git/objects/<first-2-hex-chars>/<remaining-38-hex-chars>`, where the full 40-hex-char path is the object's SHA-1 digest — identical to Git's own layout.

---

## Object Model

Three object types are supported, all sharing the same envelope: `<type> <byte-length-of-content>\0<content>`, SHA-1 hashed, then zlib-deflated before being written to disk.

```mermaid
flowchart LR
    subgraph Blob
        B1["blob &lt;len&gt;\0&lt;raw file bytes&gt;"]
    end
    subgraph Tree
        T1["tree &lt;len&gt;\0"] --> T2["mode name\0[20-byte raw sha]"]
        T2 -.repeated per entry, sorted by name.-> T2
    end
    subgraph Commit
        C1["commit &lt;len&gt;\0tree &lt;sha&gt;\nparent &lt;sha&gt;?\nauthor ...\ncommitter ...\n\n&lt;message&gt;"]
    end
    Tree -->|entry sha points to| Blob
    Tree -->|entry sha points to| Tree
    Commit -->|tree sha points to| Tree
```

- **Blob** — raw file content, tagged with a `blob` header. Built in [write_blob.cpp](src/utils/write_blob.cpp).
- **Tree** — directory listing. Entries are `<mode> <name>\0<20 raw binary SHA-1 bytes>` (note: raw bytes, not hex, matching real Git), sorted by filename via a `std::map`. Built recursively in [write_tree.cpp (utils)](src/utils/write_tree.cpp) — subdirectories become nested tree objects.
- **Commit** — points at one tree plus an optional parent commit, with author/committer/timestamp/message. Content is assembled by `create_commit_content` in [utils.cpp](src/utils/utils.cpp) and written by `write_commit_object` in [write_commit.hpp](src/utils/write_commit.hpp).

File modes written by `write_tree`: `100644` (regular file), `100755` (executable file), `40000` (directory). Symlinks are not handled.

---

## Command Reference & Code Flow

### `init`

```mermaid
sequenceDiagram
    participant U as User
    participant M as main()
    participant H as handle_init
    U->>M: minigit init
    M->>H: handle_init()
    H->>H: create .git/, .git/objects/, .git/refs/
    H->>H: write .git/HEAD = "ref: refs/heads/main"
    H-->>U: "Initialized git directory"
```

### `hash-object -w <file>`

```mermaid
sequenceDiagram
    participant U as User
    participant H as handle_hash_object
    participant WB as write_blob()
    participant Z as zlib (compressData)
    U->>H: hash-object -w file.txt
    H->>WB: write_blob(path)
    WB->>WB: read file bytes
    WB->>WB: prepend "blob <len>\0"
    WB->>WB: SHA1(content) -> digest
    WB->>Z: compressData(content)
    Z-->>WB: deflated bytes
    WB->>WB: write to .git/objects/xx/yyyy...
    WB-->>H: digest
    H-->>U: print digest
```

### `cat-file -p <sha>`

```mermaid
sequenceDiagram
    participant U as User
    participant H as handle_cat_file
    participant Z as zstr::ifstream
    U->>H: cat-file -p <sha>
    H->>H: split sha into dir(2)/file(38)
    H->>Z: open .git/objects/dir/file (auto-inflates)
    Z-->>H: decompressed "<type> <len>\0<content>"
    H->>H: strip header up to first \0
    H-->>U: print content
```

### `ls-tree --name-only <sha>`

Same object-open flow as `cat-file`, then parses the tree body: repeatedly reads `<mode> ` up to the next space, then `<name>\0`, then skips the fixed 20-byte raw SHA before continuing — collecting names into a `std::set` (which also sorts them) before printing.

### `write-tree`

```mermaid
sequenceDiagram
    participant U as User
    participant H as handle_write_tree
    participant WT as write_tree() [utils]
    participant WB as write_blob()
    U->>H: write-tree
    H->>H: find_git_root(cwd)
    H->>WT: write_tree(repo_root)
    loop each entry in directory
        alt regular file
            WT->>WB: write_blob(file)
            WB-->>WT: blob sha
        else subdirectory (skip .git)
            WT->>WT: write_tree(subdir)  (recursive)
        end
    end
    WT->>WT: sort entries by name (std::map)
    WT->>WT: build "tree <len>\0<entries>", SHA1, compress, write
    WT-->>H: tree sha
    H-->>U: print tree sha
```

### `commit-tree <tree_sha> [-p <parent_sha>] -m <message>`

```mermaid
sequenceDiagram
    participant U as User
    participant H as handle_commit_tree
    participant CC as create_commit_content() [utils]
    participant WCO as write_commit_object()
    U->>H: commit-tree <tree_sha> -p <parent> -m "msg"
    H->>H: parse -p / -m flags
    H->>CC: create_commit_content(tree, parent, msg)
    CC-->>H: "tree ...\nparent ...\nauthor ...\ncommitter ...\n\nmsg\n"
    H->>WCO: write_commit_object(content)
    WCO->>WCO: prepend "commit <len>\0", SHA1, compress, write
    WCO-->>H: commit sha
    H-->>U: print commit sha
```

Author/committer identity is currently hardcoded in `create_commit_content` ([utils.cpp:50](src/utils/utils.cpp)) rather than read from config or environment.

---

## Module Reference

| File | Responsibility |
|---|---|
| [Server.cpp](src/Server.cpp) | CLI entry point, command dispatch table |
| [commands/init.cpp](src/commands/init.cpp) | `init` — scaffold `.git/` |
| [commands/hash_object.cpp](src/commands/hash_object.cpp) | `hash-object -w` — hash + store a blob |
| [commands/cat_file.cpp](src/commands/cat_file.cpp) | `cat-file -p` — decompress and print an object's content |
| [commands/ls_tree.cpp](src/commands/ls_tree.cpp) | `ls-tree --name-only` — parse and list a tree object's entries |
| [commands/write_tree.cpp](src/commands/write_tree.cpp) | `write-tree` — CLI wrapper around `utils::write_tree` |
| [commands/commit_tree.cpp](src/commands/commit_tree.cpp) | `commit-tree` — flag parsing + delegates to commit-building utils |
| [utils/write_blob.cpp](src/utils/write_blob.cpp) | Builds a blob object from a file and writes it to the object store |
| [utils/write_tree.cpp](src/utils/write_tree.cpp) | Recursively walks a directory, builds nested tree objects |
| [utils/write_commit.hpp](src/utils/write_commit.hpp) | Wraps commit content in a `commit <len>\0` header and writes it |
| [utils/utils.cpp](src/utils/utils.cpp) | `find_git_root`, hex↔raw SHA conversion, commit content formatting, timestamps |
| [utils/compress.cpp](src/utils/compress.cpp) | zlib `deflate` wrapper (`compressData`) used by every object writer |
| [externals/sha1.hpp](src/externals/sha1.hpp) | Vendored SHA-1 implementation |
| [externals/zstr.hpp](src/externals/zstr.hpp) / [strict_fstream.hpp](src/externals/strict_fstream.hpp) | zlib-backed iostreams — transparent inflate on read (used by `cat-file`, `ls-tree`) |

---

## Known Limitations

- **No `read-tree` / working-tree checkout** — objects can be written and inspected, but nothing materializes a tree object back into files on disk.
- **No refs/branches/HEAD updates** — `commit-tree` returns a commit SHA but nothing updates `refs/heads/main` or `HEAD` to point at it.
- **No index/staging area** — `write-tree` snapshots the entire working directory verbatim rather than a staged subset.
- **Symlinks are not handled** in `write_tree` (only regular files and directories).
- **Author/committer identity is hardcoded** rather than sourced from config or environment variables.
- **`ls-tree`** always sorts by name via `std::set`, which also silently de-duplicates same-named entries rather than preserving raw tree order.
