# Plan: Move the backlog onto `nokori`

## Goal

`backlog/` is a `nokori` backlog: `nokori init`'s three READMEs are the only
documentation in it, `nokori create` and `nokori close` are the only way an
item is opened and closed, and every item that was in the old tree is under
`backlog/closed/`. Checked by: `nokori tree` runs over the backlog without
complaint, `git ls-files backlog` holds no `settle.sh` and no templates, and
`backlog-old/` is gone from the working tree.

The flow this replaces is the one the old `backlog/README.md` describes: an
item open directly under `backlog/`, a settled one under `backlog/done/`, a
`- Status:` line in every file, and `backlog/scripts/settle.sh` to write
`## Outcome`, set the status, move the file, commit, push, and delete the
branch. `nokori` has two states, no status field, and a `close` that moves a
file and changes nothing in it.

## Steps

- [x] Move the old tree aside with `git mv backlog backlog-old`, so every
      item keeps its history and the rename stays undoable until the last step.
- [x] Run `nokori init`, which writes `backlog/README.md`,
      `backlog/open/README.md`, and `backlog/closed/README.md` and nothing else.
- [x] Copy the closed items into the new tree: `git mv backlog-old/done/*.md`
      to `backlog/closed/`, so each keeps its content and its name.
- [x] Remove what the new flow does not have: `backlog-old/scripts/settle.sh`
      and the two templates. Confirm with a search that nothing outside
      `backlog-old/` refers to them before deleting.
- [x] Switch `Cargo.toml` from `exclude` to `include`, listing what the crate
      ships and naming `docs/` because `src/lib.rs` reads it with
      `include_str!`.
- [x] Check the result with `cargo package --list`, so the published crate is
      seen to hold `docs/` and none of `backlog/`.
- [x] Delete `backlog-old/` once nothing in it is needed.
- [x] Check the whole backlog with `nokori tree`, which walks the items and
      their links.

## Notes

This plan was written after `nokori init` had already run and after the closed
items had moved to `backlog/closed/`, so the first three steps are ticked here
rather than in an earlier commit. A repository following this plan from the
start runs them before writing the plan.

The items are moved, not rewritten. Their bodies were written under the old
flow, so they still end some sections with a `- Status:` line and they link
their neighbours as `done/...md` and the source as `../src/...`. Nothing in
`nokori` reads a status line, and the link check is `close`'s alone: a file
that arrives in `backlog/closed/` by `git mv` is not looked at, so those links
are left as they are. Rewriting 28 closed files to repair links no tool reads
would be editing records to no purpose.

`settle.sh` is not replaced. `nokori close` does less -- no commit, no push, no
branch deletion -- and that is the trade the new flow makes: closing is a file
move the user commits, not a script that reaches the remote.

The `include` list has to name `docs/` even though a crate's documentation is
often not shipped. `src/lib.rs` pulls `../docs/input-decoding.md`,
`../docs/frame-writes.md`, and `../README.md` in with `include_str!`, so a
package without `docs/` fails to build after `cargo publish`. That is the one
path this repository adds to the usual list.

If the plan turns out to be too big, the step to cut is the `Cargo.toml` one:
the backlog moves on its own, and the package contents are a separate concern
that can be its own item.

## Outcome

Every step ran, on `main`, in the working tree.

The move was silent: the closed items keep their `- Status:` lines and their
`done/` and `../src/` links, and `nokori tree` walks them without complaint
because nothing reads those. A postponed item stayed a closed one rather than
becoming an open one, since its decision was already made and the terminal it
waited on exists.

The `Cargo.toml` step was not only an `exclude`-to-`include` swap. The
`homepage` key was redundant with `repository` and `cargo package` warned
about it, so it went in the same change.

`cargo package` builds from the list, so the `include_str!` calls that read
`docs/` and `README.md` are resolved from a package that holds them.

