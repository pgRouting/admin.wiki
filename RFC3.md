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
  - [v2.5.0-rc](https://github.com/pgRouting/pgrouting/releases/tag/v2.5.0-rc)
  - v3.0.0-dev (no tag is created)

References
- [Semantic versioning](https://semver.org/)
- [creating releases](https://help.github.com/articles/creating-releases/)
- [tagging basics](https://git-scm.com/book/en/v2/Git-Basics-Tagging)
- [git tag](https://git-scm.com/docs/git-tag)
- [git verify-tag](https://git-scm.com/docs/git-verify-tag)

**Naming conventions**
- _Current release_: `v<M>.<m>.<p>`
- _Next Mayor_: `v<M + 1>.0.0`
- _Next minor_: `v<M>.<m + 1>.<0>`
- _Next Patch_: `v<M>.<m>.<p + 1>`

### Patch releases
- purpose: fix code bugs in **official** functions.
- commits: **In one commit**
- Do in:
  - _Current release_ `v<M>.<m>.<p>`
    - Create a Next patch`v<M>.<m>.<p + 1>`
  - Back port to:
    - For all minors <m> within 2 years: `v<M>.<m>.<p>`
       - Create a next patch `v<M>.<m>.<p + 1>`
- Create tags:
  - starting from the lowest version up to the _current release_.
  - preferably on the same day (because of the way GitHub marks the latest release)

**Example**: if v3.2.1 has a bug
- fix is on v3.2.2 with commit number `xxxxxxxx`
- back port to: v3.1.p creating v3.1.p+1 (if it has the same bug)
- back port to: v3.0.p creating v3.0.p+1 (if it has the same bug)
- back port to: v2.6.p creating v2.6.p+1 (if it has the same bug and is within 2 years)
- back port to: v2.5.p creating v2.5.p+1 (if it has the same bug and is within 2 years)
- tags are created in this order: v2.0.p+1 then v2.1.p+1 then v3.2.2

**Back Porting**
- After pumping up the version:
  - `git cherry-pick xxxxxxxx`

References
- [git cherry-pick](https://git-scm.com/docs/git-cherry-pick)


### Minor releases
- Purpose:
  - Add experimental functions.
  - Add proposed functions.
  - Deprecate functions.
  - Move up from experimental to proposed functions
    - Normally because a code changes that include:
      - fixing bugs of experimental or proposed functions
      - Adding tests
- Commits: As many as needed
- No back porting is performed.

### Mayor releases
- purpose
  - Move up experimental functions to proposed functions 
  - Move up proposed functions to official functions
  - Remove deprecated functions, add them to legacy file(s)
- Commits: As many as needed
- No back porting is performed.

### Releases plan

- Every 2 years have a **Mayor** release
  - _Proposed_ functions moves up to **official**
  - _experimental_ functions moves up to **official**
  - Remove deprecated functions
- Every 6 months (March, September, March) within the 2 years have a **Minor** release
  - _experimental_ functions moves up to _Proposed_
  - _Proposed_ functions moves down to _experimental_
  - add new _experimental_ or _Proposed_ functions
  - Deprecate functions
- March releases:
    - Adds GSoC previous year functions as Experimental


Example:

| Release | kind | date | 
| ---- | ------ | ------- 
| v3.0.0 | Mayor | September 2019 
| v3.1.0 | Minor | March 2020
| v3.2.0 | Minor | September 2020
| v3.3.0 | Minor | March 2021
| v4.0.0 | Mayor | September 2021






### Branches

| branch | contains
| -------|---------|
master | The next micro release

