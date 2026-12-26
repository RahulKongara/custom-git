# Overview
custom-git is a small Git clone in Python. It defines 15 commands and uses only the standard library. It follows Git's own on-disk format, and real Git can open a repository made by `wyag init`.

**Current state:** all the code is in place, but only the object, ref and tag commands work. Commands that read a tree or a non-empty index hang or crash.

The idea behind the whole program is that Git is a key-value store with a few naming layers on top:
- **Objects** hold content. Each is stored under the SHA-1 hash of its own bytes.
- **Refs** are small text files that give a hash a readable name, such as `master`.
- **The index** (staging area) lists the files that will make up the next commit.

| File         | Role                                                                   |
| ------------ | ---------------------------------------------------------------------- |
| `wyag`       | Three-line launcher that calls `libwyag.main()`                        |
| `libwyag.py` | Everything else: parser, commands, classes, file formats (1,350 lines) |
| README.md    | Design-Explainer doc                                                   |

# Architecture
The code has one module but clear layers, and each `cmd_*` function is the seam between the command line and the core.
![[architecture_img.png]]

A `cmd_*` function takes the parsed arguments as its only parameter. `main()` chooses which one to call by matching on `args.command`. The core functions below it take a `GitRepository` instead, so they can call each other without touching the command line.

`cmd_init` and `cmd_hash_object` without `-w` are the exceptions: they don't need an existing repository. Every other command starts with `repo_find()`, which walks up from the current directory until it sees a `.git` folder.
## Repository and object store
### GitRepository
`GitRepository` holds two paths, `worktree` (your files) and `gitdir` (the `.git` folder), plus the parsed config. Its constructor rejects a folder without `.git`, or a `repositoryformatversion` other than 0. `repo_create()` passes `force=True` to skip those checks, since nothing exists yet.

Three helpers build every path inside `.git`:
- `repo_path()` joins the path and does nothing else.
- `repo_dir()` checks the folder exists, and creates it if `mkdir=True`.
- `repo_file()` does the same for a file's parent folder.

### How an object is stored
Every object is written the same way by `object_write()`:
1. Serialize the object to bytes.
2. Put a header in front: type, space, length, null byte.
3. Hash header and data together with SHA-1. This hash is the object's name.
4. Compress with zlib and save to `.git/objects/`, using the first two hash characters as the folder and the other 38 as the filename.

For example, a file containing `hi` and a newline becomes `blob 3\0hi\n` and hashes to `45b983be...`, the same value real Git gives. Identical content always gets the same name, so it is stored once. `object_read()` reads objects back through `object_read_raw()`, which undoes these steps and checks the length. If no loose file exists, it looks in the packfiles instead.
### Object types

| Class       | Contains                                     | Parsed by                      |
| ----------- | -------------------------------------------- | ------------------------------ |
| `GitBlob`   | A file's raw bytes, with no filename         | Nothing, stored as is          |
| `GitTree`   | One folder: mode, name and hash per entry    | `tree_parse`, `tree_serialize` |
| `GitCommit` | Tree hash, type, tag name, tagger, message   | Inherits from `GitCommit`      |
| `GitTag`    | Target hash, type, tag name, tagger, message | Inherits from `GitCommit`      |

All four extend `GitObject`, which calls `deserialize()` when given data and `init()` when creating an empty object.

"kvlm" means key-value list with message, the text format commits and tags share. The parser returns a dictionary with the message under the key `None`. A repeated key, such as two `parent` lines in a merge, becomes a list. Key order is kept because changing it would change the hash.

### Packfiles
A packfile holds many objects in one file and stores some of them as deltas, which are instructions for rebuilding an object from a similar one. Real Git packs objects during `git gc`, clones and fetches, so pack support is what lets custom-git read most real repositories.

Each pack is a pair of files in `.git/objects/pack/`, named after the pack's own SHA-1:

| File              | Contents                                                                                                                              |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| `pack-<sha>.pack` | `PACK`, version 2 and an object count; then each object as a type-and-size header and zlib data; then a SHA-1 of everything before it |
| `pack-<sha>.idx`  | Version 2 index: a 256-entry fanout table, then sorted SHAs, CRC32s and offsets into the pack, then two checksums                     |
To read a packed objects:
1. `pack_find()` reads each `.idx` with `pack_index_read()`, which returns a dictionary from SHA to offset.
2. `pack_object_read()` seeks to that offset and decodes the header: 3 bits of type, then the size in 7-bit groups.
3. Types 1 to 4 (commit, tree, blob, tag) are whole objects, so the data is just decompressed.
4. Type 6 (`OFS_DELTA`) names its base by how many bytes back it sits in the same pack. Type 7 (`REF_DELTA`) names its base by SHA, which can be anywhere.
5. The base is read the same way, recursively, so delta chains work. `delta_apply()` then rebuilds the object.
A delta starts with two sizes, the base's and the result's, then a list of instructions:
- **Copy** (top bit set): copy a range of the base. Four bits say which offset bytes follow, three say which size bytes follow, so zero bytes are left out.
- **Insert** (1 to 127): the next that many bytes go into the result unchanged.
Opcode 0 is reserved and raises an error. Writing packs is covered under `repack` in Commands.
## Refs, index and ignore rules
### Refs and name lookup
A ref is a file holding either a hash or `ref: ` and the path of another ref. `ref_resolve()` follows that chain until it reaches a hash. HEAD normally points to a branch, and the branch file holds the commit hash.

`object_find()` turns whatever the user typed into one hash:
1. `object_resolve()` collects every match: `HEAD`, a full or short hash (4 characters or more), a tag, a branch, or a remote branch.
2. No match, or more than one, raises an exception.
3. If the caller asked for a type, it follows links to reach it: a tag to its target, a commit to its tree.
Step 3 is why `ls-tree HEAD` can accept a commit here a tree is needed.
### The index
The index is a binary file, `.git/index`, with one entry per tracked file. It is a flat list of fill paths, unlike trees, which are nested. The code supports version 2 only.

| Part              | Size     | Content                                                        |
| ----------------- | -------- | -------------------------------------------------------------- |
| Header            | 12 bytes | Signature `DIRC`, version, entry count                         |
| Entry, fixed part | 62 bytes | Timestamps, device, inode, mode, owner, size, SHA-1, flags     |
| Entry, name       | Varies   | UTF-8 path and a null byte, padded so entries align to 8 bytes |

The timestamps let `status` skip unchanged files: it re-hashes a file only when its time differ from the entry.
### Ignore rules
`gitignore_read()` load two kinds of rules into a `GitIgnore` object:
- **Scoped** rules come from `.gitignore` files in the index and apply to their folder and below.
- **Absolute** rules come from `.git/info/exclude` and the global `git/ignore` file.
Scoped rules are checked first, from the file's own folder up to the root. Within one rule the last matching line wins, which is how `!pattern` can re-include a file. Because rules are read from the index, a `.gitignore` has no effect until it is added.
## Commands
Nine of the 16 commands work fully or partly. Status comes from running each one on Linux against a scratch copy, in repositories made by `wyag` and by real Git, including repositories Git had packed. Results are as of 23 December 2026.

| Command                           | What it does                                                             | Status         |
| --------------------------------- | ------------------------------------------------------------------------ | -------------- |
| `init [dir]`                      | Creates the `.git` folder, HEAD and config                               | `works`        |
| `hash-object [-w] [-t type] file` | Prints a file's hash; `-w` also stores it                                | `works`        |
| `cat-file type object`            | Prints an object's content, from a loose file or a pack                  | `works`        |
| `log [commit]`                    | Prints history as a Grpahviz graph;                                      | `partly works` |
| `show-ref`                        | Lists every ref with its hash                                            | `works`        |
| `tag [-a] [name] [object]`        | Lists tags, or creates one; `-a` makes a tag object                      | `works`        |
| `rev-parse [--wyag-type t] name`  | Turns a name into a hash                                                 | `works`        |
| `ls-tree [-r] tree`               | Lists a tree's entries                                                   | `works`        |
| `checkout commit dir`             | Writes a commit's files into an empty folder                             | `works`        |
| `ls-files [--verbose]`            | Lists the index                                                          | `works`        |
| `check-ignore path...`            | Prints the paths that are ignored                                        | `works`        |
| `status`                          | Compares HEAD, index and working fles                                    | `works`        |
| `add path...`                     | Stages files                                                             | `works`        |
| `rm path...`                      | Unstages files and deletes them from disk (not on windows)               | `works`        |
| `commit -m message`               | Records the index as a commit                                            | `works`        |
| `repack [-d]`                     | Packs all loose objects into one packfile; `-d` deletes the loose copies | `works`        |

The test covered a repository made by wyag init, one cleaned up by `git gc`, and a `git clone`. In each, files were added, committed, removed and tagged, then checked with `git fsck --full`, which found nothing wrong. The root tree from `wyag commit` matched `git write-tree`, and the packs from `wyag repack` passed `git verify-pack`.

The walkthroughs below describe what the code does.
### What `add` does
1. Calls `rm()` with `delete=False`, which drops any old entries for these paths and leaves the files alone.
2. Checks each path is a file inside the working tree.
3. Hashes each file and stores it as a blob.
4. Builds a `GitIndexEntry` from the hash and the file's `os.stat()` data.
5. Writes the whole index back.
### What `commit` does
1. `tree_from_index()` groups the flat index entries by folder.
2. It handles the longest paths first, so each subfolder's tree is written before its parent needs the hash. The last tree written is the root.
3. `commit_create()` builds a commit with that tree, the current HEAD as parent, the author from the global Git config, and the message.
4. The active branch file is overwritten with the new commit's hash. HEAD still points to the branch, so history moves forward.
### How `status` compares

| Section printed               | Comparison                                                    |
| ----------------------------- | ------------------------------------------------------------- |
| Changes to be committed       | HEAD's tree, flattened by `tree_to_dict()`, against the index |
| Changes not staged for commit | The index against files on disk                               |
| Untracked files               | Files on disk that are neither in the index nor ignored       |

### What `repack` does
1. `objects_loose()` lists every loose object.
2. `pack_write()` loads them and sorts by type, then largest first, so similar objects sit near each other.
3. For each object of 50 bytes or more, it tries the previous 10 objects of the same type as bases. Bases already at the end of a 50-long delta chain are skipped.
4. The smallest delta is kept only if it is under half the object's size. It is written as an `OFS_DELTA`; otherwise the whole object is written.
5. The pack ends with a SHA-1 of its contents and is named after it. The `.pack` is written before the `.idx`, so an index never points to a missing pack.
6. With `-d`, the loose files are made writable (Windows refuses to delete read-only files), deleted, and their empty folders removed.
`delta_create()` finds matches by indexing the base in aligned 16-byte blocks. At each position in the new object it looks up the next 16 bytes, then extends any match forwards and backwards. This is simpler than Git's search, which can start a match at any byte, so it finds fewer matches.

# Modules

| Module name    | Purpose                                                                        | Documentation                                                            |
| -------------- | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `argparse`     | Python module to parse command-line arguments.                                 | [argparse-docs](https://docs.python.org/3/library/argparse.html)         |
| `configparser` | Python module to read and write configuration files in Microsoft's INI format. | [configparser-docs](https://docs.python.org/3/library/configparser.html) |
| `datetime`     | Used for date/time manipulations.                                              | [datetime-docs](https://docs.python.org/3/library/datetime.html)         |
| `grp`, `pwd`   | To save owner/group id of files (not available in windows).                    |                                                                          |
| `fnmatch`      | Python module to match filenames against patterns like `*.txt`.                | [fnmatch-docs](https://docs.python.org/3/library/fnmatch.html)           |
| `hashlib`      | Python module to hash values.                                                  | [hashlib-docs](https://docs.python.org/3/library/hashlib.html)           |
| `ceil`         | Math function to round-off.                                                    | [math-docs](https://docs.python.org/3/library/math.html)                 |
| `os`           | Module to provide file system access.                                          | [os-docs](https://docs.python.org/3/library/os.html)                     |
| `re`           | Module to handle regular expressions.                                          | [re-docs](https://docs.python.org/3/library/re.html)                     |
| `sys`          | Module to access cmd.                                                          | [sys-docs](https://docs.python.org/3/library/sys.html)                   |
| `zlib`         | Module to help compress files.                                                 | [zlib-docs](https://docs.python.org/3/library/zlib.html)                 |
