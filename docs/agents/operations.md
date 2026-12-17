# Dragging, memory experiments and undo

## A drag does not survive a workspace switch

Reported on 2026-09-22 (PR #186) as a drag from Flea into a terminal on another workspace pasting
nothing, and measured on the reporter's box: Flea 0.3.1, Hyprland 0.56.2, ghostty 1.3.1 as the drop
target, a uinput pointer. The payload is fine: `ui/js/Drag.js` `mimeFor` offers `text/uri-list` and
`text/plain`, and ghostty pastes the path. A drag onto the same workspace landed, and so did one onto
a terminal on the other monitor. A drag that switched workspace mid-gesture landed nothing.

That case is Hyprland's by construction. `CMonitor::changeWorkspace` (`src/output/Monitor.cpp:1454-1458`
at v0.56.2) calls `releaseAllMouseButtons()` on every non-internal workspace change, and a Wayland drag
ends on the button release, so the drop happens wherever the pointer is at that instant. After
`Drag.active = true` in `ui/FileDrag.qml` the compositor owns the gesture; Nautilus and Chromium lose
the same drag. Hyprland issue #15994 reports the call. The README tells users to bring the target
workspace up before lifting the file.

Two things a reproduction meets: ghostty's paste protection raises "Potentially Unsafe Paste" when the
terminal has no bracketed paste, which reads as a failed drop, and a press taken from an IPC centre can
land on the column header rather than the row, so read a screenshot before calling a drag failed.

## Backend memory levers that were measured and dropped

Measured on 2026-08-30 by Plan 5's Task 5b, warm, against a backend driven over its own wire with
THP disabled in the child exactly as the shipped launcher leaves it. Every `Pss` here is
`smaps_rollup`'s `Pss` in KiB; divide by 1024 for MiB, and never subtract these against a figure
taken with a divisor of 1000.

**Read "The listing arena returns to the OS" before this section.** The glibc threshold lever is
NOT in this list: it SHIPPED, and the first round of this task wrongly recorded it here as a null.
The measurement that produced the null opened one large directory and then a small one, and that
sequence is structurally incapable of showing the ratchet, because the ratchet only strands the
NEXT large allocation and there was never a second one. **A null is only as general as the
sequence that produced it.**

**Building the thumbnail `Pool` lazily is worth 0.042 MiB and about 0.32 ms, and both are below
anything that matters.** Once the duplicate table parse is gone (see "Thumbnail pool") all that
eager construction still costs is four worker threads blocked on a condvar. Measured by building the
same tree at `THUMB_WORKERS` 1 instead of 4: three fewer threads move `Pss` from a 1337 KiB median
to 1305 over nine interleaved pairs, about 10.7 KiB a thread, so four are about 43 KiB, which is
0.9 percent of the 4957 KiB the backend holds on the scale fixture. The startup half of the cost
was measured separately over forty interleaved pairs, fork to the first `listed` line: 3.3665 ms
against 3.1281, so three threads are 0.238 ms and four are about 0.32 ms, against a 77 ms startup
budget. The sign split is 35 of 40. The 202,800 KiB of `VmSize` those three threads also give back
is glibc arena and stack reservation with zero resident pages.

**Nothing blocks the laziness, and that was checked before it was dropped.** There is no recorded
reason for the eager construction anywhere: not in `9d26434`, which introduced it, and not in this
file. The nearest constraint is `run.rs`'s note that the workers hold `Sender<Done>` clones so the
forwarder can never see a disconnect, and that survives trivially by holding the original sender
until the pool is built. Nor is there a race, because `worker` only waits on the condvar while the
queue is empty, so a job pushed before a worker has run is found on that worker's first lock. It
is dropped on its size alone.

**`glibc.malloc.arena_max=1` is not a memory lever.** It removes 393 MiB of `VmSize`, 410,988 KiB
down to 17,904, which is arena address-space reservation with zero resident pages. Its effect on
`Pss` was 1374 against 1394 KiB on a **single** unpaired sample, which is one sample and is not
evidence of a direction; a second party's single sample pointed the other way. It is recorded
here only as the control that proves this box reads `GLIBC_TUNABLES` at all.

## Write operations and the undo journal

Ten of the main backend's requests write. Seven are file operations of their own: `transfer`,
`transfercancel`, `trash`, `rename`, `duplicate`, `mkdir` and `undo`; a New File from the menu writes
through `menuaction` and journals `MadeFile` (`opsdispatch.rs` `do_newfile`), and `archive` and
`convert` write below. Two helpers write on command loops of their own and journal nothing: the trash
browser's `restore` and `delete` (`trashbrowse.rs`, `trashdelete.rs`) and the permissions dialog's
`apply` (`permissions.rs`).
`docs/protocol.md` carries the wire; this is the part a reader of the code needs that the wire does not
say.

**A write names its files once, when it arrives.** The viewport's read requests (`window`, `thumb`, `dirsize`) name
a row of the current listing, because a viewport is a fact about the listing. A write outlives the
listing it started from: a copy of a large tree is still running when the user navigates away, and a row
index would name a different file by then. So a write resolves whatever names its files once, when the
request arrives, and never consults the listing again: absolute paths are taken as they are, and the
`rows` forms of `trash` and `transfer` are resolved against the listing in force at that moment. Those
rows carry the number of the listing they were read in, as do `paths` and `menuaction`, and
`rowguard.rs` refuses a number that is no longer in force (see "The listing swap"). `collisions`, the read a paste asks before its write, names
its sources the way the `transfer` it precedes will: paths, rows resolved at request time exactly as
the transfer's are, or a menu's captured selection.

**One of `transfer`, `trash` or `duplicate` runs at a time.** `opsdispatch.rs` holds `Ops::running`, and a second `transfer`,
`trash` or `duplicate` while one is live answers an `error` line rather than queueing. The reason is the
surface, not the backend: the operations design gives transfers the status bar's single transient slot,
so a second concurrent operation would have nowhere to report itself. `rename` and `mkdir` are exempt because
neither spawns at all. An `archive` or a `convert` never claims the slot either: `Ops::claim_id` numbers them
and they run alongside by design, so the cap was never one write of any kind.

**`rename` and `mkdir` run on the loop's thread, the other three spawn.** Both normally take one
syscall, but neither compatibility path below is one: an rclone directory rename copies the whole
tree and a GVFS WebDAV rename copies whatever the path is, file or tree, before removing the source,
inline on the loop's thread. That is an unbounded network transfer in the one place nothing else can
run. A 40 GB rclone folder is downloaded and re-uploaded through FUSE with no progress, because the
copy's byte sink is discarded, and with no way to cancel, because its flag is a fresh `AtomicBool`
nothing can set; the loop is the only writer of stdout, so the application is frozen rather than
slow for the whole transfer. The copied tree also lands with new modification times, since the crate
has no dependencies and the copy sets none, so a Date Modified column or sort shows when the copy
ran rather than the file's own history. **The alternative to this freeze is not data loss, and any
sentence saying it is has been wrong.** `duplicate` and `transfer` already spawn and report through
`Event::Op`, and `rename` could do the same while still building its target through the exclusive
copy primitives: spawning the copy and refusing to replace a raced destination are independent
choices, so taking the first has never required giving up the second. Spawning was not taken here
because a spawn that answers this complaint needs the progress and the cancel the inline copy throws
away, which turns `rename` from answer-once into started, progress and done and puts it in the
one-at-a-time `running` slot `do_rename` has never claimed. That is a wire-contract change on the eve
of a release, on the one unit that has already taken five review rounds, one of which produced a
data-loss defect, and hard rule 6 would then want every state of that new asynchronous path
exercised live. Say the cost plainly rather than burying it: for a large rclone
directory this build is worse than the one before it, which failed the rename with a sentence
instead of hanging the window. Spawning the copy is the first item of the next release.
`trash` shells to `gio` twice for the list diff plus once to trash; `duplicate` may copy a
whole tree; a `transfer` is unbounded. Those three send their results back through `Event::Op`,
joined onto the loop's receiver exactly the way the thumbnail pool's `Event::Thumb` already is, so
the loop stays the only writer of stdout.

**Every write creates its target exclusively, and this is the module's whole safety story.** A file copy
opens with `create_new`, a directory copy and a `mkdir` use `create_dir`, a symlink copy uses `symlink`, and a rename
or a move uses `renameat2` with `RENAME_NOREPLACE`. None of them can destroy a file that is already
there. Two compatibility paths belong only to `rename` and its undo, and both copy rather than replace.
rclone 1.75 returns `EINVAL` for `RENAME_NOREPLACE` on a directory under a mount identified exactly
as `fuse.rclone` in `/proc/self/mountinfo`, and GVFS returns `EIO` for a rename under a
`/run/user/*/gvfs/dav:` WebDAV mount. Ordinary rclone directory rename is never used because it was
proven to replace even a non-empty target. `renamecompat::rename_path` instead builds the target
through the existing exclusive copy primitives, removes the source only after the copy completes,
and uses the same path for undo. A copy failure removes only the partial target this operation
created. **When that removal itself fails, nothing tells the operator what was left behind.** The
error answers `where` of `rename`, which `ui/js/Errors.js` words as one of its two ordinary rename
sentences, neither of which mentions a leftover, and which `ui/PaneWire.qml` does not re-read the
listing on, so the partial tree sits on disk unmentioned until some later listing shows it. The
honest repair is a distinct wire kind, deferred beside the sibling case R14 already recorded rather
than added at round six. A source-removal failure takes the copy back only on proof
the source survived whole: a source that still stats as anything but a directory after the failed
removal, because `remove_file` removes every other kind with one unlink that either takes effect or
does not. That case removes the copy
again, or reports that it could not, and answers `rename` either way. Every other state keeps the
complete target copy, because `remove_dir_all` stops at its first failure and a source that no longer
stats, already gone or unstattable, proves nothing on the flaky mounts this path exists for. **When
taking the copy back also fails, the copy stays under the new name and nothing tells the operator
that either.** The error line does carry it in `path`, but `ui/js/Errors.js` words `rename` as one of
two fixed sentences that reproduce neither `path` nor `msg`, and `ui/PaneWire.qml` does not re-read
the listing on it, so the duplicate sits on disk unmentioned until some later listing shows it,
exactly as the partial target above does. Every other filesystem,
error and `rename_noreplace` caller stays on the atomic syscall. Mountinfo's escaped mount point is decoded and the deepest
enclosing mount wins, so a nested non-rclone mount cannot inherit the exception.
That kept copy answers `rename-kept` rather than `rename`, because the rename half
succeeded and the name it came from may be whole, a remnant, or already gone. The error line names the source in `path` and carries the removal's own message in `msg`;
neither field names the target. `ops::rename` records nothing for it, because only its `Ok` arm
carries a step list, and `do_undo` never pushes at all, so no undo in either direction removes the
kept copy: `remove_any` answers with one error and no account of how far `remove_dir_all` got, so the
source may be whole, a remnant, or already gone, and the backend cannot say which.
`ui/PaneWire.qml` re-reads the listing on that kind instead, since the pane would otherwise draw one
row beside a sentence the listing denies. `undo` reverses a rename through the same call and answers
the same kind, so the sentence names no direction, warns that the name the copy came from may now be
incomplete, and leaves the refreshed listing to show which names are on disk. The journal spends its
entry either way, because a failed reversal that stayed would block every older undo behind a step
that keeps failing.
corner: the copy is not snapshot-isolated, so a source replaced after the copy completes is destroyed
by the removal that follows, and a concurrent write into the operation-created partial target is lost
with it; both are accepted rather than defended against.
corner: `remove_any` removes a directory with `remove_dir_all`, which stops at its first failure, so
the name a kept copy came from may be left whole, half emptied, or already gone; the sentence
promises the copy only, says that name may now be incomplete, and tells the operator to check it
before deleting anything. Removing the duplicate is the operator's call, not Ctrl+Z's.

**The journal records only what an operation created or moved.** `undo.rs`'s `Step` has five shapes the
product writes: `Moved` (rename back), `Copied` (remove the copy while its root still has the identity,
ctime included, recorded when the step was journaled and nothing inside it is newer), `MadeDir` (remove it
while it is still empty, because whatever is inside it now was put there by someone else), `MadeFile`
(remove it while it is still the untouched empty file) and `Trashed` (restore it, written by a trash and
by a transfer that replaced an item, ahead of that item's own step); `Created` exists only
for the tests that drive undo's own ladder. A path an operation merely read is never recorded, so an undo
cannot delete a file the operation did not put there once the step is journaled. An operation
whose step list is empty is not pushed at all, so a refused rename leaves nothing to undo. Steps reverse
newest first, and a failing step stops the rest rather than half-reversing. A copy that fails short of a
cancel (ENOSPC, EPERM, a socket deeper in the tree) leaves the partial destination it created on disk,
because removing it on a transient error would destroy data, and `copyfile.rs` reports that path in
`Progress.partial` so `transfer` and `duplicate` journal it as a `Copied` step. Undo removes that tree
only while nothing inside it is newer than its root, and a tree copy that failed after writing any file
inside it usually is, one ctime tick being enough, so undo leaves it in place and names the newer file;
that is v0.3.2's behaviour, and `tests` pin the removal only for a partial holding nothing.
0.3.3 tried bumping the root's ctime on failure and reverted it, because the bump also blessed a file
another writer had put inside mid-copy and undo deleted it; closing the gap safely needs the copy to
record each path it created. A destination that already existed is never reported, because nothing was
created there.
corner: a copy is not snapshot-isolated: a file another writer puts inside the tree while a copy succeeds,
or directly in its root while one fails, is not newer than the recorded root and goes with the tree.

**A paste or a drop onto names that exist asks once, and the answer covers only what was asked.**
Before it sends a transfer, `ui/CollideHost.qml` sends `collisions`, which `collide.rs` `ask_beside` serves
read-only: the sources whose name `dest` already holds, each kept in `Ops::question` with the identity
of the item at that name, the latest question only. The transfer then carries `collide` and
`collideId`, and `collide.rs` `Policy::place` applies the choice to an item only while that question
listed its source for this destination and the name still holds the same item (device, inode, type).
Every other existing name goes on to the exclusive create and is refused by it exactly as before, which
is the whole race story: a name that appears while the card is open is never replaced, kept or skipped.
Keep both is `ops.rs` `free_copy_path` worked out in `dest`, the name Duplicate gives. Skip counts the
item in `skipped` with no item line, the way a cancel counts one it never started. **Replace never
deletes: it trashes, then creates exclusively.** `collide.rs` `replacing` runs `trash.rs` `trash` on the
item already there and pushes its `Trashed` step, then the ordinary transfer pushes its `Copied` or
`Moved` step into the same entry, so one undo removes the incoming item and then restores the old one to
its name. A transfer that fails with nothing holding the name, a cancel included, restores the old item
at once and drops its step, so a refused copy leaves the destination as it found it. When that restore
fails, the step stays for undo and the item's error says the old item is still in Trash, a cancel's
too, and that item counts as failed rather than skipped, since its name no longer holds what it held,
while the transfer still reports the cancel. A partial copy holding the name keeps
both steps, and undo meets the partial under the journal rule above: removed only while nothing inside
it is newer than its root. A tree copy that failed after writing any file inside it usually is newer, so
undo stops at the partial and spends the entry, and the old item stays in Trash for the trash browser
to restore. A folder is replaced whole, the old one going to Trash, and never merged. A trash that
refuses (a mount with no trash of its own, no `gio`) fails that item and touches nothing. An item
already there that holds any source the batch names, its own or another item's, is refused rather than
trashed with that source inside it, whatever order the batch runs in; so is one an incoming symlink
resolves to now, or whose text leads back to that name once the link sits there, which `collide.rs`
`walk` looks up as the kernel would, through any other link on the way, because the copy would be a link
to itself; a lookup that passes 40 links without reaching that name is its own outcome, let through like
a dangling link, since the kernel refuses it either way and the old item waits in Trash for undo.
Skip's items are left out of the sweep's
batch total too, by the same test `Policy::place` applies (the question listed the source and the name
still holds that item), run on the sweep's own thread, so the time left counts only what will move.
`redo.rs` learned one rule for it: a step whose destination an earlier `Trashed` step of the same entry
vacates skips the up-front "destination already exists" check, and meets it again right before it
runs, after that trash; the up-front pass collects those names as it goes and checks the cancel flag
per step, so a redo of a 100,000-item copy stays linear and can be stopped before its first item.
**The question runs beside the loop.** `collide.rs` `ask_beside` captures a menu's selection on the
loop's thread, because the close that expires it may be the very next request, and does the rest on a
thread of its own: measured on the aarch64 build container, 0.9 s for 100,000 local sources (the list
alone 0.13 s), and a network mount pays a round trip per `lstat`. The answer comes back as
`OpMsg::Asked`, and `landed` keeps it only if no later question was asked meanwhile, and only then is
its line written: an earlier question that finishes after a later one was asked is dropped unanswered,
the way a superseded listing's result is. The client asks one question at a time: `ui/CollideHost.qml` refuses a second while one is in
flight or its card is open, and says so in the status bar (`Collide.refusal`), rather than overwriting
the waiting transfer, which used to drop the first one without a word. **Any `collide` value
also settles the same-folder case**: a copy into its own folder takes Duplicate's name without a
question, and a move onto itself is counted in `skipped` with no error and no journal step; without
`collide` both still fail `already in that folder`, so the TUI and older clients are unchanged. The
card is `ui/CollideConfirm.qml` on `ui/TrashConfirm.qml`'s card, keys and look, with Keep both focused
because it is the one choice that changes nothing already there; the cut a paste spends leaves the
clipboard only when its transfer is sent, so Cancel keeps it. Paste, move-paste and both drop paths
ask, the shelf's drop asking about the paths its drag carries while its token still names what moves,
and so do the menu's Copy to, Move to and Move to Dropbox, one behaviour wherever a destination is
picked. Their question carries the `menuId`, and `collide.rs` keeps the menu's selection and
destination as the question saw them, because Copy to closes its dialog right after it approves, and
that close expires the live selection before the answer lands; `menu_sources` hands the transfer that
capture, with its identities still checked per item. Move to Dropbox lost its own "Moving N items to
Dropbox" sticky with this, because a move waiting on the card would have left it standing after a
Cancel; transferstarted names the move a moment later. The shelf's own `flea shelf` actions and the
TUI pass no choice and refuse as before. **The pane does not navigate behind the card**:
`ui/js/Nav.js` `mouseBack` refuses while `pane.collide.opened`, the way it refuses behind the context
menu, since the transfer waiting on the card names the folder it asked about; the keyboard and the
chrome's own back and up buttons are covered by the card's focus and backdrop, and there is no
forward mouse button binding to gate. `tests/ui-operations-design.sh` and `tests/ui-providers.sh`
drove their error and retry footers with a real name collision through Copy to and Move to Dropbox;
a collision now asks instead, so those flows fail on an unreadable source file and a read-only Dropbox
folder, both real failures that are not a name.
corner: replacing N items costs 3N `gio` runs, a list before and after each trash, because the URI is
captured per call; one batch trash up front would have to restore every untouched item on a cancel.

**The trash URI is captured at trash time, and that is forced by a measured fact.**
`gio trash --restore` refuses an original path (`Location given doesn't start with trash:///`), and two
files trashed from one path both list that same original, so a later lookup cannot tell them apart.
`trash.rs` therefore reads `gio trash --list` before and after the call and keeps the entries that are
new. The operations design says restore takes the original path; it does not, and this is the deviation.

**Which paths were trashed is read off the filesystem, not off `gio`'s exit status**, which covers the
whole batch. A path still present afterwards is counted `failed`.

**A cancel stops the item in flight and removes its partial destination.** `copyfile.rs` checks the
cancel flag between chunks and unlinks what it had written. The operations design says the in-flight
item finishes; it does not here, because a cancel that waits out a multi-gigabyte copy is not a cancel
and a half-written file is not a result anyone asked for. A `quit` or a closed stdin cancels the same
way and waits for the terminal line, so shutting down mid-copy leaves nothing half-written either.

**Testing them is `tests/ops.sh`**, which drives the real binary over a FIFO rather than a pipe: an
operation answers asynchronously, so a piped script would send `undo` before the operation it meant to
reverse had reported. Its sandbox is under `FLEA_FIXTURE_ROOT` and not `/tmp`, because `gio trash`
refuses `/tmp` and `/var/tmp` with "Trashing on system internal mounts is not supported"; `/home` is the
only mount on this box a trash round trip can be exercised on. Hard rule 9's guard is in the script
itself, and the Rust tests use `TestDir`. `collide_replace_tests.rs` drives Replace, its undo and its redo
against a stand-in for `gio` that `trash.rs` takes from a thread-local in test builds only, because a
build container's `gio` has no `trash://` to list or restore; the stand-in's trash is a folder in the
test's own sandbox.
