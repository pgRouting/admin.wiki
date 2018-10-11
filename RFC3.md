# pgRouting RFC 2: Handling releases and branches on pgRouting

| Item | value
| --- | ---
| RFC 3 | Handling releases and branches on pgRouting
| Author(s) | Vicky Vergara
| Status | WIP

## Summary
This document proposes how to proceed on:
- Handling releases and branches for the [pgRouting](https://github.com/pgRouting/pgrouting) repository.

As we move forward to version 3.0, and internally is reaching a more stable state.


## Details

### Naming

**Tags**
- Tag release names: `v<mayor>.<minor>.<patch>[-label]` 

- Examples:
  - [v2.6.1](https://github.com/pgRouting/pgrouting/releases/tag/v2.6.1)
  - [v2.5.0-rc]v(https://github.com/pgRouting/pgrouting/releases/tag/v2.5.0-rc)
  - v3.0.0-dev (no tag is created)

References
- [Semantic versioning](https://semver.org/)
- [creating releases](https://help.github.com/articles/creating-releases/)
- [tagging basics](https://git-scm.com/book/en/v2/Git-Basics-Tagging)
- [git tag](https://git-scm.com/docs/git-tag)
- [git verify-tag]https://git-scm.com/docs/git-verify-tag)

** Naming conventions **
- Current release: `v<M>.<m>.<p>`
- Next Mayor: `v<M+1>.0.0`
- Next Patch: ``v<M>.<m>.<p+1>`
- Next micro: ``v<M>.<m+1>.<0>`
Next release: 
  - `<mayor>`: 2
  - `<minor>`: 6
  - `<micro>`: 1
  - `v<mayor + 1>.<max minor>.<max micro>0.0`: 3.0.0
  - `<mayor - 1>`: 1
  - `<minor>`: 6
  - `<micro>`: 1

**Micro releases**
- purpose: fix `code` bugs.
- commits: In one commit
- Back port to:
  - v<mayor>.<minor>. 
  - v<mayor-1>.

Mayor release:
From last MinorMayor.minor.micro release

### Branches

| branch | contains
| -------|---------|
master | The next micro release

