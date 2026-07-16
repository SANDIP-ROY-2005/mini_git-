# MiniGit — A Git Implementation in C++

[![Progress Banner](https://backend.codecrafters.io/progress/git/f5a75a5c-fb7c-4664-b9c5-68ae072639e1)](https://app.codecrafters.io/users/codecrafters-bot?r=2qF)

MiniGit is a from-scratch reimplementation of Git's core plumbing, written in modern C++ (C++23). It was built as part of the [CodeCrafters "Build your own Git"](https://codecrafters.io) challenge to understand how Git actually stores and links data under the hood.

For the full breakdown of the architecture, object formats, and code flow, see [documentation.md](documentation.md).

## Table of Contents
- [Introduction](#introduction)
- [Supported Commands](#supported-commands)
- [Installation & Setup](#installation--setup)
- [Usage](#usage)
- [Git Internals](#git-internals)
- [Project Structure](#project-structure)

## Introduction

There are broadly two types of commands in Git:
1. **Porcelain Commands** — high-level commands end users interact with (e.g., `git add`, `git commit`, `git push`)
2. **Plumbing Commands** — low-level commands that operate directly on the Git object database (e.g., `git hash-object`, `git cat-file`, `git write-tree`)

MiniGit focuses on the plumbing layer, since that's where the interesting internals (content-addressable storage, object hashing, tree/commit graphs) actually live.

## Supported Commands

| Command | Description |
|---|---|
| `init` | Initialize a new Git repository (`.git/objects`, `.git/refs`, `.git/HEAD`) |
| `cat-file -p <sha>` | Print the decompressed contents of an object |
| `hash-object -w <file>` | Hash a file's contents as a blob and write it to the object store |
| `ls-tree --name-only <sha>` | List the entry names of a tree object |
| `write-tree` | Recursively snapshot the working directory into a tree object |
| `commit-tree <tree_sha> [-p <parent_sha>] -m <message>` | Create a commit object pointing at a tree |

> **Note:** the compiled binary is named `git` (kept as-is for CodeCrafters' test harness), but it implements the MiniGit command set above rather than full upstream Git.

## Installation & Setup

See [documentation.md § Installation & Setup](documentation.md#installation--setup) for full prerequisites and troubleshooting. Quick start:

```sh
git clone <this-repo-url>
cd bhvh
./your_program.sh init
```

`your_program.sh` builds the project with CMake + vcpkg on first run and then executes the binary — see the linked section for details on installing CMake, a C++23 compiler, and vcpkg/zlib.

## Usage

```sh
./your_program.sh init
echo "hello world" > hello.txt
./your_program.sh hash-object -w hello.txt
./your_program.sh cat-file -p <sha-from-above>
./your_program.sh write-tree
./your_program.sh commit-tree <tree-sha> -m "Initial commit"
```

## Git Internals

Git operates as a **key-value store** based on three primary object types:

### Object Types Overview
1. **Blob Objects** - Store file contents
2. **Tree Objects** - Represent directories
3. **Commit Objects** - Capture repository snapshots

![types of objects](public/object%20types.png)

### Blob (Binary Large Object)
A **blob** stores the contents of a file. Its format is:

```
blob <content-length>\0<content>
```
- `<content-length>`: The length of the file content in bytes
- `<content>`: The actual file content

### Tree Object
A **tree** stores information about directories and the files they contain. Its format is:

```
tree <content-length>\0<entry>
```
Each entry in a tree object follows this structure:

```
<mode> <filename>\0<hash>
```
- `<mode>`: File mode (permissions)
- `<filename>`: Name of the file or directory
- `<hash>`: SHA-1 hash of the corresponding blob or tree object

![tree object](public/tree%20representation.png)

### Commit Object
A **commit** represents a snapshot of the repository at a specific point in time. Its format is:

```
commit <content-length>\0<commit-content>
```
The **commit content** includes:

```
tree <tree-hash>
parent <parent-hash>
author <author>
committer <committer>
<commit-message>
```
- `<tree-hash>`: Reference to the tree object representing the state of the repository
- `<parent-hash>`: Reference to the previous commit (optional for the first commit)
- `<author>`: The person who created the commit
- `<committer>`: The person who committed the changes
- `<commit-message>`: A message describing the commit

All object bodies are zlib-deflated before being written to `.git/objects/<first-2-chars-of-sha>/<remaining-38-chars>`, exactly like real Git.

## Project Structure

```
src/
├── Server.cpp              # entry point / command dispatcher
├── commands/                # one handler per CLI subcommand
│   ├── init.cpp
│   ├── hash_object.cpp
│   ├── cat_file.cpp
│   ├── ls_tree.cpp
│   ├── write_tree.cpp
│   └── commit_tree.cpp
├── utils/                   # shared object-writing & helper logic
│   ├── write_blob.cpp
│   ├── write_tree.cpp
│   ├── write_commit.hpp
│   ├── compress.cpp
│   └── utils.cpp
└── externals/                # vendored third-party single-header libs
    ├── sha1.hpp
    ├── zstr.hpp
    └── strict_fstream.hpp
```

See [documentation.md](documentation.md) for a diagram of how these pieces call into each other.
