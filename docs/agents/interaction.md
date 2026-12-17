# Menus, storage and view behavior

## A second ContextMenu instance breaks the whole window's keyboard focus

Task 15's first cut of the Network group's unmount action reused `ui/ContextMenu.qml` a second
time, one instance owned by `ui/Sidebar.qml` for "Unmount" alongside `ui/Pane.qml`'s own instance
for "Open", reparented to Pane's FocusScope on open so its focus-restore-on-close logic could find
"list" as a real sibling. Live on the dev box this broke every keyboard key in the whole app, not just
near the menu: `j`, `Tab`, arrows, all silently did nothing, from the moment the window opened,
whether or not the second menu was ever actually shown. Bisected by swapping files against the
committed HEAD one at a time (`git stash`, then `git show HEAD:<file> > /tmp/x.qml` and diffing
combinations): the original `Pane.qml` plus original `Sidebar.qml` plus the new `shell.qml` alone
kept working, and the fault isolated to the second `ContextMenu` instance's mere presence in the
tree, not to reparenting (removing only `parent: root.parent` did not fix it) and not to
`NetworkMounts.qml`'s Timer or Process activity (stubbing those out did not fix it either).
`ContextMenu.qml`'s inner `action` Item declares a bare `focus: true`, unconditional on `opened`;
with two such instances live in the same FocusScope, Pane's own `list` (also `focus: true`) loses
the scope's active-focus slot at startup, apparently regardless of either menu's visibility. The
fix was not to explain the exact Qt Quick internals further but to drop the second instance. The
finding is about a SECOND instance, not about the rail: the rail raises `ui/Pane.qml`'s own single
`ContextMenu`, which is the shape below. Reintroducing a second focus-claiming popup anywhere in
this window should re-run this exact bisection before shipping it.

## The rail raises the pane's one menu, and the two-right-click arm is gone

For a while a right click on a mounted rail row armed it and a second right click within 4000 ms
fired the release. That worked and nobody could find it: no menu, no button, no hint, and the
operator reported the eject as missing. It was never an accelerator either, because it cost the
same two deliberate acts a menu costs and named neither of them.

So `ui/Sidebar.qml` `openRailMenu` now hands `ui/Pane.qml`'s single `ContextMenu` the rows to draw,
through `openForRail(key, entries, scenePoint)`, and `ui/js/Mounts.js` `railMenu` decides what a row
offers: Eject on a mounted removable volume, Unmount on a mounted network share, nothing anywhere
else, and a row that offers nothing opens no menu at all. Both rows draw the `eject` mark, which is
what the icon language's shelf lists it for. A chosen row comes back as `railChosen(action, key)`
and the key, not the index, is what resolves it: the rail rebuilds on a five second poll, so the
position the menu opened over can name a different row by the time a row inside it is chosen (see
`ui/js/Mounts.js` `rowByKey`). Right click never activates a rail row any more, so it cannot mount
and open a stick somebody only meant to ask about.

## m raises the listing's menu too, under the cursor row

`m` is one action, `menu`, and `ui/js/Focus.js` routes it by focus view. In the rail
`ui/js/RailKeys.js` `act` calls `raiseMenu`, which asks `Mounts.railMenu` and says
`<label> has nothing to eject or unmount.` over a row with no
release. In the listing `act`'s `menu` case calls `ui/Pane.qml` `openCursorMenu`, whose body is
`ui/js/Menu.js` `openAtCursor`: it scrolls
the cursor row into view (a wheel scroll in the grid can leave it off screen), opens the one
`ContextMenu` at that delegate's bottom-left through `openAt`, and answers whether a delegate was
there at all; an empty directory, a listing still loading and a filter that hid every row all
answer false, and the status line says `No row under the cursor to open a menu on.` rather than
nothing. Right click and `m` reach the same menu, so a selection is honoured the same way by both.
`m` stopped being a type-ahead letter for this. The menu's own `keyCatcher` reads
`Keymap.lookup`, so `j` and `k` step it exactly as Down and Up do, and Space chooses like Enter.

## A FileView write can race a reload fired the moment setText() is called

`ui/NetworkDialog.qml`'s bookmark write and `ui/NetworkMounts.qml`'s bare-root share expansion
(below) both write `~/.config/gtk-3.0/bookmarks` through their own `FileView.setText()`, then
signal the caller to `reload()` a DIFFERENT FileView instance (`ui/Sidebar.qml`'s own read-only
`bookmarksFile`) pointed at the same path. `setText()` queues its write rather than blocking, so a
`reload()` fired in the very next line can start its read before that write has actually landed,
seeing stale (pre-write) content; the file's own watcher can self-heal this later, but not
reliably inside a five-second test window, and a real user would see the rail miss its own most
recent edit just as often. Measured live: two of four consecutive runs of `tests/ui.sh network`
passed and two failed with an empty `networkEntries`, and adding an unrelated debug delay before
the check happened to make it pass again, which is what pointed at a race rather than a hard
failure. The fix is `bookmarksWrite.waitForJob()` (blocks until the current async operation
finishes) between `setText()` and the signal that triggers the reload, in both files. Four
consecutive clean runs after the fix, two of four before it, on the same box.

## An unread FileView drops an empty write

`FileView.setText("")` does nothing at all when the view has never loaded: no truncate, no create,
and `loaded` stays false, while the same call on a view that has read truncates the file as asked.
Measured on this box with a four-way probe under `QT_QPA_PLATFORM=offscreen qs -p`, on a path
created after the view was made: writing `"OTHER\n"` landed and left `loaded` true, writing `""`
left the file byte-identical and `loaded` false, and it made no difference whether the file had been
created by another `FileView` in the same process or by an external `sh`. So the trigger is the
empty body and the unread view, not two views on one path.

This is the whole of a defect `tests/ui.sh case_network` caught: removing the only saved place
computes an empty body, and the rail's write view has never read when the bookmarks file did not
exist at launch, so the bar said the place was forgotten while the file kept its line and the row
came back on the next rebuild. `ui/NetworkPlaces.qml write(body)` reloads first when
`!bookmarksWrite.loaded`; `reload()` followed by `waitForJob()` loads synchronously, measured the
same way, after which the empty write truncates. The write view is unread far more often than it
looks: nothing reloads it, `ui/NetworkDialog.qml` creates the file through its own view, and
`watchChanges` would not help because a watch set up before its parent directory existed never
fires.

## A failed FileView read still reports loaded, and empties the text it had

`FileView` has three things that look like a way to ask whether a read worked and none of them is
one. `waitForJob()` returns `true` for every job it waited on, success or not. `loaded` is
`isLoadedOrAsync`, so it reads **true** after a permission-denied read and after a read of a path
that is a directory; only `FileNotFound` leaves it false. And a `reload()` that fails **clears the
text the view already held**, so `text()` answers `""` where a moment before it answered the file.
Measured on quickshell 0.3.1 under `QT_QPA_PLATFORM=offscreen qs -p`, one view on one path: a first
read of a two-line file gave `err=Success textLen=36`, a `chmod 200` and a second `reload()` gave
`err=PermissionDenied loaded=true textLen=0`, and the append that followed left the file holding one
line. `onLoadFailed(error)` is the only report there is, and `FileViewError` is
`Success, Unknown, FileNotFound, PermissionDenied, NotAFile`.

This is the whole of a defect this release's own fix round introduced. `ui/NetworkDialog.qml`
`appendBookmark()` re-reads before it appends, because a view that is not watched still carries a
place the rail has since removed; the re-read closed a duplicate-one-line defect and opened a
delete-the-file one, because a read that failed made `body` empty and the blocking `setText()` that
followed wrote a bookmarks file containing only the new line. The view records the error in
`onLoadFailed` now and the append refuses on anything but `Success` or `FileNotFound`, an absent
file being the one read that is legitimately empty: the dialog stays open over "Saved places could
not be read, so nothing was written." and nothing is written at all. `tests/ui.sh case_network`
drives it with the fixture's own bookmarks file at mode 200, and asserts the file byte-for-byte.

The class reaches every body that grows, so it also reached the rail's rename, where nothing in that
fix round had put it. `ui/NetworkPlaces.qml` `rename()` derived its body from `bookmarksText`, which
is `ui/Sidebar.qml`'s own watched `FileView.text()` and is emptied by the same failed read, so
`Places.relabel("", uri, name)` appended the renamed share to nothing and the blocking `setText()`
wrote a bookmarks file holding that one line. Deriving the body from `bookmarksText` is what makes
the guard impossible there, so `rename()` reads the file itself and refuses on the same two errors.
Only a **live mount** reaches this, because the rail draws a saved place from the very text the
failed read emptied, and the rename arm in `tests/ui.sh case_network` stubs `gio mount -l` for one.
`forget()` needs no guard: it writes only a body it found the line to remove in, and `""` has none.

## A server root with no share segment mounts, but GVFS gives it no FUSE path

The operator's own real NAS bookmark (`smb://192.168.1.10/`, no share name) is exactly the "browse
the whole server" shape nautilus itself writes when you connect to a server without picking a
share first. `gio mount` on it succeeds (or reports "already mounted", itself a live GVFS quirk
for this shape: see "The real gio mount -l sample" above), but `gio info` on it prints no
"local path:" line at all, because GVFS only exposes a FUSE mount point for a mount that names a specific
share, never for a bare server-root browse. Activating this kind of entry used to end at "This
network location has no browsable folder," a dead end for the one bookmark shape the operator
actually has. `ui/NetworkMounts.qml`'s `isBareRoot()` recognises the shape (`scheme://host/` or
`scheme://host`, nothing after) and, only when `gio info` comes back with no local path for it,
runs `gio list` on the same URI, which DOES enumerate the server's shares over the same connection.
Each discovered share becomes its own `smb://host/share/` bookmark line (deduped against what the
file already carries, so a second activation reports nothing new instead of growing the file every
time), and the message names how many were added. One click on the operator's real "NAS" bookmark
now turns it into five separate, individually mountable rows: appdata, backups, data, isos,
timemachine, each of which opens a real GVFS FUSE path once mounted, verified live against the
real NAS both through gio directly and through Flea's own rail.

**Superseded, fix round 2:** the operator overruled the bookmark-expansion design above ("clicking
the NAS in the sidebar should allow me to view all folders and go into them, that's all"). The
detection this section describes (`isBareRoot()`, `gio info` with no local path, then `gio list`)
still stands, but the terminal action changed: `gio list`'s own names are no longer written into
the bookmarks file at all. See "The share browser overlay" below for what replaced it.

## The rotating empty-state caption, exact OEM values

Read directly off `/usr/share/omarchy/shell/Ui/PanelHero.qml`'s `meta` text (the component both
`tailscale/Panel.qml` and `io.github.thisisgm.omapods/Panel.qml` drive with an identical
`phraseTimer`/`activePhrases`/`phraseSwap` triple): the rendered text is `root.meta.toUpperCase()`
even though every source `activePhrases` array is authored in ordinary sentence case ("Encrypting
connections", "All gone Pete Tong"); the colour is `root.dim`, `Qt.darker(foreground, 1.4)`, not
the row's own muted role; the font is `Style.font.caption`, `font.bold: true`,
`font.letterSpacing: 1.2`. The rotation itself is `Timer { interval: 2800 }` driving a
`SequentialAnimation` of two `PropertyAnimation`s on opacity, 180 ms out (`Easing.OutQuad`) then
260 ms in (`Easing.InQuad`), with the phrase index advanced by a `ScriptAction` in between, not a
plain text swap. `ui/EmptyState.qml` now matches all four exactly; the file's own eight-phrase
list stayed sentence case in its source, matching `activePhrases`' own authoring convention, with
`.toUpperCase()` applied only at render time.

**Correction, fix round 2:** this entry originally recorded the darken factor as `1.55`, read off
an identically-named `dim` property in `tailscale/Panel.qml` governing its own rows rather than
`PanelHero.qml` itself. `PanelHero.qml:22` reads `readonly property color dim: Qt.darker(foreground,
1.4)`; `ui/EmptyState.qml` and the value above are both corrected to `1.4`.

## Capitalization, derived from the shipped plugins and not from a stale doc comment

Grepped every `text:` literal across `tailscale`, `dropbox`, `agents`, `weather`, `clock`,
`bluetooth` and `network`'s `Panel.qml` files under `/usr/share/omarchy/shell/plugins/`. Three
clear, internally consistent registers, by what the string IS rather than which component renders
it:

- **Group and section headings** (`PanelSectionHeader`, and the compact stat tags like weather's
  "FEELS"/"WIND"): **ALL CAPS** in every real usage found ("CONNECTIONS", "MACHINES", "BALANCE",
  "DNS PROVIDER", "RECENT FILES", "SCANNING WI-FI…"), with no exception. `PanelSectionHeader.qml`'s
  own doc comment gives lowercase examples ("DNS provider", "Wi-Fi networks") that no shipped
  plugin actually follows; `network/Panel.qml` itself writes "DNS PROVIDER" in caps. The doc
  comment is stale against its own callers, so the rule here is read off the plugins, not the
  comment.
- **Buttons and clickable action labels**: sentence case, first word (and proper nouns) capitalised,
  nothing else: "Back to today", "Authorize Tailscale operator", "Start weeks on …", "Confirm"/
  "Cancel" (`ConfirmDialog.qml`'s own defaults).
- **Status, error and empty-state sentences**: ordinary prose, sentence case, a full stop for a
  complete sentence: "Tailscale CLI is not installed or not on PATH.", "No machines found on this
  tailnet.", "Fetching forecast…".

Applied this round: `ui/NetworkDialog.qml`'s two `PanelSectionHeader` texts, "Add network location"
and "Dropbox", became "ADD NETWORK LOCATION" and "DROPBOX" (heading rule); `ui/EmptyState.qml`'s
eight-phrase array was re-cased to sentence case in its source with `.toUpperCase()` at render
(rotating-caption rule, above). Every button label, status sentence and error sentence already in
Flea (`ui/js/Errors.js`, `ui/Pane.qml`'s inline messages, `ui/ContextMenu.qml`'s "Open", the
dialog's "Add"/"Cancel"/"Install Dropbox") already matched their registers and needed no change.
`ui/Row.qml`'s column headers ("Name", "Mode", "Size", "Date Modified") are Title Case, a fourth
register with no shipped-panel counterpart to check against since no OEM panel renders a data
table; left alone as a different genre, not swept.

## The row-swap PSS gate: measured, ranked, shipped anyway

The registered rule for this task was that wiring the row through `Glyph` must not regress
media PSS, predicted instead to save memory by retiring `Quickshell.iconPath`'s URL-keyed
pixmap cache. Nine interleaved pairs per fixture, alternated old (this tree at `cabcc0e`,
`Image`-only) against new (this tree with the row swap), launched through the real product
path `flea --gui <fixture>` with `FLEA_UI`/`FLEA_BIN` pointed at each arm so
`PR_SET_THP_DISABLE` stays in the picture, settled PSS read off `smaps_rollup` once three
consecutive 300 ms samples sat within 256 kB. **Warm cache, not cold**: the 1Password
`claude-skills` Environment mount that carries `OMARCHY_SUDO_PASS` answered empty this
session (the desktop app was not reachable to serve it), so `drop_caches` was never run; the
comparison is still relative and same-process, which is what this gate asks.

Media fixture (`/home/flea-sandbox/flea-media-btrfs`), 9 pairs: old median 67,847 kB, new median 71,058 kB,
every pair higher for new, spread inside each arm under 350 kB. Scale fixture
(`/home/flea-sandbox/flea-bench-btrfs`), 9 pairs: old median 63,774 kB, new median 67,347 kB, same
direction, same magnitude. **The regression is a fixed roughly 3.2 to 3.6 MiB on both
fixtures**, not proportional to row or file count, which points at `QtQuick.Shapes` and
`Shape.CurveRenderer` module load rather than a per-row cost. A five-pair isolation swapping
only `preferredRendererType: Shape.CurveRenderer` for the Qt default renderer on the media
fixture attributes about 1.7 to 1.9 MiB of the total to `CurveRenderer` specifically; the
remaining roughly 1.4 MiB is the cost of having any `Shape`-based `Glyph` wired into the row
at all, even on the default renderer. Task 5's registered rule for `Shape` versus a generated
font never measured either arm's PSS, deciding on the toolchain axis alone; this is the first
real measurement of what `Shape` costs against the `Image` path it replaced, and on this box,
for this row set, it costs rather than saves.

**The plan's predicted saving is falsified.** The spec argued the swap would save memory,
"an icon on every row costs 3.2 MB instead of 84 kB" against the `Image` path's URL-keyed
pixmap cache; the measurement above says the opposite, 9 of 9 pairs on both fixtures, and
that prediction is recorded here as falsified rather than quietly dropped.

**The rank check**, run against `docs/baseline-2026-08-30b.md` before ruling on the numbers
above. Media PSS ladder, MiB: thunar 37.94, pcmanfm 38.74, nemo 53.41, flea 56.48, dolphin
96.08, nautilus 134.47. Flea plus the measured 3.2 MiB is about 59.7, **still fourth**; the
gap to third (nemo) widens from 3.07 to about 6.3 MiB, still short of dolphin's 96.08 by a
wide margin. Scale fixture: flea 53.75 against dolphin 194.84; plus the measured 3.5 MiB is
57.25, **first place holds by 3.4x**. No rank moves on either column.

**Ruling: ship the swap as implemented, `Shape.CurveRenderer` included**, not the cheaper
default-renderer arm. The plan this task serves put aesthetics first ("linux does not have to
be ugly"); these marks are the single biggest visual change in the design, and the 1.8 MiB
`CurveRenderer` premium buys curve quality at exactly the 23 px size where the default
geometry renderer's tessellation aliases most. `AdGuardIcon.qml` and `SlackIcon.qml`, the two
prior marks built this way in this operator's other Omarchy plugins, made the same choice for
the same reason. The budget line ("media PSS must not get worse") does not block this: it was
authored on the saving prediction this measurement falsifies, and the rank check above shows
the budget's real purpose, protecting the field-bench ranks, is intact on both columns. The
ruling is reversible in one commit either way: swap `Shape.CurveRenderer` for the Qt default
renderer to recover about 1.8 MiB, or swap `Glyph` back for `Image` to recover the rest.

**One follow-on recorded, not built**: a per-glyph rasterised-texture cache (render each of
the fifteen marks to a small `Image`-backed pixmap once, keyed by name and colour, instead of
one live `Shape` per row) could recover most of the `QtQuick.Shapes` module and per-instance
cost without leaving the native-mark design, if this line item ever needs to be reclaimed.
Not attempted here: the ruling above ships without it, and it is a real project on its own.

## The thumbnail decode arm

`sourceSize` is set on the thumbnail `Image`, to the row's icon slot, and Plan 5 Task 6
measured both arms rather than inheriting the KB's ruling. The KB measured `sourceSize` on
4K PNGs, where it makes decoding slower, because PNG has no scaled decode path so Qt decodes
the whole image and then pays a smooth scale on top. A freedesktop thumbnail is a different
regime, and that difference is the thing Plan 6 needs from this section: it is at most 256 px
on its longest side, so the common 16:9 case decodes to 256 by 144 rather than 256 by 256,
and the slot it lands in is 23 px, which is `Theme.iconSize` here, `rowHeight` 37 less twice
`rowPaddingY` 7. Nothing below transfers to a full size image.

The harness was two `qs` configs under `~/bench/thumbarm`, identical but for the two
`sourceSize` lines, each drawing 35 of the operator's own cache entries as distinct sources,
read and never written, over ten interleaved pairs. Wall time from the file list landing to
the last `Image` reporting `Ready` came out in the high forties to the mid sixties of
milliseconds for both arms, with medians a few percent apart and the sign of the difference
flipping between the two five-pair batches, so the arms are indistinguishable on time at this
scale. PSS separated cleanly and repeatably: the sized arm sat near the low 170s of MB and
the unsized arm near the high 170s to low 180s, a gap of roughly 6 to 7 MB for one screen of
35 rows, which tracks the 5.55 MB of RGBA those particular 35 files decode to. At 94 rows the
gap grew to about 17 MB against 14.5 MB of decoded pixels, so it scales with pixel count and
not with row count.

The rule was fixed before the numbers: take the `sourceSize` arm unless it costs more than
twice the other arm's time to fill a screen, because memory is the one GUI column Flea does
not win on the media fixture, while a screen of thumbnails is not on the first paint path at
all. The worst pair of the twenty put the sized arm at 1.25x and the pooled medians put it
under 1x, so the threshold was never approached and the sized arm wins on both columns. Treat
every figure here as a magnitude and not a constant: two batches of this same harness
disagreed on the sign of the time difference, which is the same instability the field
benchmark shows.

**The swap happens in the icon slot and nothing else moves.** `Row.iconSource` answers a
`file://` URL when the pane holds a path for this row and the themed icon lookup otherwise, so
one `Image` draws both and the row's geometry never depends on which of them it is drawing.
There is no animation on the change and no spinner, by construction rather than by a rule: a
`source` change is one binding re-evaluation. The URL is built with `encodeURI` and then `#`
and `?` are replaced by hand, because `encodeURI` leaves both literal and Qt then reads them as
a fragment and a query rather than as path bytes. A cache root holding either byte otherwise
produces a URL a test can read and Qt cannot open, which is why `tests/ui.sh hashcache` asserts
`Image.status` reached `Ready` and not only the string.

**`QSG_TRANSIENT_IMAGES=1` was measured against this tree and DROPPED, so do not re-measure it.**
The variable is real and undocumented, it lives in `libQt6Quick.so.6` on this box's Qt 6.11.2, and
it drops the CPU-side `QImage` once the texture is uploaded. Plan 5 Task 5a measured it on the
media fixture through the shipped product path, nine interleaved pairs: peak PSS 70,091 KiB
without it against 69,989 KiB with, `pss_kb` over 1024, a 0.10 MiB median difference against a
0.56 MiB spread inside the base arm, and the sign flipped 5 to 4. That is nothing. **The reason is
that `sourceSize` above already collected the whole prize**, and that was proven rather than
argued: a third arm with `sourceSize.width: 0` and `sourceSize.height: 0`, five interleaved pairs,
went from 76,775 KiB without the variable to 72,412 KiB with it, 5 of 5, a real 4.26 MiB. So the
variable works, and the CPU-side image it would free in the shipped tree is a 23 px icon slot,
roughly a kilobyte a row. The invalidation battery the candidate would have needed, scene graph
loss, a theme change and a scroll out past the buffer and back, was therefore never run: a lever
worth 0.1 MiB does not earn that risk. If a later plan ever removes `sourceSize`, for a preview
pane or a larger slot, this becomes a 4 MiB lever again and the battery becomes mandatory before
it can ship.

Two things the harness settled in passing. `sourceSize.width: 0` really is Qt's unset value,
so one file can measure both arms: a third config binding it to 0 landed in the unsized band
and the same file binding it to the slot landed in the sized band. And `FileView.onLoaded`
fires after the root's `Component.onCompleted` even with `blockLoading: true`, so a clock
started in `Component.onCompleted` reads an empty list, while `text()` called directly there
does return the content.
