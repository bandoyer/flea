# Desktop integration and updates

## Modes

`main.rs` dispatches on argv before anything else runs, but only `--backend` is fully insulated
from the flag parsing below: it is matched anywhere in argv and always wins. `--prewarm`,
`--open` and `--terminal` are matched only in their exact well-formed shape, `args.len() == 5`
for the first and `args.len() == 3` with the flag in argv[1] for the other two, so a MALFORMED one
is not caught here at all. It
falls through to the parsing below and leaves by the unknown-flag branch, which names the flag
and exits 2; `flea --open` with no path and `flea --open a b` are both that case. The looseness
predates this branch for `--prewarm` and this branch extended it to `--open` and `--terminal`. `--open` takes exactly one path and exits with the whole of its contract: `0` is a
successful handoff, `2` is anything that could not be opened and carries one elided
sentence, and `3` means the resolved target is a directory and carries no output at all. A
directory is refused rather than handed on because the desktop default for `inode/directory` is a
file manager either way, `org.gnome.Nautilus.desktop` on an unclaimed box and
`com.thisisgm.flea.desktop` once `--default` has claimed it, so handing one on opens a file manager
from inside a file manager; the caller navigates instead. See "Opening a file".

`--terminal` takes exactly one directory and has a two-value contract: `0` is a successful handoff
to `xdg-terminal-exec`, and `2` is everything else, carrying one elided sentence on stderr. A path
that does not resolve and a path that resolves to something other than a directory both answer
`that directory could not be opened in a terminal, check that it still exists`; a handler that
could not be run at all answers `nothing on this system could be asked to open a terminal there`,
so the pair tells a refusal from an unimplemented mode the way `--open`'s does. There is no third
status: a terminal has no `IS_DIRECTORY` case to report. See "Opening a file".

`--update` and `--update check` are matched in their exact shapes (`args.len() == 2`, and
`args.len() == 3` with `args[2] == "check"`), and a third check catches any other argv whose `args[1]`
is `--update` with the usage error `--update takes nothing, or check`. `--update check` prints one line
and has a three-value contract: `0` is an update the installing source can deliver, `3` is nothing to
install (up to date, or a build no release describes), and `2` is a check that could not be made, which
still prints its line and adds one sentence on stderr. `--update` alone has `--terminal`'s two values:
`0` is a handoff to Omarchy's updater and `2` is a presenter that could not be run. See "Updates".

`--ui-state` is matched on `args[1]` alone and handles its own shapes: none reads the state file,
one merges that JSON object through the shared update path, and anything more is a usage error. See
"The state file".

`--default` and `--default off` are matched the same way, in their own exact shape
(`args.len() == 2`, and `args.len() == 3` with `args[2] == "off"`), dispatching to `main.rs`'s own
`claim_both()` and `release_both()` rather than straight into `defaults`: a box updating from 0.1.3
carries a Flea with no chooser routing at all, so one command finishes the job. Unlike `--prewarm`
and `--open`, a malformed `--default` does not fall through to the unknown-flag branch: a third
check catches any argv with `args[1] == "--default"` that matched neither shape and names its own
usage error, `--default takes nothing, or off`, before exiting 2. `defaults::claim()` refuses and
writes nothing when Flea's own desktop entry, `com.thisisgm.flea.desktop` (`defaults::DESKTOP_ID`),
is not installed under `$XDG_DATA_HOME` (or `~/.local/share`) or any of `$XDG_DATA_DIRS` (default
`/usr/local/share:/usr/share`): the packaged entry is the proof the pacman package landed, and
pointing `xdg-mime` or Hyprland's bindings at an uninstalled binary would be a claim on nothing.
Past that check `defaults::claim()` runs three independent halves, each one line of output through
`defaults::report()`, which takes exactly those three and prints every one whatever the others did:
the `inode/directory` MIME default via `xdg-mime`, the user-level D-Bus registration described in
"Show in folder", and the additive, markered block `hyprkeys::claim()` adds to Omarchy's
`~/.config/hypr/bindings.lua` for the two file-manager chords. The first and third rewrite existing
per-user files through `userfile::replace_file` (see "Predictable path writes"); the second creates
its own file with `userfile::create_file`, so a symlink planted at that path is refused rather than
followed.

**The registration half refuses rather than skipping.** `claim_service()` reads its `Exec` out of
the packaged `com.thisisgm.flea.FileManager1.service` found on the same XDG ladder
`installed_entry()` reads, and with none installed it returns an `Err` naming what is missing rather
than writing a path of its own. That `Err` makes `defaults::claim()` non-zero, so `claim_both()`
stops before the chooser step. The box that reaches it is the same one the chooser step skips: a
`cargo build` binary run against a package that predates 0.1.4.

**The chooser step is the one that skips rather than fails, and no other step does.** Past the handler half,
`claim_both()` asks `chooser::backend_installed()`, and with no `flea.portal` in any portal
directory it says `no portal backend is installed, so the file chooser step was skipped` on stderr
and counts that as no failure: that is what a source build gets, because only the pacman package
installs that file. With one installed it runs `chooser::claim()` too, which writes
`~/.config/xdg-desktop-portal/portals.conf` and a second markered block in the same
`~/.config/hypr/bindings.lua`. So a full `--default` touches four files, not two:
`~/.config/mimeapps.list`, `~/.local/share/dbus-1/services/org.freedesktop.FileManager1.service`,
`~/.config/hypr/bindings.lua` and `~/.config/xdg-desktop-portal/portals.conf`.
**A refused handler claim stops the command there**, so
the chooser half never writes behind a step that wrote nothing. `release_both()` is
unconditional and runs every step back, each half a no-op when it was never claimed; no half's
failure blocks another, see `defaults::report` and `chooser::report`. **Running a step back is not
always restoring it.** The key block and the picker's window rule are marked blocks, the chooser
routing is one key, and the registration is a whole file of Flea's own, so cutting them leaves what
was there before; the handler half is
`release_mime()`, which only calls `drop_default()` to delete Flea's line and then reports what
`xdg-mime query default` answers next. Nothing persists the `was <id>` that `claim_mime()` printed,
so a handler the operator had pinned is never written back, and on a box that had one
`flea --default off` leaves a `[Default Applications]` section that no longer names it.
The `undo both with:` line
belongs to the invocation and not to a step, so `main.rs` prints it once, after the steps it ran,
and `--default off` prints none at all.

`--youleftmeforstrata` is a second, undocumented spelling of `--default off`, matched in its own
exact shape and dispatching to the same `release_both()`. It is deliberately kept out of `usage()`,
`README.md` and `docs/install.md`, and it is written down here because this file is the internal
contract: it is state-changing, so anything auditing the mode list has to know it exists.

`--picker` and `--picker off` are matched in the same two exact shapes as `--default`, with the
same third check naming `--picker takes nothing, or off`, and dispatch to `main.rs`'s
`claim_picker()` and to `chooser::release()`. `claim_picker()` is `chooser::claim()` plus the
`undo both with: flea --picker off` line, printed only when there was a backend to claim, and it
lives there rather than in `chooser` so that `--default` cannot print a second undo line naming a
command the operator did not run.
`--pick <reply>` is matched in its own exact shape and is not for people: it is how
`tools/flea-portal` opens one chooser window. See "The file chooser portal".

What remains chooses between the terminal interface and the window with two
booleans, `want_tui` and `want_gui`, not an enum: there are four modes total, each dispatched
exactly once, and a type nobody matches on twice would be ceremony.

`--tui` and `--gui` are mutually exclusive; giving both is a usage error naming the conflict,
never a coin flip. With neither flag the window is the default, including when both handles are
a terminal, because the terminal interface is reserved but not built and a bare invocation must
open the product that exists. `--tui` is the only route to that reserved interface, and the only
mode that reads the tty at all: `main.rs` computes the `is_terminal()` pair one line above the
`if want_tui` that is its only reader, so no other mode can consult it even by accident. It requires
both stdin and stdout to be a real terminal, not just one, so a future implementation cannot write
escape codes into a pipeline. `flea | head` gives stdin a tty and stdout a pipe and an explicit
`--tui` therefore refuses. A window launch without a non-empty `WAYLAND_DISPLAY` or `DISPLAY`
refuses rather than trying and failing inside `qs`.

`./tests/modes.sh` checks both no-flag shapes: redirected handles exercise the launcher path and
`script` from the hard `util-linux` dependency gives the child a real pty on both handles, pinning
the terminal invocation that used to fall into the unbuilt interface.

`paths::ui_dir()` finds the UI the same way `FLEA_BIN` finds the backend binary (see "Where
the backend binary comes from" below): `FLEA_UI` first, then the packaged
`/usr/share/flea/ui`, then the dev tree's `ui/` found by walking up three parents from the
running binary (`target/debug/flea` to the repository root). Each candidate is confirmed by
checking for its `boot/shell.qml` before being accepted, and an empty `FLEA_UI` is rejected before
that check because `PathBuf::from("")` would test the working directory, so a stale or empty
`FLEA_UI` falls through instead of handing `qs` a broken path.

`gui::exec_qs` calls `Command::exec`, replacing this process instead of spawning a child, so
`flea` never leaves an orphaned pid behind and signals sent to it reach `qs` directly. It also
calls `prctl(PR_SET_THP_DISABLE)` immediately before that `exec`, because the setting is
preserved across `exec` and this is the last point that can hand it to `qs`; see "Transparent
huge pages" below for what it is worth and what it cost.

## The file chooser portal

Every application that asks the desktop to pick a file goes through the XDG portal, and the dialog
that opens is whichever backend owns `org.freedesktop.impl.portal.FileChooser`. That is the whole
reason the Tailscale bar widget raised a GTK dialog in the middle of Omarchy: its Panel calls
`omarchy-tailscale-send` with no file arguments, that script runs `omarchy-file-select`, and
`omarchy-file-select` is a 124-line portal client. Nothing about it is Tailscale specific, so
neither is the answer: Flea implements the backend interface, and every portal caller on the box
gets the same chooser.

**Three moving parts.**

- `tools/flea-portal` owns the bus name `org.freedesktop.impl.portal.desktop.flea`, exports
  `FileChooser` at `/org/freedesktop/portal/desktop` and a `Request` object at each request's own
  handle, turns one call into one JSON request, runs `flea --pick`, and turns the reply into a
  response code and results. It exits after 30 s with no request open, because D-Bus starts it
  again on the next call.
- `flea --pick <reply>` is `gui::pick`: it refuses without `FLEA_PICKER` or a reply path, refuses
  without a display, resolves the UI with the same `paths::ui_dir()` the window uses, and `exec`s
  `qs -p <ui>/boot/picker.qml` with the same renderer choice `--gui` makes. One code path chooses Vulkan
  for both front doors.
- `ui/PickerWindow.qml` is the window, loaded by file: URL from `ui/boot/picker.qml`; see "The
  first window". It instantiates the same `Backend`, draws the same `Row` behind a
  check box, reads the same `Theme` and the same `Places.favorites`, and carries none of the
  window's operations: a chooser that can rename or delete is a file manager wearing a dialog's
  clothes. `SendPicker.html` draws that row as the name, a 70 px size and an 80 px date, so
  `ui/PickerList.qml` hands `Row` `Picker.HIDDEN_COLS` and the chooser never inherits Mode or Kind
  from `ViewState`, whatever the header menu has switched on for the browser window.

**Stalled chooser listings.** `PickerListing.qml` owns a separate read-only backend for list,
listpaths and window. Navigation invalidates its output immediately, kills and reaps that worker,
then starts only the latest request with a fresh stdout parser. The chooser's other `Backend`
opts into `pickerOnly`: only picker checks and capability reads may be sent, and shutdown can
terminate a stuck identity check without touching a file-manager write backend. `PickerLifecycle`
waits for both workers only after the reply file has been saved. `tests/picker-stall.sh` drives
blocked FIFO reads, latest-navigation recovery, incomplete stale output, early cancellation,
failed spawn and process reaping under offscreen Quickshell; it needs no production mount.

**Recent, and why it is read-only.** `SendPicker.html` draws a Recent row above Home in the rail,
says the location's own name where the path would be, and draws Parent disabled with the words
"unavailable in Recent". The history it lists is the desktop's own,
`$XDG_DATA_HOME/recently-used.xbel` and `~/.local/share` when the session set no data home: Flea
keeps no history of its own, writes nothing to that file, and reads it only when the location is
opened. Qt's XML reader does the parsing in `ui/PickerRecent.qml`, because a hand-rolled XBEL
reader would be a second implementation of a file this application does not own. Every application
on the box appends to it, so `ui/js/Recent.js` treats a bookmark as untrusted text: only a real
local `file://` URI with an empty or `localhost` authority becomes a path, a control character in
the decoded form refuses it, and the read stops at 500 entries. That cap is
`ui/PickerRecent.qml`'s and not only the rail's: it reads the bookmarks off the model with `data()`
rather than instantiating one QObject per bookmark, which cost seconds against a fraction of one on
a 50,000 bookmark history here, a magnitude and not a number to cite. The rows come back from the
backend through `listpaths`, which stats each path and drops the ones that are gone, so a stale entry is
removed rather than drawn against a failed stat; the listing's base is `/` and each row is named by
its path under it, which is why `ui/PickerList.qml` draws a Recent row by its own leaf and
`Picker.rowPath` answers with the whole path. Recent is a location and never a directory: it is
named by the token `flea:recent`, which no absolute path can equal, Parent refuses in it, Back
works out of it, a caller's own `folder` still wins at startup, and a save is not offered it at all
because a history is not a directory to write into.

**Why the backend is Python.** It is the second non-Rust helper in this tree, after
`tools/flea-gio-auth`. A portal backend has to own a bus name, export objects, answer calls out of
order and stay reachable while a window is open; this crate has no dependencies at all, so the Rust
answer was a hand-rolled D-Bus marshaller. `python-gobject` is what `omarchy-file-select`, the
client this serves, is already written against, so it is an already-installed dependency rather
than new code, and the backend is a request-scoped daemon and not a hot path.

**Discovery, measured against xdg-desktop-portal 1.22.1's own source, not its documentation.** The
backend guide says `.portal` files live in `{DATADIR}/xdg-desktop-portal/portals`, but
`src/xdp-portal-config.c` `load_installed_portals()` scans `$XDG_DATA_HOME/.../portals` first and
the data dirs after, so a user-local registration is discovered too; that is what the box test uses
and what the package path does properly. `load_portal_configurations()` is the other half and works
differently from the `.portal` scan: it collects EVERY configuration file it finds into an ordered
list, `$XDG_CONFIG_HOME` first, and `xdp_portal_config_find()` walks that list per interface,
trying the interface key and then that file's own `default` before moving to the next file. A user
`portals.conf` naming only `FileChooser` therefore leaves `default=hyprland;gtk` in
`/usr/share/xdg-desktop-portal/hyprland-portals.conf` answering for everything else, which is why
`chooser::claim()` writes one key and never a default. Inside one directory a
`<desktop>-portals.conf` shadows the plain `portals.conf` entirely, so `claim()` refuses with the
shadowing file named rather than writing a file nothing will read.

**The two exit codes the caller distinguishes, and which of ours map to them.** In
`omarchy-file-select`, exit 1 is nothing picked, a decision, and `omarchy-tailscale-send` exits 0
without sending; exit above 1 is a chooser that never opened, a fault, and the caller raises a
critical notification. Those are CLIENT behaviours and not this backend's interface. What crosses
the wire is a response code: 0 with `uris`, 1 for the user's own refusal, 2 for everything else.
xdg-desktop-portal collapses 1 and 2 into the same client exit, so 2 is still the honest answer for
a request the caller withdrew, a window that died and a chooser that could not open: the pair is
never mixed at the boundary that can tell them apart. A response that never arrives is the real
defect, because the client waits 600 s for it, so `flea --pick` refuses loudly before opening
anything and every path out of `Pick.answer` answers exactly once.

**The reply is a file, not the child's stdout.** `qs` writes its own logs to stdout, so the answer
travels in a JSON file inside a `mkdtemp` the backend owns and removes. `ui/PickerWindow.qml` writes it
with `FileView` and only kills its own process on `saved()`: the backend reads the file after the
child exits, and a write still in flight would be a lost answer read as a fault.

## Show in folder

`org.freedesktop.FileManager1` is the interface a desktop's "Show in folder" goes through, and issue
54 is what happens with nothing of Flea's owning it: Chromium reveals a download and Nautilus opens.
Measured with `strings` against Chromium 151.0.7922.173 on this box, the binary carries exactly
`org.freedesktop.FileManager1`, `/org/freedesktop/FileManager1` and `ShowItems`, so that one call is
the whole of what has to be answered for the reported symptom.

`tools/flea-filemanager1` answers it, and it is the third non-Rust helper in this tree for the same
reason as the second: a D-Bus service has to own a name, export an object and answer method calls,
and this crate has no dependencies at all. It copies `tools/flea-portal`'s shape, its `FLEA_BIN`
seam, its `say()` elision and its release-then-quit idle exit.

**Every window it opens is `flea --select` or `flea <dir>`**, which is why the service is small.
`--select` already resolves a `file://` URI to its parent and puts the cursor on the entry, so
`ShowItems` is that flag and nothing more; `ShowFolders` wants the folder itself open, which is the
positional argument. Two items in one directory are one window, because a window can only put the
cursor on one row, and the first URI named under a directory is the one its window selects.

**`ShowItemProperties` answers `org.freedesktop.DBus.Error.NotSupported`.** Flea has no properties
dialog. Falling back to `ShowItems` would answer a different question than the caller asked and
would look, to the caller, exactly like success; a reply that did nothing at all would be worse.
The signature returns no values, so the error reply is the only channel a refusal has.

**The URIs come from another application, so the boundary is the whole of the rest of the file.**
The decoder is `GLib.filename_from_uri`, glib's own, rather than a second one: measured here with
PyGObject 3.56.3 on Python 3.14.7 it refuses a foreign scheme, a bare path, `file:`, `file://` and
a `%00`, and it hands back the authority separately. The two rules it does not carry are the two the
service adds: an authority that is neither empty nor `localhost` is refused, and a decoded path
holding a control character is refused, because `%0A` decodes to a newline without complaint. A path
that is not there and a target with no parent are refused too. Each refusal is per URI and elided to
one sentence on stderr, so one bad URI beside a good one does not take the call down; a call left
with nothing to open answers `org.freedesktop.DBus.Error.InvalidArgs`.

**The shape was verified with a real round trip, not assumed.** `tools/flea-portal` had shipped an
`isinstance(value, bytes)` test where PyGObject 3.56.3 delivers a list of ints for a D-Bus `ay`. A
`GLib.Variant("(ass)", ...)` unpacked on this box gives a `list` of `str`, so `isinstance(uri, str)`
is the right test here, and it is there because the check costs nothing and the last guess was wrong.

**Registration is `packaging/com.thisisgm.flea.FileManager1.service`, named for Flea and not for the
interface.** Nautilus owns `/usr/share/dbus-1/services/org.freedesktop.FileManager1.service` on this
box, so a file of that name is a pacman conflict; dolphin, thunar and nemo each ship their own
vendor-named file carrying `Name=org.freedesktop.FileManager1`, which makes a vendor name the
measured convention rather than a workaround. The user-level file `flea --default` writes takes the
plain interface name instead, because no package installs into `$XDG_DATA_HOME` and there is nothing
there to collide with; D-Bus keys on `Name=` either way.

**Installing does not decide which one answers, and `flea --default` is what does.**
D-Bus keeps the FIRST registration it reads, and inside one directory the two buses disagree about
which that is. Measured on 2026-09-06 with all five files in one directory, every `Exec` rewritten
to a marker: dbus-daemon 1.16.2 ran nautilus's, which is first in `ls -U` and third alphabetically;
dbus-broker 37 kept `com.thisisgm.flea.FileManager1.service`, which is last in `ls -U` and first
alphabetically, and logged the other four as duplicates. So dbus-daemon takes readdir order and
dbus-broker sorts, neither is newest-wins, and an installer can steer neither. Omarchy ships
nautilus in `omarchy-base.packages`, so a stock box always has a second claimant; on this box on
2026-09-06, four installed and no Flea package, dbus-broker threw away nautilus's, dolphin's and
thunar's, so nemo's is the one answering.

The directory order is what settles it, and it is not readdir's. `$XDG_DATA_HOME/dbus-1/services` is
read before every `$XDG_DATA_DIRS` entry, so one file there outranks all four: that is the same
shadowing that shipped a development portal backend to the operator as a bug this morning, used on
purpose. `defaults::claim_service()` writes it, `defaults::release_service()` removes it and the two
directories it created when nothing else is in them, and both are per-user preferences pacman cannot
own, which is why they are steps of `flea --default` and not PKGBUILD lines. Measured on this box
with dbus-broker 37 and a sandbox XDG ladder: with the user file present the broker logged
`Ignoring duplicate name 'org.freedesktop.FileManager1' in service file '<path>'` for all five
system files and none for the user one.

**The file leads with a comment saying who wrote it.** dbus-broker 37 and dbus-daemon 1.16.2 both
accept a `#` comment in a `.service` file, before the group header and after it, measured on this
box; the untraceable user-level service file was this morning's production bug, so the first line
is the provenance and it is also how `release_service()` tells Flea's file from somebody else's. A
file at that path whose first line is not the marker is left alone and named, never overwritten.
The `Exec` is copied out of the installed packaged registration, so the two can never disagree and
no install path is written down twice.

**`tests/filemanager1.sh` drives the real interface on a private session bus** it starts inside its
own fixture, with service directories of its own and `FLEA_BIN` pointing at a stub that records its
argv. That makes D-Bus activation itself part of the test rather than a manual step, and the first
case is the negative control: on a bus with an empty service directory the same call fails
`ServiceUnknown`. The registration under test is the shipped file with only its `Exec` repointed at
the checkout, so a broken `Name=` in `packaging/` reddens the suite.

**Its last five cases are `flea --default`'s claim on the name.** They run the real binary against a
sandbox `HOME` and a sandbox XDG ladder, with `xdg-mime` and `hyprctl` stubbed on `PATH`, because a
reachable `hyprctl` would reload the operator's live Hyprland config rather than anything in the
fixture. The last of them is the ordering one, and it is a driven negative control rather than an
assertion: the bus is given the sandbox data home and then a directory of four rival registrations,
the rival first in `ls -U` answers, `flea --default` makes Flea answer over it, and
`flea --default off` hands it back. The suite is already in `tests/run-all.sh`'s `headless` list, so
this coverage needed no new entry there.

## Updates

Omarchy installs; Flea may check and launch. That is GM's revision of the About board's "no duplicate
updater" rule on 2026-09-22, and it is the whole design: Flea asks the source that will install an
update whether it has one, and hands installing to Omarchy's own updater. Nothing in Flea downloads,
verifies, unpacks or writes a package, and pacman stays the only writer of `/usr/bin/flea`.

**What is checked.** `flea --update check` is `src/update.rs`. It asks `pacman -Qqo` which package owns
the running binary, `std::env::current_exe()` rather than a literal `/usr/bin/flea`, so a checkout build
run beside an installed package reports itself and not the package. `pacman -Qi` under `LC_ALL=C`, because
pacman translates its field names, then gives the installed version and "Validated By", and the owner
decides the kind:

- `flea` validated by a signature is OPR's package, and `checkupdates` is asked. pacman-contrib is a hard
  dependency of `omarchy`, so it is on every box Flea installs on. It syncs a private copy of the sync
  databases without root and exits 0 with updates, 2 with none and 1 on an error; it is never given
  `--nosync`, which answers 2 when it has no copy to read. GitHub is never asked for OPR, because it
  would announce a tag OPR cannot install yet.
- `flea-bin` asks the AUR's RPC v5 `info` endpoint once: `curl -q --silent --fail --globoff --max-time 10
  --max-filesize 1M`, `-q` first so the user's `~/.curlrc` is never read, `--globoff` because `arg[]` is
  otherwise curl's own glob syntax, and a body over 1 MiB is refused in Rust too. `src/jsondoc.rs` parses
  it. The release workflow pushes a version to the AUR only after its makepkg proof.
- `flea-git`, a `flea` no signature validated (a local `makepkg -si` build), any other owner name, and a
  binary no package owns are all `unchecked`: no source describes them, and none is asked.

Every version that reaches `vercmp` or a screen matches `^[0-9]+(\.[0-9]+){2}-[0-9]+$` first, which is
how network text is kept out of the line; `vercmp` then decides. The line is
`<state> <kind> <installed> <latest>`, the states `available`, `current`, `failed` and `unchecked`, the
kinds `opr`, `aur`, `git`, `local` and `unowned`, and `-` for a version the check does not have. See
"Modes" for the exit statuses.

**What is launched.** `flea --update` spawns `omarchy-launch-floating-terminal-with-presentation
omarchy-update`, the command Omarchy's own menu and its bar widget run, as a fixed argv; nothing the
network said reaches argv or a shell. It updates OPR `flea` through pacman and `flea-bin` through
`yay -Sua`, with Omarchy's snapshot, keyring, migrations and pacman guard in step, and it asks for sudo
in a real terminal. It goes through Rust for the same reason `--terminal` does, "Transparent huge
pages": `terminal::detach` is the one set of guards both use, the huge page hand-back, the display-GPU
pin and theme trade dropped, `/dev/null` on all three descriptors and a process group of its own.

**Why nothing is replaced in place.** A self-replacing download was rejected in the research: the
binary is package-owned, so `pacman -Qkk` would fail and the next upgrade would overwrite it; the
package also ships the QML under `/usr/share/flea/ui`, the helpers, the portal and two D-Bus services,
so a newer binary against older QML is a skew bug; a `~/.local/bin` copy would put two Fleas on the box;
and it would need HTTP, TLS and archive code this crate does not have, for no more than same-origin
checksum integrity. OPR's signature and the `flea-bin` checksum makepkg verifies remain the authenticity.

**The window.** `ui/UpdateCheck.qml` is a singleton that owns both processes, the state (pure, in
`ui/js/Update.js`) and two `Timer`s. A check starts four ways: Enter on Settings > About's Update Flea
row, Settings > About opening (`ui/AboutFacts.qml`), a single look one minute after the window opens,
which asks only when About would, and a six hour timer that counts from the last answer, whichever
trigger asked for it. `ui/WindowBody.qml` starts both timers with the window. `updates.autoCheck` in
`src/uischema.rs`, "Check automatically" under the row and on by default, governs the three automatic
triggers and never a press. About opening does not ask again while
an answer from the last six hours stands, and a failed check never stands. The row, its eight states,
the caption and the note line follow the Update Flea boards (`UpdateStates`, `Main` and `UpdateMenu` in
the 0.3.3 design canvas). Enter checks from idle and up to date, opens Omarchy's updater from available
and from a check that failed, because the updater can still run, and does nothing while a check or an
update runs; a rolling or local build is a fact row. A launch is final for the process: the row reads
"Updating in terminal", the note asks for a restart, and no automatic check runs again, because pacman
may replace QML this process still loads lazily.

The background menu carries Update Flea only while a check has found a newer build, in the last group
under Settings, with the version in the hint slot beside the rail's 6 px status square; every other
state leaves that menu exactly as it was. Choosing it launches, the footer says "Opening Omarchy update
· restart Flea when it finishes", and the row is gone, because the state is then `launched`. It is an
Extras switch in Settings > Menus and ships visible. `ui/js/Focus.js` reaches the singleton through
`ui/Opener.qml`'s `updateFlea`, because a `.pragma library` cannot name a QML singleton.

**Privacy.** This is the first request Flea can make on its own: `Cargo.toml` has no dependencies, and
everything else that reaches another machine, a network mount or a LocalSend send through `localsend-cli`,
starts from something someone did. For an OPR install it is `checkupdates` fetching the
sync databases from the mirrors pacman already uses; for `flea-bin` it is one GET to
`aur.archlinux.org` with curl's own user agent, naming the `flea-bin` package and nothing about the box,
its installed version or its user. A rolling, local or
unpackaged build makes no request at all, only the two local pacman queries. Requests happen only on a
press of Update Flea, when Settings > About opens, one minute after a window opens (off the launch
path, so no benchmark or first frame pays for it) and every six hours after that, all but the first
only with "Check automatically" on; off means nothing leaves the box until someone presses the row.
Nothing is written: the answer lives in the running process.

**Tests.** `src/update_tests.rs` feeds each parser canned output and never runs pacman.
`tests/update.sh` drives the binary with only a stub directory on `PATH`, so a program the suite forgot to
stub fails to start rather than reaching a mirror, and asserts the printed line, the exit status, the curl
argv, the presenter's argv, descriptors and process group, and the huge page hand-back through a stub
`qs`. `tests/js/update.js`, `tests/js/settingsabout.js`, `tests/js/menu.js` and `tests/js/settingsmenus.js`
hold the row states, the About rows, the menu row and its switch. The GUI suites launch a `target/`
binary, which no package owns, so an automatic check there answers `unchecked unowned` and asks nothing.

## Make Flea the default, in Settings > About

`flea --default` and `flea --default off` (see "Modes") have a switch in Settings > About, the check
row "Make Flea the default" in the This box group, directly under the File manager fact, which stays
as it was. The row is the label and the box, with no caption and no mark, and a one-line note under
it. It is an action with a live state, not a setting: it writes no `ui.json` key and has no rule in
`src/uischema.rs`, so `src/uistate.rs` would refuse a `makeDefault` patch whole. `ui/SettingsPanel.qml` `activate()`
routes the id `makeDefault` to `DefaultClaim.toggle()` before the generic branch that hands every
other check to `ViewState.changeSetting`, so Enter, Space and a click all reach the run and none
reaches the writer.

**The box is the truth, not the last click.** It is ticked exactly when `xdg-mime query default
inode/directory` answers `com.thisisgm.flea.desktop`, the same answer the File manager fact states.
`ui/DefaultClaim.qml`, a singleton so one run is in flight per process whatever window pressed it,
reads that answer when About first opens, the read `ui/AboutFacts.qml` used to make itself, and again
after every run; a run that started counts as in flight until that re-read lands, and after a switch
until the portal restart below has answered too, so the box never shows the answer from before it.
Only the run's own re-read ends a run that started; one that never started ends at once (below). Reads are numbered as they start and `finished()` records the number
the next one will carry, so `settled()` ignores a read another window's About began while flea was
still running, or one already in flight when it exited, whose answer may predate what flea wrote.
Quickshell does not restart a `Process` whose `running` is already true, so a run that exits during
such a read asks for one more behind it. Each process's answer is taken once its exit and its
`StdioCollector`'s text have both landed, in either order (`landed()` and `whole()`), because
`onExited` can race the collector's text (see "The state file"); measured on Quickshell 0.3.1 the
text lands first, which `tests/mount-listing.qml` records, so this is the tree's guard and not a
reproduced race. **A program that never starts still ends the run**, by `ui/ViewState.qml`'s writer
rule: Quickshell raises no `exited` for it, only `running` going false, and a real exit lands its
status before that false, so a false with no status in (`neverRan()`) is a program that never ran.
An xdg-mime that cannot start is a read answered `NEVER_RAN`, which states no handler, so File
manager reads "Not reported" and the run it was the re-read of settles. A flea that cannot start
fails at once with "<command> could not start" in the error role (`unstarted()`), owing no re-read
and no restart. A systemctl that cannot start is caught by the same rule with `claim.restarting` as
the book and gives the restart-failed note. A press runs `[FLEA_BIN, "--default"]` from an unticked box and
`[FLEA_BIN, "--default", "off"]` from a ticked one, the running binary the way `ui/UpdateCheck.qml`
runs `flea --update`, as a Quickshell `Process`, which never blocks the window. It is not
`startDetached()`, because the exit status and stderr are what the note is made of. A press while a
run is in flight does nothing.

**The switch restarts the portal, and so does the command at a terminal.** xdg-desktop-portal reads its routing once,
at startup, so after a run that exits 0, a claim, a partly claim or a release, `ui/DefaultClaim.qml`
runs `systemctl --user try-restart xdg-desktop-portal.service` as its own `Process`, and file dialogs
follow at once. `try-restart` does nothing when the portal is not running. A failed or refused run
restarts nothing. The run stays in flight until both the handler re-read and the restart have
answered. A restart that exits non-zero does not fail the switch: the box keeps the re-read answer and
the note says "File dialogs follow after xdg-desktop-portal restarts." in the foreground, except after
a partly claim, whose own note stands because its file dialogs never follow. GM chose on 2026-09-22
that the switch restarts the portal so file dialogs follow at once, and the command then restarted
nothing. GM ruled on 2026-09-23 that the install line is `omarchy pkg aur add flea-bin && flea --default`
with no restart of its own, so `chooser::report()` now makes the same `try-restart` for `flea --default`,
`--picker` and both `off` forms when stdout is a terminal and the routing half went through. With
stdout piped or redirected, as the switch runs it, the command restarts nothing and prints the restart
hint, which keeps the switch at exactly one restart; a refused or failed routing prints neither.
`tests/modes.sh` pins each path with a stub `systemctl` and script(1) for the terminal.

**The seven states and their notes** are `ui/js/MakeDefault.js`, pure, so `tests/js/settingsabout.js`
drives each one. Off has no note. On says "Folders, Show in folder and file dialogs open Flea." in the
foreground. Working greys the row (`inert`, which `ui/SettingsRow.qml` draws at the disabled opacity
without its handlers, the cursor still resting on it) and says "Making Flea the default" or "Handing
folders back" in the muted role. Partly is a claim that exited 0 having printed `claim_both()`'s
`no portal backend is installed, so the file chooser step was skipped`: the box is ticked and the note
says "File dialogs need the flea package's portal files." Portal is a switch whose restart failed, as
above. Failed is a non-zero exit that is not the refusal below: the note is the first stderr line
that starts `flea: `, prefix removed, in the error role, because xdg-mime's own complaints reach the
same stream; with no such line it is the first non-empty one, and with none at all the command and
its status. A refusal is told from a failure by its sentence and never by its status, because both
exit 1: a non-zero run whose stderr carries `defaults::claim()`'s `is not installed in any
applications directory` is Unpackaged, and `defaults::claim()` prints it having written nothing.
Unpackaged greys the row and says "Install a Flea package to make it
the default.": it is known up front from a probe that walks `src/userfile.rs` `data_file()`'s ladder
(`$XDG_DATA_HOME` or `~/.local/share`, then `$XDG_DATA_DIRS` or `/usr/local/share:/usr/share`, an
empty variable read as unset) for `applications/com.thisisgm.flea.desktop` with `sh -c`'s `[ -f ]`,
each path its own argument, and from `defaults::claim()`'s refusal if the probe and the binary ever
disagree. Every note is one caption line, 11 px at the base size, that elides rather than wraps
(`elide: "right"` on the hint), so a long failure never pushes the rows under it down.

**Tests.** `tests/js/settingsabout.js` holds the rows, the seven states, the notes and their roles,
inertness, what a press runs, the stderr reading, which handler read may settle a run, the exit and
text join in either order, each of the three programs never starting, when the portal restart is asked for and its argv, and the probe's paths
and its argv with the script pinned word for word. The refusal and the partly line it matches are
not copied: it reads `src/defaults.rs` and `src/main.rs` the way `tests/js/themes.js` reads
`colors.toml` and takes `claim()`'s and `claim_both()`'s one `flea: ` sentence and `DESKTOP_ID`
from them, so a reworded sentence reddens the suite instead of turning a refusal into Failed.
`tests/ui-makedefault.sh`, sourced by `tests/ui.sh` as the `makedefault` case, launches with a
stub `flea` on `FLEA_BIN` that answers only the two exact `--default` argv shapes, refuses any other
argv of the modes `src/main.rs` routes to `claim_both()`, `release_both()`, `claim_picker()` or
`chooser::release()`, and execs the real binary for everything else; a stub `xdg-mime` that answers
only the handler query, from a fixture file; and a stub `systemctl` that logs every call and answers
only the exact portal restart. A refused call exits non-zero into `refused.log`, which the case
asserts empty, so a drifted argv reddens the case and never reaches the real `xdg-mime`, the
operator's `mimeapps.list` or their portal. The refusal and skipped-chooser sentences the stub prints
are read from the same Rust source. A fixture desktop entry is prepended to `XDG_DATA_DIRS`. It
drives Space, a click and Enter, a second Space during a run, the partly, failed and refused runs, a
failing restart, and a press on the inert row, then relaunches with the first handler read held
past a claim's exit and asserts the held answer from before the claim settles nothing and the read
behind it ticks the box, and relaunches once more on a PATH with no xdg-mime anywhere on it, the
stubs and a link to the first of every other program on the suite's PATH, and asserts the claim
still leaves working with File manager reading "Not reported". It asserts exactly one `--user try-restart xdg-desktop-portal.service` after
each run that went through and none after a failed or refused one, and that neither the session
state nor `ui.json` carries the id at any depth, reading each as an object first so an IPC or parse
failure fails the check rather than passing it.
