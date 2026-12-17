# File budgets and key generation

## File budget

`tools/flea-file-budget` scans `src`, `ui` and `tests` for `.rs`, `.qml` and `.js`
files. Rust and QML get a 250-line soft budget and a 400-line hard cap; JS gets 200
soft and 300 hard. Going over the hard cap fails the tool; going over the soft budget
only warns. The budget is a smell detector, not a target, and **it is not a reason to refactor a
stable file**. Three files cross the hard cap purely as arithmetic of a clean merge for 0.1.4, with
no conflict and no new code: `ui/ChromeBar.qml`, `ui/Sidebar.qml` and `ui/Row.qml`, the last by a
single line. `ui/NetworkMounts.qml` was a
third until its own reconciliation extracted `authFailure` to `ui/js/Errors.js` and brought it to
398, so it is not listed. They
are listed in `tools/flea-file-budget` as known exceptions so the tool still fails on anything
else, and each prints its own line rather than being hidden. The view fixes of 2026-09-07 took
`ui/NetworkDialog.qml`, `ui/Ipc.qml`, `ui/Pane.qml` and `ui/PreviewColumn.qml`, all already at the
cap, 2 to 6 lines over each (overlay sinks, the column player in its frame, per-view IPC readers,
the columns thumbnail relay); they are listed the same way, as 0.1.6 exceptions. Every count below is
`wc -l` on the file, and every test-module count runs from its `#[cfg(test)]` line to
the end of the file; run the tool rather than trusting these if the two disagree. **Three of them
had gone stale by a whole plan and were re-derived from `wc -l` in Plan 5 Task 5a**, so when you
touch a file here, re-derive its count from the artefact rather than adjusting the nearest
number.

`src/vulkan.rs` is 0.3.2's own exception, recorded rather than split. PR119's display-GPU pin took
it from 472 to 604 lines, the growth being `icd_for_displays`, `display_pin` and the tests that
drive a hybrid tree this box cannot produce. The file has one subject, which is what Vulkan can be
asked for on this machine, and splitting the fake-tree tests away from the function they pin would
make the seam the test harness rather than the subject.

`src/backend/thumbworker.rs` is 0.3.2's second recorded exception, at 855 lines: 498 before its
`#[cfg(test)]` line and 357 from it. The file is one job's confinement, the descriptor hand-off, the
limits, Landlock, the seccomp call filter and the reap, and its walk test checks the filter's tables
against `asm/unistd_64.h` and `linux/sched.h` beside the tables themselves. The same release moved
three recorded ceilings: `src/backend/thumbs.rs` 432 to 441 for routing a video to the worker,
`ui/Row.qml` 410 to 421 for the row diet's `Loader`s, and `ui/Ipc.qml` 762 to 780 for the three
readers of a dual pane's path and the file row height a density sets. Each count is `wc -l` on the file at the commit that recorded it.

0.3.3 records its growth the same way, each count re-derived with `wc -l` at the commit that
recorded it. `src/backend/thumbworker.rs` 855 to 903 for the aarch64 tables of #187, whose test still
checks each against the kernel header. `src/vulkan.rs` 604 to 620 for the skip on a build box with no
Vulkan loader. `src/backend/localsend.rs` crosses the cap at 403, from 399, for its test's tolerance of
a descriptor `sleep` closes just after exec; the file is the LocalSend bridge and its tests, one
subject. `src/tui/actions.rs` 999 to 1016 and `src/tui/model.rs` 1174 to 1196 for the anchored re-sort
and the cursor keys that spend it.
`ui/PickerWindow.qml` 632 to 676 for the chooser's sort header, PR #185, which yields to the save form. `ui/ChromeBar.qml` 409 to 421
for the handlers that stop under Quick Look. `ui/Sidebar.qml` 532 to 543 and `ui/NetworkMounts.qml` 553
to 560 for the rail's one-step settle. `ui/OpenWithDialog.qml` 583 to 588 and `ui/Ipc.qml` 780 to 781
for the scrollbars of PR #128, and `ui/WindowBody.qml` 476 to 484 for the dual view's launch folder.
`src/backend/run.rs` goes from 429 to 441, 9 lines for the anchored re-sort's reply and 3 for U7's prefetch
record at the first rows reply, then to 442 for U9's `collisions` request, and U7 takes
`ui/js/Keymap.js` from 310 to 313 for the generator's
first-use hint build. `ui/Pane.qml` goes from
640 to 641 for the dual path strip's `inputLive`, the chrome's Quick Look gate on the pane's own crumbs,
and to 645 for U9's `CollideHost`, the collision card every paste, drop and menu transfer asks through,
then to 647 for "The listing swap"'s `swap` alias and its comment. That section takes `ui/Ipc.qml` two lines
further, to 791, for its `swapState` reader, and `src/backend/run.rs` from 442 to 449 for the stale-rows
refusal ahead of the dispatch, the numbering's first value and its move in `forget_rows`; the refusal itself
and its tests are `src/backend/rowguard.rs`. It moved the listing's `listed` and `rows` handling out of
`ui/PaneWire.qml` whole into `ui/PaneSwap.qml`, inside the soft budget, which took `ui/PaneWire.qml` from 485
to 453, under its recorded ceiling.
Its review then moved the list arm's success tail into `run::adopt`, which prewarm's test drives, and the
backend's start into `State::new` and `Tables::load`, which took `src/backend/run.rs` back down to 427, now
its recorded ceiling.
`src/uistate.rs` goes from 440 to 442 for `Rule::Version`, one arm in `fits` and the refusal in `check`
with its comment, less one stray blank line in its tests; the `showUnmounted` migration itself went to
its own module, `src/uimigrate.rs`, 174 lines inside the soft budget with its `#[cfg(test)]` at 41, so
40 lines of implementation and 134 of tests, rather than raising that ceiling further.
`ui/Ipc.qml` goes from 781 to 789 for U9's `collideState`, the card's reader for `tests/ui.sh collide`.
`src/backend/opsdispatch.rs` stays at its recorded 536, because the menu selection lookup moved into
the new `src/backend/collide.rs` with the rest of the collision logic.

The updater made room rather than raising a ceiling. `ui/js/Settings.js` is 407 of its recorded 427:
the About section's rows moved whole to `ui/js/SettingsAbout.js`, and Update Flea's Menus switch took two
lines back. `ui/js/Menu.js`, which stood at the 300 line hard cap, is 287: `refreshedCursor` moved whole to
`ui/js/MenuRefresh.js`, 23 lines with its one caller in `ui/ContextMenu.qml`, and the Update Flea row took
seven lines back. `ui/ContextMenu.qml` is 524 of its recorded 534, because its two scroll-edge fades became
`ui/MenuEdgeFade.qml`, and `ui/SettingsPanel.qml` is 541 of 542, because the About rows now carry their
own URLs. `ui/SettingsRow.qml` 408 to 409 and `ui/WindowBody.qml` 483 to 484 stay inside their recorded
ceilings. Make Flea the default put its processes in the new `ui/DefaultClaim.qml` (134 lines, 73
before its reads were numbered, each answer joined from exit and text, and a program that never
starts caught) and its state in `ui/js/MakeDefault.js` (174, from 139), and took `ui/AboutFacts.qml`'s
handler query with it (110 to 103). `tests/js/settingsabout.js` went from 187 to 250 lines for the same review, over the 200 line
soft budget and not the hard cap. The row spends the last line of `ui/SettingsPanel.qml`'s ceiling on its route, 542 of 542, and
raises `ui/SettingsRow.qml`'s from 409 to 410 for the note that elides on one line instead of wrapping. `src/update.rs` is 301 lines with its tests in `src/update_tests.rs`, over the soft budget and
not the hard cap; the seam if it needs one is the six parsers of what each command printed.

`src/backend/ops.rs` split to `src/backend/renamecompat.rs` at 455: composing PR 35's safe rclone
rename into the release tree put the rename exception over the 400-line hard cap, so the exception
and its tests moved to the module that already owned classifying which rename failures need it.
Both sides re-derived with `wc -l` on the files after that split and its review rounds:
`src/backend/ops.rs` was 305 and `src/backend/renamecompat.rs` was 382, so both were under the 400
hard cap and both over the 250 soft budget, which `tools/flea-file-budget` warns about and does not
fail on.

`src/backend/renamecompat.rs` split to `src/backend/mountinfo.rs` at 396: a review round needed one
more test and the file had four lines left under the hard cap, so `mount_type_in`, the two helpers
that decode its octal escapes, and the three tests over them moved out. The seam is the parser's own
subject, which is the filesystem type of the mount that owns a path, decided from a body of text it
is handed and from nothing about renames; the one line that reads `/proc/self/mountinfo` stays with
the caller that needs it. Re-derived with `wc -l` after the move and the test it made room for:
`src/backend/renamecompat.rs` was 325 and `src/backend/mountinfo.rs` 97; later rounds pinned five of
its tests to the arm each names and took the rename module to 346, so the parser is under both
budgets and the rename module is under the hard cap and over the soft one.

**Every count in this section is a SNAPSHOT, not a live figure, and eleven of the eighteen had
drifted by 2026-09-01: `src/heap.rs` was claimed at 15 and is 100, `ui/Row.qml` at 166 and is 310,
`ui/Theme.qml` at 264 and is 187.** Nothing was over the hard cap when that was checked; only the
record was wrong. So read the numbers below as the reasoning's own context, never as the current
size of anything, and run `tools/flea-file-budget` for what a file measures today. The warning
directly above this paragraph was already there and was violated eleven times in the paragraphs
beneath it, which is why this one states the failure rather than repeating the instruction.

`src/backend/proto.rs` was 241 lines when this was written, under both budgets: 71 are the wire types,
the request dispatch and the four one-line responses, the other 170 the test module. It has
been split twice, each time at the seam that leaves each file a single job. **At 399 of the
400 hard cap** `src/json.rs` took the whole of what this tree's JSON then was, the field scanner as
well as the escaper: the scanner is protocol-agnostic by construction, the decoding half of the
encoder already living there, and the same mutations still redden the four tests that moved
with it. **That is no longer the whole of this tree's JSON**: the state file needed a whole-document
type, so `src/jsondoc.rs` was written beside it and `json.rs` kept the one-line wire scanner alone,
which is what its own header comment and the module map at "Module map" both now say. **At 489,
after the dirsize and Kind wave pushed it through the cap**, the rows
serialiser moved out to `src/backend/rows.rs`: every other response is one `format!` line,
and the one that loops, allocates and owns the Kind dictionary was the file's whole growth.
The old rule that every consumer imports the wire layer from `proto` alone went with it:
`run.rs` and `prewarm.rs` now import `rows_line` from `rows` and everything else from
`proto`, the same shape as the `thumbspec`/`thumbargv` split. Ten serialiser tests and the
literal-database `dbs()` helper moved with `rows_line` unchanged; the request and one-line
response tests stayed.

`src/backend/rows.rs` is 251 lines by `wc -l`, one over the soft budget and well under the
hard cap: 88 are `rows_line` and its Kind dictionary, the other 163 the test module. It is
one job: serialise one window of rows, with the per-response dictionary that sends each
distinct Kind string once and an integer per row. `kind_for` lives here because the
dictionary is its only caller.

`src/heap.rs` is 15 lines by `wc -l`, well inside both budgets: two named constants, one
`extern "C"` declaration and one call, in the same shape as `src/thp.rs`.

`src/json.rs` is 187 lines, under both budgets. 101 are the scanner and the escaper and 86
are the test module. It is one job in two directions: pull one
named field out of one JSON line, and escape one string into one. Nothing here builds or
validates a document, because the wire is one object per line and never anything else.

`src/jsondoc.rs` is 379 lines by `wc -l`, over the soft budget and 21 under the hard cap, with its
`#[cfg(test)]` at 273, so 272 lines of implementation and 107 of tests. **Those three read 352, 272
and 271 until this round and all three were one out**: `wc -l` on the commit that wrote them said
353, the fourth count on this branch read off the shape of an edit rather than off the artefact.
It is one job in two
directions, the same shape as `json.rs`: a whole JSON document in, and the same document back out
with its own numbers written the way they were read. **It stood at 398**, and this register said the
next change here would split `parse` off from the `Json` type plus `render`. That is not the cut
that was taken. `jsondoc::parse` is called from 20 sites in four other modules, two of which
(`uistore.rs` and `uistate.rs`) are themselves over the soft budget, so that split renames 20 lines
in four files and buys a reader nothing. **That count read 17 until this round**, and it was counted
off the shape of the source rather than off `grep -o` over `src/`, which is the fourth count on this
branch to be wrong that way. The string decoder went instead, to `src/jsonstring.rs`: a
different job on the same bytes, with exactly one caller in this file. `parse` against `render` is
still the cut if this file needs another one.

`src/jsonstring.rs` is 113 lines by `wc -l`, inside both budgets, with its `#[cfg(test)]` at 92, so
91 lines of implementation and 22 of tests. It is one job: one JSON string in and one Rust `String`
out, the `\u` escapes and UTF-16's surrogate pairing, which is the reading half of what `json.rs`'s
`escape` writes. It came out of `jsondoc.rs` when `parse_number` needed JSON's own number grammar
and that file had two lines of headroom left; `parse_value` is its only caller.

`src/uischema.rs` is 237 lines by `wc -l`, inside the soft budget, with its `#[cfg(test)]` at 117,
so 116 lines of implementation and 121 of tests. It is one job: the shipped `ui.json` shape and the
rule table beside it. Its tests are half the file because each one is a table read back, and the
rule-edge test lives here rather than in `uistate.rs` because the rules it bites are declared here
and that file has 37 lines of headroom left. **It stood at 250, exactly at the soft budget**, and
the five keys that came out are the round's own subject: `display.opacity`, `display.hyprlandIcons`
and `display.shadows`, which are the compositor's and which Flea mirrors rather than owning a second
writable copy of, and `language` and `updates`, which nothing in this release reads.

`src/uistore.rs` is 397 lines by `wc -l`, over the soft budget and 3 under the hard cap, with its
`#[cfg(test)]` at 195, so 194 lines of implementation and 203 of tests. Just over half the file is
that test module because every claim it makes is about a real file, a real symlink, a real lock and
a real rename, and each of those costs a fixture on disk. The seam for the next change is the four
write helpers at the bottom, `make_dir`, `take_lock`, `refuse_a_bad_target` and `write_new`, which
know nothing about `Store` beyond the paths they are handed.

`src/uistate.rs` is 363 lines by `wc -l`, over the soft budget and 37 under the hard cap, with its
`#[cfg(test)]` at 188, so 187 lines of implementation and 176 of tests. It is one job in three
shapes and all three are the same merge: a file onto the shipped defaults, one caller patch onto a
document, and 0.1.3's `view.json` onto the defaults. They share `merge`, `fits` and the `SCHEMA`
walk, so cutting `patched` away from `from_file` would put the validator on one side of a file
boundary and the rule table's only other reader on the other. The seam, if this ever needs one, is
the value predicates at the bottom, `one_line`, `is_column_set`, `is_action_id` and `is_a_place`,
which know nothing about a document or a schema.

`src/backend/thumbspec.rs` is 312 lines, over the soft budget and under the hard cap: 190 the
discovery, the desktop-entry parser and `is_runnable`, the other 122 the test module. Those
three are one security boundary and are read together, so they stay in one file: splitting the
validation from the exec line it validates would be the wrong cut. **`argv` moved out**, to
`src/backend/thumbargv.rs`, when this file reached 398 of the 400 hard cap. That is a different
job: the table answers "which validated program declares this type", and `argv` answers "what
exact argv does that program get for this input". `argv` reads `Spec.exec` and nothing else here,
and the seam is where the two-URI rule lives, which is easier to see in a file that holds only
the substitution. Every test in the table file builds its fixture through the one-line
`one(body)` helper rather than repeating a seven-line `from_entries` call.

`src/backend/thumbargv.rs` is 121 lines, well inside both budgets: 24 the substitution, 97 the
test module. **That ratio is four to one and it is right**, not a smell: this file is a security
boundary, and every placeholder, the refusal, the absolutisation and both spellings of the input
need a real file, a real symlink and a real directory on disk before they prove anything. A
reader arriving without that context will read the ratio as top heavy; it is the cost of testing
a boundary against the filesystem rather than against a mock.

`src/backend/child.rs` is 231 lines by `wc -l`, inside both budgets and so not one of the files the
tool warns about, with its `#[cfg(test)]` at line 96, so 95 lines of implementation and 136 of
tests. It runs one argv
under a deadline and reports `Ran::Succeeded`, `Ran::Failed` or `Ran::NotStarted`. It came out of
`thumbs.rs` at 397 of the 400 hard cap, and it completes a three-part story each of whose parts is one file:
`thumbargv` builds the inner argv, `sandbox` wraps it, `child` runs the result. Nothing in it
knows about thumbnails, which is why the pool's `JOB_TIMEOUT` stays in `thumbs.rs` and is passed
in.

`ui/Pane.qml` is 393 lines by `wc -l`, over the soft budget and 7 lines under the hard cap. It stood at
exactly 400 of 400 and could not gain a line, which is why `ui/Header.qml` came out of it
first and alone, before any behaviour was added; it then took on the settle timer, the
thumbnail row map, the opener wiring, the input-to-rows stamps and the first-screen settle, and
reached 398. **There was almost no room left**, and PR 34's three-line `openTerminal` would have
put it at 401, so `openCursorMenu`'s body was the helper that went: it is menu placement, and
`ui/js/Menu.js` already owned where a frame sits when it opens at a point. It stays one
component because the integer model, held window, list-reply pairing, focus and action
dispatch share one state owner; splitting them would add a state boundary in the exact
path that prevents untagged backend replies from crossing directory navigation.

`ui/Header.qml` is 70 lines, well inside both budgets. It is the column header band, its
labels and its rule, lifted out of `Pane.qml` whole and carrying no behaviour of its own. The
cut shipped as its own commit exactly so that no behaviour change could hide inside a move.

`ui/js/Errors.js` is the second such cut, made for the same reason and shipped the same way.
`Pane.sentence` was already a pure function of two strings with no QML in it, so it moved to
`ui/js/` whole and gained the suite every other file there has, `tests/js/errors.js`, which is
what makes the move provable rather than merely asserted.

`ui/NetworkMounts.qml` is 265 lines by `wc -l`, and it is the third cut of that class. It was 343 on
its own branch and 400 on the 0.1.4 composition branch, over the same base: the two changes are
additive to different halves of one file, so no resolution of that merge fitted the 400 cap, which is
a number no branch gate can see because neither branch is over it alone. Two whole subjects came out
before the merge rather than inside it, which took it to 250, exactly the soft budget; the `gio info`
deadline below then took it to 265, so the file reports over soft again and has 135 lines left before
the cap. `ui/MountListing.qml` is 84 lines and owns the five second `gio mount -l`
poll, its 10 s bound, the re-read queued mid-listing and the collector fallback; the Service keeps one
`_mountListing` string and rebuilds on its `listed()` signal. `ui/NetworkPlaces.qml` is 74 lines and
owns the bookmarks file: the write `FileView`, `rename()`, `forget()`, and the one blocking `write()`
those two share. Both cuts shipped as one commit carrying no behaviour change, the way `ui/Header.qml`
did; what `forget()` writes changed in the commit after it. Neither could go into `ui/js/Mounts.js` or
`tests/js/mounts.js`: `rowMenu()`, `railLabel()` and `removeBookmark()` are what took the first to 299
of its 300 hard cap, the second is exactly 300, and the file that owns the subject was already full.

`ui/Row.qml` is 166 lines, under both budgets. It gained the icon `Image` and its
`sourceSize`, the two read-only aliases the icon checks assert through, and `iconSource`,
which answers a thumbnail URL when the pane holds one for this row and the OEM two-step icon
lookup otherwise.

`ui/Opener.qml` is 92 lines, well inside both budgets: three `Process` objects, three functions
(`open`, `openTerminal` and `copyText`) and five signals. `flea --open` waits for `gio open` and
not for the application, which is 11 to 15 ms against an `Exec=` handler but 0.32 to 0.75 s against
a `DBusActivatable` one, so one process serves every open and a second Enter is dropped for that
long and told to try again; this is the only component in the tree that runs `flea --open` or
`flea --terminal`.

`ui/js/Thumbs.js` is 77 lines by `wc -l` against a 200-line soft budget, and its suite
`tests/js/thumbs.js` is 66. It is arithmetic over the row map and nothing else, with no QML
import, which is what lets `./tests/js.sh` mutate it and watch a check redden.

`src/backend/thumbwrite.rs` is 280 lines, over the soft budget and well under the hard cap: 179
the temp creation, the chunk writing and the marker, the other 101 the test module. It went over
the soft budget when `write_stamped` gained the strip pass that keeps a published entry to one of
each key it owns, and the test that pins it walks the chunks twice, once first-match and once
last-match, because agreeing is the whole property.

`src/backend/thumbcache.rs` is 312 lines, over the soft budget and well under the hard
cap. 176 of those are the test module, which carries its own on-disk fixtures: `lookup`'s
ordering and its `Thumb::MTime` guard are both invisible to a pure-function test, so they
are proved against real files written under a per-pid temp root through `Cache::at`. The
implementation stays one file because the URI builder, the digest-named paths and the
`tEXt` reader are three parts of one cache key: a change to any one of them silently stops
matching entries the rest of the desktop wrote, and the tests that pin that against a real
entry have to see all three.

`src/backend/run.rs` is 425 lines by `wc -l`, already over the hard cap before this change, and has
no test module at all: it is the command loop and the window writes, and every
one of its behaviours is proved through the real binary by `tests/protocol.sh` and
`tests/thumbs.sh`. The two small structs it carries, `Tables` for the four databases read
once per process and `State` for everything the loop mutates, exist so a handler takes six
arguments instead of the twelve the flat form reached; their fields are `pub(crate)` because
the thumbnail request policy in `src/backend/thumbreq.rs` is the same loop's other half. **It
reached 451 of the 400 hard cap in the dirsize wave and was split there**: this file already
described it as "the command loop and the thumbnail request policy", two jobs, and the cut is
that sentence.

`src/backend/thumbreq.rs` is 133 lines by `wc -l`, inside both budgets and, like `run.rs`,
without a test module: `tests/protocol.sh` and `tests/thumbs.sh` prove it through the real
binary. It is the thumbnail request policy alone, the per-row cache lookup, the queue-once
map, cancel and result reporting, moved out of `run.rs` whole. Nothing in it touches the
event loop, and `run.rs` keeps `forget_rows` because a listing change invalidates dirsize
state too, not only thumbnails.

`src/backend/thumbs.rs` is 393 lines by `wc -l`, over the soft budget and under the hard cap. Its
`#[cfg(test)]` is at line 250, so 144 of those are the test module, and that is where the cost sits: proving cancellation without a
race needs a worker pinned inside a real child, and the round trip through a real thumbnailer,
the real sandbox and the rename is the only test that proves the subsystem end to end. The
implementation is the other 249 lines, after the PNG writing and the temp creation moved out to
`src/backend/thumbwrite.rs` and running one child under a deadline moved out to
`src/backend/child.rs`. What is left is the queue, the worker and one job's lifecycle, and it
stays one file because the queue, the pop and `cancel` share one invariant: splitting the worker
from the queue it pops would put the two halves of that invariant in different files.

`ui/Theme.qml` is 264 lines, over the soft budget and under the hard cap. Theme and
user-override parsing plus palette and token application stay together as the single
theme owner. Splitting its pure parsers is deferred because that change needs its own
automated regression coverage.

## The key table is generated

`keys.toml` at the repository root is the single source of truth for every binding.
`ui/js/Keymap.js` is generated from it by `tools/flea-keymap-gen` and must not be hand
edited: change `keys.toml`, run the tool, commit its output.

`docs/images/glyphs.svg` is generated the same way, by `tools/flea-glyph-sheet` from the `PATHS`
table in `ui/js/Icons.js`. It has no diff guard, so re-run the tool whenever a mark joins or
leaves that table: the sheet kept drawing `send` twelve minutes after `e4b4911` took it out, and
never drew `drive`, `filter` or `lock` at all.

Three guards cover it, and each catches what the others cannot. `./tests/keymap-gen.sh`
regenerates into a temp file and diffs that against the committed one, so an edit to
`keys.toml` with no regeneration and a hand edit to `Keymap.js` both turn it red, and the
diff names the stale file either way. The same script then hands every `Qt.Key_*` the
generator emitted to a `qml6` probe and fails naming any that is `undefined`, because a
mistyped `key = "Downn"` generates `key === Qt.Key_Downn`, which is false forever and diffs
perfectly clean. `tests/js/keymap.js`, run by `./tests/js.sh`, asserts the lookups
themselves, so it catches a binding wired to the wrong action; it is a hand-maintained list,
so it says nothing about a binding nobody wrote an assertion for.

The reasoning the hand-written `Keymap.js` used to carry lives in `keys.toml` now, one
comment above the block it explains: control-modified keys are checked first, so plain `d`
can mean cut while ctrl-d pages, and the character is authoritative for letters, so shift-g
is distinguishable from `g`. The generated file carries only the header saying where it came
from.

A `[[shift]]` table joined this for Task 9's shift+arrow selection extend. Unlike `[[ctrl]]`,
whose block returns `""` on no match so an unbound ctrl-combo never falls through to a plain
binding, the generated `[[shift]]` block has no such return: a shift-modified letter is
already distinguished by its own capital text (the `G` idiom above), so an unmatched
shift+key needs to fall through to the ordinary key and text switches rather than being
swallowed. The table exists only to give the arrow keys, which carry no text at all, a
shift-modified meaning.

The generator's block parser is a plain `while read` loop over `name = value` lines, not the
multi-statement `awk` the plan sketched, because the project's code rules send a
multi-statement `awk` back for exactly that rewrite and the loop came out shorter and needs
no second language. Do not restore the `awk`.

A `[[pointer]]` table joined this on 2026-09-02, when a single left click stopped opening a
row and the second tap started to. It declares what each button, modifier and tap count does
in five places, and the generator emits it as `Keymap.POINTER`: the listing, the columns view's
two neighbour columns, the rail, the `window` itself and the `chrome`. `ui/js/Tap.js` is the
only code that decides the first three and `tests/js/tap.js` drives every listing and neighbour
row of the table through that file, so neither side can move without the other. `tests/ui.sh`
case `click` then drives real clicks at the window, which is the half a JavaScript suite cannot
reach: it is what says a delegate hands `Tap.tapped` the tap count and the modifiers the click
actually carried.

The last two rows landed with issues 20 and 45 and are not `Tap.js`'s. `window` is the mouse's
back button, which belongs to no row: `ui/WindowBody.qml` carries the handler and `ui/js/Nav.js`
`mouseBack` decides between the history and the climb. `chrome` is the path above the listing and,
in the dual view, each pane's own path, whose segments `ui/Crumb.qml` draws as their own click
targets for both, placed by `ui/ChromeBar.qml` and by `ui/PanePath.qml`, from `ui/js/Crumbs.js`.
Until 0.3.2 a dual pane's path was one `Text` answering only the double click, so a tap on a parent
there did nothing, measured on 0.3.1 and on the 0.3.2 candidate after the second report on issue 45;
the `row` column reads `parent` there because the leaf is the directory already listed and answers
no single click. Neither `where` has a `pointercase_` driver in `tools/flea-acceptance-drive`, so
both report as derived and undriven in that battery; `tests/js/tap.js` holds their counts and drives
neither, because both are QML bindings rather than `Tap.js` calls, and **`tests/js` is structurally
unable to press either one**. `tests/ui.sh` case `click` is what presses them at the real window,
and case `dual` presses a pane's crumb from `paneCrumbCentre`, then double clicks that pane's path
in its padding, past its last crumb and on its own folder's crumb from `panePathRect`. A pane's path builds no crumbs while it is hidden,
because the single view keeps it at height 0 and rule 6 is exactly that cost.

The `Qt.BackButton` binding is now driven at the product, and the probe that used to stand in for it
is the reason to say what changed. That probe was a standalone Quickshell `FloatingWindow` carrying
nothing but a `TapHandler`, clicked with `ydotool click 0xC3`: it shows Hyprland delivering that
button to a Quickshell surface and Qt reporting it as `Qt.BackButton`, and it never loaded the
shipped tree, whose `ListView`, delegates, rail and overlays all sit under the same handler.
`grep -rn acceptedButtons ui/*.qml` finds no child that accepts the button, so nothing should take
it first. `tests/ui.sh` case `click` now closes that gap the way this paragraph said it had to:
after the crumb press it parks the pointer over a listing row with `omarchy-drive move`, sends
`ydotool click 0xC3` twice, and reads the path back through the IPC seam both times, so the history
branch and the climb branch of `mouseBack` are each pressed through the shipped tree. The crumb half
is pressed the same way, from `crumbCentre`, which is the seam `ui/Ipc.qml` grew for it.

A crumb click answers on the first tap, GM's ruling of 2026-09-22. `ui/Crumb.qml` used to carry
`exclusiveSignals: TapHandler.SingleTap | TapHandler.DoubleTap`, which makes the tap count decide by
holding `singleTapped` until the double-click interval expires: measured on this box, 392 to 433 ms
after the press against Qt's 400 ms interval, on every crumb click. Nobody double-clicks a
breadcrumb, so a parent now opens at once, a double click on a parent is simply two taps, and the
double click that types the path lives only where a single tap opens nothing: the leaf segment, the
collapsed marker and the strip beside the crumbs, which `keys.toml` calls `inert`. Ctrl+L and `:` still
open the bar anywhere. `tests/ui.sh` case `click` double clicks a parent with the backend stopped,
because the path is written only when a listing answers: a listing landing between the two taps
rebuilds the crumbs and hands the second tap to a fresh delegate, which would pass with the guard in
`onDoubleTapped` deleted. The same case double clicks the collapsed marker, the guard's other arm.

Its effect field is `does` and not `action`, and that is load bearing. `tools/flea-acceptance`
derives its whole key checklist with one `sed` for `^action = ` over this file, with no table
scoping, so an `action =` in a pointer block would put an item on that checklist that no key
can press. The generator refuses an empty or unreadable `[[pointer]]` table for the same
reason `[digits]` is expanded by hand in that battery: a checklist derived from an empty table
passes by having nothing in it.

A `[[preset]]` table joined this with the settings panel's Keys section, and it is the whole of
the four-value chooser SettingsKeys.html draws. Each row names the preset it belongs to, the modifier state, the Qt key,
the chord as the Keys section prints it, the action and a label. The generator emits it twice
from that one row: as `Keymap.PRESET_KEYS`, which the settings panel lists, and as the if-chain
inside `Keymap.lookupPreset`, which `lookup()` consults before every shared table. Emitting both
from one row is what stops the panel advertising a chord the preset does not bind, and emitting
the binding as a literal `Qt.Key_*` is what keeps it inside the `qml6` probe above.

The live preset is a module-level `var preset` in the generated file, set by `ui/ViewState.qml`'s
`onKeysPresetChanged`. A `.pragma library` holds one copy per QML engine, so that one assignment
reaches every caller of `lookup()` with no second wire and no plumbing through `ui/js/Focus.js`
or `ui/Pane.qml`, both of which sit against their file budget. Every one of the four presets owns a
row in that table. SettingsKeys.html's inventory gives `default` and `vim` a dash on the three view
rows, but view switching is bound in no shared table, so a Default that overlaid nothing shipped
with no keyboard route to the views at all; GM ruled on 2026-09-06 that both carry the Mac spelling,
`ctrl-1`, `ctrl-2` and `ctrl-3`, which is safe because only one preset is ever live. Every other row
a preset governs is already a bare shared key. `ui/ViewState.qml` is the validator: it resolves a
stored name that is not in `Settings.PRESETS` to the first of them, `default`, so an unknown name,
which would match no overlay row, never reaches the generated module.

**A chord claimed twice inside one preset fails the build.** That is SettingsKeys.html's "Conflicts
fail the build", and until this change it was not true: a second `mac` `ctrl-1` claiming `viewGrid`
emitted two rows into `lookupPreset`'s if-chain, exited 0, and let the first silently win.
`preset_conflict` keys on the preset with the modifier state and the Qt key, never the printed
chord, because that is what the if-chain matches, and it names the preset, the chord and both
actions. Two presets may hold the same chord, because only one is ever live. The tool takes the
table to read as its second argument, so `tests/keymap-gen.sh` proves the refusal against a broken
copy in its own probe directory rather than by editing the table this repo ships.

**A preset overlay must never hold a chord the `[[sheet]]` table draws.** The sheet is one static
array with no preset of its own, so a cap it draws for a Mac-only chord would be wrong for half
its readers the moment the toggle moved. `tests/js/keymap.js` resolves the whole sheet under both
presets and fails if any row answers differently.

The tool emits JavaScript only. Plan 6 adds the Rust output together with the terminal key
type that consumes it; a generated module with no caller is dead code, so the second output
waits for its consumer.
