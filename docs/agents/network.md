# Network, places and shutdown

## The share browser overlay: fix round 2 replaces the sidebar bookmark expansion

The operator ruled round 1's fix ("A server root with no share segment mounts..." above) out:
turning a bare `smb://host/` bookmark into five permanent sidebar rows was not what "clicking the
NAS should let me view its folders" meant. Fix round 2 keeps round 1's detection (`isBareRoot()`,
the `gio info` no-local-path check, `gio list` to name the shares) but changes what happens with
the names: `ui/NetworkMounts.qml`'s `listShares()` fires a `sharesListed(baseUri, baseLabel,
names)` signal instead of writing bookmark lines, and nothing in this file touches
`~/.config/gtk-3.0/bookmarks` for this path any more (`addShareBookmarks` and `expandBareRoot` are
gone). `ui/ShareBrowser.qml` is a new overlay, the same instantiated-from-shell pattern as
`ui/EmptyState.qml` and `ui/Preview.qml`: `ui/WindowBody.qml` sizes it over `pane.listArea`, exactly
like the empty state, and `ui/Pane.qml` gained a `shareBrowser` property wired the same way
`preview` already was, so its own `Keys.onPressed` can route j/k/Enter/Escape to
`Focus.shareBrowserAct` while it is active, ahead of the normal list/rail routing.

Each share row is a real `Flea.Row` fed a synthetic row object
(`{ n: name, d: true, p: 0, s: 0, m: null, i: "folder" }`) rather than a hand-rolled second row
visual: `Icons.glyphFor("folder")` already maps to the folder mark, `p: 0` renders as the mode
column's own all-dashes string with no special-casing needed, and `d: true` already blanks the
size column (`Row.qml`'s own `root.row.d ? "" : Format.size(...)`). Only the date column needed a
real change: `root.row.m === null` now renders `"--"` instead of calling `Format.date(null, ...)`,
which would have silently printed the 1970 epoch as if it were a real date. This is the only line
`ui/Row.qml` gained; every other column already degraded correctly for a directory it had never
listed a stat for.

Enter on a row calls the exact same `openShare(uri, false, label)` a bookmarked share's own
`activate()` already calls, so a share picked from the overlay is never a second code path: mount,
`gio info` for the local path, `pane.open()`. `ui/WindowBody.qml` closes the overlay on `pane`'s own
`opened` signal (fired once a listing actually lands), not on the mount succeeding, so a share that
mounts but is slow to enumerate over the network still shows the overlay until there is something
real to show instead of it.

## "Already mounted" is not just a bare-root quirk

Proving the overlay's own Enter action live against the real NAS surfaced a second bug in code
round 1 shipped, not round 2's own new code: `gio mount` on a URI GVFS already considers mounted
answers a nonzero exit and the stderr line `"<uri>: Location is already mounted"` for ANY uri
shape, not only a bare server root. Reproduced directly: `gio mount smb://192.168.1.10/isos/`
against an already-mounted `isos` share exits 2 with exactly that stderr, identical in shape to
the bare-root case. `mountProcess.onExited`'s old check, `exitCode !== 0 && !isBareRoot(uri)`,
treated this as a hard failure for any non-bare-root uri, which is wrong: the location IS mounted,
that is what the message says. This is reachable through the overlay in one ordinary sequence: pick
a share, mount it, browse back to the bare root, pick the SAME share again (or a different overlay
instance discovers a share Flea already mounted through some other route). The fix reads the
process's own stderr instead of guessing from the uri's shape: `mountProcess` gained a
`StdioCollector` on `stderr`, and `isAlreadyMountedQuirk(text)` (`/already mounted/i`) replaced the
`isBareRoot()` check at that one call site. `isBareRoot()` itself stays, still used by
`infoProcess.onExited` to choose `listShares()` over the dead-end message, a genuinely
shape-dependent decision. `tests/ui.sh case_sharebrowser` reproduces this with a stubbed `gio`
that answers exit 2 plus that exact stderr for its second fixture share, asserting the mount still
resolves to an open rather than the "could not be mounted" message.

**Superseded, issue #36.** That stderr sentence is gvfsd's, and gvfsd translates it, so no client
locale makes it English and reading it at all was the defect. `isAlreadyMountedQuirk()` and
`mountProcess`'s `stderr` collector are both gone. `mountProcess.onExited` now records the exit code
in `_mountFailed` and always runs `gio info`, under the same 15 s deadline the mount leg has (see
"A single-flight guard needs a deadline" below), and the info result is the whole decision: a FUSE path
opens the share whatever the mount attempt reported, a bare root lists its shares, and only a
location `gio info` could not describe either reports the mount failure or the dead-end sentence.
The case still proves the same two behaviours; its stub now speaks Spanish.

**The bare-root branch reads no exit code, decided in the 0.1.4 composition.** The round that wrote
this also gated the listing on `exitCode === 0`, so a server root whose `gio info` refuses would
never have its shares listed. `gio info` on a reachable root refuses on some servers and answers on
others, and `tests/ui.sh case_network` drives the refusing shape, so the gate cost the share browser
those servers. It is gone: the listing leg carries its own deadline (below), which is what the gate
was really protecting against, and the listing itself is what answers.

## A public key mounts sftp, and a password is asked only after a mount has failed

**The defect, in 0.2.1 as shipped.** A saved `sftp://user@host` place could never be opened with a
key. `openShare` gated the mount on `credentialed(uri)`, true for any `sftp://...@`, so with no
password in the process map it set `result = "missing-credential"` and raised the dialog saying
"Enter the password to mount this location." **before `gio` was ever run**: no key, no agent and no
`~/.ssh` could get a hearing. Typing one did not rescue it either, because the credentialed leg runs
`/usr/lib/flea/flea-gio-auth`, and that helper exits 1 when the mount succeeds without ever asking
(`if {!$password_sent && [lindex $result 3] == 0} { exit 1 }`), so a key that authenticated anyway
came back as a refusal and `failMount` then forgot the password.

**Why sftp is the exception.** gvfs's sftp backend is not libssh, it is the ssh binary: measured on
this box, `gvfsd-sftp` execs `ssh -oForwardX11 no -oForwardAgent no -oPermitLocalCommand no
-oClearAllForwardings yes -oProtocol 2 -oNoHostAuthenticationForLocalhost yes -oControlMaster auto
-oControlPath=/run/user/1000/gvfsd-sftp/%C -l tom -s nas.test sftp`, with a pty. So
everything ssh can do without a password a Flea mount can do too: a key in `~/.ssh`, an agent, and
`ssh_config`'s `User`, `HostName` and `IdentityFile`. smb, ftp and dav have no such source, which is
why the split is on the scheme and not on a preference. `Mounts.keyless()` names it, and it sits
beside `Mounts.credentialed()` in `ui/js/Mounts.js`, where both are pure URI predicates with
`tests/js/network.js` coverage: `credentialed` says a password may be GIVEN, `keyless` says one may
not be NEEDED, and an sftp place with no remembered password now takes the plain `gio mount` leg.

**The password is still asked for, just later.** A refused mount is the only evidence that a
password is what is missing, so that is when it is requested: `infoProcess.onExited` answers
`failed` with `Mounts.keyless(uri) && Mounts.credentialed(uri)` through `failMount`'s new `missing`
argument, which is what makes the two routes into the dialog one behaviour: same
`missing-credential` result, same "Enter the password" sentence, same populated Retry, and the
secret is never forgotten, because a keyless attempt that failed is not a server refusing one. The
extra leg is cheap and it does not hang: measured against the real NAS with a user no key of ours
authorizes, `gio mount sftp://nosuchuser@nas.test/` with stdin on `/dev/null` and
no tty exits **2 in 171 ms**, printing `Authentication Required` and `Password:`. So a host that
wants a password costs one failed attempt, not the 15 s deadline.

**That check runs BEFORE the bare-root listing, and the order is the fix CodeRabbit caught in
review.** `isBareRoot()` matches `sftp://user@host/` as well as `sftp://user@host`, which is the
shape of this box's own saved server root, so with the check below it, a password-protected server
root fell into `listShares()`, failed there, and ended on "Connect failed: location has no
browsable folder" with the prompt unreachable: a listing of a root gvfs could not mount cannot
authenticate either. Phase 3 of `tests/network-keyless.qml` opens exactly that shape against a stub
whose `mount`, `info` and `list` all refuse, and asserting the bare-root half first would print
`NETWORK_KEYLESS FAIL retry=sftp://ask@slot.test/ reason=Connect failed: location has no browsable
folder password= phase=3`.

**A remembered password is a fallback for sftp, not a first resort.** `openShare` used to enter the
credentialed leg whenever `passwordFor(uri)` was non-empty, so an sftp place with a password in the
session map never reached the keyless attempt at all. Because the helper exits 1 when the mount
succeeds without asking, a remembered password turned a place a key opens into "Connect failed:
authentication was refused" and then forgot the secret. Caught by CodeRabbit in review; the gate is
now `!Mounts.keyless(uri) && (password.length > 0 || Mounts.credentialed(uri))`, so sftp always
tries the key first. What a password-authenticated sftp place pays for that is one extra Enter: its
keyless attempt is refused first, and the retry dialog opens **already populated**, because
`failMount` is handed `root.passwordFor(root._pendingUri)` and passes it to `retryRequested`. Phase 4
of the suite proves a key still opens a place a password is remembered for, and phase 5 proves the
refused one comes back with `password=fixture-secret` rather than empty. Reverting the gate prints
`NETWORK_KEYLESS FAIL retry=sftp://key@slot.test/home reason=Connect failed: authentication was
refused password=fixture-secret phase=4`.

**The workaround, for a box running 0.2.1 today.** Drop the `user@` from the bookmark line, so the
URI is `sftp://nas.test/home/tom` instead of `sftp://tom@...`: `credentialed` is
false for it, the plain leg runs, and ssh supplies the user from `ssh_config` (or from the local
login name). Verified end to end on this box: the mount succeeds on the key, `gio info` answers
`local path: /run/user/1000/gvfs/sftp:host=nas.test/home/tom`, and the rail row
opens. This box's own bookmarks file had also accumulated three identical `sftp://tom@nas.test/ nas
root` lines, which the rail dedupes on the normalized uri but which no writer should have produced.

**The gate is `tests/network-keyless.sh` and `tests/network-keyless.qml`**, run by
`./tests/run-all.sh`. They drive real `Quickshell.Process` instances against a stub `gio` whose
plain mount succeeds for one sftp place and exits 2 for the refused places. The trace asserts that
the key path opens before any helper call, each refused sftp path reaches `gio mount` and `gio info`
before the exact password prompt, the remembered password reaches `saveLocation` and its helper with
the exact URI and one stdin line before the path opens, and the SMB root still enumerates its shares.
The helper log contains only those nonsecret facts. Stubbing
`Mounts.keyless()` to `return false` reddens both that suite and five checks in
`tests/js/network.js`, and the failure is the reported symptom verbatim:
`NETWORK_KEYLESS FAIL retry=sftp://key@slot.test/home reason=Enter the password to mount this
location. password= phase=1`.

## Issue #36: no network decision reads a translated sentence

`@janoguerra` reported that network shares never open on a non-English box. There were three
locale-dependent decisions, not the two the issue named, and each takes a different fix because the
strings come from two different processes.

**The gio client's own output is pinned, not parsed in every language.** `ui/NetworkMounts.qml` sets
`readonly property var gioEnvironment: ({ "LC_ALL": "C" })` on its own five `Process` objects and
hands the same object to `ui/MountListing.qml`, whose listing is the sixth. Counted off the merged
file, not remembered: `authProcess` is the fifth, the credentialed leg the 0.1.4 base added, and the
locale reaches the `gio` its helper runs through the same property.
`Process.environment` merges into the inherited environment rather than replacing it, measured live
on this box (a probe run under `QT_QPA_PLATFORM=offscreen qs -p` printed `LC_ALL=C PATH_SET=yes
PROBE=yes HOME=/home/gm`), so `PATH` and `HOME` survive and only the locale is added. GNU gettext
ignores `LANGUAGE` whenever the category value is `C` or `POSIX`, so `LC_ALL=C` alone is the whole
pin. That makes `gio info`'s `local path: ` line deterministic, and `ui/js/Mounts.js localPath(body)`
is the one resolver that reads it: the product calls it and `tests/js/network.js` drives it, so the
wording exists in exactly one place.

**gvfsd's strings are not fixable that way, so nothing decides on one.** The already-mounted refusal
and a mount's own display name are composed by the daemon, which has its own locale, so
`LC_ALL=C` on the client changes neither. The refusal is no longer read at all (above). The display
name is no longer parsed for the English word "on": `ui/js/Protocols.js shareName(rawLabel, uri)`
cuts the tail only when it is this URI's own host, which `hostOf(uri)` takes out of the authority
between `://` and the next `/` by dropping the userinfo at its last `@` and any port after the host,
so `sftp://user@host/` measures the label against `host` alone. A bracketed IPv6 literal is kept whole,
brackets included, and a gio label spelling that host without them is therefore never cut: a wrong
label and never a wrong destination, pinned in `tests/js/network.js`. The one assumption left is that gvfsd's connector is a single
whitespace-delimited word in whatever language it renders: the cut is
`head.replace(/\s+\S+\s+$/, "")`, which takes one token, so a translation using two would leave the
other on the name. A wrong label, and never a wrong destination, because activation navigates on the
entry's own uri.

**The old rule also mangled labels that had nothing to do with a host**, which no report had named.
`/^(.*)\s+on\s+\S+$/` never tested that its tail was a host, only that it was a final
whitespace-delimited token, so a mount actually named `backup on tuesday` came out as `backup`.
`tests/js/network.js` drives that exact label, and the pair beside it, `backup on tuesday on nas`,
is what says the fix cuts a real host and only a real host. Deciding from the URI fixes it and leaves every non-share label alone:
an MTP phone whose label is `Pixel 7` under `mtp://Google_Pixel_7_1A2B/` keeps its name, because that
label does not end in that host.

**The suite could not fail before this.** `tests/ui.sh case_sharebrowser`'s `gio` stub hardcoded
English, so it passed on a Spanish box and would have passed after a fix that changed nothing. Both
network stubs now speak Spanish: `case_sharebrowser` answers `ruta local` unless the caller pinned
`LC_ALL=C`, and both its already-mounted refusal and `case_unmount`'s `Mount(0): stubshare en
stubhost` stay Spanish whatever the client asks for, because gvfsd would. Only one of the two is the
pin's control, and live matrix step 0b measured which: with the pin neutralised `case_sharebrowser`
reddens on demand and greens on demand, twice each, on `tests/ui.sh`'s own
`l on share1 never opened` line, while `case_unmount` passes in both arms. It cannot move, because
its `Mount(0)` line is gvfsd's in both arms, the reader never looks at the connector word, and the
stub answers no `gio info`. What `case_unmount` proves is that the parser is robust to a translated
connector, which is worth having and is not a locale control.

## The Network group's plus mark: a lucide glyph, not a font character

The operator's own words: the `Text "+"` next to the NETWORK heading "looks more like a christian
cross than a proper plus sign." Fetched `lucide-static@1.38.0`'s `plus.svg`
(`https://unpkg.com/lucide-static@1.38.0/icons/plus.svg`, ISC licence): two straight strokes,
`M5 12h14` and `M12 5v14`, joined the same way `Icons.js`'s other multi-subpath marks are (one
string, each subpath its own leading absolute `M`). Straight lines have no curve-fitting error to
introduce, so the `rsvg-convert` plus `magick compare -metric AE` check this project runs for every
lucide conversion came back an exact 0 differing pixels at 240x240, the same result the `server`
glyph's own all-straight-lines conversion got. `ui/Sidebar.qml`'s `addMark` is now a `Glyph` sized
off `Theme.font.caption`, the same token the NETWORK heading beside it renders at, in place of the
`Text` element; the click handler and keyboard path (`a` from the rail) are unchanged, since neither
ever depended on the mark being a `Text` item.

## That plus, and its hit target, sit on the rail's indicator centre line

GM's contract is that the `+` **and its 24 px hit target** share the centre line of the rail's
right-hand indicators. `ui/SidebarRow.qml`'s `dot` is that line: a `Theme.font.caption`-wide slot
right-anchored at `Style.spacing.rowPaddingX`. `addMark` used to be a 24 px `Item` right-anchored at
the same margin with the glyph inside it, which lines the two **right edges** up and not the two
centres, so the target's centre sat `(Theme.hitMin - caption) / 2` left of the dot's: 6 px at
`caption = 12`, 8.5 px at `caption = 7`. The glyph and the target are now siblings in the heading
row. `addGlyph` carries the dot's own anchors, and `addMark` takes its position from the glyph's box
rather than from an anchor, because a centre anchor quantises an odd size difference: measured at
`caption = 7`, both `anchors.centerIn` and `anchors.horizontalCenter` applied `(24 - 7) / 2` as 8
and not 8.5, leaving the two real centres half a pixel apart even where the rounded ones still
agreed.

The old check could not have caught any of it. `networkMarkGeometry()` measured the **glyph** and
compared it against an arithmetic slot, `heading.x + heading.width - rowPaddingX - caption / 2`,
which is term for term what a right-anchored glyph's centre already is: an identity, and it passed
at all thirteen interface scales it was walked over. `tests/ui.sh` then pinned the same anchoring a
second time by grepping the source. Both are gone. `networkMarkGeometry()` returns three measured boxes through `ui/boot/shell.qml`'s `boxOf`, the
ink, the target and the real `dot`, in one coordinate system, and `tests/ui.sh case_netmark` asserts
their centres agree at Omarchy's seven text sizes, 9, 10, 11, 12, 14, 16 and 20 px, driven through a
fixture `[font] base-size`, plus both ends of the interface zoom.

**A printed edge is a rounded edge, and a printed centre is not.** `boxOf` rounds `x` and `width`,
and at text size 9 the target's real box was `[71.344, 95.344)`. Qt Quick's `contains` is
`x >= 0 && x < width`, so a click at the printed left edge, 71, lands 0.344 px outside and does
nothing, while 72 and 95, the first and last whole pixels inside the real box, both open the dialog.
An earlier run read exactly that miss as evidence the box was somewhere else and inferred
`[136, 160)` from the ink centre; the runtime rectangle was in fact exactly what the source implied.
`probe_network_mark_target` therefore stays a whole pixel clear of each printed edge in both
directions, which is true for any fractional part.

The **centre** is the one field that must not round, because the misalignment above is half a pixel
and 8 and 8.5 are the same integer. The first version of this check rounded all three fields and
compared the centres with `-eq`, so it passed the very anchor form the fix replaced: re-applying
`anchors.centerIn: addGlyph` to `addMark` puts the ink centre at `x + 3.5` and the target centre at
`x + 4`, which `Math.round` maps onto one number. `boxOf` therefore reports the centre as
`toFixed(3)` and `assert_network_mark_alignment` compares the two with `==` rather than `-eq`, the
only comparison in the suite that has to see a fraction. Every layout term here is an integer or a
half, so three decimals is four orders of magnitude of headroom, not a tolerance to tune. The click
probes read `x` and `width` and are unaffected.

## The preview strip's play/pause marks

Task 22's transport strip needed two more lucide marks `Icons.js` did not carry yet.
`lucide-static@1.38.0`'s `play.svg` (`https://unpkg.com/lucide-static@1.38.0/icons/play.svg`) is
a single path, `M5 5a2 2 0 0 1 3.008-1.728l11.997 6.998a2 2 0 0 1 .003 3.458l-12 7A2 2 0 0 1 5
19z`, copied across unchanged since it has no `<rect>` or `<circle>` to convert. `pause.svg` is
two rounded `<rect>`s (`x="14" y="3" width="5" height="18" rx="1"` and `x="5" y="3" width="5"
height="18" rx="1"`), run through the same rounded-rect-to-path formula the `archive` and `server`
marks above already use. `rsvg-convert` at 240x240 plus `magick compare -metric AE` against each
source SVG came back 0 differing pixels for both, the same exact-match result straight lines and
circular arcs give every time there is no curve to fit.

## URI normalization: one canonical form, so a trailing slash cannot fork a row in two

The dialog wrote whatever the user typed verbatim, and `gio mount -l` always reports a share URI
with its own trailing slash; nothing forced the two to agree, so `smb://h/data` (typed) and
`smb://h/data/` (gio's own report of the same share once mounted) compared unequal everywhere a
uri was used as a dedup key, and could show as two rows for one share. `ui/js/Mounts.js` gained
`normalize(uri)`: every trailing slash is stripped, except a bare server root (nothing left but
`scheme://host`), which keeps exactly one, the shape `gio` itself needs to parse it back. Applied
in two places, per the ruling ("apply it... on write and on compare"): `ui/NetworkDialog.qml`'s
`appendBookmark()` writes the normalized form rather than the raw typed string, and
`ui/NetworkMounts.qml`'s `rebuild()` dedups live mounts against bookmarks using normalized keys
rather than the raw `uri` fields, so a live mount (gio's trailing-slash form) and a bookmark (now
also normalized, but an old hand-edited line might not be) still collapse to one row. `parseMounts()`
and `nonFileBookmarks()` themselves are left returning whatever form their own source actually
carries; only the write path and the dedup comparison were ever the places two spellings needed to
agree. `tests/js/mounts.js` proves `normalize("smb://h/data") === normalize("smb://h/data/")` and
that a bare root normalizes to its one-trailing-slash form regardless of how it was typed.

## The rail menu, tested with a stubbed gio and a stubbed lsblk

`tests/ui.sh case_unmount` and `case_eject` drive the rail menu through the real window.
`ui/Ipc.qml`'s `railRowCentre(i)` is the same `itemRect`-based reader `rowCentre` uses for list
rows, through `ui/Sidebar.qml`'s `railItemFor(index)` (the rail has no `ListView` and every
Repeater keeps every row instantiated, so this just indexes into whichever group carries it).

`case_unmount` stubs `gio mount -l` to report one fake share as mounted and `gio mount -u` to log
its own call, and proves that a right click opens `Unmount|Rename|Remove` drawing `eject|rename|minus`
without unmounting anything, that Escape closes it with nothing run, that choosing the first row
unmounts and messages "Unmounted \<label\>.", that a favourite opens no menu at all, and that the
list still takes keys afterwards, which is the focus regression the second-instance bisection found.

## PR #21: rename and remove a saved place, and one rail row per share

`@TomFaulkner`'s branch asked for editing and removing network places and for a share to stop
appearing twice when its port is spelled two ways. It is reimplemented here rather than merged,
because the same branch carries a separate connection layer, and because its own `stripDefaultPort`
scanned for the last `@` in the whole URI: `sftp://u@h:22/inbox@2026` made `2026` the host, kept the
`:22`, and produced the exact second rail row the function existed to remove.

**The port.** `ui/js/Protocols.js stripDefaultPort(uri)` finds the authority first, between `://` and
the next `/`, so a `:` or an `@` in the path is never read as a port or a host, and a bracketed IPv6
literal cannot match because it ends in `]`. `defaultPortFor()` reads `SCHEME_PORTS`, one row per
scheme, because the port gio omits belongs to the scheme and not to the protocol the form picked:
one number for `dav` and `davs` both stripped a real `:443` off a `dav://` URI and left a real `:80`
on it, the exact duplicate rail row `stripDefaultPort()` exists to remove. Every row is measured
against gvfs 1.60.2 and glib2 2.88.3 on this box by round-tripping each spelling through `Gio.File`,
the uri mapper `gio mount -l` prints a mount through: it drops smb 445, sftp 22, ftp 21, ftps 21,
dav 80 and davs 443, and keeps every other port it is given, so `ftps` is 21 here and not IANA's
990, and a `dav://host:443` keeps its 443. It canonicalises no `nfs` port at all, which is why 2049
is still in the table for the other half of the job: it is the port an nfs client uses when the line
omits one, so the two spellings of one export still make one row.
`Mounts.normalize()` runs it, so the dedup key, `ui/NetworkDialog.qml`'s
stored bookmark line and `Places.relabel`'s matching all agree with what `gio mount -l` reports.

**And the form prefills out of that same table**, which is the half advloop round 2 found still
open. `SCHEME_PORTS` said `dav` was 80 while `Protocols.defaultPort()` read a second table keyed by
protocol and prefilled 443 for both WebDAV spellings, so unticking the TLS box built
`dav://host:443/path`: a port the scheme does not use, offered by the dialog, on the one code path
that exists to keep the dialog and the dedup agreeing. `defaultPort(protocol, tls)` now returns
`defaultPortFor(scheme(protocol, tls))` and the protocol-keyed `PORTS` table is gone, so there is
one table again. `ui/NetworkForm.qml` re-prefills on `onTlsChanged` as well as on `pick()`, because
the box picks half the scheme and the chip picks the other half; without it the number the chip left
behind survives the tick. `tests/ui.sh case_network` drives the tick and reads the port back.

**And that prefill has to run before the port, not after**, which the 0.1.4 composition found: the
base reopens the form on a saved URI, and `NetworkForm.load()` set the port and then the box, so
`onTlsChanged` overwrote a real `:443` on a `dav://` place with the scheme default. `load()` assigns
`root.tls` before the port now, so the tick's prefill is the fallback and the saved number wins.
`tests/ui.sh case_networkauth` reparses both spellings and prints `dav-default=80 dav-explicit=443`.

**The two rows.** `ui/js/Mounts.js rowMenu(entry)` is what the rail's right click opens: the release
row, then `Rename` and `Remove` for any network share, mounted or not. It is deliberately not
`railMenu()`, which stays the release verdict alone, because `ui/js/Eject.js` reads `railMenu()[0]`
and Ctrl+E must keep refusing a row with nothing mounted instead of starting an editor on it.
`Mounts.release()` dispatches all four actions and takes the rail itself, so `Rename` reaches
`Sidebar.startRename()` (the same editor `r` already opened) and `Remove` reaches
`NetworkMounts.forget()`, which hands `ui/NetworkPlaces.qml` the uri; it drops the line through
`Mounts.removeBookmark()` and the blocking write `rename()` already uses. A share that is mounted right now stays on the rail as the live mount
it is until something unmounts it, which is why `Unmount` is still offered beside `Remove`.

**The label on a live row is the bookmark's own.** `ui/js/Mounts.js railLabel(mount, marks)` answers
the label of the first bookmark whose normalized uri matches the mount, matched the way `rebuild()`
dedups, and gio's own name only when nothing has saved that share. Without it a rename typed on a
mounted share was written to the file and then overwritten on the rail by the next five second poll.

**`Remove` says which of the three states the press landed in**, because the row is offered on every
share whether or not a bookmark exists for it. `ui/NetworkPlaces.qml forget(uri)` decides from
`bookmarksText`, the same text the rail was built from, and the body it writes is derived from that
same text, so no write this rail makes can be older than the rail. No line for that uri and nothing
is written at all: the bar says `<name> is not a saved place, and stays on the rail until it is
unmounted.`, and only a mounted row reaches that arm, because an unmounted row is on the rail
precisely because that text carries its line. A line that is there is dropped, and the bar reads
`<name> is forgotten, and stays on the rail until it is unmounted.` over a live mount and
`<name> is forgotten.` otherwise.

`tests/ui.sh case_unmount` drives all three across four presses: a live mount this home never saved,
a saved live mount, a saved place nothing mounts, and a second press on the row the first one left
behind, which also asserts the file's own mtime did not move. `case_network` drives the sequence that
used to be refused forever: Add through the dialog, then Remove in the same session.
`ui/NetworkDialog.qml` appends through a `FileView` of its own and nothing reloads the one this
Service writes with, so a body read back from it was the pre-Add snapshot, `next === body` was true
and the removal was refused on every retry until a restart. Deriving the body from `bookmarksText`,
which `ui/Sidebar.qml`'s own `FileView` reloads on that dialog's own `saved()`, is what closed it for `forget()`;
`rename()` took its body from the same place for the same reason until it had to answer a failed
read as well, and reads the file itself now (see "A failed FileView read" above).

**Every edit reads the file, and no edit reads a copy of it that has aged.** Two more instances of
that one defect were measured on this box in the fix round, both of them the mirror of the first,
and both are why `case_network` now runs an Add after its Remove and a rename after both.

- **Add after Remove put the removed place back.** `ui/NetworkDialog.qml appendBookmark()` read
  `bookmarksWrite.text()` from a `FileView` that is not watched and had last read before the rail
  removed a line, so its "append" wrote the whole stale body plus the new line. Driven: Add
  `198.51.100.1`, Remove it, Add two more, and the rail came back with all three. It re-reads,
  blocking, before it composes the body.
- **Two rail edits in one turn put the first one's line back.** `ui/NetworkPlaces.qml` derives
  `forget()`'s body from `bookmarksText`, which is only newer than the last write if the reload
  that write caused has landed, and `ui/Sidebar.qml reloadBookmarks()` did not wait for it.
  Measured through the real `NetworkMounts.forget()` chain with the wiring under test as the only
  variable: over an asynchronous reload two `forget()` calls in one turn left `smb://nas/one One`
  in the file, over a blocking one they left it empty. `reloadBookmarks()` blocks now, and
  `ui/NetworkPlaces.qml`'s own header says which question that answers, because "no removal can be
  older than the rail" was never an answer about this one.

Not reimplemented, and both are omissions of PR #21 rather than of this rail: the branch's
Add-dialog reuse, which reopens the form prefilled to edit a place's URI (that needs a
`ui/WindowBody.qml` connection and an `ui/Ipc.qml` reader, and the pinned-places store itself is being
replaced, so `Rename` is the edit this rail offers today), and its per-host SFTP collapse.
`gvfsd-sftp` mounts one connection per host, so `gio` lists `sftp://user@host/` while the bookmark
is `sftp://user@host/home/tom`; those normalize to different keys and `rebuild()` keeps both rows.
`stripDefaultPort` cannot collapse them, because the difference is the path and not the port, so the
fix is a containment rule that changes the dedup contract for every scheme and needs a live gvfsd
sftp mount to verify.

`case_eject` stubs `lsblk --json` as well, so a removable volume exists at zero privilege with no
real device anywhere near it. Its negative control is the whole point: the `gio` stub always exits
0, and while the stubbed listing still shows the volume mounted the status bar must refuse rather
than say "safe to unplug", because the verdict is read off the listing and never off the exit code
(`ui/js/Eject.js`). Only when the stub actually drops the mountpoint does the safe sentence appear.
It also asserts the eject went through `gio mount -e <mount point>` and never `mount -d`, which
glib dispatches before it reads `--eject`, and that no `-f` ever reached gio.

A status bar transient clears after 4000 ms and an eject verdict lands on the rail's own 5000 ms
poll, so both cases catch a sentence with `wait_message` as it lands rather than sleeping past it.

## Places.relabel: normalized matching, every duplicate rewritten, control characters stripped

Task 19's network rename writes through `ui/js/Places.js`'s `relabel(body, path, name)`, the one
function in this tree that edits the GTK bookmarks file's own bytes. Matching is normalized the
same way `ui/js/Mounts.js`'s `normalize()` already dedups the rail, so a live `gio`-reported uri
(trailing slash) still finds a bookmark line written without one (`ui/NetworkDialog.qml`'s own
`appendBookmark()` strips it). Fix round 1 found two gaps: the function used to stop at the first
matching line, so a hand-edited file carrying two bookmark lines for the same normalized uri
(never produced by Flea's own writers, but not excluded either) left the second stale after a
rename; `relabel` now rewrites every matching line in one pass and appends only when none match at
all. Second, `name` reached the join with no defence against an embedded `\n` or `\r`; today's
`qs.Ui` `TextField` cannot produce one, but the function is a trust boundary in its own right and
must not depend on its one caller staying that way, so `name` is stripped of both before it is
trimmed. `tests/js/places.js` proves both: a two-line-duplicate fixture ends with both lines
rewritten and every other line byte-identical, and a name carrying an embedded newline still
produces a file with the same line count it started with, the newline gone rather than splitting
one bookmark into two.

Round 2 of advloop closed a third gap, the asymmetry from the other side: `relabel` read each line
raw while `Mounts.removeBookmark()` reads it trimmed, so an indented bookmark line was one `Remove`
could drop and `Rename` could only ever duplicate, appending a second line for a uri the file
already carried. `relabel` trims first now, the same way, and the line it rewrites loses its
indentation along with its old label.

## Flea ends when its last window closes, and a wedged listing no longer freezes the rail

Three fixes on 2026-09-02, one on the way out and two on the rail. None of them had a line here.

**The exit, `5fc2668`, `ui/WindowBody.qml`.** A Quickshell shell outlives its windows by design, and
0.3.1 exposes no exit API: `Qt.quit()` and `Qt.exit()` are no-ops, which the engine says out loud
as "no receivers connected", so signalling its own pid is the only lever left. The window carries
`Connections { target: Quickshell; function onLastWindowClosed() { ... } }` and the body is
`Quickshell.execDetached(["kill", String(Quickshell.processId)])`. Closing the window is what a
user does to quit, so without it the process stayed resident with nothing on screen.

**The NETWORK rail, `8cf5418`, now `ui/MountListing.qml`.** `gio mount -l` against a share whose
server has stopped answering never returns, and nothing bounded it, so `pollMounts` refused every
later poll and no new mount appeared until the app was restarted. A `timeoutMs` of 10000 now
ends it. `_timedOut` gates both the collector's `onStreamFinished` and `onExited`, because a
listing ended that way collected nothing and reading that as "no shares" would empty the rail and
take Unmount with it exactly when a server is misbehaving; it is cleared when the next listing
starts and never in `onExited`, so it still reads true while the ended listing's stream drains. A
re-read asked for mid-listing sets `_pollAgain` and runs when that listing ends, instead of being
dropped and leaving a just-mounted share to wait out the five second poll. All of it moved out of
`ui/NetworkMounts.qml` behaviour-for-behaviour when that file had to make room for the 0.1.4
composition; two names are shorter in a file that owns nothing else, `listTimeoutMs` is `timeoutMs`
and `_listTimedOut` is `_timedOut`, so a grep for the old names finds `ui/DeviceMounts.qml` alone.

## A single-flight guard needs a deadline, and a refusal the user can see

`ui/NetworkMounts.qml openShare()` is single flight over its children and only one of them was
bounded. `mountProcess` had a 15 s `Timer`; `infoProcess` had nothing, and issue #36's fix made
`mountProcess.onExited` run `gio info` on **every** exit, the dead-server path included, which is
exactly where `gio info` never returns. So one hung info left `infoProcess.running` true and the
guard's bare `return` refused every later share for the life of the window, in silence.

Both halves are fixed. The `mountTimeout` `Timer` is restarted by `runInfo()`, so each leg of an
open carries the same 15 s bound; whichever leg is still running when it fires is the one it ends,
`_infoTimedOut` keeps that leg's own `onExited` from reporting a second, contradictory failure, and
the bar gets the same "did not respond" sentence a hung mount already produced. The guard itself
now says so too: "Another network location is still opening; give it a moment." `tests/ui.sh`
`case_hangshare` drives all three against a `gio` stub that hangs `info` on one share and answers
for the other, and it went red on the guard's own silence before the fix.

**There are three legs, not two**, which advloop round 2 caught against the very commit subject that
claimed otherwise. A bare server root ends in `listShares()`, and `gio list` on a server gvfs cannot
reach hangs exactly the way `gio info` does: it had no `mountTimeout.restart()` and nothing else in
the chain was left to end it, so the share browser waited for a listing that never came, forever and
in silence. `listShares()` restarts the same timer, `mountTimeout` gains a third branch and
`_listSharesTimedOut` its own consume-once flag, and `openShare()`'s guard now counts
`listSharesProcess.running` too, because otherwise a new open started over a hung listing would
restart the timer onto itself and leave the listing unbounded again. `case_hangshare` drives it
against a stub whose bare root's `gio list` hangs; it went red on the deadline that never fired.

The rule this follows, and it holds for anything written after it: **a single-flight guard needs a
deadline on the thing it guards, and a refusal the user can see.** A guard that returns in silence
names nothing at all, which is the opposite of an error naming its failing component. Four more
guards in this tree are still unbounded, `ui/NetworkDialog.qml`'s `dropboxCheck`,
`ui/ShareLink.qml`'s `sharelink`, `ui/Taildrop.qml`'s `statusProcess` and `ui/Opener.qml`'s
`copier`. All four are pre-existing, none is a regression of this release, and they are a 0.1.5
ticket rather than a fifth front in this one.

**The DEVICES rail, `b28e992`, `ui/DeviceMounts.qml`.** `lsblk` on the same five second poll was
unbounded too, and one that stopped answering left `poll()` refusing every later listing for the
life of the process. It takes the same 10000 ms bound and the same `_listTimedOut` rule, so a
listing ended that way holds its rows rather than emptying the rail, which is what keeps Eject
reachable while a device is misbehaving. The `_streamPending` interlock is released in `onExited`
rather than in the timer, because a collector whose stream was cut off may never finish it and
`poll()` refuses on that flag alone.

## Closing the window quits the backend, and a copy in flight is cancelled

`ui/WindowBody.qml` answers `Quickshell.onLastWindowClosed` with `backend.quit()` and signals its own pid
only once `Backend.onQuitReady` reports the child gone. Before this it killed the pid immediately and
left the backend to notice EOF by itself.

**The old path was right here by a margin of milliseconds that nothing in this tree owned.** Measured
on this box over three closes at 5 percent of a 4 GiB copy, driven with Omarchy's own SUPER+W bind:
`qs` exited 64 to 82 ms after the key, and the backend exited 18 ms before it once and 1 ms after it
twice. Every run removed the partial, because Quickshell closes the child's stdin during teardown and
`drain()` cancels inside that window. Which of the two dies first is not stable between runs, and
`src/backend/copyfile.rs` creates the destination with `create_new(true)` under its FINAL name, so a
drain that lost the race would leave the file in the destination at partial size with nothing having
said so. Sending `quit` makes the drain happen while `qs` is fully alive instead of racing its
teardown. After the change, three closes at the same point put the backend at 66 to 222 ms and `qs`
at 106 to 261 ms, the backend consistently about 40 ms ahead of it; on an idle close with nothing to
drain the two land within 1 ms, which is this harness's own resolution and not an ordering claim.

**What a close does to a running transfer: it cancels it.** That is the transfer card's own Cancel
control reached by a different gesture, and it is the only answer that holds the invariant without
inventing a surface. Finishing the copy instead would run it for minutes inside a process with no
window, no progress and no way to stop it, which is the resident-with-nothing-on-screen state the
exit exists to prevent. A confirmation dialog would be the only one in the product: `Delete` trashes
with no prompt, as `tools/flea-live-ops` asserts, and a cancelled copy destroys nothing, so the
dialog would guard the least destructive action of the set. A cancelled move keeps its source too,
because `move_any` copies before it removes and the cancel path removes the partial destination.

**The two edges `Backend.quit()` answers.** A quit before `onStarted` would only join the pending
queue and never be written, so `queueing` short-circuits straight to `quitReady`; nothing can be in
flight that early anyway. And a child that never answers at all would leave a shell resident with no
window, the exact defect the exit fixes, so `quitDeadline` bounds the wait at 30 s, longer than the
backend's own 25 s `DRAIN_LIMIT`.

**Measuring a close needs the real bind, and the wrong one reports the window it never touched.**
`hyprctl dispatch closewindow address:0x...` is not valid on this box: Hyprland takes Lua here and
answers `')' expected near 'address'`, then names the shape it wanted, `hl.dsp.window.close()`. A
harness discarding that stderr reads a syntax error as a close and then reports whatever the
untouched window was still doing, which is how a copy still running at 30 percent was first written
down here as a surviving partial. SUPER+W is Omarchy's "Close window" bind, and only a real uinput
key press fires a compositor bind, so `omarchy-drive hotkey --global super w` is the gesture. It acts
on the ACTIVE window, so assert the active window is the one the run launched before sending it, and
never call `hl.dsp.window.close()` with no argument: it returns `ok` rather than printing a signature
and acts on whatever is active, which may be a window you did not open.
