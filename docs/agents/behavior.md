# File behavior, desktop integration and icons

## Deliberate corners

- The name arena uses u32 offsets, so it tops out at 4 GiB of names. No directory
  reaches that, but a later search phase reusing this arena could.
- The context menu's backdrop consumes the press that dismisses it, so a left click on a row
  while the menu is open closes the menu without selecting that row; `tests/ui.sh menu`
  covers this and it is behaviour, not a bug.
- `ui/Preview.qml` decodes an untrusted file inside the GUI process on Space, where thumbnail
  decoding runs argv-direct under `bwrap` instead. The difference is consent and blast radius: a
  thumbnail sweep decodes files the user never chose, a preview decodes the one file the user
  pressed Space on, the same trust the user already extends by opening it in any other viewer.
  The no-sweep rule is untouched: a preview reads exactly one path per open and issues no
  thumbnail requests, which `tests/ui.sh nosweep` still covers unchanged.
- `ui/Preview.qml`'s markdown kind is a name-suffix check (`.md`/`.markdown`/`.mkd`), not an icon
  check: `text/markdown`'s own `/usr/share/mime/generic-icons` entry is `x-office-document`, not
  `text-x-generic`, so the row's icon name alone cannot carry it. It is a display-mode choice
  over an already-text-shaped file, not client-side content sniffing.

### Size formatting matches real GLib, not Finder, and not the design spec's assumed rounding

`ui/js/Format.js`'s `size()` is GLib's SI, one-decimal ladder (`g_format_size`), because storage
capacity has no power-of-two basis and hard rule 2 picks the desktop's own convention over
Flea's old IEC one. Finder renders 26,950,000,000 bytes as "26.95 GB". The design spec that
named this fixture quotes that string as a value that "reproduces exactly" and assumed GLib
rounds it up to "27.0 GB"; measured live on this box (glib 2.88.3, `python3 -c "from
gi.repository import GLib; print(GLib.format_size(26950000000))"`, and cross-checked with
`numfmt --to=si 26950000000`) real GLib prints "26.9 GB", not "27.0 GB". The nearest IEEE-754
double to the decimal 26.95 is 26.949999999999999289, strictly below the true midpoint between
26.9 and 27.0, so any correctly-rounded one-decimal formatter, GLib's included, rounds it down.
`tests/js/format.js` pins "26.9 GB" to match the measurement, not the design spec's assumption.
A later reader comparing this test against that spec should trust the live measurement here,
not the spec's quoted string.

### Transparent huge pages

`/sys/kernel/mm/transparent_hugepage/enabled` is `[always]` on this box, and Quickshell is the
most huge-page-inflated process on it. Every `FileView` and every Qt worker gives `qs` another
thread, each thread stack is collapsed onto a 2 MB huge page, and the settled process carried
roughly 70 MB of `AnonHugePages` against roughly 80 MB of anonymous memory: that memory was
rounding, not allocation. `gui::exec_qs` therefore calls `prctl(PR_SET_THP_DISABLE)` immediately
before `Command::exec`. That is the last point that owns the launch and the only one that needs
to, because the setting is preserved across `exec` and inherited by every child. `qs` then
settles around 44 to 45 MB of PSS instead of around 101 to 104 MB, on the media fixture and on
the 100,000-file fixture alike, with `AnonHugePages` at zero.

`prctl` is declared once in `src/thp.rs` as an `extern "C"` symbol rather than pulled in with a crate, because
`std` already links the system libc and this project has no Cargo dependencies. The fixed-arity
declaration is not a tolerated mismatch against a variadic symbol: `objdump` on glibc 2.44 here
shows `prctl` is a raw syscall stub, `endbr64; mov %rcx,%r10; mov $0x9d,%eax; syscall`, so the
prototype matches the machine-level contract exactly. The kernel rejects a non-zero `arg4` and
`arg5` for this option, so passing all five is required rather than merely harmless. **`arg3` is a
flags argument and not a zero-only field**, corrected on 2026-08-30 after this section had asserted
the opposite: `/usr/include/linux/prctl.h` lines 181 to 190 here define
`PR_THP_DISABLE_EXCEPT_ADVISED` as `1 << 1` and say outright that flags apply when disabling, and a
direct probe on this 7.1.9 kernel returns 0 for `arg3 = 0` and for `arg3 = 2` while returning
EINVAL for `arg3 = 1`, for `arg4 = 1` and for `arg5 = 1`. The shipped call passes `arg3 = 0`, the
plain disable, which is what every figure in this section measures. The call is
deliberately not fatal: a non-zero return prints one sentence and the launch continues, since a
larger process is not a reason to refuse to open a window.

`PR_THP_DISABLE_EXCEPT_ADVISED`, `arg3 = 2` on this 7.1 kernel, was built and measured and buys
nothing: 42.08 MB against the shipped call's 42.12 MB, because nothing in the Qt or Mesa stack
advises huge pages. It also leaves `THP_enabled` reading 1, so the shipped test would not pin the
mechanism under it. The simpler call is the right one.

**// corner: the setting is inherited by every descendant, and that is fine only while Flea launches
nothing foreign.** Today the only descendants are the backend and the `bwrap` thumbnailer children,
both measured to pay nothing for it: `ffmpegthumbnailer` on a fixture clip ran 88 to 94 ms with huge
pages on against 89 to 92 ms off over five interleaved pairs, output byte-identical. A foreign program
CAN now be launched from the window, because Enter on most files runs `flea --open`, and the undo the
corner asked for ships with it: `open::open` calls `thp::enable()`, which is
`prctl(PR_SET_THP_DISABLE, 0, ...)`, in the `flea --open` process before it spawns `gio open`, so the
opened program inherits huge pages back on. That call lives in `src/open.rs`, after the
`canonicalize` and after the directory refusal and immediately before the spawn, so a path that
never reaches a handler never changes the setting, and `src/thp.rs` holds the one `extern "C"`
declaration that both it and `gui::exec_qs` call. Without it Flea would silently change a
system-wide performance setting for every application launched from it, for that
application's whole life. `tests/modes.sh` pins it through a
stub `qs` that execs `flea --open` against a stub handler reporting its own `THP_enabled`, which is
the only shape of check that can redden when the `thp::enable()` call is deleted. See "Opening a
file" below.

`--backend` never reaches this branch, so a backend started from a shell keeps huge pages on and
its stdout is byte-identical either way. The backend `qs` spawns does inherit the setting, and
that was measured to cost it nothing: over nine interleaved pairs on the 100,000-file fixture the
listing read stayed in the same 22 to 25 ms band in both arms with the per-pair sign split five
to four, and the sort in the same 2.1 to 2.3 ms band.

The price was paid in CPU and not in latency. Over eighteen interleaved pairs at two workload
sizes, the same scripted scroll workload cost `qs` a few percent more CPU with huge pages off,
the same fraction at both sizes rather than a growing one, while the input-to-rows latency of a
jump to the far end of the listing did not move: equal medians at both sizes and an even per-pair
sign split. The extra minor faults are in the low thousands, far too few to account for the CPU,
so what is being paid for is page-walk work rather than allocation.

### Opening a file

`flea --open <path>` is the one route that opens a file with the desktop's own handler, and both
front ends use it rather than launching anything themselves. It exists in Rust because the huge page
setting above is inherited by every descendant, so a program launched from QML would run its whole
life with transparent huge pages disabled without ever asking; `open::open` hands the setting back
before it spawns.

It runs `gio open <path>` and waits for that one process, which is not the same as waiting for the
application. `gio open` asks the desktop database for the handler, launches it and returns: measured
on this box in the low tens of milliseconds against a stub handler that then ran for five seconds
of its own, with the handler still running long after `gio` had been reaped. Ten runs against an isolated
`XDG_DATA_HOME` holding one entry, whose `XDG_DATA_DIRS` was still the box's own 107 system
entries, and ten more with the operator's 17 user entries on the search path as well, were the
same 10 to 14 ms, so the size of the database is not what that number is made of. **That whole
paragraph measures the `Exec=` path and is not a bound on the other one**: a `DBusActivatable` entry
makes `gio open` wait on the `org.freedesktop.Application.Open` reply instead, which on this box's
archive default is 0.32 to 0.75 s, and the `ui/Opener.qml` paragraph below carries those numbers.
Waiting is what makes the exit status mean
anything, and the detached `xdg-open` spawn it replaced answered `0` for a handoff that had not
happened. It is still a spawn and never an `exec`, because an `exec` would leave a Flea-descended
process alive for the application's whole life, as a child of the `qs` process, which Quickshell may
kill when Flea quits. `Command::status` is argv-direct exec and never a shell, which is the binding
requirement. The child gets `process_group(0)` so that nothing which later kills Flea's process group
reaches the opened application.

The child also gets `/dev/null` on all three descriptors. Quickshell hands `flea --open` pipes and
closes them the moment it exits, so a handler that inherited those pipes dies with `SIGPIPE` on its
first write. Measured on this box: `imv` was spawned and gone inside 250 ms without ever mapping a
window, and the same spawn with `Stdio::null()` opened normally. `tests/modes.sh` pins it by giving
`flea --open` a pipe of its own and reading the stub handler's `/proc/$$/fd/1`.

The path is `std::fs::canonicalize`d, which does two jobs at once: a symlink opens its target rather
than the link, and the absolute result cannot be read as a flag by the child, so a file named
`--output=/etc/x` is passed as `/tmp/.../--output=/etc/x`. A broken symlink fails canonicalization,
which is the error path.

The exit statuses are the whole contract: `0` is a successful handoff, `2` is anything that could not
be opened and carries one elided sentence on stderr, and `3` means the resolved target is a directory
and carries no output at all. `2` now covers the launcher refusing as well as failing to start, and the three sentences are
distinct because `std::fs::canonicalize` has already proved the file is there before `gio` is run at
all: a path that does not resolve gets `that file could not be opened, check that it still exists`, a
`gio open` that exits nonzero gets `gio open refused that file, so no application on this system took
it`, and a `gio` that could not be run at all gets `nothing on this system could be asked to open that
file`, so the set tells a refused open from an unimplemented one and neither one blames the path. A directory is refused rather than handed on because
the desktop default for `inode/directory` is a file manager either way, `org.gnome.Nautilus.desktop`
on an unclaimed box and `com.thisisgm.flea.desktop` once `--default` has claimed it, so opening one
through the opener from inside a file manager opens a file manager; the caller navigates instead.
`flea --open` with no path and `flea --open a b` both fall through to the unknown-flag branch, which
names the flag and exits 2.

`ui/Opener.qml` is the window side of that contract and the only component in the tree that runs
`flea --open` or `flea --terminal`. It holds a `Process` for each of the three it runs, and the
opener's own `onExited` is the whole mapping for this half: `0` says nothing, `3` raises
`isDirectory` and `Pane` navigates there, and anything else raises `failed` and `Pane` writes one
sentence to the status line. That sentence names no cause, because `2` covers all three failures and
`std::fs::canonicalize` has already disproved the one the window used to blame. A second `open()`
while that `Process` is running is dropped rather than queued, and the drop raises `busy`, which
`ui/PaneWire.qml` answers with one plain sentence in the same slot; `openTerminal()`'s guard raises
`terminalBusy` the same way. The first press stays silent, so only a press that was refused speaks.

**That window is a third of a second on an archive, not the low tens of milliseconds this file used
to claim.** `gio open` on an `Exec=` entry forks and returns; on a `DBusActivatable` entry it waits
on the `org.freedesktop.Application.Open` reply instead, which is a cold application start.
Twenty-five of the twenty-six MIME types `org.gnome.Nautilus.desktop` claims resolve to it as this
box's default (`gio mime application/zip` and twenty-four more), and an archive is a regular file
that reaches `.status()` like any other. Measured on this box with Nautilus not running: 463, 317,
318 and 340 ms idle, and 748, 709 and 707 ms with twenty-four spinners on twelve cores. With
Nautilus already up it is 34 to 48 ms, and the `text/plain` `Exec=` control on the same harness is
11 to 15 ms. Driven against the real window, `Return`, `Down`, `Return` sent as one `wtype` burst
produced exactly one `gio open` call and an empty status line; the same `Return` on the same row
after the wait cleared produced the second call, so the drop is the guard and not the driver.
Saying something in the status bar is what the tree now does. Bounding the wait was declined because
a deadline above the measured range is a guess and one below it cuts off a legitimate cold start, and
queueing was declined because it fires an open after the operator gave up and answers a double Enter
on one archive with two windows. **Enter no longer reaches that wait on an archive at all**, which
is the ruling below; the numbers stand as the cost of any `DBusActivatable` default and as what the
guard exists for. `Pane.openCursor` sends a row with `d` true to `open()`, an archive to the preview
and every other row to the opener, so a symlink to a directory reaches the opener, comes back 3 and
navigates; `tests/ui.sh open` asserts all four answers on one listing.

**Enter on an archive opens Flea's own view and launches nothing, which is the operator's ruling of
2026-09-05.** `ui/js/Nav.js` `openCursor` carries one branch beside the directory branch: a row whose
`Kinds.quickLookKind(row.i, path)` is `archive` goes to `pane.preview.open(path, row.i, row.s)`, the
same call `ui/js/PreviewKeys.js` already makes for Space and `l`, so the three keys cannot disagree
and the routing test is the same function `ui/Preview.qml` runs on the same two arguments a moment
later. It is a route and not a mechanism: `ui/PreviewArchive.qml`, `ui/js/Archive.js` and
`src/backend/archivelist.rs` already drew that frame and the wire already carried its index. The
classifier is the icon rather than an extension table because the icon is what the frame itself
reads; measured here, all eight extensions in `ui/js/Archive.js` resolve through
`/usr/share/mime/globs2` to a type whose `/usr/share/mime/generic-icons` row is `package-x-generic`,
and so do `.deb`, `.rpm`, `.jar`, `.cab`, `.gz` and `.xz`.

**That one icon covers the whole Nautilus class on this box, derived rather than assumed.**
`org.gnome.Nautilus.desktop` lists 26 `MimeType` entries; 25 resolve to it as the default and the
26th is `inode/directory`, which `flea --default` has claimed. Of those 25, 20 carry
`package-x-generic` in `generic-icons`, and the other five have no glob at all in `globs2`, so
`src/backend/mime.rs`, which classifies by glob and by nothing else, cannot produce them for any
filename. 89 `generic-icons` rows carry `package-x-generic`: 20 default to Nautilus, 69 have no
default handler at all, and none defaults to anything else, so the branch takes over exactly the rows
that used to open another file manager, plus rows `gio open` used to refuse.

**The other half of that ruling was measured and then declined, and the expectation did not hold.**
The candidate was resolving the handler in Flea and running `gio launch <desktop-file> <path>` in
place of `gio open <path>`, on the theory that the default-handler machinery was pulling something
extra in. Measured under `flock /tmp/flea-display.lock` on one real `text/plain` file, two
repetitions of each arm plus a third pass with the whole session bus captured: both launchers
produced the same process tree (`kitty -- nvim <path>` reparented to pid 1, with `nvim` and
`nvim --embed` beneath it), both exited `0` in 8 to 10 ms, both made exactly one
`org.freedesktop.DBus.StartServiceByName` call and both named `org.gtk.vfs.Daemon` in it, and neither
produced a single line of bus traffic or one journal entry naming Nautilus. **They are the same on a
text file, so `gio open` stays** and no desktop-entry parsing enters `src/open.rs`.

**Issue 41: `xdg-open` does not honour `Terminal=true`, which is why the handoff is `gio open`.**
`xdg-mime query default text/plain` is `nvim.desktop` here, whose `Exec` is `nvim %F` and whose
`Terminal` is `true`, and Enter on a text file mapped no window at all. Reproduced against an
isolated `XDG_DATA_HOME` and `XDG_CONFIG_HOME` carrying one `Terminal=true` entry, so the operator's
own MIME state was neither read nor written: `xdg-open` exited `3` with
`no method available for opening`, the handler never ran, no terminal was reached, and `flea --open`
still exited `0` over it. `gio open` on the same fixture ran the handler inside the stub
`xdg-terminal-exec` and exited `0`. `src/terminal.rs` execs `xdg-terminal-exec` by name, which is
why it is a `depends` entry and not an `optdepends` one; `/usr/lib/libgio-2.0.so` on `glib2
2.88.3-1` carries that name too, but alongside other terminal names it can fall back to, so glib
alone would not have required it.

**The entry here used to decline the issue, and its stated remedy was false.** It said the remedy
belonged to the operator and was `omarchy default editor`, which rewrites the association.
`/usr/bin/omarchy-default-editor` is 36 lines, contains zero occurrences of `xdg-mime` and zero of
`mimeapps`, and its one path reference is line 7,
`editor_file="$HOME/.local/state/omarchy/defaults/editor"`, which lines 33 and 34 are the only
writer of. It chooses what `omarchy-launch-editor` runs and changes no MIME association at all, so
it could not have fixed this and never could have.

Flea still decides nothing about which programs are terminal programs. That judgement is the desktop
database's, `gio open` is how it is asked, and there is no desktop-entry parsing anywhere in
`src/open.rs`.

**`flea --terminal <dir>` is the same shape for a terminal**, and the topbar's terminal button and
`Ctrl+T` are its only callers. `src/terminal.rs` canonicalizes the directory the same way, refuses
anything that is not one, and hands the result to `xdg-terminal-exec` as a single `--dir=` argument
built as an `OsString`, because `Path::display` would substitute U+FFFD for a byte that is not
UTF-8. **That `OsString` is load-bearing, and argv is not where the byte comes from.** `main()`
converts `std::env::args_os()` once above every mode and refuses a non-UTF-8 argument there with one
sentence and status 2, so no such byte reaches this mode through argv at all. It arrives from the
filesystem instead: `resolved()` calls `std::fs::canonicalize`, so a UTF-8 argument naming a symlink
whose target carries a byte that is not UTF-8, and a relative UTF-8 argument resolved against a
directory that does, both answer a `PathBuf` that is not valid UTF-8. Measured on this box against a
`target-\377` directory reached through an all-ASCII symlink: the canonical path's last byte is
`0xFF`, `Path::display` renders it as U+FFFD, and the `OsString` keeps it. It carries the same three
guards the opener does: `/dev/null` on all three descriptors,
`process_group(0)`, and `thp::enable()` before the spawn. Unlike `--open` it does not wait, because
the terminal it starts lives as long as the user keeps it open: it returned with the stub's log
still empty, against a stub that slept half a second before its first write. `xdg-terminal-exec` is
the OEM route rather than a terminal name of Flea's own, and `omarchy default terminal` is what
configures it: that command writes `~/.config/xdg-terminals.list`, one of the config files
`xdg-terminal-exec` reads, so whatever the operator set is what opens.
`tests/modes.sh` pins the argument, both refusals, the descriptors, the process group and the huge
page restore against a stub on `PATH`, and `tests/ui.sh openterminal` drives the button and the
chord from both views against a logging `FLEA_BIN`.

### No type-ahead, and trash is a pair

Removed in v0.1.3 for issue 7. The type-ahead was the fallback for a printable key that
`keys.toml` did not bind, so it only ever worked for the letters nothing else had claimed:
typing `Vid` toggled the selection on `v`, jumped on `i`, and trashed the row on `d`. An
unbound letter now answers `Press / to filter this listing by name.`, which is the filter
that already narrows the held rows without a walk.

Bare `d` is `trashArm`, not `trash`: `ui/js/Trash.js` owns the pair, the first press arms and
says so, a second inside `Trash.ARM_MS` trashes, and `Focus.handleKey` clears
`pane.trashArmedAt` for every other action so an arm never survives the key after it. `Delete`
and `Ctrl+Delete` still go on one press, because neither is a letter a name is typed with. The
sheet draws `dd`, and `tests/js/keymap.js` resolves a doubled cap as that one character.

### Theme roles and sources

`Theme.qml`'s `applyColors` assigns only Flea's eight palette roles and ignores unknown
keys because Omarchy themes contain more roles than Flea uses. `color.surface` walks the
ladder `ThemeRoles.html` specifies, `dark_background` then `background`, because background
is the neutral fallback when the chrome plane is absent. Alacritty-derived palettes contain
neither of those two, so the measured surface fallback for them is `selection`, the third rung.
Shell parsing consumes only `[font]` and `[spacing]` because Flea has no bar, popups,
tooltip or lock screen.

### Plain text filenames

Every filename in `Row.qml` uses `Text.PlainText`. `Text.AutoText` treats markup in a
filename as rich text, so it is never safe for backend-provided names.

### A key bound ahead of its feature says so

The rule, applied on 2026-09-02 after two silent-by-accident keys and one silent-by-design: every
row in `keys.toml` either works or says why it does not, in a sentence written for the user and
never an action name. The list is empty as of v0.1.3: both entries that were on it have landed.
`t`, `w` and `1` to `9` open, close and switch directory tabs, one live listing with a snapshot per
hidden tab and the strip only once there are two; closing the last tab is refused and nine is the
cap because those digits are the jump keys. `:` and `Ctrl+L` open the path bar, whose action is
`pathBar` rather than `palette` (the old name read as a command palette, and `ui/js/Palette.js` is
the theme's colour file); `Focus.handleKey` opens it beside the keymap sheet as a global action and
`ui/ChromeBar.qml` carries the field, answered by `keycase_pathBar` in
`tools/flea-acceptance-drive`, which drives the key and reads `pathBarOpen` off the seam. The generic
`<action> is not built yet.` fallback below those stays as the loud failure for a row the
dispatcher does not answer, and should never be reachable from the shipped table. `Ctrl+Shift+N`
was on this list for one afternoon and is not on it now: `295e757` routed the action through
`Focus.act` to `Ops.newFolder`, which sends the backend's `mkdir` (docs/protocol.md), and
`ui/ContextMenu.qml` carries the same action as its New Folder row.

### Finder's chords, Cmd read as Ctrl, beside the vim keys

Hyprland grabs every `SUPER` chord, so no app ever sees one; Omarchy's own universal clipboard
(`/usr/share/omarchy/default/hypr/bindings/clipboard.lua`) works by injecting `CTRL+C`, `CTRL+V`
and `CTRL+X` into the focused surface with `send_key_state`. So the Finder table lands in
`keys.toml` as `[[ctrl]]` and `[[ctrlshift]]` rows, every one additive to the bare vim key it
doubles, and `tools/flea-keymap-gen` checks the shifted rows first and falls through. Two Finder
conventions are refused on purpose and should not be reopened: Enter opens and does not rename
(every Linux file manager and the vim table open on Enter, and the TUI is generated from this
table), and `Cmd+D` is not duplicate because `Ctrl+D` already pages with `Ctrl+U` as its pair.
`Ctrl+E` goes through `ui/js/Eject.js` `release`: the rail's cursor row when the rail has focus,
otherwise `Mounts.holding`, the mounted removable volume whose path holds the listing, and the
verdict is `Mounts.railMenu`'s either way. `XF86Eject` and the transport keys are not bound here
and cannot be: `media.lua` binds them through `o.bind`, which is a consuming `hl.bind`, so a
client never receives them; the play key runs `omarchy-shell media playPause` against the MPRIS
player the shell tracks, and Flea's Quick Look (`ui/PreviewMedia.qml`, a plain QtMultimedia
`MediaPlayer`) registers no MPRIS name, so it is untouched by it. On the sheet a chord is `^c`,
`^N` with a capital is ctrl-shift, and two rows keep the bare key alone because `f ^f` beside
`find in subtree` (155 px) and `a ^k` beside `add network place` (169 px) overrun the 154 px
column at base-size 14 in JetBrainsMono; the README carries those two chords.

### Prewarm correlation

The two-line prewarm file's `listed` line names its directory, as every `listed` line does, but
nothing in the file says whether that directory changed after it was written, so the UI cannot tell
whether prewarmed content is stale. Production ignores `FLEA_PREWARM` until the file carries that
proof and a first-paint measurement proves a real win.

### MIME globs

`/usr/share/mime/globs2` on this box holds 1596 lines, two of them the header comment,
leaving 1594 data lines. `mime::Db::from_str` drops 10 of those: 4 use a character class
or `?` (`*.so.[0-9]*`, `*.anim[1-9j]`, `*.[1-9]`, `[0-9][0-9][0-9].vdr`) and 6 carry a
star that is not the leading character, always trailing a literal prefix rather than
buried mid-pattern (`sconscript.*`, `cachegrind.out*`, `callgrind.out*`, `dockerfile.*`,
`makefile.*`, `readme*`). No line in this file actually has a star with literal text on
both sides. The remaining 1584 lines resolve to either a suffix or a literal name entry.

A line carries an optional 4th field, a comma-separated flag list, and `cs` is the only
flag this database uses. Exactly 5 lines carry it: `*.gs`, `perf.data`, `core`, `*.C` and
`*.c`, each immediately followed by an unflagged twin of the same glob and the same MIME
type. `Db` keeps two key spaces per lookup, a case-sensitive one keyed on the glob's
original text and a case-insensitive one keyed on a lowercased copy, and `lookup` probes
the case-sensitive space first. One shared key space cannot work here: the unflagged
`*.C` twin lowercases to the same `.c` key as the flagged `*.c` entry, ties at weight 50,
and wins on file order, which is how every `.c` file resolved to `text/x-c++src` before
this was fixed. The flag is honoured for literal names as well as suffixes, for one rule
rather than two, though no test can tell the difference on this box: both flagged literal
names have twins carrying the same MIME type.

- `thumbspec.rs`: the first file to declare a MIME type keeps it, and `load` sorts each
  directory's files by path as it reads them, so that winner is the same on every box and
  after every reinstall. `image/tiff` is declared by both `evince.thumbnailer` and
  `glycin-image-rs.thumbnailer`, and without the sort the winner was whatever `read_dir`
  happened to yield first, which POSIX does not specify. The sort is per directory and not
  across the whole list, deliberately: sorting the collected list would reorder the search
  path itself, and a `XDG_DATA_HOME` that does not sort before `/usr/share` would then let
  a system thumbnailer beat the user's own, which is backwards. `sorted_by_path` is a
  separate function so a test can prove the ordering without depending on what `read_dir`
  returned.
- `thumbspec.rs`: only a whole-token placeholder substitutes, so `--input=%i` would be
  passed through literally. Every one of the nine shipped files writes its placeholders as
  standalone tokens, so nothing on this box needs the embedded form.
- `thumbspec.rs`: `fields` reads `Exec`, `TryExec` and `MimeType` only inside
  `[Thumbnailer Entry]`, and a duplicate key inside that group is last-wins. All nine shipped
  files open with that group and carry no other, so the group test costs nothing here and
  closes a file that could otherwise hide the program it runs under a second heading.
- `mime.rs`: on a tie in weight for the same key, the first line in file order wins,
  because `insert_heaviest` only replaces a stored entry when the new weight is
  strictly higher. This is exercised by real data: eleven lines share `*.pem` at
  weight 50, and `lookup("cert.pem")` resolves to `application/pkcs7-mime`, the first
  of the eleven in the file.

- `scan.rs`: an entry the directory iterator itself cannot read (`fs::read_dir`'s
  per-entry `Result` came back `Err`) is dropped by `.flatten()` and never reaches the
  listing. An entry that read fine but whose `file_type()` call then fails is kept, as
  a file (`unwrap_or(false)`), because the entry itself is real even if the type
  lookup raced it. Two different failures, two different outcomes, on purpose.
- `meta.rs`: a row that existed during `scan` but is gone by the time `stat_range`
  reaches it (deleted, renamed) reports `size: 0, mtime: 0, mode: 0` rather than
  failing the whole window; one vanished file should not blank the screen.
- `ordering.rs`: a `sort` key that is not `"name"`, `"size"`, `"mtime"` (or its `"date"` alias) or
  `"kind"` answers `Err`, and `run.rs` refuses it with an `error` line whose `path` is the key. It used to fall back to
  name order "so a stale sort key never refuses to list a directory", and that reasoning was wrong
  twice: `list` sorts by name itself, so a refused `sort` leaves the listing exactly as it was, and
  the fallback answered `kind` and `mode` as name order in silence, so a header mark reading Kind
  described an order that was not on screen and a descending sort was undone under it.
- `sort.rs`: the name sort is stable and stays stable, and `metasort.rs` holds `SortBy::Size` and
  `SortBy::Mtime` to the same rule. **Neither may reach for `sort_unstable_by`**: those keys are
  not total, because two files can share a size and two can share an mtime, so an unstable sort
  would order them arbitrarily and two runs could differ. `metasort.rs` breaks the tie on the name
  for that reason, and "Why the listing is an arena" says why the unstable sort loses on time here
  anyway.
- `run.rs`: a request line that is not valid JSON, or whose `"c"` is not one of
  `list`/`window`/`sort`/`quit`, becomes `Request::Unknown` and is answered with
  silence, deliberately: no error line, no crash, the loop just reads the next line.
  `tests/protocol.sh` asserts this ("junk produces no output and no crash").
- `run.rs`: `sort` with a `by` this wire never defined, `"mode"` among them, answers
  `{"t":"error","where":"sort",...}` rather than silently sorting by name. An honest error beats a
  silently wrong order.
- `prewarm.rs`: see Predictable path writes above; the pid in the temp file name and
  the unlink-both-on-failure contract both live there rather than being repeated here.
- `scan.rs`: a non-UTF8 filename goes lossy in phase 1 and then cannot be stat'd, so
  it reports zeroes. The fix is a byte arena and belongs to a later plan. **The thumbnail
  path inherits it**: two names in one directory that differ only in their invalid bytes
  collapse to the same lossy string, so `State::asked` sees one path where the client named
  two rows, the dedupe swallows the second and that row is answered only when the listing is
  replaced or the process drains. Not fixed here, because the fix is the same byte arena and
  it is a whole plan's worth of change through `Listing`, `stat_range` and the wire.
- `main.rs`: a non-UTF-8 argv byte is refused rather than carried, and that refusal is the corner.
  `std::env::args_os()` is converted once above every mode, and a byte that is not valid UTF-8
  answers `flea: <name> is not valid UTF-8, and Flea takes text paths` on stderr with status 2, so
  `--open`, `--terminal` and a bare path all answer 2 where `std::env::args()` used to panic with
  101. Only a shell or a `.desktop` file can produce such an argv and the window cannot, because
  `scan.rs` goes lossy in phase 1 and `Pane`'s `join` only ever sees that lossy name. Opening such a
  path at all needs the byte arena in the entry above, so this stays a refusal until that lands.
- `open.rs`: between `canonicalize`, `is_dir` and `spawn` a path that vanishes or is swapped
  for a directory changes the answer, which a concurrent `rm` in the user's own session on
  this single-user machine can produce and which is not exploitable, since no shell and no
  privilege boundary is involved.
- `thumbcache.rs` and `ui/Row.qml`: the cache READ path is not sandboxed, and Plan 5 shipped
  the decoder that reads it. `lookup` reads a PNG out of `~/.cache/thumbnails/large` in the
  backend process and parses its `tEXt` chunks there; that parser is bounds checked and total.
  `Row.iconSource` then hands the same path to a QML `Image`, so Qt's PNG decoder runs
  unconfined in the `qs` process, on bytes this process did not write and that any application
  on the box may have written. **Generation is sandboxed and display is not.** The mitigations
  that exist are real and partial: the path always comes from the backend's own `lookup` and
  never from a filename or from anything a client names, the read is a plain `Image` with no
  scripting surface, and generation is still confined under `bwrap` with `prlimit`. What is
  left is Qt's decoder against a cache the whole desktop shares, and the residual risk is a
  decoder bug in a PNG some other application wrote. **This plan did not close it and closing
  it belongs to a later plan**: the candidates are decoding outside the shell process and
  validating the bytes before one sees them, and choosing between those is a design pass
  rather than a step in an implementation plan.
- `scan.rs`: `d` describes the link, not its target, so a symlink to a directory
  reports false. The UI still does not guess the target: only `d` navigates directly, and
  every other row goes to `flea --open`, which canonicalises and answers 3 for a directory,
  so the pane navigates on that answer rather than on a guess of its own. The ICON does
  follow the target, see "Icons in the row".
- `run.rs`: an unreadable stdin line stops the loop after an error line, because the
  stream's framing cannot be trusted past it.
- `tools/flea-bench`: refuses to run against tmpfs, because `drop_caches` cannot evict
  pages that are already the filesystem.
- `tools/flea-bench`: the directory-exists check it runs before a warm pass reads the
  directory and warms the cache, so a cold run must skip that check entirely; that is
  what `COLD=1` is for.

### Icons in the row

`icon_for` answers a name for every row, and two of those names were wrong before Plan 5
put a renderer in front of them.

A symlink to a directory keeps `d:false`, because `d` is the link's own type and
`Pane.openCursor` navigates on it. Only the icon follows the target, through
`Meta::target_is_dir`, which `stat_range` fills with a second `metadata()` call made for
symlink rows alone. `stat_range` is already scoped to the window a client asked for, so
this cannot become a directory sweep. `t` stays true for every symlink whatever its
target, which is a documented gap the renderer guards against rather than a narrowing
this made.

That second call follows the link, and following a link is a blocking syscall with no
timeout on the one thread that answers requests. A symlink pointing into a mount that has
stopped answering therefore stalls the backend itself, not just the row that named it.
This box has no NFS, no CIFS and no sshfs, but it does mount `fuse.gvfsd-fuse` at
`/run/user/1000/gvfs` and `fuse.portal` at `/run/user/1000/doc`, so a symlink into a live
gvfs mount whose server goes away is a reachable case here rather than a hypothetical.
The exposure is bounded by the window: `stat_range` only ever runs over the rows a client
asked for, so a 100,000 row listing with 350 rows held makes at most 350 of these calls,
and only for the symlinks among those 350. It is not defended against in code on purpose.
There is no way to put a timeout on a synchronous `stat` without giving each row its own
thread, which is an absurd price for an icon, and the precedent is already shipped:
`thumb_rows` in `backend/run.rs` calls `std::fs::metadata` on a client-named path, also
following the link, also on this loop, and Plan 4 shipped that deliberately. A real fix is
one asynchronous stat path for both call sites and belongs to whichever plan takes on
non-blocking IO, not to an icon change.

190 of the 613 distinct `application/*` types in `globs2` have no `generic-icons` entry on
this box and fall through to the class arm. Both counts move with the installed applications,
because `update-mime-database` merges `/usr/share/mime/packages/`: a root built from
`freedesktop.org.xml` alone gives 138 of 552, which is why no test asserts a row of these
tables, see `docs/protocol.md` and issue 1. That arm used to answer `application-x-executable` for
all 190, so a `.pem` drew as a program. The row's own execute bit now decides, the same
three bits `Row.nameColor` reads: set gives `application-x-executable`, clear gives
`application-x-generic`. Of the 190, three are usually executable and reachable by a glob:
`application/x-sharedlib` (`*.so`), `application/x-object` (`*.o`, `*.mod`) and
`application/x-ms-dos-executable` (`*.com`). They still draw as programs when the mode
says so. `application/x-shellscript` and `application/x-pie-executable` have no `globs2`
entry at all, so `mime::Db` can never produce them; `*.sh` is `text/x-shellscript`, which
`generic-icons` lists as `text-x-script`, so a shell script never reaches this arm.

`Row.iconSource` turns that name into a source. `Quickshell.iconPath(name, true)` does not
answer a filesystem path: it answers the image provider URL `image://icon/<name>`, and the
empty string for a name the theme lacks. Measured against `Yaru-wartybrown-dark`, both
`application-x-generic` and a made-up name answer empty, which is why the call is the OEM's
own two-step from `AppLibrary.qml`, name then `text-x-generic`. Cutting the second half
leaves every `application/*` row with no source at all.

That lookup needs a Qt platform theme in the process environment. Hyprland's `envs.lua`
exports `QT_QPA_PLATFORMTHEME=gtk3` and the session republishes it, so a user launch
resolves icons; a bare ssh inherits neither, and `omarchy-drive env` does not emit it, so
every name answers empty and every row draws nothing. `tests/ui.sh` imports it from
`systemctl --user show-environment` rather than hardcoding it, and so does
`tools/flea-field-bench`. The harness did not until Plan 5 Task 3, so every Flea row in
`docs/baseline-2026-08-29.md` is a Flea with no icon theme. **Both corrections below come from
Task 3's own A/B at `32a3e68`, three cold runs an arm, differing in nothing but whether Qt
loaded the gtk3 platform theme. Neither is a subtraction across the two documents**, which
would cross a unit boundary; what licenses applying the A/B to that document's rows is that its
theme-off arm reproduces them to within 0.02 MB, 45485 kB against a printed 45.5 and 44805
against a printed 44.8. **PSS: the theme is worth 3285 kB on the scale fixture and 3824 kB on
the media fixture**, 45485 against 48770 and 44805 against 48629, that is 3.21 and 3.73 MiB, so
the understatement is a pair and not the one number it was written as. **CPU: up to 0.08 s, and
that is the scale figure alone**, medians 0.22 s against 0.30; media moved 0.26 to 0.29. **That document's Flea rows are not a valid before for
anything in this plan**, and `docs/baseline-2026-08-30b.md` supersedes them. Of the rest
of the field only `dolphin` is Qt and can move at all; the GTK entrants and the terminal ones
cannot see the variable. The same trap catches a launch by hand: `~/bench/flea-relaunch.sh`
does not publish the variable either, so a window started through it draws blank icon slots
with thumbnails still working, which reads as a renderer bug and is not one. Export it from
`systemctl --user show-environment` for any by-hand launch.

The slot is `Theme.iconSize`, which is `rowHeight` less twice `spacing.rowPaddingY`, which is
by construction the row's own text line box, `Math.round(font.bodySmall * lineBoxRatio)`. It is
23 px at this box's text size, from a `rowHeight` of 37 and a `rowPaddingY` of 7, and it moves
with `omarchy display text size` because every term in it does. No pixel constant appears
anywhere on the path, which is why `tests/ui.sh icons` asserts the rendered pitch off `itemRect`
against `Theme.fileRowHeight`, the text line box with its padding scaled by density, rather than
against a number.

Qt keys the pixmap cache by source URL, so the column is bounded by the number of distinct
names a directory produces and not by the row count. Measured at 256 px against a window
holding no images: 335 `Image`s sharing one source cost 3.2 MB, ten distinct sources over
the same 335 cost 14.3 MB, and decoding per `Image` would have cost about 84 MB. The column
is not memoised. `Quickshell.iconPath` costs 0.6 to 0.9 microseconds per call once warm,
because Quickshell caches it already, so memoising the name would save about 0.3 ms across
a whole 335 row scroll. What the column does cost, 2.3 MB and 0.02 CPU s on both fixtures,
is the decode, the texture upload and the per-delegate `Image`, none of which a lookup memo
touches.

**That same cache is also how a stale frame reaches the screen, and the row carries an mtime query
because of it.** A freedesktop thumbnail path is the md5 of the file URI, so a regenerated thumbnail
lands at the SAME path, `Image.source` never changes, and Qt hands back the pixmap it already has.
Every correctness check on this branch compared URLs and stayed green while the screen was wrong.
Reproduced by pixel on 2026-08-30: a flat red JPEG replaced by a flat blue one, the pane left and
re-entered so `Pane.open` clears the thumbnail map and the row is asked again, the PNG on disk going
from RGB 220,20,20 to 21,20,220, and the icon slot still reading 217,20,20. `iconSource` now appends
`?m=` and the row's own `m`, which is exactly the key the backend validates the cache entry against,
so the URL moves when and only when the entry is no longer valid. `QUrl::toLocalFile` reads the path
alone, so the query changes Qt's key and not the file that opens.

**`cache: false` was the other candidate and it was measured, not argued about.** Five interleaved
rounds, both fixtures, both a settled listing and one after ten scroll bursts, every arm launched
through `flea --gui` so the launcher's `PR_SET_THP_DISABLE` is in the picture. `cache: false` cost
PSS in the settled column of both fixtures in 5 of 5 pairs, median +418 kB on scale and +292 kB on
media, because it stops the whole icon column sharing one pixmap per name. The mtime query keyed only
the thumbnail branch and came out inside the noise, medians -79 and -6 kB with the sign flipping
across rounds. Memory is the one GUI column Flea does not win on the media fixture, so the arm that
costs nothing is the arm that ships.

**What the mtime query does NOT cover.** The row's `m` comes from the listing while the backend
validates against a fresh `metadata()` call at thumb time, so a row re-asked without a re-list keeps
its old key. The only path to that is the 240-entry `thumbCap` evicting a row, and scrolling far
enough to evict 240 entries crosses `refetchMargin` and refetches the window's rows too, which
refreshes `m`. `cache: false` has no such hole; it was still the wrong trade.

The IPC seam reports `icon.source` through the `iconUrl` alias and not `iconSource()`,
because the two can disagree: cutting the `source` binding while leaving the function
intact drew no icons at all and left the case passing. `sourceSize` caps the themed PNG,
which is the only half that applies here, since Yaru ships mimetypes and places as PNG
alone at 16, 24, 32, 48 and 256, so a 23 px slot resamples the 24 px art by 23/24.

### The row mark: Shape, not a generated font

Plan 5 Task 5 registered a decision rule before running any measurement, writing the rule
down before looking. The contest, spec section 5aa: a lucide mark drawn as `Shape` with
`preferredRendererType: Shape.CurveRenderer`, the same pattern this operator's other Omarchy
plugins already use for `AdGuardIcon.qml` and `SlackIcon.qml`, against the same mark shipped
as a generated subset font rendered through `OpticalGlyph`. `Shape` wins unless it costs more
than 2 MiB of PSS or more than 15 percent of scroll CPU against the font arm across nine
interleaved pairs on the media fixture. It wins ties: no toolchain, no binary blob, no build
step, and two prior good results in this project. The 2 MiB threshold is set by the budget:
media PSS is fourth place and 2.80 MiB from third, a column this plan may not make worse.

The font arm never reached that measurement. `python3 -c "import fontTools"` on the dev box
raises `ModuleNotFoundError: No module named 'fontTools'`. `pacman -Ss python-fonttools`
answers `extra/python-fonttools 4.63.0-1`: the package exists upstream, nothing on this box
has ever pulled it in, and installing it needs a `pacman -S` this task was told not to spend,
even though the sudo chain to run one works headless. A gate meant to be decidable cheaply
does not buy a win with a box mutation, so the check stopped there rather than installing a
toolchain to measure the thing the toolchain requirement was already an argument against. An
arm that needs a toolchain this box does not carry, a checked-in binary blob no diff can
review, and a name-to-codepoint map loses on the toolchain axis alone, which the registered
rule already treats as decisive by itself. The nine interleaved pairs were never run; there
was no font glyph built to interleave against.

`Shape` wins by the registered rule, on the toolchain axis, without needing the PSS or CPU
numbers. `ui/Glyph.qml` is the one mark this task ships: the `file` outline at lucide's
native 24 unit grid, `strokeWidth` fixed at 2, and a `Scale` transform doing the resize so the
stroke never doubles with it. It is registered in `ui/qmldir` per "Every component needs a
qmldir line" above. Task 6 wires it into `ui/Row.qml` in place of the themed `Image` and
supplies the rest of the set; this task decided only the renderer.

### Lucide path data

Lucide-static 1.38.0, ISC licence, fetched from `https://unpkg.com/lucide-static@1.38.0/icons/
<name>.svg` (unpkg resolves `@latest` to that version as of 2026-08-31); source repository
`https://github.com/lucide-icons/lucide`. `ui/js/Icons.js` carries fifteen marks this way:
`file`, `folder`, `file-text`, `code`, `image`, `film`, `music`, `archive`, `type`, `terminal`,
`table`, `presentation` for the row map, plus `house`, `download`, `folder-git-2` for the
sidebar. `Icons.js` stayed one file at 79 lines against its 300 hard cap, so the split into a
separate `IconPaths.js` this task's brief anticipated was not needed.

The brief expected some marks to carry "a second optional path"; the real set needed as many as
eight shapes in one icon (`film`: one rounded rect plus seven strokes), so `Glyph.qml` instead
takes one `PathSvg` per mark whose `d` string is every source `<path>`, `<rect>` and `<circle>`
joined into one multi-subpath SVG path, which `PathSvg` already draws as a single shape. This
is simpler than a second-path property and needed no change to `Glyph.qml` beyond reading
`Icons.pathFor(name)`, one line.

A `<rect>` or `<circle>` element has no `d` attribute, so each was converted with the standard
rounded-rect-to-path and circle-to-two-arcs formulas rather than typed by hand. Concatenating
several independently authored `<path>` elements into one string surfaced a real bug in the
first pass: a leading lowercase `m` is only equivalent to an absolute `M` when it is the very
first command in the whole string, and several lucide marks (`code`, `terminal`, `download`,
`presentation`, the diagonal in `image`) lead with `m` followed by a bare-number implicit
lineto tail, whose relativity is inherited from that leading letter. Naively forcing every
leading `m` to `M` reset that tail to absolute too and drew a diagonal line to the wrong point;
the fix re-issues an explicit lowercase `l` before the tail so its relativity survives the
letter change. Every one of the fifteen conversions was checked against this: `rsvg-convert`
rendered the original multi-element SVG and a synthetic single-path SVG carrying the converted
`d` at 240x240, and `magick compare -metric AE` came back under 4 differing pixels out of
57,600 for all fifteen (antialiasing only) once the fix landed, against thousands of differing
pixels for five of them before it.

**The Omarchy cut, 2026-08-31.** The set was recut for the brand pass on `oem-look`: every
rounded corner lucide bakes into a `d` as an `a2 2` arc became a hard corner, keeping the
source glyph's bounding extents (a first pass shrank `file`, `file-text`, `folder` and
`download`; review round one restored them to lucide's box), genuine curves stayed (circles,
the `folder-git-2` pipe), and `Glyph.qml` switched RoundCap/RoundJoin to SquareCap/MiterJoin,
the edge of `omarchy-logo.svg`'s square spiral. The mechanical rule for recutting any stock
lucide glyph is therefore: square the corner arcs, keep the extents. One deliberate geometry
change beyond corners: `music` note heads are squares, not circles, the set's brand tell
(`file-text`'s three rules are lucide's own, restored with the body). The AE compare
above no longer applies to recut marks (they differ from source on purpose); the gate is the
montage eyeball plus a live `QSG_RHI_BACKEND=vulkan qs -p ui` look on the box, which names the
renderer but not `FLEA_RENDERER_AUTOMATIC` and so leaves the QML fallback arm disarmed (bench
numbers still come from the launcher path, hard rule 7). `rsvg-convert` only
proves a `d` parses; librsvg renders through a bad tail and exits 0, so its exit status is
not a gate.

**The row-name distribution, re-derived 2026-08-31** (the task brief's own figures, checked
against the artefact and not just quoted): `cut -d: -f2 /usr/share/mime/generic-icons | sort |
uniq -c | sort -rn | head -30` gives `x-office-document` 106, `package-x-generic` 89,
`application-x-executable` 57, `text-x-generic` 46, `image-x-generic` 40,
`x-office-spreadsheet` 38, `text-x-script` 36, `font-x-generic` 23, `x-office-presentation` 21,
`video-x-generic` 15, `text-html` 11, then a tail of five or fewer each, exactly matching the
brief.

### The Network row marks: TailscaleMark and DropboxMark

**Both third-party marks are reproduced from the official artwork, not recut**, and neither appears
in `ui/js/Icons.js`. GM ruled the reproduction after both recuts were rendered beside their originals
at 19, 24, 32, 48 and 96 px, which brackets the sizes these actually draw at: a 2 unit stroke on a 24
unit grid spends most of a small mark on outline, and a one-weight language cannot carry the
Tailscale mark's own emphasis, because varying size to signal weight destroys the uniform grid that
is the mark's strongest feature. **The recut ruling is superseded and must not be restored.**

`ui/TailscaleMark.qml` is nine circles of radius 18 at centres 30.5, 84.5 and 138.5 on both axes of
the official `0 0 169 169` box, four at full opacity and five at 0.4. The two opacities are
load-bearing: the brand toolkit says the gray dots adapt in opacity and says to avoid single-colour
reproduction, so one palette role at two opacities is the correct reading. `ui/DropboxMark.qml` is
five tiles on a box `iconSize * 1.18` by `iconSize`, centres at 0.25/0.75/0.25/0.75/0.50 across and
0.188/0.188/0.564/0.564/0.812 down, each half the box wide and 0.376 of it tall. The wide box is the
AdGuard lesson: scale to the drawn box, not to a square slot, or the mark renders smaller than its
neighbours.

Both sit outside the 24 grid and outside `Glyph.qml` sizing, where the brand marks sit, and both keep
a `ui/qmldir` line. Monochrome and palette-tinted, no brand colour anywhere.

**The geometry replacement retired the Font Awesome Free 5.4.1 Brands "dropbox" derivation** that the
previous `DropboxMark` carried, and with it the CC BY 4.0 attribution the repo would otherwise have
taken into a public release. Nothing in the tree derives from Font Awesome now.

SMB and WebDAV rows use lucide's `server` glyph instead of a hand-drawn mark, added to
`ui/js/Icons.js`'s `PATHS` the same way as the fifteen marks above: `lucide-static@1.38.0`'s
`server.svg` is two rounded `<rect>`s (converted with the same formula as `image`'s outer
rounded rect) and two near-zero-length `<line>` elements, which is lucide's own technique for
the rack unit's two LED dots since `Glyph.qml`'s `RoundCap` turns a zero-length stroked segment
into a filled circle. `rsvg-convert` at 240x240 plus `magick compare -metric AE` against the
original four-element SVG came back 0 differing pixels, an exact match, because a path made of
straight lines and circular arcs has no curve-fitting error to introduce.
