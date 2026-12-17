# Directory listing and memory

## Two-phase listing

Phase 1 (`scan.rs`) reads only names and `file_type()`, which is backed by `d_type` in
the `getdents64` buffer libstd already read to produce the directory iterator, so
knowing whether an entry is a directory costs nothing extra. Phase 2 (`meta.rs`) calls
`symlink_metadata()`, either for the rows one `window` request names, through
`stat_range()`, or for every row in the directory when a sort needs it, through
`stat_all()`. Sorting by name and directory-first works entirely on phase-1 data;
sorting by size or modification time runs `stat_all()`, one `lstat` per row split across
`available_parallelism()` scoped threads, and `metasort.rs` then orders an index against
the result and gathers the spans behind it. Those stats live for the one request and are
dropped with it, so a listing in name order carries nothing extra and `Span` stays 12
bytes. `kind` orders by MIME group after phase 1, `date` is an alias for `mtime`, and any
other key, `mode` included, reaches neither phase: `ordering.rs` refuses it with the one
sentence that names the four it accepts.

## The open directory is watched

Issue 68: a folder open in Flea did not follow a create, rename or delete made by another program.
`list` ran once when the pane arrived, and after that only Flea's own writes re-read the directory,
so a window kept open beside a terminal drew whatever was true when it was opened.

**The backend watches, the client re-reads.** `backend/watch.rs` holds one non-recursive inotify
watch on the directory being listed, armed by `list` BEFORE the scan and dropped by `search` and
`listpaths`, whose listings are not directories. Arming after the scan lost every change the scan
itself raced, a hole the width of one readdir: reproduced on the 100,000 file fixture, where a
create during the scan answered no `changed` line at all and the same create a second later
answered one. The new watch is armed BESIDE the current one rather than in place of it, so a scan
that fails costs the directory still on screen nothing: `commit` drops the old watch only once the
new listing replaced it, and `abandon` drops the new one when the scan failed. Replacing it up front
was the first fix and it was wrong, because a failed list then handed the open directory a new
descriptor and `is_current` dropped anything still carrying the old one.
Its reader thread sends the loop an `Event::Changed(wd)`, and the loop answers
`{"t":"changed","path":"<the directory>"}` and changes nothing else: the rows, the count and
the sort order stay exactly what they were, because the client is the only thing that knows whether
it still wants them. See `docs/protocol.md` "changed" for the mask and the coalescing.

**The descriptor is why the payload is read at all.** `inotify_rm_watch` delivers an `IN_IGNORED` for
the watch it removed, so a reader that treated every wakeup as "something changed" answered one
`changed` line for every navigation, for the directory the pane had just arrived in. The reader walks
the burst for its watch descriptors and nothing else, and `Watch::is_current` drops any that is not
the one being listed now. `tests/protocol.sh`'s "a change in the directory just left answers nothing"
is that case.

**One burst is one re-read, and it is not restarted.** `ui/PaneWire.qml` starts a 400 ms timer on the
first `changed` after idle and lets later ones land inside it rather than restarting it: a restart
would mean a directory under continuous writing never settled and so never refreshed at all. Worst
case is one full re-scan per 400 ms while something is actively rewriting the folder the user is
looking at, which is 25 to 38 ms of that on the 100,000 file fixture.
**The test for this has to sample while the writing is still going**, which is what makes it a
test: measured after the writer stops, a restarted timer and an absorbing one both show a re-read
and the check passes either way. `tests/ui.sh watch` samples once inside a background writer's run
and requires the count to have moved; under `restart()` it does not move at all. No number is
quoted here on purpose, because each `omarchy-drive ipc` round trip costs 190 to 565 ms and the
sample therefore lands later than the sleep in front of it says.

**A re-read is a fresh `list`, so it renumbers every row, and that is what the anchor is for.**
`ui/js/Nav.js`'s `refreshWatched` records the NAME under the cursor before the re-read and
`applyAnchor` puts the cursor back on that name when the rows return, because a file created above
the cursor shifts every index below it and restoring by index alone would move the user onto another
file. The listing answers from row 0, so a cursor deep in a large directory also asks for its own
window back and the anchor stands until that window arrives. The wait is on the window and not on a
number of replies, because `applyAnchor` runs on every rows delivery and a counter was spent by the
first screenful arriving twice; it ends when the listing has shrunk to that offset or below, the one
case where the backend clamps the window to row 0 and the reply being waited for is never coming.
A name that is gone from both falls back to the clamped old index, which keeps the view where the
user left it. The filter query is put
back too: it narrows the rows the pane holds rather than choosing which directory it holds.

**The selection is not re-anchored; the re-read waits for it instead.** `ui/js/Selection.js` is a set
of row indices and its own rule is that a new listing clears them, because an index into a directory
that has changed names another file. Re-pointing a selection at other files is how a delete hits the
wrong ones, so `PaneWire`'s `watchBusy`, decided by `ui/js/Anchor.js busy`, defers the re-read while
a selection stands, and with it while a rename editor is open, the context menu is up, a filter is
being typed, a search listing is showing, a list is already in flight or a transfer waits on the
collision card. The debt is kept, not dropped: `onWatchBusyChanged` starts the 400 ms timer the moment
the last of those clears, and `ui/CollideHost.qml decide` writes its transfer before it clears
`pending`, so the transfer reaches the backend ahead of any re-read the card held back. A user holding a selection therefore sees the same stale
listing 0.1.4 always showed, for as long as they hold it. **The debt does not travel**: leaving the
directory clears it, because the pane's own `onPathChanged` fires before the navigation clears the
selection that was holding it, and without that a change in the folder being left was paid for by a
full re-list of the folder being opened. `ui/Backend.qml`'s `listRequests` counter is what makes
that assertable, the same idiom as `thumbRequests` and `dirSizeRequests`: `tests/ui.sh watch` counts
from before the navigation and requires exactly one listing for it.

**// corner: this is the local kernel's view of one directory.** A change another machine makes to an
NFS or SMB share raises no inotify event here, so a network mount is exactly as live as it was
before. So is a box whose inotify instance limit is exhausted, which says so once on stderr and then
never sends the line. `IN_MODIFY` is deliberately not in the mask: it fires on every `write(2)` and a
listing does not draw a partial size, so a row's size follows `IN_CLOSE_WRITE` instead.

**Flea's own writes pay for one extra scan.** A rename, mkdir, trash or transfer already calls
`pane.refresh()`, and the watch answers for the same write about 400 ms later, so the directory is
read twice. The second read is anchored the same way and moves nothing the user can see. Suppressing
it would mean deciding that a `changed` arriving during a listing belongs to that listing, which is
exactly the guess that would drop a real outside change, so it is paid rather than guessed at.

## The listing swap

Opening a folder drew 3 to 4 frames of an empty list, 50 to 67 ms at 60 fps: a 60 fps
`gpu-screen-recorder` capture on the box showed it on 12 of 12 navigations into and out of a 300-file
folder, and one frame grab had the breadcrumb already on the new folder over an empty list.
`ui/js/Nav.js openWithoutHistory` cleared the pane at the request, and the rows came back a round trip
later. **The round trip is not where the time went.** In the container `flea --backend` answers a
300-file `list` with its `rows` line in 0.9 ms median over 35 requests, 4.4 ms at worst, and V4's
`JSON.parse` of that 30 KB line costs 0.9 ms. The frames were the pane's own: the reset lands inside
the input handler, so the next vsync presents an empty list however fast the reply is; `listed` moved
the breadcrumb and set the count before `rows` filled it, and the two lines can arrive in separate
reads, which is the grab's frame; and building the new rows' delegates holds the GUI thread for a
frame interval or more while the screen keeps the last frame presented, which was the empty one.

**A settled listing now stays drawn until the next one's rows land, and then everything lands in one
turn.** `ui/PaneSwap.qml` owns it and `ui/js/Swap.js` decides. `Nav.openWithoutHistory` asks
`pane.swap.hold()`: a pane showing a settled listing, any `listingState` but `loading` with no query
line or walk on screen, holds, and every other pane runs `Nav.forget` at the request exactly as
before. While it holds, the `listed` line naming the directory asked for is kept rather than applied, and
its `rows` line runs `land()`: `Nav.forget`, the rows, the kept `listed` line (count, path, state,
`opened`), then what a rows reply always did (pending select, anchor, tab restore, settle,
`listInFlight` false), all in one JS turn. **Only the list's own `listed` line is kept.** A sort sent
just before the list answers first, a `listed` line naming the folder being left and then the window
`ui/js/Sort.js` asked for; keeping the first `listed` line after the request swapped the sort's rows in
as the new folder's. So while any listing is out, `Swap.onListed` drops a `listed` line whose path is
not `pane.listingPath`, and the `rows` behind it then arrive with no `listed` line seen and are dropped
as they always were. The path is a reliable key because a `list` answers with the directory exactly as
it was asked for, byte for byte: `run.rs` sets `st.base` from the request's own path string and
`listed_line` prints it, and `pane.listingPath` and the request are the same `newPath` (`Nav.js`).
A search never meets a hold: `Search.run` puts the pane in the loading state and a walk on screen
refuses one, so its opening line always lands unheld.
The path cannot tell a sort answered after a re-list of the same folder from that re-list, so there the
sort's reply lands the hold and the re-list's own lines land unheld over it, as every listing did before
the swap; the order converges, and a row request sent between the two names the sort's numbering and is
refused. The rows go in before the count, so each delegate the count builds is built on its row
rather than built empty and bound again. The count still passes through 0, which keeps the view's
reset to its top even between two folders holding the same number of rows.

**The hold ends four ways.** The swap above. A failed or refused listing: `ui/PaneWire.qml onFailed`
calls `Swap.failListing`, which runs `drop()` before it clears `listInFlight`, so `Nav.forget` runs and
the failure then draws the error or Locked state it always drew; a `stale` refusal ended only its own
request and ends nothing. An empty folder: its `rows` line rides right behind its `listed`
line (docs/protocol.md invariant 1), so it swaps into the empty state at once. And a listing still out
after `Swap.HOLD_MS`, 150 ms, falls back: the cap runs `Nav.forget`, and `ui/LoadingState.qml` shows
its mark at once through `heldOff`, because the hold already spent that mark's own 150 ms hold-off. A
`listed` line kept before the cap, or arriving after it, waits for its `rows` line and lands with it
through `land()`, so the mark stands until the rows do rather than giving way to a count over no rows.
A slow folder shows the crawl exactly when it always did, with the old rows where the blank was.

**No row acts while a listing is out, held or not.** After the `list` request the backend numbers
every row for the directory asked for, so an action on a row by its index would land on another file.
That was true before the swap too, and it was reachable: in a loading state the rows are forgotten
but the cursor is 0, and `dd` sent `trash [0]`, which the backend applied to the new directory's first
file. So the rule covers the whole of `listInFlight`, the hold, the fallen-back loading state and a
slow network folder alike, in two layers. `ui/PaneStates.qml` lays a `MouseArea` over the header, the
filter strip and the listing slot while a listing is out, which takes every press and wheel notch and
says "A directory is already loading." on a press, and `ui/js/Focus.js handleKey` swallows every
listing key but `Swap.ANSWERED_WHILE_LISTING` and says the same sentence: the navigations, which refuse
themselves with it, escape, which touches no row, and the view, rail, new-window and preview-column
keys, which change the window rather than a file. The rail, the crumbs and the tab strip already
refused a listing while one was out, a row drag already could not start, and the list and the grid
now ask for no `window` while one is out, the rule
the columns view's active column already kept: a coalesce left running by a scroll just before the
request would otherwise fetch the new listing's rows at the old scroll offset, and the swapped view,
which starts at its top, would draw them as blank rows until the next fetch. The inert window is one
round trip for a local folder and the cap at most, and as long as a slow folder takes after that.
Swallowing was chosen over acting on what is visible because the backend can no longer resolve an old
index once it has the new listing, and a path-based rewrite of every row action is a larger change
than a window of refused keys; a rename editor already open keeps its keys, because a rename names its
file by path.

**The backend refuses rows read from a listing it has replaced, because the client cannot be the only
guard.** Before this it did not: `list A`, `list B`, `paths [0]` answered B's first file, measured on
this branch's own binary. Every change of what a row index names already runs `forget_rows`, a `list`,
a `listpaths`, a `search`, an accepted `sort` and a walk's ranking, so `forget_rows` now also moves
`State.generation`, and `write_window` stamps each `rows` line with it as `listing`. `ui/Backend.qml`
records the numbering of the rows the pane applied in `heldListing` (`ui/PaneSwap.qml takeRows`), and
`send()` names it on every request that carries `rows` and names none yet (`Swap.named`). **Rows read
before a later send keep the numbering they were read in**, because a listing can land in between: the
collision card stamps its question and the transfer waiting on it at the ask (`Collide.waiting`),
except a menu's, which the backend resolves from the menu's own capture and never by its rows, and a
row drag stamps its rows at the lift (`ui/FileDrag.qml dragListing`), so a watched re-read or a refresh
that lands before the choice or the drop gets that transfer refused rather than resolved in the new
numbering onto another file. The watched re-read also waits while a transfer waits on the card, so the
usual case keeps its rows. `src/backend/rowguard.rs` refuses a `trash`,
`transfer`, `paths` or `menuaction` whose `listing` is not the one in force, before anything resolves:
an `error` line with `where` `stale` for the first three, which `ui/PaneWire.qml onFailed` reports
without ending the listing that is out, and a failed `menuaction` reply for a snapshot, the shape the
menu already waits for. A request that names no numbering is resolved as before, which is every
older client, the picker and `tests/protocol.sh`'s own lines; `thumb`, `dirsize`, `meta` and `window`
only read and are not refused. This also closes the re-sort's window: between `s` and the reordered
rows the pane still draws the old order, and a key that reached the backend there is now refused.

**What the older guarantees rest on now.** The path is still written only from the answer, now in
`PaneSwap.applyListed`, so a refused hop never moves the breadcrumb. `listInFlight` is still set at the
request, so `menuSelectionIdentity` changes then and a menu raised over the old rows refuses its next
row, and the second-open guard still runs first, before any hold. `Nav.forget` still clears the rename,
the filter, the thumbnail and dirsize maps and the selection before the new rows are set; a filter line
that has the caret when a hold starts is committed there, so a key typed over the held rows meets the
key gate rather than a query the swap would then forget. `thumbed` and `dirsized` lines are still
dropped while a listing is out. `listingPath` is still
recorded at the request, so `dropPath` sends a drop taken during a hold to the directory asked for.
Each pane of the dual view has its own `ui/PaneWire.qml` and so its own swap. The columns view's
preview column keeps the file it shows while rows are held: `ui/SelectionPreview.qml` no longer clears
the moment `listInFlight` turns it unreadable, and is cleared instead by the rows, the path and the
selection `Nav.forget` changes, which is at the request when nothing is held and at the swap when rows
are. It still asks for nothing while a listing is out.

**Who does not hold.** A search's exit, a reveal, and a tab switch that dropped a search: the rows on
screen are the walk's matches and the strip that explained them is gone, so holding them under the
directory's header would draw half of each; `PaneSwap` records whether the last listing applied was a
walk's and refuses the hold after one. A tab switch into a tab with another view passes `clearAtOnce`,
because these rows were never listed in that view and would be built in it only to be built again. A
pane still loading has nothing to hold. Refresh after a write, the watched re-read, the settings
re-list and the hidden toggle all hold: their rows are the same directory's, and the reset lands with
the rows that replace them. The watched re-read hands its filter query back as `keptQuery`, and
`Nav.forget` restores it when the hold ends; restoring it at the request, as `ui/js/Anchor.js` did,
would be undone by the swap's own reset.

**How it is proved.** `tests/js/swap.js` drives the decisions, the Nav route with a swap stub that
holds or does not, and the key gate through the real `Focus.handleKey` and `Focus.act` over a backend
stub: at rest `dd`, Delete, F2 and Return reach it, and in a fallen-back loading state and over held
rows none of them does. Removing the gate reddens six checks, `dd` sending `trash 0` among them, and
removing the hold reddens four. It also replays a sort's `listed` and `rows` ahead of the list's, a
search's opening line after its escape, a `listed` line kept across the cap, a failed listing and a
`stale` refusal, and a key typed while a filter line held the caret; `tests/js/collide.js` sends rows
the card read in numbering 4 after a `rows` line in 5 has landed, and they still name 4. It also builds
the real `ui/FileDrag.qml`, `ui/RowDrag.qml` and `ui/CollideHost.qml` from their own text over a stub
pane and backend, lifts a row in numbering 7, moves `heldListing` to 8 while the drag is up as a landed
re-list does, and drops it on a folder row: the question and the Replace transfer name 7, the transfer
is written before the card clears `pending`, and `Anchor.busy` holds the watched re-read until then.
`src/backend/rowguard.rs` carries the guard's unit tests and
`tests/protocol.sh` drives it through the binary: two lists answer numberings 1 and 2, `paths`,
`trash` and a menu snapshot naming 1 are refused and the file that trash names survives, 2 and an
unnamed request resolve, and after a sort 2 is refused too.
`tests/ui.sh noblank` reads `swapState`. `PaneSwap` counts, from the window's own `afterAnimating`,
every frame synchronised while a listing was out and the pane drawn in the loading state: `blankFrames`
before the cap, the defect, and `loadingFrames` after it. The case requires `blankFrames` not to move
across Enter, a double click and BackSpace into and out of a 300-file folder in the list, grid and
columns views; a listing its stub backend holds back 80 ms to be held that long and still swap; and one
held back 2.5 s to fall back at the cap and count loading frames, which is the control that shows the
counter sees frames drawn with no row. Each step is shot as it is issued and again once it has
landed, as `noblank-<step>-issued` and `noblank-<step>-landed`, and the fallback as
`noblank-slow-loading`.

**// corner: two things still move after a swap, as they did before it.** A watched re-read with the
cursor deep in a large folder swaps to the listing's first screenful and then jumps back when the
anchor's own window arrives. The columns view's two neighbour columns are peeks keyed on the path, so
they are asked for again when the path moves and stand empty for one peek round trip at the swap, as
they did at the `listed` line before.

## Why the listing is an arena

`Listing` (`listing.rs`) holds one `String` with every entry's name written back to
back, plus a `Vec<Span>` of `{off: u32, len: u32, is_dir: bool}` indexing into it. A
100,000-entry directory then costs one allocation for the names and one for the spans,
instead of 100,000 individual `String` allocations. Sorting moves 12-byte `Span` values
(the compiler pads the struct to 12 bytes for `u32` alignment), never the name bytes
themselves, so `sort_by_name` never touches the arena at all. Offsets are `u32`, so the
arena tops out at 4 GiB of names, which no directory reaches but a later search phase
reusing this arena could.

**The comparator is macOS Finder's, not a byte compare, and it costs about 2.3x.** Three properties
apply per segment as two names are walked together: a run of digits compares by value so `file_2`
comes before `file_10`; letters compare case-insensitively so `Apple` sits beside `apple` instead of
in an upper-case block above it; and leading zeros do not change a value, so `file_01` and `file_1`
are equal and fall through to a tie-break. **The tie-break is a raw byte compare and it is not
optional**: case-insensitivity makes `README` and `readme` equal, and a stable sort would then
preserve readdir order, which is not reproducible across runs.

A digit run is compared without parsing, because a 40-digit run overflows every integer type: skip
leading zeros, longer remaining run wins, then compare the digits as bytes. **corner: ASCII only.**
Finder also collates a diacritic beside its base letter, which needs a collation table, and this
tree ships zero dependencies with `Cargo.lock` byte-identical as a gate, so a byte above `0x7f`
falls back to byte order, which for UTF-8 is code point order. A name that is not UTF-8 never
reaches the comparator at all: the arena is a `String` and `scan.rs:16` already converts lossily at
the readdir, with its own corner tag there.

Measured on this box, release build, seven runs each, medians: **100,000 rows 2.02 ms to 4.62 ms,
2,000 rows 0.225 ms to 0.586 ms.** So the listing hot path pays about 2.6 ms once on the largest
directory this product is benched against, which is inside the noise of a settle time measured in
hundreds of milliseconds. Zero allocation per comparison: `u8::to_ascii_lowercase` inline, no
`String`, nothing collected.

**The name sort is stable on purpose, and `sort_unstable_by` is a measured LOSS here.** Plan 5's
Task 5b made the substitution, proved it output-identical, and reverted it on time.

The order argument, for whoever revisits this. The comparator's key is `(is_dir, name)`, it
returns `Equal` only when both fields match, and POSIX gives each entry in a directory a unique
name, so on names that are valid UTF-8 the order is total and the substitution cannot change the
output. The one hole is that `scan.rs` pushes `file_name().to_string_lossy()`, so two distinct
non-UTF-8 names in one directory can collide on the same lossy string and tie; see the `scan.rs`
entry under "Deliberate corners". That hole is harmless, because two rows that tie there carry
the same name, the same `is_dir` and the same failed stat, which makes them byte-identical
objects on the wire, so no permutation of them is observable. It was exercised rather than
argued: a fixture with three file names and two directory names colliding on two lossy strings
sorted identically under both. **The output was byte-identical in all ten comparisons taken**,
four trees plus that fixture, ascending and descending, 100,000 rows down to 7, with the only
difference anywhere being the `rows` line's own `ms` stat-timing field, which is a measurement.

**The reason to revert is time.** btrfs returns `readdir` in creation order, which is largely
name order, so the stable sort's run detection is what this product's directories actually hand
it. The 100,000-file fixture comes back in 5 ascending runs and `sort_by` costs a 2.09 ms median
against `sort_unstable_by`'s 14.50 ms, twelve interleaved pairs with the arms alternating and no
run of either arm overlapping the other. The media fixture (401 ascending runs over 2001 entries)
reads 0.227 against 0.243 ms and `/usr/lib` (388 over 4734) 0.698 against 0.727 ms, nine pairs
each. **Those two are a not-a-loss and not a win**: the medians favour stable by 0.016 and
0.029 ms, but the distributions overlap heavily, media's A maximum of 0.289 sitting above B's
minimum of 0.228 and `/usr/lib`'s B minimum of 0.668 below A's minimum of 0.689. The conclusion
rests on the scale fixture and the shuffled control alone. Only a deliberately shuffled
20,000-file directory (9989 runs)
favoured unstable, 3.64 against 5.08 ms, and nothing on this box produces that shape by itself.
The 600 KiB of stable-sort scratch that motivated the change never showed up either: peak RSS
moved 4 KiB on the scale fixture, because the scratch reuses pages the arena's own growth had
already faulted in.

**The 7x magnitude is doubly fixture-dependent, and the direction is not.** Beyond the run count,
every name in that fixture shares the 15-character prefix `some_file_name_`, so each comparison
chews 15 identical bytes before it can diverge. Both arms pay that, but the arm doing several
times more comparisons pays several times more of it. A directory of short, early-diverging names
would narrow the ratio without changing its sign.

## The listing arena returns to the OS

`backend::run` calls `heap::pin_mmap_threshold()` before anything else, which is one
`mallopt(M_MMAP_THRESHOLD, 131072)` through an `extern "C"` in the idiom `src/thp.rs` already
uses. **It is worth 4.8 MiB of the backend child's memory while a second large directory is on
screen, and it costs nothing measurable in time.**

The mechanism, which matters because the obvious measurement cannot see it. glibc's `free`
ratchets `mmap_threshold` upward, to the size of the block, whenever it frees a block that `mmap`
served. A listing's name arena and its span vector both cross the 128 KiB default, so the FIRST
large listing is `mmap`'d and is handed back to the kernel when it is freed. That free is also
what raises the threshold past the arena's own size, so **every large listing after the first is
served from the heap and never leaves the process.** Naming a threshold is what stops the ratchet:
glibc sets `no_dyn_threshold` the moment a program sets one, through the tunable or `mallopt`.

**So the size of the win depends entirely on the sequence, and any single number quoted without
its sequence is wrong.** Measured through the REAL path, a live Flea window driven by `h`,
`g`, `j` and `Return` to list the 100,000-file fixture, leave it, and list it again, with a
negative control on the same tree and the arms alternating over six interleaved pairs. `Pss` from
`smaps_rollup` in KiB, divide by 1024 for MiB:

| When | No lever | Pinned | Saving |
|---|---|---|---|
| first large directory on screen | 4999 | 4949 | 50 KiB, nothing |
| **second large directory on screen** | **9882** | **4957** | **4925 KiB, 4.81 MiB, 6 of 6 pairs disjoint** |
| back on a 10-entry directory | 1633 | 1453 | 180 KiB |

`VmRSS` on the middle row is 11788 against 6862. Read the second row as what it is: **without the
lever, listing a large directory a second time roughly DOUBLES the backend, and with it the second
listing costs what the first did.**

**The field bench will not show this and must not be expected to.** `tools/flea-field-bench`
launches an entrant once and lists one directory, so its `child_pss_kb` column is the first row of
that table and moves by about 50 KiB. This is a session property, not a cold-start one. **The
2026-08-30 field run confirmed it**: the whole branch, this lever plus the shared table parse's
0.11 MiB, moved that column by **0.17 MiB on the scale fixture** (5.00 MiB before, 4.83 after,
identical in all three batches) **and 0.16 MiB on the media fixture** (1.76 before, 1.60 after).
Do not go looking for the 4.81 MiB in that column.

Corroborated on the direct wire with the same THP setting, medians over interleaved pairs:
`big, big, small` ends at 3145 against 1449 (1696 KiB, 12 of 12 pairs, every delta 1628 to 1756);
`big, small, big, small`, which is the sequence the GUI produces, ends at 1631 against 1407.5
(223.5 KiB, 8 of 8) and reads 8851 against 4911.5 while the second large listing is still held;
`big, small` ends at 1475.5 against 1418 with the arms overlapping, which is why the first round of
this task measured that sequence and recorded a null.

**The lever cannot cost time on the first large listing and is a small win on the second, which is
what was measured and is neither a null nor a clean sweep.** `mmap` faulting pages in one at a time
is a different profile from a warmed heap and could have cost something, so this was chased rather
than assumed.

**On the first large listing the two arms are provably allocation-identical**: the same threshold is
in force in both and the smaps probe returned byte-identical mappings, so the lever cannot be acting
on that listing at all and no difference appearing there can be caused by it. A difference does
appear, 0.26 to 0.33 ms slower pinned, medians 25.75 ms plain against 25.99 ms pinned, and **it is a
build-layout artefact rather than a behavioural one**: it localises entirely in the `sort` phase,
1.95 to 1.99 ms unpinned against 2.18 to 2.26 ms pinned, in every batch **including both self-pair
controls**, an arm measured against a copy of itself. A difference that survives a self-pair control
is not caused by the change under test.

**The per-pair sign split is a range across batches and not a constant, and every majority favours
the plain arm**: 6 to 6 in the first batch, then 9 of 12 and 11 of 16 in two later batches of the
same comparison. That is stated plainly rather than softened, because it is not what the conclusion
rests on: those are counts on the first-listing row, which is the row the arms cannot differ on, and
the self-pair control above is what discounts them.

**On the second large listing, the only listing where the arms genuinely differ, the pinned arm is
FASTER**: by 0.923 ms in 11 of 12 pairs, against a self-pair control on that same row of 4 of 8 and
a median of -0.119 ms. The earlier medians agree in direction, 24.29 ms plain against 23.74 pinned.
The whole `big, small, big` sequence is 0.647 ms faster pinned, and the earlier three-listing
sequence reads 50.28 against 50.11 ms.

**So there is no speed-for-memory trade to rank against the 4.81 MiB**, and what time movement there
is points the same way as the memory.

**The zero-warning gate is only a partial guard on `src/heap.rs`.** Deleting the `mallopt` call
makes `cargo build` emit five warnings, an unused import plus four never-used items, and the gate
fails on those. But a wrong parameter number or a wrong threshold value warns about nothing and
silently LOSES the 4.81 MiB above, which is why `src/heap.rs` now carries its own test.

**The guard is a re-exec.** `a_freed_large_block_does_not_ratchet_the_mmap_threshold` spawns the test
binary again behind `FLEA_HEAP_PROBE`, ratchets the threshold the way a first large listing does with
one 8 MiB allocation and free, and asserts a 1 MiB allocation landed outside `[heap]` in
`/proc/self/maps`. A fresh process is what makes it not flaky: a heap already holding a free chunk of
that size would answer from the arena for a reason that has nothing to do with the lever. 0 red in 50
runs in each profile.

**The 64 KiB control is what makes it a test at all.** libtest runs a test on a spawned thread even
under `--test-threads=1`, glibc hands that thread its own mmapped arena, and nothing a secondary
arena serves is EVER in `[heap]`, so the probe would have passed for the wrong reason for ever. The
child therefore runs with `MALLOC_ARENA_MAX=1`, which makes `arena_get2` reuse the main arena, and
asserts a below-threshold 64 KiB allocation is INSIDE `[heap]` before it asserts anything else. That
tunable sets `mp_.arena_max` alone and does not touch `no_dyn_threshold`, which the deleted-call
mutation proves rather than asserts.

**The parent asserts the child said `1 passed`, not only that it exited 0.** `--exact` against a
renamed test filters to nothing and libtest reports success on an empty run, so without that second
assertion a rename would leave the guard vacuous and green. Proved by renaming the function and
leaving `CHILD_TEST` behind: exit status 101, "the probe child ran no test, so CHILD_TEST no longer
names this one".

**What it catches, measured by mutation on 2026-08-30 and not claimed.** RED for the call deleted,
for an undefined parameter number, and for the threshold raised to 4 MiB. GREEN, so NOT covered, for
the threshold lowered to 64 KiB, because a 1 MiB probe is above both values: what it pins is the
interval `(65536, 1048576]`. GREEN, so NOT covered, for the pin moved after the large free, because
`mallopt` sets the threshold explicitly and so UNDOES a ratchet rather than only preventing one. The
ordering `run.rs` depends on is about memory already given to the arena and is still held up by the
comment there and by this section, not by a test. And it cannot redden for `M_TRIM_THRESHOLD` or
`M_MMAP_MAX`, which freeze the ratchet by accident at a default that happens to equal the pinned
value.

**Why `mallopt` in `backend::run` and not `GLIBC_TUNABLES` in `ui/Backend.qml`.** Both work and
both were measured head to head over ten interleaved pairs, 1453.5 KiB against 1450, three and a
half KiB apart with the distributions fully overlapping. `Process` on Quickshell 0.3.1 does carry
`environment` and it does MERGE rather than replace: with the map set, the backend's
`/proc/<pid>/environ` holds the tunable and still holds `HOME`, `PATH`, `XDG_RUNTIME_DIR`,
`WAYLAND_DISPLAY` and `FLEA_BIN`, 26 variables in all, verified live. `mallopt` wins on reach
rather than on numbers: it applies however the backend is started, including `tests/protocol.sh`,
`tests/thumbs.sh` and any second front end, whereas the QML property covers only the process the
GUI spawns; and it keeps an allocator decision in the module whose allocation pattern was measured
rather than in the layer that is meant to be strictly a display. `src/gui.rs` is wrong for either
form, because a tunable set before `cmd.exec()` lands on `qs` as well, whose allocation pattern is
nothing like the backend's and was never measured.

**There is no return value to check.** glibc 2.44 here answers 1 from `mallopt` for every
parameter number, including ones it does not define, measured at `-3`, `-1`, `-99` and `3`, so a
test on the result could not redden on a wrong constant and would be a test that cannot fail. The
evidence for this lever is the interleaved measurement above, taken through the real window with a
negative control, and not a runtime check.

`malloc_trim` was considered and not taken. It is a second `extern "C"` plus a call site inside the
listing path, spent to reclaim at a moment we choose what pinning the threshold already reclaims
by itself.
