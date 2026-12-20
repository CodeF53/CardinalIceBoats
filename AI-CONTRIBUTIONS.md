# AI contributions

These rules apply to any AI agent or tool making changes in this repository, and to anyone
submitting a contribution produced with AI assistance.

## 1. Language

When generating text of any kind, use the ASD-STE100 rules.
The vocabulary may be extended, but only with terminology about computer science and Minecraft
modding!

## 2. Authorization

- Make only the change you were asked to make. No drive-by refactors, renames, reformatting or
  "while I was here" fixes. Report what you noticed; do not act on it.
- Do not edit, create or delete files unless explicitly instructed to.
- Do not perform write git operations (commit, stage, push, merge, rebase, tag, branch changes)
  unless explicitly instructed to.
- Never rewrite published history. Never force-push.

## 3. Remotes

Push only to `origin`, naming the remote and the ref explicitly
(`git push origin refs/tags/vX.Y.Z`). Never `git push --tags`, never a bare `git push`. Other
remotes are mirrors and are updated on the maintainer's schedule.

## 4. Honesty about verification

- State what you verified and how. A green build means it compiles, nothing more — there are no
  automated tests.
- Do not claim something works unless you ran it. Say what was not checked.
- When reading Minecraft or modloader APIs, name the exact version you read them from.
- Do not assume how code behaves. Before you make a statement about the behaviour of code (this
  project, a library, a Gradle plugin or Gradle itself) or build on it, read the source. If you did
  not read the source, say so and read it first. General knowledge is not a source.

## 5. Copying or moving platform directories

When copying or moving a platform/version module directory, move **the whole directory**,
not just the files git knows about.

Do not use `git archive`, `git ls-files`, or `rsync` with `--exclude` filters to reproduce a
module. Use a plain recursive copy (`cp -a`) or `git mv` for the whole directory, then fix up
only what genuinely differs (version properties, symlink targets).

**Why:** a module directory contains more than tracked sources — untracked local
configuration, generated sources, `runs/` state, and empty directories that exist because a
source root or symlink target is expected to be there. Filtering by git status or by an
exclude list silently drops them, and the module then fails in ways that look unrelated to
the copy.

The same applies in reverse: do not delete "empty" directories as cleanup. An empty
directory under a platform module is usually a source root the build plugin registers
unconditionally, or the parent of a symlink.

After moving or renaming anything a symlink points at, verify that every
`src/shared`, `src/minecraft` and `src/modloader` link resolves to a directory containing the
expected files — "no dangling links" is not sufficient, since `git mv` onto an existing
directory nests instead of renaming.

## 6. Code style

### Control flow

Prefer nested `if`s over early-return guard clauses. Do not restructure a method into a
sequence of `if (!condition) return;` statements to keep the body flat — nest the positive
conditions instead, so the code reads as the conditions under which the work happens.

Complex boolean expressions are allowed and preferred over splitting one condition across
several guards. Combine with `&&` / `||` and parentheses rather than adding early exits.

```java
// yes
if (delay > 0 && cheatsEnabled) {
    if (removeCooldown || (player != null && player.getAbilities().instabuild && instantMining)) {
        delay = 0;
    }
}

// no
if (delay <= 0) return;
if (!cheatsEnabled) return;
if (removeCooldown) {
    delay = 0;
    return;
}
```

### Line length

Maximum line length is **220** columns. Don't wrap a condition or a call chain that fits
within it — a long single line is preferred over an artificial break.

Both rules apply to Kotlin and Java alike.

## 7. AI-assisted contributions

CardinalIceBoats follows the Linux kernel project's [guidelines for AI coding assistants](https://docs.kernel.org/process/coding-assistants.html). Before submitting AI-assisted code, read [.agents/ai-coding-assistants.md](.agents/ai-coding-assistants.md). Key rules:

- **No `Signed-off-by` from AI.** Only the human submitter may sign off on the Developer Certificate of Origin. One exception: automation a maintainer operates signs off with *that maintainer's* identity, since no other human submitter exists to certify it. See [.agents/ai-coding-assistants.md](.agents/ai-coding-assistants.md).
- **No `Co-Authored-By: <AI>` trailers.** The human contributor owns the change.
- **Use an `Assisted-by:` trailer** to attribute AI involvement. Format: `Assisted-by: AGENT_NAME:MODEL_VERSION`.
- **The human submitter is responsible** for reviewing, testing, and understanding every line of generated code.
- **Keep the change to one purpose.** Large AI-generated changes spanning many files will be closed.

These trailer rules also apply to every commit an agent creates when instructed to commit (section 2), not only to pull requests.
