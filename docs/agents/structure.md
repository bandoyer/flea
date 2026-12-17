# Module map and UI structure

## Module map

- `main.rs` dispatches on argv, and this is every flag it matches: `--backend` runs the command
  loop, `--prewarm <path> <first> <dest>` writes the prewarm file, `--open <path>` hands one file
  to the desktop's handler, `--terminal <dir>` opens the configured terminal there,
  `--update [check]` asks the installing source for a newer Flea or opens Omarchy's updater,
  `--default [off]` claims or releases the OS-level default, the "Show in folder" registration and
  the chooser routing together,
  `--youleftmeforstrata` is the undocumented second spelling of `--default off`, `--picker [off]`
  claims or releases the desktop's file chooser alone, `--pick <reply>` opens one chooser window
  for `tools/flea-portal`, `--ui-state [<patch>]` reads or merges the shared view state,
  `--prefetch <list>` is the launcher's read-ahead helper, which `gui.rs` alone starts and which forks
  and exits 0 whatever the list holds, see "The first window",
  `--version` prints the version, `--print-target` resolves `--select`'s pair for the tests, and
  anything else opens the window, on `--select`'s parent directory when one is given, unless
  explicit `--tui` requests the terminal interface, `--gui` being the explicit spelling of the
  window a bare invocation already means, see "Modes".
- `paths.rs` resolves the UI directory and whether a display is available.
- `gui.rs` execs `qs` against the resolved UI directory.
- `thp.rs` the one `prctl(PR_SET_THP_DISABLE)` declaration, `disable()` and `enable()`.
- `open.rs` hands one file to `gio open` and waits for it, see "Opening a file".
- `terminal.rs` hands one directory to `xdg-terminal-exec --dir=` and does not wait, see "Opening a file";
  its `detach` is the set of guards every program Flea starts and does not wait for carries.
- `update.rs` `flea --update [check]`: the install kind, the source's answer, and Omarchy's updater, see "Updates".
- `defaults.rs` claims or releases the OS-level default: the desktop-entry install check,
  the `inode/directory` MIME default via `xdg-mime`, and reporting each half, see "Modes".
- `hyprkeys.rs` adds or removes the additive, markered block in Omarchy's
  `~/.config/hypr/bindings.lua` that binds the two file-manager chords to Flea, see "Modes".
- `userfile.rs` resolves `$HOME`, `$XDG_CONFIG_HOME` and `$XDG_DATA_HOME`, walks the XDG data
  ladder for an installed file, and rewrites a per-user file through an exclusive temp plus
  rename, see "Predictable path writes".
- `error.rs` the one error type, naming the failing operation and input.
- `json.rs` the wire's JSON: read one named field out of one line, escape one string into one.
- `jsondoc.rs` one whole JSON document in and out, which the one-line scanner above deliberately is not.
- `jsonstring.rs` one JSON string in and one Rust `String` out: the escapes and the surrogate pairs.
- `uischema.rs` the shipped `ui.json` shape and the rule each key is measured against.
- `uistate.rs` the `ui.json` merges: a file onto the defaults, one caller patch, and 0.1.3's `view.json`.
- `uimigrate.rs` the one-time changes a stored `ui.json` is owed, applied on read and recorded by its
  `stateVersion` stamp, see "The state file".
- `uistore.rs` where `ui.json` lives and the one locked, atomic way it is rewritten, see "The state file".
- `backend/mod.rs` is module declarations and nothing else, the `#[cfg(test)]` ones included. It
  declares more modules than the list below names, which is the load-bearing ones and not a census.
- `backend/listing.rs` the arena-backed `Listing`.
- `backend/aliases.rs` resolves a MIME alias to its canonical name, see "MIME aliases".
- `backend/scan.rs` phase 1: readdir plus `file_type()`.
- `backend/sort.rs` parses the sort key, holds the name order, and holds the one sentence a key it does not know answers with.
- `backend/meta.rs` phase 2: stat a row range for a `window`, or every row for a size or date sort.
- `backend/metasort.rs` the size and date orders: sorts an index over the metadata pass, then
  gathers the spans behind it, see "Two-phase listing".
- `backend/owner.rs` resolves a uid to its login name from `/etc/passwd` alone, for the meta reply.
- `backend/mime.rs` resolves a file name to a MIME type from the shared globs2 database.
- `backend/icons.rs` resolves a MIME type to a freedesktop icon name from generic-icons.
- `backend/md5.rs` computes the thumbnail cache's filename digest, see "Thumbnail cache".
- `backend/thumbspec.rs` parses the `.thumbnailer` files on the search path into a table of
  validated specs, see "Thumbnailer specs".
- `backend/thumbargv.rs` turns one spec plus one input into the exact argv a child is exec'd
  with, see "Thumbnailer specs".
- `backend/thumbcache.rs` names and reads entries in the shared thumbnail cache, see
  "Thumbnail cache".
- `backend/thumbwrite.rs` creates the temp, stamps the PNG and writes the fail marker.
- `backend/sandbox.rs` wraps a thumbnailer's argv in bwrap and prlimit, see "Thumbnail sandbox".
- `backend/child.rs` runs one argv under a deadline and says whether it succeeded, failed or
  never started, which is the whole of what decides a `fail/` marker, see "Thumbnail pool".
- `backend/thumbs.rs` the bounded, cancellable thumbnail pool, see "Thumbnail pool".
- `backend/proto.rs` the wire types, the request dispatch and the one-line responses.
- `backend/rows.rs` serialises one window of rows and its per-response Kind dictionary.
- `backend/rowguard.rs` stamps each rows line with its listing's numbering and refuses a trash,
  transfer, paths or menu snapshot that names an older one, see "The listing swap".
- `backend/thumbreq.rs` the thumbnail request policy: cache lookup, queueing, cancel and
  result reporting, see "Thumbnail requests".
- `backend/run.rs` the command loop, see "Thumbnail requests". stdin is read on its own
  thread and the pool answers on its own channel, and a forwarder thread joins the two, so
  client requests and worker results arrive on one `recv`, because `std` has no `select`.
- `backend/dirsizeworker.rs` runs one cancellable size job at a time, with generation-checked
  replies and an explicit 16 MiB stack for the recursive walker. Navigation never joins it.
- `backend/events.rs` the `Event` those sources arrive as, and the forwarding threads that join
  them onto the loop's one channel. It came out of `run.rs` at 398 of the 400 hard cap, and it is one
  job: how work reaches the loop, as against what the loop does with it.
- `backend/watch.rs` the one inotify watch on the directory the current listing came from, its
  reader thread and the `changed` line it answers with, see "The open directory is watched".
- `heap.rs` pins glibc's mmap threshold for the backend, see "The listing arena returns to the OS".
- `launcher/mod.rs` re-exports `prewarm`, nothing else.
- `launcher/prewarm.rs` writes the listing and first screenful before the UI starts.
- `ui/boot/shell.qml` owns the pragmas, the window, its geometry readers and the scene-graph
  error path; it holds nothing else, see "The first window".
- `ui/WindowBody.qml` owns everything inside that window: the view, the startup path, the quit
  handshake and the read-only IPC seam. It is loaded by file: URL, so it has no qmldir line.
- `ui/RendererRetry.qml` owns the OpenGL retry argv, loaded by file: URL only once the scene
  graph has failed.
- `ui/Backend.qml` is the only QML component that talks to the Rust child, and carries
  `thumb` and `thumbcancel` out and `thumbed` in alongside `list`, `window` and `sort`.
- `ui/ViewState.qml` reads `ui.json` once at startup with a blocking `FileView` and writes nothing
  itself: every change, the header menu's columns and all three settings sections alike, goes back
  out through `flea --ui-state` as a patch naming that change alone, see "The state file".
- `ui/js/UiState.js` is `ViewState`'s writer bookkeeping and the two pure rebuilds every writer goes
  through: the newest patch a writer landed, what the running writer carries and what waits behind
  it, and the key and group rebuilds `ViewState` runs over both the state it draws and the patch it
  owes. It imports no QML, so
  `tests/js/uistate.js` can redden on a mutation of the rule that only a zero exit proves a save.
- `ui/Theme.qml` owns the singleton palette, type and spacing tokens from the Omarchy
  theme plus the user override.
- `ui/Pane.qml` owns one directory view, its integer model, held window, actions, the
  settle timer and the row-to-thumbnail map, see "Thumbnail requests in the GUI".
- `ui/PaneWire.qml` is where every reply from outside the window lands: the backend's, and
  those of the three foreign programs the pane runs (`ui/Opener.qml`, `ui/ShareLink.qml`,
  `ui/Taildrop.qml`); it writes through the pane handed in and owns only the state a reply needs
  before the pane has a row for it: the folder a `made` line will open an editor on, and the
  watched re-read's debt, timer and cursor anchor, see "The open directory is watched".
- `ui/PaneSwap.qml` is where a listing's `listed` and `rows` replies land, and holds the old rows
  on screen until they do, see "The listing swap"; `ui/js/Swap.js` makes its decisions.
- `ui/Header.qml` renders the column header band and its rule, and owns nothing else: it
  was lifted out of `Pane.qml` at the 400-line hard cap and has no behaviour.
- `ui/Row.qml` renders one row delegate: the icon slot, which a thumbnail replaces in
  place, the PlainText name and the semantic colours.
- `ui/Opener.qml` is the only component that runs Flea's own opening modes, by running
  `flea --open`, `flea --terminal` and a one-line `sh` that pipes into `wl-copy`, which is why
  `wl-clipboard` is a `depends` entry, see "Opening a file".
- `ui/ContextMenu.qml` is the one pane-owned right-click popup and its single Open action.
- `ui/StatusBar.qml` renders the path, row counts and transient messages.
- `ui/TabBar.qml` is the window's tab strip, hidden with no height until a second tab exists.
- `ui/ChromeBar.qml` renders the top chrome, and owns the path bar: the same strip typed into
  rather than drawn, opened by `:`, `Ctrl+L` or a double click on the path.
- `keys.toml` is the one key table, and `tools/flea-keymap-gen` turns it into `Keymap.js`.
- `ui/js/Keymap.js` is the generated key-to-action lookup and imports no QML.
- `ui/js/Format.js` is the pure size, date and permission formatter.
- `ui/js/Errors.js` turns a backend failure into the one sentence the status bar shows, and
  imports no QML; it was lifted out of `Pane.qml` at the hard cap and has no behaviour of
  its own.
- `ui/js/Thumbs.js` is the pure row-to-path map and the visible-row request plan, and
  imports no QML so `./tests/js.sh` can redden on a mutation.
- `ui/js/Tabs.js` is the directory-tab snapshots and the t/w/1-9 policy, and imports no QML. A
  snapshot carries a cursor and a selection only across a switch that re-lists nothing, because an
  index names a row and a re-read can put a different file behind the same number.
- `ui/js/Trash.js` is the dd pair's arm-and-fire policy, split out of `Focus.js` at its cap.
- `ui/js/Collide.js` is the paste-collision card's pure decisions: its words, where h, l and Tab move
  its focus, and the question and transfer it shapes. `ui/CollideHost.qml` holds the transfer waiting
  on the answer and `ui/CollideConfirm.qml` draws the card; `backend/collide.rs` answers the question
  and applies the choice, see "Write operations and the undo journal".
- `ui/js/TextSize.js` is the Display section's text size: the seven stops the SettingsScale board
  documents, 9, 10, 11, 12, 14, 16 and 20 px, the two modes it names, and the sentence a chord
  announces. `ui/ViewState.qml` stores `display.textSize` as `{"mode":"system"}` or `{"mode":N}`,
  which is `src/uischema.rs`'s own rule for that key and the only stored shape, and owns
  the writers, `ui/Theme.qml` derives its whole token ladder from the size in force, and `keys.toml`
  aliases `textSizeUp`, `textSizeDown` and `textSizeReset` onto the same three writers, so no
  surface reads the chord itself and a chord and a row cannot hold two different sizes. The monitor
  scale is the compositor's: `ui/Theme.qml` reads it once from `hyprctl monitors -j` and the panel
  shows it read-only, because the board rules that Flea does not step or cycle it.
- `ui/js/Settings.js` is the settings panel's whole model: the three sections, the context-menu
  action inventory and its groups, the tri-state master over the six basic actions, which
  `masterState` derives from `menu.hidden` rather than storing beside it, the Shortcuts group's
  single `keyHints` row, which is the one check that is not a menu action and so is never in
  `MENU_GROUPS`, and the row list each section draws. Pure, so `tests/js/settings.js` drives every control without a window.
  `ui/SettingsPanel.qml` paints what `rows()` returns and owns the panel's two-sided keyboard,
  `ui/SettingsRail.qml` the section rail and `ui/SettingsRow.qml` one row of the pane.
- `ui/js/SettingsAbout.js` is the About section's rows, the Updates group among them; `ui/js/Settings.js`
  routes `rows("about")` to it.
- `ui/UpdateCheck.qml` is the updater singleton: the check and launch processes and the six hour poll,
  see "Updates". `ui/js/Update.js` is its state and every word the row, the note and the footer use.
- `ui/DefaultClaim.qml` is the Make Flea the default singleton: the handler read, the entry probe,
  the `flea --default [off]` run and the portal restart after it. `ui/js/MakeDefault.js` is its state, the row, the note and what a press
  runs; see "Make Flea the default, in Settings > About".
- `ui/js/MenuRefresh.js` is where the menu's keyboard cursor lands when a provider refresh rebuilds the
  rows under it, and `ui/MenuEdgeFade.qml` is one edge of a menu that scrolls; both came out of
  `ui/js/Menu.js` and `ui/ContextMenu.qml` whole, see "File budget".
- `ui/js/Menu.js` `applyHidden` is the only consumer of the stored hidden set, and it runs at the
  end of `listingEntries`, so a switched-off action leaves every menu that carried it at once.
  `open` and `toggleHidden` are refused there as well as drawn locked in the panel, so a
  hand-edited state file cannot empty the menu.
- `ui/js/PreviewKeys.js` is what the preview overlay does with a key, and the 5 s seek step only it
  reads, split out of `Focus.js` at its cap the second time it reached one.
- `ui/js/RailKeys.js` is what the rail does with a key, split out of `Focus.js` at its cap the third
  time it reached one; `Focus.handleKey` calls it directly, as it already called `PreviewKeys`.
  Enter or `l` on a row (#181) arms `Sidebar.focusOnOpen` and moves focus into the folder only when
  its open lands through `openFrom`, so a mount, or a share whose `gio info` is slow or never answers,
  leaves focus on the rail rather than in the folder it came from.
- `ui/js/Menu.js` is what either menu holds and where its frame sits: the submenu test, the
  edge clamp, the listing and header row lists, and `openAtCursor`, the keyboard's own entrance,
  which came out of `ui/Pane.qml` when PR 34's `openTerminal` would have pushed it past its cap.
- `ui/js/Scale.js` is the interface scale's step, clamp and sentence; `ui/ViewState.qml` holds it
  for the window and `ui/Theme.qml` multiplies its own tokens by it, so no surface reads the chord
  itself. It is a session value: the state file stores an Omarchy text-size stop and no multiplier.
- `ui/js/PathBar.js` is what a typed path line means: the tilde, the relative name, the
  `file://` URI, the interior `.` and `..`, and what Tab makes of one directory's names. Pure,
  so `tests/js/pathbar.js` drives all of it; the field itself is `ui/ChromeBar.qml`'s.

## Where the backend binary comes from

`ui/Backend.qml` spawns the child as `[Quickshell.env("FLEA_BIN") || "flea", "--backend"]`.
A relative path cannot be right, because `Process` resolves it against the working
directory of the `qs` process rather than against the config directory, and `qs` is started
from several different directories here, including a non-interactive ssh whose cwd is
`$HOME`. Measured with `command: ["./target/release/flea", "--backend"]` and `qs` started
from `$HOME`: the child never ran, and the log read `Process failed to start, likely
because the binary could not be found. Command: QList("./target/release/flea",
"--backend")`.

`workingDirectory` does not rescue it. It can only relocate a relative path that is wrong
in the packaged layout anyway, where the binary installs to `/usr/bin/flea` and the UI to
`/usr/share/flea/ui/`, so no single working directory makes `./target/release/flea`
correct in both layouts.

The default is therefore the bare name `flea`, which is exactly what a packaged install
puts on PATH, and `FLEA_BIN` is the development seam that points at `target/release/flea`
in this tree. Every script that starts `qs` for a test exports it. It is a deployment seam
and not a tuning knob: a user never sets it.

## Every component needs a qmldir line

`ui/qmldir` is the type authority for that directory, and **the qualifier decides whether a
reference goes through it**. An unqualified name resolves only through the qmldir, so a bare
`Backend` is a type only because a line declares one, however correct `Backend.qml` itself is.
A namespace-qualified name does not: under `import "." as Flea` an undeclared sibling still
resolves by file name, so `Flea.StatusBar` loads `StatusBar.qml` with no qmldir line at all.
`WindowBody.qml` carries both `import "."` and `import "." as Flea`, so both spellings are in scope
and only the qualified one falls back to the file on disk. Deleting the `Header`, `Row` or
`StatusBar` line therefore does nothing whatever with the caches cleared, not an error and not
a warning, while deleting the `Backend` line breaks the load outright: `StatusBar` and
`Backend` are both used from `WindowBody.qml`, and the qualifier is the only thing separating them.
Adding `ui/Backend.qml` alone left the config refusing to load, and the entire message
was `ERROR: Failed to load configuration` followed by `caused by @shell.qml[25:13]: Backend
is not a type`, which names the line that uses the type and says nothing about the qmldir.
Deleting that one line from a working tree reproduces it exactly and putting it back clears
it.

**Every component added to `ui/` still needs its own line**, `<Name> 1.0 <Name>.qml`,
alongside `singleton Theme 1.0 Theme.qml`. The qualified form loading undeclared is not a
licence to skip it: a singleton has no unqualified fallback and `Theme` is referenced bare
everywhere, and the first bare reference anyone writes to an undeclared component fails the
whole config load with a message that points at the use and never at the qmldir.

## Where the UI patterns come from

`ui/ContextMenu.qml` is a plain overlay `Item`, not a Controls `Popup`. It fills the pane, sits
at `z: 1` above the list, and stays invisible until `openAt` places its frame and sets `opened`.
A backdrop `MouseArea` gives close-on-press-outside and the action's `Keys.onPressed` gives
close-on-escape, which together are what the popup's `closePolicy` used to provide. `Pane.qml`
reads `menu.opened` and never `menu.visible`, because a full-pane overlay's visibility is not the
menu's state.

That was the only Controls import in the tree, and it cost 10 to 12 ms of warm startup and 2.2 MB
of PSS, measured across nine interleaved pairs and slower in 9 of 9. Dropping it moved the warm
product path from about 205 ms to about 193 ms, faster in 16 of 18 pairs over two nine-pair runs
with the arms swapped between them.

Closing a popup restored focus to the item that had it for free. The overlay does not, so `openAt`
records the sibling holding active focus and `close` hands it back. Without that the list stopped
answering the keyboard after Escape, which is exactly what `./tests/ui.sh menu` catches by pressing
a cursor key after Escape. The pointer convention the menu answers is
`/usr/share/omarchy/shell/Ui/WidgetButton.qml:94-116`, where left and right arrive through one
handler and the button decides. No QML is imported from `shell/Ui`: the pointer convention was
copied, not imported. `qs.Commons` is a different matter: not a public API, but already
load-bearing tree-wide (Theme, NetworkDialog, SidebarRow, ContextMenu and Preview all import it
for Style and Color), so an `omarchy update` reshaping it is a standing, tracked risk rather
than a rule any one file breaks.

## How the list renders

`ui/Pane.qml`'s `ListView` sets `clip: true` because the top row of a wheel-scrolled viewport is
only partly inside the list, and the rest of it draws over the column header: the cursor's accent
band, its edge bar and the row's filename all landed on top of the header labels and the header
rule. `tests/ui.sh cursor` counts the accent pixels in the header band to hold that closed.

**It also sets `reuseItems: true`, and that is safe here only because `ui/Row.qml` has no
`Component.onCompleted`.** Every property the delegate draws is a binding that reads `index`, so a
row leaving the small `cacheBuffer` is re-bound rather than destroyed and rebuilt. Imperative
setup in the delegate does NOT re-run on reuse, so anything added there later has to move to a
binding or to `ListView.onReused` or this line has to go. Measured in Plan 5 Task 5a on the
100,000-file fixture, nine interleaved pairs each driving 2400 wheel detents then 400 single-row
`j` steps: the fling cost 1.60 s of process CPU without reuse and 1.46 s with it, reuse winning
every one of the nine pairs, and the row-by-row steps cost 0.94 s against 0.72 s, again nine pairs
out of nine, about a quarter less on the churn case reuse exists for. Input to rows for one `G`
jump, stamped inside the UI, went from a median 39 ms to 37, reuse winning eight pairs and tying
one. It is not free, and the direction reverses here: peak PSS after that fling rose from
76,146 KiB to 77,299 KiB, reuse the WORSE arm in all nine pairs, about 1.1 MiB of pooled
delegates, `pss_kb` over 1024. **That cost does not reach either
field column**, because the benchmark samples PSS from launch to settle and never scrolls:
first-paint PSS moved by a median 0.16 MiB on the scale fixture over five interleaved pairs, with
per-pair deltas of 16 to 626 KiB against a 455 KiB spread inside the base arm, and by 0.06 MiB on
the media fixture over nine, where reuse is the higher arm in 6 of 9 and the lower in 3, and the
57 KiB median-to-median sits well inside the base arm's own 727 KiB spread. Call it a fifth of a
megabyte at worst where the fling costs 1.1.

The correctness hunt was the point rather than the timing. A delegate that failed to re-bind shows
the wrong icon on a row, so the check pairs delegate state against model state through the
read-only seam: `rowIcon(i)` is what the row draws and `thumbFile(i)` is what the pane holds for
that index, and they must agree for every instantiated row. A purpose-built fixture of 100 jpegs
and 100 text files interleaved by name puts both kinds on every screen. Zero violations across
eight dumps, with and without reuse, after a hard fling and after scrolling out past the buffer and
back to the top. The dumper and the comparison both live at `~/bench/t5a-rows.sh` and
`~/bench/t5a-checkrows.py`, outside the repo, so the next session re-runs them rather than
rebuilding them.

**The comparison was proved able to fail twice, and the second control is the one to copy.** A
mutation of a saved dump, swapping two rows' drawn icons and relabelling a thumbnailed row as
`.txt`, reddens it with three violations. Stronger, and run live on the box: an arm whose delegate
takes `thumb` in `Component.onCompleted` instead of binding it, which is exactly what a real reuse
break looks like, produced **21 violations across the 21 thumbnailed rows of the screen while the
qs log still reported `LOGCLEAN`**. **The log check alone would never have caught a live reuse
break**, so anything that touches delegate reuse runs this comparison and not a clean log.

## The list model

Task 8's registered decision rule, written before any measurement was taken through the product
path: ship `ScriptModel` plus Qt's documented `ItemSelectionModel` only if BOTH an interleaved
fling on the scale fixture drops no more frames than the integer model does within the
run-to-run spread AND the scale `Pss` regression sits inside a 1 MiB budget; otherwise keep
`model: root.total` (rule 2 above) and hand-roll selection as an index set. A windowless probe
had already measured `ScriptModel` holding 100,000 integers at about 3.7 MB more `Pss` than the
same process holding nothing, so the prediction, registered in advance, was decline on memory.
This section is that prediction checked against the real application rather than a probe.

**Two scratch UI trees, one shared binary, because the model lives only in QML.** Arm I is the
shipped `ui/` unmodified, `ui/List.qml`'s `model: pane.total`. Arm S patches `ui/List.qml` to
`model: rowModel`, a `ScriptModel` filled through one `setRowCount(n)` function that assigns `[]`
before the new array, because a single disjoint replace of 100,000 values diffs quadratically
(about 294 s in the windowless probe; clear-then-fill there cost 17 ms). Both arms launched
`flea --gui` against the same `target/release/flea`, so only `FLEA_UI` differed. Nine interleaved
pairs on the scale fixture (`/home/flea-sandbox/flea-bench-btrfs`, 100,000 files), `Pss` read from
`smaps_rollup` in KiB after settling to a 256 KiB band held for three 300 ms samples, order
alternated pair to pair:

| | Arm I median (KiB) | Arm S median (KiB) | delta |
|---|---|---|---|
| Pss | 76,308 | 78,064 | **+1,756 KiB, 1.71 MiB** |
| Pss_Anon | 37,400 | 39,052 | +1,652 KiB |
| USS (Private_Clean + Private_Dirty) | 54,988 | 56,704 | +1,716 KiB |

Arm S cost more `Pss` in **9 of 9 pairs**, fully disjoint from Arm I in every one (per-pair delta
567 to 1,925 KiB, no overlap). This box permanently holds a resident `quickshell`, which is the
sharing condition `Pss` divides against.

**Ruling: `ScriptModel` is declined on memory**, per the registered rule: 1.71 MiB median against
a 1 MiB budget, over budget in 9 of 9 pairs. The fling half of the gate was not run. The ship rule
needs both halves to pass and this half already fails on its own with no overlap across nine
pairs, so a second box-time measurement on the scale fixture cannot change an outcome the first
one already settled; this project already used the same reasoning to stop the row-mark gate once
its own decisive axis (the toolchain) made the rest of that measurement moot. `ui/List.qml` keeps
`model: pane.total`, unchanged. Task 9's selection is a hand-rolled index set in
`ui/js/Selection.js`, not `ItemSelectionModel`.
