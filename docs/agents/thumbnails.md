# MIME and thumbnail pipeline

## MIME aliases

`/usr/share/mime/aliases` is one pair per line, the alias first and its canonical name
second, separated by a single space. On this box it holds 357 lines with no comment line,
no blank line, no tab and no line carrying a third field, so `split_once(' ')` reads all of
it. `Aliases::from_str` still skips a blank line, a `#` line and a line with no space,
because the file is shipped by `shared-mime-info` and its shape is not Flea's to promise.

A thumbnailer may declare either side of a pair, and the two pairs that matter here fall on
opposite sides:

| Pair in `aliases` | Thumbnailer | Declares |
|---|---|---|
| `image/heic image/heif` | `glycin-heif.thumbnailer` | `image/heif`, the canonical name |
| `video/x-matroska video/matroska` | `ffmpegthumbnailer.thumbnailer` | `video/x-matroska`, the alias |

So neither "always canonicalise" nor "always alias" works: a rule fixed in either direction
misses one of the two container types. The rule is that **both** sides pass through
`Aliases::canonical` before they are compared, which maps each spelling onto the
equivalence class it names. The matcher owns that comparison; this module owns only the
table.

The table is many aliases to one canonical name, so it must never be inverted. `image/heif`
is the canonical name for three aliases here, `image/heic`, `image/heic-sequence` and
`image/heif-sequence`, and an inverted table would keep only whichever of the three came
last in the file. Reversing the insert is one of the two mutations this module's tests are
proved against.

`canonical` returns a borrow of its input when there is no alias, so a caller that
canonicalises every row pays no allocation for the common case. An unknown type and the
empty string both come back unchanged rather than erroring, and a missing file yields an
empty table rather than a panic, because a box without `shared-mime-info` should fall back
to icons rather than fail to list.

`Aliases::load` measured a p50 of 78 to 82 microseconds across three release runs of 50
iterations each, min 78 and max 195, against `mime::Db::load`'s 390 to 679.

## Thumbnail cache

The freedesktop thumbnail spec names every cache entry by the MD5 of the file's `file://`
URI: `~/.cache/thumbnails/large/<md5>.png`, with the same rule for `normal/` and for the
`fail/` markers every application on this box honours. There is no way to read or write the
shared cache without computing that digest, and reading it is the whole point, so
`backend/md5.rs` is a hand-written MD5.

It is hand written because the crate has zero Cargo dependencies and `std` ships no hash
that produces this digest. It is MD5 because the spec says MD5, not because MD5 was chosen:
the digest is a cache filename, never an authentication or integrity check, so its collision
weakness costs nothing here. A review finding that flags MD5 as a weak hash is answered with
that fact rather than with a different algorithm, which would simply miss every entry the
rest of the desktop wrote.

`hex` takes the URI bytes and returns the 32-character lowercase digest. Its tests are RFC
1321's own four vectors, the 55, 56 and 64 byte lengths that straddle the padding boundary,
and one real filename that exists in this box's cache,
`4b971187c53a6a6ff1925d1147d8dacf.png`, which is what proves the implementation
interoperates rather than merely being self-consistent. The two mutations it is proved
against are a zeroed padding byte and a big-endian length append; the second leaves the
empty-string vector green, because a zero length has the same eight bytes in either order.

`backend/thumbcache.rs` reads that cache. The root is `$XDG_CACHE_HOME/thumbnails`, or
`$HOME/.cache/thumbnails` when the variable is unset or empty, which is what runs over a
non-interactive ssh here. Under it, `large/<md5>.png` holds the 256 px thumbnails and
`fail/<application>/<md5>.png` holds the markers that say a file could not be thumbnailed.
`fail/` is namespaced by application because one program failing on a file says nothing
about another; Flea's namespace is `flea`, and the only namespace this box already carries
is `gnome-thumbnail-factory`. `Cache::new` computes that root, and `Cache::at` takes one,
so a test writes its markers into a temporary directory and never into the shared cache.

`lookup` checks `fail` before `large`, deliberately. A file that failed to thumbnail may
still have an old thumbnail sitting in `large` from before it was edited, and checking
`large` first would hand that stale image back and then retry the generation that already
failed. Three permanent tests pin this, all through `Cache::at` on a temp root: one writes
both entries for a single URI and asserts `Hit::Failed`, one writes only a `large` entry
and looks it up under a different mtime for `Hit::Miss`, and one looks the same entry up
under its own mtime for `Hit::Ready` naming the file it found. The third is not redundant:
without it the second passes on an implementation that returns `Miss` for everything.

An entry is only a hit when its `Thumb::MTime` text equals the source file's mtime. That is
the spec's whole staleness rule: the thumbnail carries the modification time of the file it
was made from, so an edited file misses and gets regenerated rather than showing its old
picture. A missing, unparsable or different `Thumb::MTime` is a miss, never a hit.

The metadata lives in uncompressed PNG `tEXt` chunks, and only those are read. `zTXt` and
`iTXt` would need a DEFLATE decompressor, which this crate has no dependency for, and no
thumbnailer shipped on this box writes them; every one of the 94 entries here is `tEXt`
written by `GNOME::ThumbnailFactory`. The chunk walk steps length, type, payload and the
4-byte CRC, stops at `IDAT` or `IEND` because no text follows the pixels, and returns
`None` rather than panicking on any truncation.

**A published entry carries exactly one of each key this application owns.** `stamp` inserts
`Thumb::URI`, `Thumb::MTime` and `Software` straight after `IHDR`, so a first-match reader such as
`png_text` sees ours. That is not enough: `ffmpegthumbnailer` writes a `Thumb::URI` of its own, a
bare canonical path with no `file://` scheme, and it survives later in the same file, so a
last-match reader saw a URI that is not the cache key. We own the entry we publish and two of one
key in it is a defect whichever one a reader picks, so `write_stamped` strips any existing `tEXt`
chunk carrying one of those three keys before inserting its own. Keys the thumbnailer owns are
left exactly where it put them: `ffmpegthumbnailer`'s `Thumb::Mimetype`, `Thumb::Movie` and
`Thumb::Size` all survive untouched. The strip pass is a rewriter and not a validator, so bytes
that do not parse as a chunk are copied through rather than dropped.

**Two URIs are built from one file, and collapsing them breaks half the thumbnailers.** The
CACHE KEY is `uri_for(job.path)`, the URI of the path the user actually named, because that is
what every other application on the box keys on and what `Thumb::URI` stamped into the PNG has
to equal or nobody can read the entry back, this tree included. The CHILD-FACING URI is
`uri_for(abs)`, built inside `thumbargv::argv` from the canonical path, because that is the one
path `sandbox::wrap` binds into the namespace. `%i` and `%u` are two spellings of that one
input; the cache key is a different thing that happens to have the same type. Giving the child
the raw-path URI while binding the canonical path lost every `%u` thumbnailer under a symlink,
which on this box is 54 of the 172 types the loaded table serves, every still image through
glycin and everything evince handles, against video, audio, office and xournalpp on `%i`. It
failed silently for the glycin types, because `glycin-thumbnailer` prints
`Error opening file ...: No such file or directory` and **exits 0**, writing a zero-byte file,
so the job read as a success and only died later when `stamp` refused the empty PNG. `argv`
therefore builds the child URI itself and takes no URI argument at all, so the two cannot be
handed the same value by mistake.

`uri_for` builds the URI the digest is taken over, and its literal set is GLib's, not RFC
3986's unreserved set. This was measured on the box rather than read off the spec: a probe
of every printable ASCII byte through `GLib.filename_to_uri` leaves `!$&'()*+,-.:=@_~`
and the alphanumerics literal, along with the `/` that separates components and is
structure, and escapes space, `"`, `#`, `%`, `;`, `<`, `>`, `?`, `[`,
`\`, `]`, `^`, `` ` ``, `{`, `|`, `}`. Non-ASCII is escaped one UTF-8 byte at a time. The
narrower RFC set is not merely stricter, it is wrong: this box's cache holds
`67471ae1929105f9f387addc0af2eb20.png` for
`file:///home/gm/Downloads/CleanShot%202026-08-17%20at%2018.25.25@2x.png`, whose `@`
GNOME left literal, and percent-encoding it yields a different digest and a permanent
miss. `a_uri_matches_the_one_gnome_wrote_for_a_real_entry` pins that entry, and the same
rule is what keeps the very common `file (1).jpg` shape addressable.

A warm hit on this box costs single-digit microseconds in a release build, roughly 9 for
the median across five runs, against roughly 24 in a debug build, for one failed open on
the `fail` path plus a 9912-byte read and the chunk walk. The maximum in a 50-iteration
batch runs 4 to 5 times the median on scheduler noise, so treat this as a magnitude and
remeasure rather than quoting a constant.

### The writer, `backend/thumbwrite.rs`

The writer lives next to this reader on purpose: the two agreeing is the only property either
of them has, so a change to one that is not made to the other is invisible until the desktop
stops matching Flea's entries. `png_text` above reads a `tEXt` chunk; `thumbwrite.rs` writes
one, and `a_stamped_png_reads_back_through_the_cache_parser` is the test that pins them
together against a real file on disk.

It owns the whole of publishing one entry safely: `exclusive_temp` opens
`.flea-<pid>-<16 hex>.png` with `create_new` at 0600, `stamp` reads back the bare PNG a
thumbnailer wrote and inserts three `tEXt` chunks directly after IHDR, and `write_marker`
puts the same three chunks in a 67-byte 1x1 greyscale PNG for the `fail/` namespace. The keys
are `Thumb::URI`, `Thumb::MTime` and `Software`.

**The CRC-32 is in-tree because the cache is shared.** A `tEXt` chunk needs a CRC that `std`
does not have, and the alternative, skipping the chunks and keeping the mtime in a Flea-owned
sidecar, was rejected: `lookup` reads `Thumb::MTime` out of the PNG itself, so a cache Flea
writes but cannot re-read is worthless, and a `fail/` entry no other application honours
defeats the only reason for using the shared cache. It is twenty lines, its table is built
once in a `OnceLock` because it runs three times per stamped file, and
`the_crc_matches_the_standard_vector` pins it to `crc32("123456789") == 0xCBF43926`.

**`ONE_PIXEL` was generated and CRC checked on this box, not transcribed.** 67 bytes, three
chunks, `PNG 1x1 8-bit Grayscale`. An earlier hand-transcribed version was 66 bytes with a
wrong IDAT CRC that ImageMagick silently tolerated, so do not tidy that array. Both it and a
real generated entry were walked chunk by chunk against python's `binascii.crc32`; `xxd` is
not installed here, so use `python3` or `od`.

## Thumbnailer specs

`backend/thumbspec.rs` reads the freedesktop `.thumbnailer` files, which say which program
turns a file of a given MIME type into a PNG. The search path is `$XDG_DATA_HOME` then every
entry of `$XDG_DATA_DIRS`, each with `thumbnailers/` appended. Over a non-interactive ssh on
this box both variables are empty, so the defaults apply: `~/.local/share/thumbnailers`,
which does not exist here, then `/usr/local/share/thumbnailers`, then
`/usr/share/thumbnailers`, which holds all nine shipped files.

Files are parsed in search-path order, and within one directory in sorted path order, so a
duplicate declaration always resolves the same way; see "Deliberate corners".

**Only the `[Thumbnailer Entry]` group is read.** The field scan used to have no group awareness
at all, so an `Exec=` under any other heading was honoured and the last one in the file won. That
is a key naming a program to run, read out of a file in a user-writable directory, which is the
one place in this subsystem where being quiet is not an option. Keys before the first group and
keys in any other group are now skipped, and a file that never opens the group declares nothing.

The first directory on that path is inside the user's home and is writable without root, so
a `.thumbnailer` file is untrusted input naming a program to run. Two rules follow. First,
the program is validated before it can ever be run: `is_runnable` refuses anything that is
not a regular file with an execute bit, resolving a bare name through `PATH` and an absolute
name directly. Second, the argv `argv` returns is exec'd directly and never through a shell,
so a file named `a; rm -f canary.jpg` reaches the child as one argument and its semicolon
means nothing. Both were proved on the box: the same string through `sh -c` deletes the
canary and through a direct exec does not.

`TryExec` is optional, and **both it and the `Exec` program are validated**, not one or the
other. `com.github.xournalpp.xournalpp.thumbnailer` ships without a `TryExec`, so the first
token of `Exec` has to be checked anyway; checking only `TryExec` when it was present meant a
file could name `TryExec=/bin/true` and any `Exec` at all and still report `t:true`, which put a
row on the wire that no thumbnailer can serve. All nine shipped files
resolve here, and five of them name their program by bare name rather than by absolute path
(`xournalpp-thumbnailer`, `evince-thumbnailer`, `ffmpegthumbnailer` twice,
`gsf-office-thumbnailer`); only the four `glycin` files give `/usr/bin/glycin-thumbnailer`.
A bare name is why `is_runnable` searches `PATH`, and why anything that later runs these
programs with a scrubbed environment has to supply one.

`argv`, in `backend/thumbargv.rs`, substitutes four placeholders: `%i` the input path, `%u` its
`file://` URI, `%o` the output path and `%s` the pixel size. The input is put through `canonicalize` first, so a
relative path or one carrying `..` reaches the child absolute and cannot be read as a flag.
It returns `Option<(PathBuf, Vec<String>)>` and answers `None` when that call fails, which is
the file being deleted between the listing and the thumbnail, a permission denied on an
intervening directory, or a symlink loop. Refusing is the whole point: passing the raw path
through on failure would hand the child a non-absolute string in exactly the case the guarantee
exists for. A caller turns `None` into a failed thumbnail, never into a run.

**One call produces the bind, `%i` and `%u`, and that is the whole point of the signature.** The
sandbox binds one input read-only by the path its caller gives it, and the child opens whatever
`%i` or `%u` names, so all three have to be the same path; see "Thumbnail cache" for why the
cache key deliberately is not. This has been got wrong twice, in opposite directions, and both
were silent.

First the bind and `%i` diverged: `run_one` passed the raw `job.path` to `sandbox::wrap` while
`argv` canonicalised it for `%i`, so a file reached through a symlink or a symlinked parent was
bound under one name and opened under another. Inside the shipped wrapper that is
`ffmpegthumbnailer -i .../real/clip.mp4` against a bind of `.../link/clip.mp4`, which exits 255
with `Could not open input file`, and it wrote a permanent `fail/` marker each time.

Fixing only that inverted the defect onto the larger half. `%u` was still built by the caller
from the raw path while the bind had become canonical, so **54 of the 172 types the loaded table
serves** stopped thumbnailing under a symlink, while the 118 `%i` types, video and audio through
`ffmpegthumbnailer`, office through `gsf-office-thumbnailer` and three note formats through
`xournalpp-thumbnailer`, started working.

**Count the table, not the declaration lines.** The five `%u` files carry 57 `MimeType=` entries
between them, which is the number a `grep` of the field gives and the number this paragraph
wrongly quoted twice. The table holds 54, because `image/tiff` is declared by both
`glycin-image-rs` and `evince` and because two of evince's comic-book pairs canonicalise
together, `application/x-cbz` onto `application/vnd.comicbook+zip` and `application/x-cbr` onto
`application/vnd.comicbook-rar`. **57 is the raw declaration count and 54 is what the table
serves**, and every claim below is about the table. Re-derive it by loading `Thumbnailers::load`
and counting `by_mime` by `exec[0]` rather than by counting declarations; the fix report carries
the command.

The 54 split **22 glycin and 32 evince**, and the two halves failed differently. The 22 glycin
types failed silently: `glycin-thumbnailer --input file://<raw>` inside the real sandbox prints
`Error opening file ...: No such file or directory` and **exits 0** with a zero-byte output, so
the child read as a success and the job only died later when `stamp` refused the empty PNG. The
32 evince types failed permanently: `evince-thumbnailer` takes the ordinary non-zero exit,
measured at **254** on the same shape, and each one wrote a `fail/` marker, the same damage the
first direction did to video. So the regression lost 22 types silently and 32 permanently, and
either way the row never got a thumbnail and burned a full sandbox spawn on every viewport pass.
The zero-byte case is now recorded as a failure in its own right; see "Thumbnail pool".

`argv` therefore takes NO URI argument. It canonicalises once and derives the returned path,
`%i` and `%u` from that one value, which makes the divergence unrepresentable rather than
merely fixed. `tests/thumbs.sh` now carries four symlink checks, a video and an image through a
symlinked parent directory and a video and an image through a symlink to the file itself,
because the single video check it had before is exactly why the second defect shipped.

Matching is alias-aware in both directions: the declared type and the queried type both pass
through `Aliases::canonical` before they are compared, because the two pairs that matter fall
on opposite sides of the declarations, see "MIME aliases".

## Thumbnail sandbox

`backend/sandbox.rs` builds the argv that confines a thumbnailer child. Untrusted bytes
reach media decoders there, which is the richest CVE seam in this subsystem, so the child
gets no network, no writable path outside its output directory, and a bounded amount of CPU
and address space. The module only builds the argv; nothing in it runs a process, and the
argv is exec'd directly and never through a shell.

**The sandbox is mandatory, and its absence fails the job closed.** `sandbox::available()` looks
for `bwrap` and `prlimit` on `PATH`, and when either is missing `run_one` returns `Outcome::Failed`
before spawning anything: the row answers with an empty `file` and nothing is written to the shared
cache. It used to run the UNWRAPPED argv instead, with no log line, no `fail` marker and no wire
signal, which was reproduced by pointing `PATH` at an empty directory and watching glycin produce a
real 60 kB thumbnail from an untrusted file with no namespace, no network isolation, no rlimits and
full access to `$HOME`. The composed case is the point: with the sandbox up, a hostile
`~/.local/share/thumbnailers/x.thumbnailer` is contained, and with `bwrap` absent that same file was
unconfined code execution as the user. One missing package must not turn the first into the second.
**No `fail/` marker is written for this**, on the same reasoning as a vanished input under
"Thumbnail pool": a missing package is not a broken file, and a marker keyed by URI plus mtime would
stop every application on the box from ever thumbnailing that file again. The backend also checks
once at startup and prints one line on stderr, so the cause is stated rather than silent; it is not
fatal, because listing directories does not need the sandbox. `tests/thumbs.sh` runs the real binary
with `PATH` pointed at an empty directory and asserts the empty `file`, no cache entry and no marker.

The shape is `prlimit --cpu=30 --as=2147483648 bwrap <flags> <inner>`. **`prlimit` is the
outermost program because `bwrap` has no rlimit option**, verified against `bwrap --help`
on bubblewrap 0.11.2 here. Setting the limits from Rust would need raw `setrlimit`, which
`std` does not expose and which the zero-dependency rule forbids reaching for through
`libc`, so stock `/usr/bin/prlimit` from util-linux 2.42.2 carries them. `prlimit` is
outermost because it keeps the argv one flat exec and covers `bwrap`'s own setup as well
as the child, not because the limits would otherwise miss the decoder: rlimits survive
fork and exec, so the reverse nesting was measured to kill the same spin and to report
the same `/proc/self/limits`.

The two numbers: `--cpu=30` seconds, because a 1080p decode is well under a second of CPU
here and 30 s is a runaway rather than a slow file; `--as=2147483648`, two GiB, because
`--as` bounds address space and not resident memory, and issue #17's own trace is a
thumbnailer that could not `mmap` a thread stack. The original one GiB was set from
`ffmpegthumbnailer`'s tens of megabytes on the media fixture, which measured the wrong
thing: issue #17 reported `glycin-thumbnailer` exhausting one GiB on a large ICC-tagged
JPEG and aborting. What inside `glycin` reserves that much is not measured here and is not
claimed, but it is not the profile: the same 6000x3375 pixels generated with `-strip` abort at
exactly the same cap as the profiled ones, so PR #39's "the same image without ICC stays below
it" does not hold on this box. The amount is measured. Driven through the production argv on
`tests/thumbs.sh`'s own 6000x3375 ICC fixture, `glycin` 2.1.5-2 on this box aborts with
status 134 at `--as=536870912` and writes a 601-byte PNG at `--as=671088640`, so it wants
between 512 and 640 MiB for 81 MB of RGBA pixels. **This box therefore does not reproduce
the reporter's one-GiB abort**: the same fixture and the same argv pass at
`--as=1073741824` here (status 0, a 601-byte PNG), so their `glycin` wanted more address
space than ours does, and the headroom is bought on their number and not on this one. **Two
is the smallest value the ticket records as working**, and it is chosen on that rather than
on a judgement: issue #17 says increasing `--as` to 2 GiB or omitting it succeeds without
error, so 2 GiB is the reporter's own known-good number and three times what this box's
`glycin` was measured to want. The same fixture and argv pass at `--as=2147483648` here
too, status 0 and the same 601-byte PNG. The reporter proposes 4 to 8 GiB, so two leaves no
margin over their range and a larger image on their box could reopen the issue; that is
accepted, because the rung here is the smallest thing that works and the number moves again
when somebody brings a measurement. It is still finite and still refuses a decompression
bomb.

The flags, and why each is there:

- `--unshare-all` drops every namespace, which is what removes the network.
- `--die-with-parent` means a wedged decoder cannot outlive the backend.
- `--new-session` detaches the controlling terminal so the child cannot inject input with
  `TIOCSTI`, and it puts bwrap's sandboxed side in a session, and so a process group, of its
  own. That is what bounds `src/backend/mediaprobe.rs`'s watchdog: measured on the box, the
  launcher's group holds exactly one process, the `prlimit` that exec'd `bwrap`, while the
  inner `bwrap` and the decoder share a group of their own, so `kill(-pid)` reaches only the
  launcher and what ends the decoder is `--die-with-parent` plus the PID namespace dying with
  it. Both were gone two seconds after the group kill.
- `--clearenv` empties the environment, so no `LD_PRELOAD`, no `XDG_*`, no session bus.
- `--ro-bind /usr /usr` and `--ro-bind /etc /etc` give the decoder its libraries and its
  loader configuration, read-only.
- `--symlink usr/lib /lib`, `/lib64`, `--symlink usr/bin /bin`, `/sbin` reproduce this
  box's merged-`/usr` layout. `ls -ld /lib /lib64 /bin /sbin` shows all four are symlinks
  into `usr`, so binding `/usr` plus these four lines is the whole filesystem the child
  needs.
- `--proc /proc` and `--dev /dev` are the minimal kernel interfaces a decoder expects.
- `--tmpfs /tmp` gives it scratch space that is discarded with the namespace.
- `--ro-bind <input> <input>` is the one file it may read.
- `--bind <out> <out>` is the one path it may write, which production makes the temp file itself.

**A bare program name resolves without a `PATH`.** Five of the nine shipped `.thumbnailer`
files name their program by bare name, see "Thumbnailer specs", and `--clearenv` means the
child has no inherited `PATH` at all: the historical `env` probe inside the sandbox printed only
`PWD=/`; the current wrapper also explicitly sets `LC_ALL=C.UTF-8` and `MALLOC_ARENA_MAX=2`, so a
present-day probe prints those two alongside `PWD=/`. `bwrap` execs
through `execvp`, whose glibc fallback when `PATH` is unset is `confstr(_CS_PATH)`, measured
here as `/bin:/usr/bin`. All four installed bare-name thumbnailers live in `/usr/bin`, so
they resolve, and a bare-name `ffmpegthumbnailer` under the shipped flags produces a real
PNG from the video fixture. **No `--setenv PATH` is needed and none is set.** The limit
worth knowing is that `/usr/local/bin` is not on that fallback path, so a thumbnailer
installed there would fail to resolve by bare name; nothing relevant is installed there
today.

**Measured overhead, nine interleaved pairs with the arm order alternating.** Against a
trivial `/usr/bin/true` child, which isolates the wrapper from the decode, the full
`prlimit` plus `bwrap` wrapper costs in the low single-digit milliseconds: the nine deltas
ran 3.3 to 4.1 ms with a median near 3.7 ms, and `prlimit`'s own share of that was 0.2 to
0.9 ms, median near 0.4 ms. That leaves `bwrap` at roughly 3 ms, consistent with the 3.2 ms
recorded for `bwrap` alone, so adding `prlimit` costs well under a millisecond. Against a
real `glycin-thumbnailer` run the same nine pairs gave 1.2 to 5.8 ms, median near 2.5 ms,
but the decode itself is about 45 ms and drifts by as much as the effect, so the isolated
number is the one to quote. Either way the wrapper is under a tenth of one thumbnail's
cost. Do not treat any of these as a citable constant; two batches of the same harness on
this box have disagreed by more than 2x. `systemd-run --user` was measured at 23.8 ms and
rejected on that number.

**Confinement results, all measured on the box.** It produces a real 256 px PNG through the
full argv; the canary file outside the output directory survives and a write to it fails
with `No such file or directory`; `/home` is not visible at all and the root holds only
`bin dev etc lib lib64 proc sbin tmp usr`; `getent hosts example.com` exits 2 with no
resolution; `ulimit -v` inside reads 2097152 KiB, so the address-space limit is applied;
and a spin under `--cpu=2` is killed rather than returning 0. **The `sh -c` in those probes
is a test OF the sandbox, not production code.** Production execs the argv directly, and
`grep -rn 'sh -c' src/` finds nothing.

**The writable path is whatever the caller binds, and production binds one file.** `wrap`'s
third argument is the single path mounted `--bind`, and `thumbs.rs` passes the pre-created
temp file rather than its parent directory, so that temp is the only path the child can
write. Binding a single pre-created file was measured to work for both `glycin-thumbnailer`
and `ffmpegthumbnailer`, both writing a valid PNG through a `--bind <out>/t.png <out>/t.png`,
and `glycin-thumbnailer` was re-checked against a 1x1 PNG when the pool started using it. A
caller may still pass a directory, which is the looser bind and what a thumbnailer that wrote
to a temporary name and renamed would need; only those two thumbnailers were probed.

**A video the worker takes is confined without this argv.** `sandbox::wrap_worker` runs
`flea --thumb-worker` under the same flags minus the two binds and minus `prlimit`, and each child
it forks sets the same two limits itself through an `extern "C"` `setrlimit` from the system libc
that `std` already links, so no crate is taken and the zero-dependency rule above holds.
"Thumbnail worker" has what stands in for the binds.

## Thumbnail worker

**42 of the 97 ms a video thumbnail cost was `ffmpegthumbnailer` linking itself**, about a hundred
shared libraries, once per file; the sandbox around it is about 5 ms. `flea --thumb-worker`
(`backend/thumbworker.rs`) links `libffmpegthumbnailer.so.4` once and forks one child per video,
and `backend/workerlink.rs` is the backend's side. It changes how a video is decoded and nothing
about what may be thumbnailed: the `.thumbnailer` files stay the only source of that.

**Which jobs it takes.** `workerlink::worker_shape` accepts exactly the program ffmpegthumbnailer
ships, `Exec=ffmpegthumbnailer -i %i -o %o -s %s -f`, bare or by path, with `-f` optional. Any
other program, any other flag, `%u` for `%i`, or a repeated flag keeps the job on the exec path
described under "Thumbnail pool", so the worker never guesses at an option it does not implement.

**The image is the program's own, pixel for pixel.** `-s N` is `video_thumbnailer_set_size(N, N)`
and `-f` is the struct's `overlay_film_strip`; measured on minipc with ffmpegthumbnailer 2.3.1,
`generate_thumbnail_to_buffer` so set wrote the CLI's exact bytes for all 43 videos on the media
fixture's first screen and for 360x640, 640x360, 200x200 and 1080x1920 test clips, each handed its
real path. `set_size(N, 0)` differs on every portrait clip, so it is not the CLI's `-s`. **Through
Flea the published entry differs in one optional key**: the program writes `Thumb::Mimetype` from
the input's extension, and the worker's `/proc/self/fd/3` has none, so the worker's entry omits it.
The pixels and every other key match, which `tests/thumbs.sh` asserts on the entries both paths
publish for the same file, and the key's presence is what tells that test which path made each
entry; the freedesktop spec makes the key optional and Flea's cache reads only `Thumb::URI` and
`Thumb::MTime`. **libav does not lean on the missing extension**: on 2026-09-21 the program run on
`/proc/self/fd/3` gave the same pixels as its run on the real path for all fifteen containers
probed, mp4, mkv, webm, avi, mov, ts, mpg, flv, 3gp, wmv, m4v, ogv, m2ts, raw h264 and vob.

**One worker for the pool, started lazily.** The first job that qualifies spawns it under the pool's
own bwrap flags from `sandbox::wrap_worker`: every namespace flag, `--clearenv`, read-only `/usr`
and `/etc`, and the flea executable itself bound read-only, and no input or output bind at all.
There is no `prlimit` around it, because the limits are per job and every child sets its own after
the fork. A cap on the worker would be inherited by every child anyway, and the 30 s `RLIMIT_CPU`
would also count the worker's own CPU for the whole session, which `RLIMIT_CPU` accumulates and
which never includes its reaped children: measured on minipc at 9 ticks for 60 videos, about 1.5 ms
a job, so such a cap would end the worker after roughly 20,000 videos. Pool threads meeting their
first video together start one worker between them, because it is spawned under the link's lock.
**It stays resident for the rest of the backend's life**, and that is its cost: about 20 MB of PSS
for the worker, 37.5 MB resident, and a third of a megabyte for its two `bwrap` processes, against
the backend's 2.5 MB, in one sample on minipc after one video. The libraries it keeps linked are
that number; nothing else in Flea maps them.

**One job sees one file, and can write nothing else or signal anyone.** The backend opens the
input read-only and the pre-created temp write-only and passes both, with a reply socket, over the
worker's stdin as `SCM_RIGHTS` (`backend/fdpass.rs`). The child the worker forks for it then:

- keeps `/dev/null` on 0 to 2, the input on 3 and the output on 4, and closes everything else, which
  is the request socket, every other job's reply socket and every sibling's pidfd;
- sets `RLIMIT_CPU` 30 s and `RLIMIT_AS` 2 GiB, the values `prlimit` applies on the exec path;
- sets `no_new_privs` and a Landlock ruleset handling every right that writes, creates, removes,
  renames or truncates, with no rule granting any, and from Landlock ABI 6 scoped for signals, so it
  cannot signal a sibling, the worker or anything else outside its own domain. Reading is not
  handled, so it still reads its libraries and its input;
- installs a seccomp filter that answers `EPERM` to every call changing a file's mode, owner, times
  or extended attributes, to every `ioctl` and to `io_uring_setup`, whose ring has xattr operations
  of its own, answers `EPERM` to every x32 call, whose number carries `__X32_SYSCALL_BIT` under the
  x86_64 arch, and kills a call from any arch but the one it was built for, x86_64 or aarch64 (any
  other target fails to compile until it has its own table). Landlock leaves all of those to the file's
  owner: measured on minipc, kernel 7.2 at Landlock ABI 10, a process under this ruleset alone
  reopened descriptor 3 for writing and got `EACCES`, then `fchmod`, `futimens` and `fsetxattr`
  through that same read-only descriptor all changed the operator's file, where the exec path's
  `--ro-bind` answers `EROFS`. The same filter refuses `fork`, `vfork` and a `clone` without
  `CLONE_THREAD`, so a job can start threads, which die with it, and never a process that would
  outlive the `SIGKILL` its deadline sends, where each exec-path job's own bwrap took every
  descendant down with it; `clone3` answers `ENOSYS`, because its flags sit behind a pointer the
  filter cannot read, and glibc then falls back to `clone`. The numbers are each arch's own from
  `asm/unistd_64.h`; aarch64 has no `chmod`, `chown`, `utime`, `fork` or `vfork` at all, only the
  `*at` forms and `clone`. On aarch64 only the two thumbworker tests below have measured it, under
  kernel 6.8 at Landlock ABI 4, so there without the signal scope (issue 187);
- hands libav `/proc/self/fd/3` and writes the encoded PNG to descriptor 4.

**The Landlock step is not optional, and here is why.** A read-only descriptor is not a read-only
file: measured inside this exact bwrap, a child holding one reopened `/proc/self/fd/3` for writing
and could have rewritten the operator's video, which the exec path's `--ro-bind` makes impossible.
With the ruleset the same reopen is `EACCES`, a direct open of the path is refused too, the read
reopen still works and the file is untouched. `thumbworker::tests::
a_confined_child_holds_only_its_job_and_can_write_or_signal_nothing` runs twice, once with its two
files on 3 and 4, where recvmsg lands a job in an idle worker, and once well above them, where it
lands one in a busy worker, plants a socket on descriptor 0, where the worker's request socket sits,
runs `confine()` itself in a copy of the test binary and reports through descriptor 4, the way a job
writes its PNG, that exactly descriptors 0 to 4 are open, 0 to 2 are `/dev/null`, 3 is the input,
both limits are set, neither the input nor its path opens for writing, the path cannot be truncated,
the input still reads, the parent can no longer be signalled, its mode and times can no longer be set, `fsetxattr`, `ioctl` and
a `fork`, which glibc makes through `clone`, answer `EPERM` and a thread still starts; the `_before`
facts are the negative controls, taken unconfined with a `fchmod` to the file's own mode, a
`futimens` that omits both times, a `truncate` to the file's own length and a fork whose child only
exits, so they change nothing. The
probe makes a few of the refused calls for real;
`thumbworker::tests::every_call_that_changes_a_file_or_starts_a_process_is_refused` covers all of
them without making any, by running the built filter the way the kernel does for each call named in
its own list, at the number `/usr/include/asm/unistd_64.h` gives, and checks every entry of the
table against that header by name, so an entry deleted from the table or typed with the wrong number
goes red; the thread bit is checked against `/usr/include/linux/sched.h` the same way, with the
flags glibc's `pthread_create`, `fork` and `posix_spawn` pass. **The signal scope is what lets the
children share one PID namespace**: every exec-path job had a namespace of its own, and without the
scope a decoder compromised by one video could kill a sibling mid-decode, or the worker. corner: a
kernel at Landlock ABI 3 to 5 still gets the worker, without that scope. A kernel without Landlock,
or with one before ABI 3, which cannot deny a truncation, gets no worker at all: the worker answers
`K` and the exec path takes every video. The
worker is also not dumpable, which children inherit, so no process of the same user can ptrace it or
read its descriptors.

**The worker's only final verdict is a thumbnail.** It reaps each child through a pidfd, kills one
still running at `JOB_TIMEOUT`, and writes one byte on that job's reply socket: `S` for exit 0, `F`
for a refusal, a signal or the deadline, and `N` for exit 2, a failure of this machine inside the
child such as a confinement step refused or a write that failed. `S` publishes the thumbnail. `F`
sends the job down the exec path, which judges the file exactly as it always has, so only the
thumbnailer program ever writes a `fail/` marker: the worker's child is more confined than the
program, with no writable `/tmp`, and a file only the worker failed must not be recorded broken on
its word. `N` retires the worker, as below. corner: a video that hangs the decoder costs two
deadlines, one in the worker and one on the exec path, and costs them once, because the exec path's
failure records the marker. `workerlink::tests::
only_a_thumbnail_is_final_and_a_machine_failure_retires_the_worker` answers one request each way
from a stand-in worker and pins that only `S` publishes, that `F` keeps the worker and that `N`
retires it, and `gone_because` is what names an `N` apart from a worker that stopped answering.
`thumbworker::tests::a_verdict_is_read_from_how_the_child_ended` forks a real child for each ending,
exit 0, 1 and 2, a signal, and exit 0 or a hang past the deadline, and pins the byte `finish`
answers. The child never holds its reply socket, so a reply that closes with no byte can only mean
the worker died.

**Every failure of the worker falls back, and none judges a file.** No worker, a library that will
not load, no Landlock that can deny a truncation, a request that cannot be sent, an `N`, a reply that closes with no byte, or
no word within `JOB_TIMEOUT` plus 5 s all retire the worker for the rest of the process and send
that job, and every later one, down the exec path. One stderr line names the cause, such as `flea:
the thumbnail worker did not start (libffmpegthumbnailer.so.4 did not load), so videos use the
thumbnailer program`, or no Landlock, no answer within 5 s, an exit before any answer or `bwrap` not
starting, and once it ran, `failed a job on this machine`, `stopped answering` or `stopped taking
requests`. The backend says it because the worker's stderr is `/dev/null`, like every child's, so
libav's logs never reach the operator's. Before this, a hard `RLIMIT_AS` below 2 GiB made every
child refuse its confinement and every video answer empty with nothing on stderr and no fallback;
reproduced on minipc under `prlimit --as=1900000000:1900000000`. Under that limit the exec path it
now falls back to fails too, because `prlimit` cannot raise a hard limit, and records a `fail/`
marker for the video exactly as it already did for every image; the stderr line is what says so.
corner: minipc's hard `RLIMIT_AS` is unlimited, in the Hyprland session as in a login shell, so that
limit exists only where someone sets it. An input that no longer opens, or is no longer a regular
file, is answered as `NotStarted` without touching the worker and records nothing, where the exec
path writes a `fail/` marker for a file it cannot read; `tests/thumbs.sh` asserts the missing
marker for an unreadable video, which is what pins that branch. The request policy already answers
a row that is not a regular file, so only a file swapped after that check reaches the other branch,
and `workerlink::tests::an_input_that_is_not_a_file_to_judge_never_reaches_the_worker` drives a
fifo and a vanished path through `generate` itself. `FLEA_THUMB_WORKER=off` starts with the worker retired:
`tests/thumbs-exec.sh` runs all of `tests/thumbs.sh` that way inside `tests/run-all.sh`, and it is
how an operator gets the exec path back.

**Measured before it was built**, outside Flea, from the research session's `prefork.c`: the first
43 videos of the media fixture took 828 ms at 4 at a time against 1489 through the sandboxed exec
path, and 2595 against 4387 one at a time.

## Thumbnail pool

`backend/thumbs.rs` is the only thing that generates a thumbnail, directly or through the
worker above, and it generates one only for a `Job` a caller submits. **Nothing in it enumerates
a directory**, at any
priority: the load-bearing rule that every per-file operation stays scoped to the viewport
is the reason the product beats the field, and a sweep here would forfeit it.

`Pool::new(workers, results, root, aliases, specs)` spawns `workers.max(1)` threads that pop from
one `Mutex<VecDeque<Job>>` under a `Condvar` and report every finished job down one `Sender<Done>`.
The worker count is the caller's, not a constant here: it is a scheduling policy that belongs
with the request policy in `run.rs`, and the only thing this module insists on is that zero
workers is not a pool. The MIME alias table, the thumbnailer specs and the `Cache` live in one
`Arc<Tables>` shared by every worker, so the caller's one parse and the one cache root reach four
threads as a single handle rather than as four copies. **No worker reads either file on any path
now**: both arrive as `Arc`s from the caller, `Cache::at` only stores the root, and even
`with_specs` builds its tables in the constructor.

**Both tables are the caller's, passed in as `Arc<Aliases>` and `Arc<Thumbnailers>`.** `run.rs`
has already parsed both to answer the `rows` line, and `Pool::new` used to parse them a second
time at startup, so a client that never asks for a thumbnail paid for two tables it could not
use. Sharing that one parse is worth **0.11 MiB of the backend child's PSS**, measured over 12
interleaved pairs on each of three trees with no run overlapping the other arm: 5075 to 4957 KiB
on the 100,000-file fixture, 1525 to 1409 KiB on the media fixture and 1453 to 1345 KiB on a
12-file directory, `Pss` read from `smaps_rollup` in KiB with THP disabled in the child as the
shipped launcher leaves it. `with_specs` still builds its own, because a test names thumbnailers
no shipped file declares.

**The cache root is a constructor argument, not `Cache::new()`.** Production passes
`thumbcache::default_root()`; every test in this module passes a per-pid directory under the
temp dir. The shared cache at `~/.cache/thumbnails` is the operator's, and a suite that
records a `fail/flea/<md5>.png` marker there on every run would poison it for every other
application on the box.

`submit`, `cancel` and `cancel_all` each return the queued `Job`s they dropped, taken under the
same lock that dropped them, so `run.rs` can unmap exactly those rows and answer them rather
than only counting them; see "Thumbnail requests".

`MAX_QUEUE` is 70, two viewports of about 35 rows, and `submit` drops from the FRONT when it
is full. The oldest job is the row furthest from the viewport after a scroll, so it is the one
whose answer nobody is waiting for. `cancel` and `cancel_all` only remove queued jobs; a job
already inside a child runs to its own end or to the timeout.

`JOB_TIMEOUT` is 20 seconds, and `backend/child.rs` enforces it. The child is waited on
exactly, not polled: `pidfd_open` gives a descriptor that becomes readable when the child exits,
and one `poll` on it with the remaining time as its timeout is BOTH the wait and the deadline, so
a child still alive at the deadline is killed and reaped and only that case records a marker in
`fail/`. `poll` returning `POLLIN` says only that the child exited, so the status itself still
comes from `wait`. The two symbols are `extern "C"` declarations in the idiom `src/thp.rs` already
uses, because `std` links the system libc and this project takes zero crates; glibc has shipped a
`pidfd_open` wrapper since 2.36, so no `syscall()` is needed. The descriptor is held in an
`OwnedFd`, which closes it on Drop, so the deadline path and both error paths release it without
anyone remembering to. `EINTR` is a retry and is the only reason the loop goes round twice, and
the retry recomputes the remaining time against the same deadline rather than restarting it, so a
stream of signals cannot hand a hung child an unbounded wait.

**There is deliberately no fallback to a sleep loop.** A `pidfd_open` that fails leaves a child
already running with no way to enforce a deadline, so it is killed and reaped and reported as
`Ran::NotStarted`. A second wait implementation, reachable only on fd exhaustion on a box whose
kernel always has `pidfd_open`, would be code nobody ever runs and therefore code nobody has
tested when it matters.

**A syscall failure is the machine's fault, so it never records a marker.** `Ran::NotStarted` is
the variant whose call-site behaviour is right for it: `run_one` discards the temp and writes
nothing to `fail/`. Reading the variant by its NAME rather than by what the call site does with it
argues the other way, since the child did start and did read the file, and that reading is wrong.
The distinction this enum draws is whether a thumbnailer's verdict on these bytes exists, and a
`pidfd_open`, a `poll` or a `wait` this process could not complete produces no verdict at all,
exactly like a fork that failed under memory pressure.

**Three of the eight ways a job can end record a marker, and the deadline is only one of them.**
That count is the `yes` column of the table below, counted off it rather than carried in from
anywhere else. `run_with_timeout` itself returns `Ran::Failed` for only two of the three, a child
still alive at the deadline and a child that exited non-zero; the third is `run_one`'s. Every way
a job can end:

| Path | Variant | Marker |
|---|---|---|
| `spawn` failed | `NotStarted` | no |
| `pidfd_open` failed | `NotStarted` | no |
| `poll` failed, or was ready with no `POLLIN` | `NotStarted` | no |
| `wait` failed | `NotStarted` | no |
| still alive at the deadline | `Failed` | **yes** |
| exited non-zero | `Failed` | **yes** |
| exited 0 having written nothing | `Succeeded`, then recorded by `run_one` | **yes** |
| exited 0 having written a thumbnail | `Succeeded`, published by `run_one` | no |

`run_one` records on its `Succeeded | Failed` arm (`src/backend/thumbs.rs:211-213`), which a
success reaches only when it wrote nothing, and `tests/thumbs.sh` exercises that arm on every
run. What the recording paths share is that a decoder ran on the file and produced no answer.

The `wait` row was `Failed` until 2026-08-30, which contradicted the rule the rest of this
section states: an `Err` from `wait` is `ECHILD` or nothing, never a verdict, and it wrote a
permanent marker for a file that may be perfectly sound. The tail of `run_with_timeout` is
`verdict`, its own function, so the failing wait is reachable from a test: it spawns a child,
reaps it directly with `waitpid`, and leaves `verdict` a wait with nothing to reap. Against the
old single `_ => Ran::Failed` arm that test fails and the other six in the file pass.

**A machine-caused SIGKILL is NOT told apart here, and the attempt was refused on evidence.**
The proposal was to read `status.signal() == SIGKILL` as `NotStarted`, since the deadline path
kills and returns before `verdict`, so a SIGKILL arriving there is not ours. It fails on three
counts, each measured on this box against the real `sandbox::wrap` argv by
`~/bench/sigkill-probe.py`.

**It cannot see the kill it was proposed for.** bwrap's man page says under `EXIT STATUS` that it
returns the exit status of the initial application process, and its `--json-status-fd` entry
documents the encoding as "n if it exited normally with status n, or 128+n if it was killed by
signal n". So a decoder SIGKILLed inside the sandbox reaches the direct child as **exit 137, not
as a signal**, and the direct child is `prlimit` having exec'd `bwrap`, which is one process
either way.

**A file's own death is the same number.** `prlimit --cpu=N` sets the soft limit EQUAL to the hard
limit, read back from inside the sandbox as `Max cpu time 2 2 seconds`, and with them equal the
kill that arrives is SIGKILL and not SIGXCPU. Measured both ways, a bomb that ignores `SIGXCPU`
and a plain one that does not: **exit 137 for both**, never 152. That is a decompression bomb, a
file verdict that must record, and it is indistinguishable from the OOM kill at the only layer
where either is visible. A discriminator keyed on 152 does not exist to be built.

**The premise is close to unreachable here anyway, for one decoder.** The sandbox caps address
space at 2 GiB, so a memory bomb surfaces as the decoder's own non-zero exit long before the box is
short: re-measured at the 2 GiB cap, the probe's `as_rlimit_bomb` row is still exit 1, a Python
`MemoryError` and not a kill. The box carries 19 GiB of RAM and 38 GiB of swap. **The cap bounds
address space and not resident memory, so it does not net against those 19 GiB**: `sandbox.rs`'s
own test has the kernel admit the same `PROT_NONE` reservation at 1536 MiB and refuse it at
3072 MiB while `VmRSS` stays under the test's 256 MiB ceiling, so the cap decided on the mapping
and not on a resident page. What the cap change moves is the composed case, and it moves it in
permitted address space: `src/backend/run.rs`'s `THUMB_WORKERS` is 6 since 0.3.2, so six decoders
multiply the permitted total to 12 GiB; at four workers it was 8. The case
that matters is the bomb that faults its pages in instead of reserving them sparsely, because that
is the only one that turns permitted address space into memory the box has to find. Not run,
deliberately: six decoders each faulting in a 2 GiB bomb at once is the state this paragraph warns
about, not a test to schedule on the box.

Only a SIGKILL of the sandbox launcher itself arrives as `signal=9`, and that process decodes
nothing, allocates nothing and burns no CPU, so it can reach neither rlimit; with
`--die-with-parent` the realistic producer of that signal is something killing Flea's whole
process tree, at which point nothing records anything. The probe's six rows are `inner_sigkill`
exit 137, `as_rlimit_bomb` exit 1, `cpu_rlimit_ignoring_xcpu` exit 137, `inner_exit_1` exit 1,
`outer_sigkill` signal 9 and `cpu_rlimit_plain` exit 137.

**Two discriminators were looked for and rejected, so nobody re-derives them.** `--json-status-fd`
carries the same `128 + n` encoding as the exit status and so adds nothing. `wait4` rusage could
separate a CPU-limit kill from an OOM kill by `utime`, but it needs raw FFI replacing
`Child::wait`, and on this box there is nothing for it to discriminate.

This replaced a `try_wait` plus `sleep(25 ms)` loop on 2026-08-29. It cost up to a full 25 ms of
pure latency per job: measured through the real pool at 4 workers on 35 videos, 61 of 70 `child`
durations sat within 1 ms of a multiple of 25 ms, and after the change 3 of 70 did, which is what
chance alone gives. The `child` median fell from 125.65 ms to 110.49 ms.

**What is recorded in `fail/` and what is not.** A marker means "this content cannot be
thumbnailed at this mtime", and every other application on the box honours it, so it is
written only when a thumbnailer actually ran on a readable file and failed or hung. A missing
thumbnailer for the type is not recorded, and neither is an input that will not canonicalise:
a file that vanished between the listing and the job is not a broken file, and recording it
would stop every application from ever thumbnailing that path again if it came back with the
same mtime, which a `mv` back, an `rsync -t` or a `git checkout` all produce. The failure path
is one `canonicalize` syscall with no child spawned, so the retry it allows is cheap and the
queue bounds it.

**A child that exits 0 having written nothing IS recorded.** `glycin-thumbnailer` exits 0 on
bytes it cannot decode and leaves the output file empty, measured here on 4 kB of `/dev/urandom`
named `.jpg`; a real jpeg truncated to 1 kB, by contrast, still yields a 1456-byte thumbnail and
is a genuine success, so emptiness and not partiality is the test. `run_one` therefore checks the
child's own output at the child boundary, immediately after `Ran::Succeeded`, and treats an empty
file as a failure to record. **The placement is deliberate.** Judging it at `stamp` instead would
be simpler by one line and wrong, because a `stamp` error also covers a write this process could
not complete, which is ours and not the file's; judging the child's own output keeps `stamp`'s
failure meaning "we could not publish" and keeps this one meaning "the decoder ran against these
bytes and produced nothing", which is exactly what a marker says. Before this, such a file was
retried at a full sandbox spawn on every viewport pass, measured at about 25 ms on both the first
and the second request, against about 0.05 ms once the marker answers it. **Stopping the rule at
emptiness is deliberate.** A non-empty but malformed output still discards without a marker,
exactly as before, because no thumbnailer on this box was observed to produce one, and retrying
is the conservative direction against recording a verdict nothing measured.

**Three failures were moved the other way, onto the not-recorded side.** A missing `bwrap` or
`prlimit` records nothing, see "Thumbnail sandbox". And `run_with_timeout` returns three states
rather than a bool: a child that could not be SPAWNED at all is `NotStarted` and records nothing,
because a fork that failed under memory pressure says nothing about the file, and so is a child
this process could not `wait` on, while a child that ran and exited non-zero, or that was killed
at the deadline, is `Failed` and does record.
The rule that separates them is whether a decoder ever looked at the bytes. The seam that
bound the raw path while `argv` handed the child the canonical one, see "Thumbnailer specs",
was in the recording class and wrote a permanent marker for every video under a symlinked
directory; it is closed at the source rather than by widening this rule, because from inside
`run_one` a bad bind and a corrupt file are the same non-zero exit and cannot be told apart.
The `NotStarted` distinction cannot be reached from a test through `run_one`, because
`sandbox::available()` has already checked `prlimit` microseconds earlier and both paths
`discard` without a marker anyway; it is pinned at the `run_with_timeout` level instead.

**The destination is never handed to a child.** The output is a `thumbwrite::exclusive_temp`
name in the target directory, and the entry is published by `rename`, which is atomic. `create_new` is what makes the guard load bearing: with `create(true)` a
symlink planted at that name is followed and the file outside is created, measured here.
Every failing path removes its own temp before returning, so a directory of dangling symlinks
cannot litter the shared cache.

**The sandbox binds the temp FILE, not its directory.** The spec asks for the output temp file
to be the only writable path, and Task 6 measured both real thumbnailers writing in place
through a single-file bind, so `run_one` passes the temp to `sandbox::wrap` and the child can
write nothing else; see "Thumbnail sandbox".

**The temp, the stamping and the marker are `backend/thumbwrite.rs`**, documented under
"Thumbnail cache" beside the `tEXt` reader they have to agree with. This module calls three of
its functions and owns none of them.

**Cancellation is tested against a pinned worker, and the pin is load bearing.** `submit` then
`cancel` on the main thread races the worker's own pop, so a test that just does the two in a
row passes or fails on scheduling: with a 50 ms delay inserted between them it goes red here
while `cancel` is working perfectly. The tests therefore submit a job whose spec is a
`/usr/bin/sleep` of their own unique duration first, wait until that child appears in `/proc`,
and only then submit and cancel the job under test. **The gate is the child's own cmdline and
not its temp file**, because a child that has exec'd has already made every bind: gating on the
temp instead lets the test's own teardown delete it while `bwrap` is still setting up, which
fails the bind, which is a child failure, which records a `fail/` marker and recreates the
directory the test just removed. That reproduced 5 times in 5 under three concurrent suites and
0 times in 8 after the gate moved. `Pool::pending` exists for these tests and is `#[cfg(test)]`.

## Thumbnail trace

`FLEA_THUMB_TRACE`, set and non-empty, makes the backend write one line per reported job to
**stderr**. Off by default, and off it costs a `None` on `Job` and nothing else: the environment
is read once for the process behind a `OnceLock`, and an untraced job reads no clock and carries
no marks.

```
flea: trace row=12 depth=8 queued=182.41 setup=0.31 child=94.77 after=1.02 total=278.51
```

`row` is the listing row the job answers and `depth` is the number of jobs already queued when
this one was submitted, which is what says whether the workers were starved. The four durations
are milliseconds and they SUM to `total`, because all of them are deltas from one `Instant`
captured in `thumbs::trace` at submit rather than four clocks of their own. Each names a
different suspect:

- `queued`, submit to the worker's pop, is queueing.
- `setup`, the pop to the moment the argv is handed to the spawner, is worker startup, the cache
  key, `create_dir_all`, `exclusive_temp`, the argv build and the sandbox wrap.
- `child`, that moment to `run_with_timeout` returning, is the decode. **It is not pure decode.**
  It carries the `bwrap` and `prlimit` fork and exec, and about a millisecond of notice latency,
  because `child.rs` waits on a pidfd; see "Thumbnail pool". Until 2026-08-29 it also carried up
  to a full 25 ms poll step, which is how the poll was caught: every one of 70 sampled `child`
  durations landed on a multiple of 25 ms.
- `after`, the child to the row being flushed to stdout, is `stamp`, the `rename`, the result
  channel, the forwarder hop and the write itself.

**The line is written in `run.rs`, not in the pool**, so `after` covers the whole tail including
the single-threaded report path. The consequence is that it is a line per REPORTED job, and THREE
paths answer a row without reporting it, so a trace-line count is not a job count:

1. A job whose listing was superseded is dropped in `report_done` before it is reported.
2. A row the drain deadline cut short is answered in `drain` rather than by a result.
3. A job the pool evicted for `MAX_QUEUE` overflow is answered by `queue_row`'s own loop over
   what `submit` returned, which writes a bare `thumbed_line` and never enters `report_done`.
   That job carries a live `Trace` it never gets to emit. It is not a defect, since the row IS
   answered, but a debugger reconciling counts will trip on it.

**stderr is not negotiable.** stdout is the wire, `ui/Backend.qml` parses every line of it, and a
trace line there is reported to the user as a line this build cannot read. `tests/thumbs.sh`
pins all three of on-stderr, never-on-stdout and silent-when-unset.

## Thumbnail requests

`backend/run.rs` owns the policy; `backend/thumbs.rs` owns the mechanism. **A thumbnail is
generated only for a row a client named in a `thumb` request.** Nothing in the loop walks
the listing looking for work at any priority, and the proof is on the record: listing the
100,000-file fixture and stat'ing every row through two full windows grows
`~/.cache/thumbnails/large` by zero files and never creates `fail/flea`.

**`THUMB_WORKERS` is 6 since 0.3.2, and it is a measured choice and not a core count.** It lives here and
not in `thumbs.rs` because it is scheduling policy and belongs with the request policy.

**The reason this paragraph used to give was half wrong, and the box said so.** It claimed the
box has 12 cores and that a decoder child is itself multithreaded, so four children already
reach twelve-way parallelism. Neither half survives. The box is an i7-8700T with **6 physical
cores and 12 logical**, two threads per core, which `lscpu` reports and the six distinct entries
in `/sys/devices/system/cpu/cpu*/topology/core_id` confirm. And one `ffmpegthumbnailer` decode of
this fixture costs **0.088 to 0.118 CPU-seconds, median 0.104**, against 0.079 to 0.110 wall
seconds, median 0.095, over 15 warm runs on five videos; the artefact is `~/bench/t4/cpuwall.csv`.
CPU-seconds is the number to quote and not the ratio: a stalled run stretches `real` while
`user + sys` holds, which turns the ratio into noise, and a child decoding three ways would show
0.3 CPU-seconds against the same tenth of a second of wall. One child is one thread and a little.
Four children are about four and a half cores of work, not twelve.

**Throughput keeps rising with width, so throughput is not what picks the number.** Through the
real pool, the media fixture's first 35 videos, this run's own cache entries dropped before every
run, 12 measured runs an arm over three batches of a four-arm Latin square: the median time from
the `thumb` request to the last `thumbed` line is 1108.5 ms at 4 workers, 909.0 at 6, 801.5 at 8
and 709.5 at 12. **That one is monotone at the individual run level**, which is the strongest form
available: the slowest run of each arm beats the fastest run of the next, 1077 against 956, 886
against 817, 790 against 725. Sublinear everywhere, negative nowhere.

**Two things get worse as the pool widens, and both are what a person actually sees.**

The first is the first thumbnail. From those same runs, the median time to the FIRST filled row is
121.5 ms at 4 workers (116 to 127), 123.5 at 6 (111 to 136), 135 at 8 (116 to 142) and 204.5 at 12
(185 to 214). **That one is monotone only in the medians.** At the run level only 8 against 12
separates; the 4, 6 and 8 ranges all overlap, and 10 of 12 8-worker runs land above the 4-worker
maximum of 127 while 2 do not. A wide pool starts its whole first wave at once and the wave
finishes together, so the screen stays empty 83 ms longer at 12 in exchange for filling 399 ms
sooner. The fill curve is a rotation and not a translation, and this is derived from all 35 rows of
the artefact rather than off a sampled table: 4 workers are lowest at rows 1 to 4, 6 workers at 5
and 6, 8 workers at 7, 8, 13 to 16 and 25, and 12 workers at 9 to 12, 17 to 24 and 26 to 35. Read
the other end the same way: 12 workers are LAST at rows 1 to 4, 6 workers at 7 and 8, 262.0 and
273.5 against 248.5 and 255.5, 4 workers everywhere else, and 8 workers are never last at any row.

The second is input latency while the pool is busy, which is the half of the old argument that was
right. **It has to be timed by the UI's own clock.** The first version of this measurement pressed
a key and polled `rowAt` until it answered, and reported 361 / 430.5 / 464 / 635.5 ms at the four
widths; almost all of that was the harness. One `omarchy-drive ipc` call costs 213 ms idle here and
287, 323, 389 and 482 ms under 4, 6, 8 and 12 worker bursts, with 213 again on the return-to-idle
control, and `ready()`, which returns a constant and reads no UI state, costs the same as `rowAt`
at every load. Those numbers are the harness measuring itself. `inputToRows()` exists for this; see
"Testing".

Measured with it: a Flea window on the 100,000-file fixture, `omarchy-drive key --window flea G`
and `g` to jump to the far end and back, a 210-row generation burst at the arm's own width running
beside it, eight rounds an arm with every arm twice in every position. With no burst every arm
reads a median of 38 ms over 48 samples; that is a sanity check and not a result, since each
baseline is taken before the burst process launches, on the identical shipped tree, so no mechanism
exists by which the arms could differ there.

**The last jump of a round can outrun the burst, and every figure below drops it.** The harness
checked burst liveness once per jump PAIR, and a jump costs half a second of quiet window plus a
200 to 480 ms read, so the final sample of a round could be answered after the load had ended. It
shows up in the artefact: the sixth and last sample of the 8-worker arm reads 39, 37, 38, 39, 39,
40, 39, 37 across the eight rounds, which is that arm's own no-burst level, while no other position
of any arm sits near baseline. **The last sample of every round is therefore dropped in every arm,
symmetrically, no arm favoured.** Untrimmed the medians of medians are 48.25, 52.25, 51.5 and
73.25, which is NOT monotone: it puts 8 workers below 6. Trimmed they are **48.0, 51.0, 53.5 and
73.0**, per-round medians spanning 45 to 49, 49 to 57, 50 to 57 and 56 to 83, and the series is
monotone. The trimmed figures are the ones to quote. The harness now checks liveness before each
jump AND again after its read, and reports what it dropped as `offload_dropped`; the numbers here
predate that gate and come from the symmetric trim.

**Each of 6, 8 and 12 is above the 4-worker arm in 8 rounds out of 8** either way, which is
p = 0.004 for a sign test, and at the sample level the trimmed arm is the slower of a cross pair
72.6, 76.6 and 88.8 percent of the time against a null of 50. **6 and 8 are not separated from each
other**, trimmed or not: head to head the 6-worker median is above the 8-worker one in 2 rounds
and below in 6 after the trim, and above in 5, below in 2 and tied in 1 before it, so no ordering
between those two arms is a finding.

**Hyprland is not what is starved**: it holds at 1.8 to 2.5 percent of one core at every width. Do
not read the `qs` process's falling percentage-of-core as starvation either. Its CPU per COMPLETED
jump pair does not fall in the direction that claim needs: 87.2, 96.7, 90.4 and 105.6 ms across the
four widths over all eight rounds, ending higher than it started. The percentage falls because
fewer jumps complete per second, not because anything was denied to it.

**The rule, written before the numbers: take the highest width whose input latency is inside the
noise of the 4-worker arm and whose first thumbnail is too.** On the trimmed series, 12 fails both,
by 25.0 ms of latency and 83 ms of first thumbnail; 8 fails both, by 5.5 ms and 13.5 ms; and 6
passes the first-wave check outright, 123.5 against 121.5 with overlapping ranges, and fails the
latency check by 3.0 ms while sitting above the 4-worker arm in 8 of 8 rounds. Nothing above 4
survives both, so **4 stayed**, until 0.3.2 below.

**Say the margin out loud, because it is small and the trade is not.** The honest cost of 6
workers is **3.0 ms** of input-to-rows latency on the trimmed series, 51.0 against 48.0, and 4.0 ms
untrimmed, 52.25 against 48.25; the trim is the one described above and it is the figure to quote.
Three milliseconds is under a fifth of a 60 Hz frame. What it would buy is 199.5 ms off the 35th
thumbnail and a tie on the first. The rule disqualified 6 because the cost is measurable, 8 rounds
out of 8, not because it is large, and the 69.5 ms that looked decisive before the instrument was
fixed was the harness timing itself. Anyone revisiting this constant should start from 3.0 against
199.5 and not from the conclusion.

**0.3.2 moved it to 6, on a different question.** Strata caught Flea's settle on the media fixture
through a reusable sandbox worker of its own, and the research session measured the harness at
both widths on the final 0.3.2 candidate, two interleaved batches of three: settled 2701 to 2860 ms
at 4 and 2333 to 2631 at 6, which clears strata's 2804 to 3071. GM's ruling for that release was to
keep 4 only if 6 cost input latency a person would feel. Re-timed with `inputToRows()` by the method
above, eight rounds, arm order alternating, a second backend generating 210 media rows at the arm's
own width, every sample the burst had already finished by dropped and the last survivor of each
round trimmed: idle 46.5 against 46.5 ms over 48 samples each, and under the burst **65.0 at 4 and
70.5 at 6**, 33 and 24 samples, 6 above in 6 of 8 rounds. **5.5 ms is a third of a 60 Hz frame**,
which nobody feels, so 6 ships. The 6-worker burst ended sooner, 5.2 against 6.5 s, so more of its
samples were dropped, and every one it kept was taken with its whole pool busy. The artefact is
`fw-lat.csv` in the 0.3.2 release evidence.

**One thing this measurement does not contain.** The burst runs in a SECOND backend process, so
the window under the input has an idle pool of its own and the contention a real burst adds to
`run.rs`'s single event loop, where every `thumbed` line is written and flushed, is in no number
here. That omission is conservative for the decision, since it can only understate what a wider
pool costs the window it lives in, which is why it is said rather than left out.

**Four answers cost no job at all.** A directory row, a row that is not a regular file, and a
row whose type no validated thumbnailer declares are answered with an empty `file` on the spot,
which is the same condition the `t` flag already reports to the client. A row the shared cache
already holds
at the file's current mtime is answered with that path, and a row recorded as failed at
that mtime with an empty `file`. Only a real miss is queued. A cache hit costs about 12
microseconds end to end on the wire here, against 9 for `Cache::lookup` alone: treat both
as magnitudes and remeasure.

**Only a regular file is ever handed to a thumbnailer.** `scan` fills `is_dir` from `d_type`, so
a fifo, a socket or a device node reads as an ordinary file and its NAME alone decides whether a
thumbnailer declares it. Four fifos called `*.mp4` were enough to take the whole pool down: all
four came back `"t":true`, all four workers blocked on the open for the full 20 second job
timeout, each wrote a permanent `fail/` marker, and every visible row behind them waited. Seventy
such names kill the pool for six minutes, and a filename is the whole trigger, which is the threat
model this section exists for. `thumb_rows` therefore takes the `std::fs::metadata` it already
needed for the mtime and gates on `m.is_file()`, which costs nothing and subsumes the directory
test, and `rows_line` mirrors it through `meta::thumbnailable`, which reads the file-type bits out
of the `st_mode` the window already carries rather than adding a second stat per row. That flag
accepts a symlink as well as a regular file, because the request path stats the target: a symlink
to an image still thumbnails, and a symlink to a fifo is refused when it is asked for.

**The row-to-path map is `State::asked`, and it holds only rows a client asked for.** It is
not a map of the directory: building one would be a per-file pass over the listing, which is
the one thing this product does not do. A `list` or a `sort` clears it and cancels the queue,
because both change which row an index names, so a result that arrives afterwards finds no
entry and is dropped rather than printed against a row it no longer describes. That is this
tree's answer to the generation problem, and it is strictly stronger than a generation counter
carried in the `Job`: a counter bumped on `list` alone would still misreport a row after a
`sort` reordered the listing under an outstanding job. `tests/thumbs.sh` proves it by listing a
second directory between the request and the result and asserting no `thumbed` line at all;
removing the clear from the `list` arm reddens exactly that check and nothing else.

**The map is bounded by the pool, and the loop never trims it.** It holds one entry per queued or
running job, so the pool's own `MAX_QUEUE` plus the worker count already bounds it at 74 and
nothing in `run.rs` removes an entry the pool still owns. An earlier version trimmed the map from
the FRONT past that number, justified as dropping "the entries the pool silently dropped to make
room". The box disproved that: workers pop from the front, so the oldest mappings are the RUNNING
jobs. A single request for 80 rows against the 70-job queue and four workers answered 74 of them
and stranded the first six, four of which finished inside a worker and had their results discarded
because `report_done` found no mapping, which breaks the contract that a client never waits forever
for a row that will not arrive. `submit` therefore returns the `Job`s it dropped rather than a
count, and `queue_row` unmaps each one and answers its row with an empty `file` on the spot.
`tests/thumbs.sh` asks for 80 rows and asserts one `thumbed` line per row; the old trim answers 74.

**The map is also the dedupe.** A path already in it has a job queued or running for this
listing, so `queue_row` returns without submitting a second one. Without that, `rows:[0,0,0]`
queues three identical decodes, because all three iterations run before the first job finishes
and so all three see `Hit::Miss`. The wire stays correct either way, since `report_done` removes
the mapping and the duplicate results are dropped on arrival, but three of a four worker pool
spend tens to hundreds of milliseconds each on work already in flight, which is the exact
resource `MAX_QUEUE` and the worker count exist to ration. `tests/thumbs.sh` proves it without
timing anything: it saturates the four workers, queues a victim row, then floods one row with 75
repeats, and the victim is evicted from the front of a full queue and answers empty unless the
dedupe holds.

**A cancelled row leaves the map with its job.** `thumbcancel` with an explicit `rows` unmaps each
row whose queued job it actually dropped, and `thumbcancel` with an empty or malformed `rows`
cancels everything queued and unmaps every one of those rows too. The asymmetry that made the empty
form poison the map was real and reproduced: `list` and `sort` clear the map through `forget_rows`,
`thumbcancel` did not, so every cancelled mapping went stale, `queue_row`'s dedupe then swallowed
every later request for those paths until the next `list`, and shutdown answered them all with an
empty `file`. A viewport-change handler sends exactly that request, so the headline feature stopped
after the first cancel-all. `tests/thumbs.sh` cancels all of twelve queued rows and asks for them
again; without the unmap only the four already inside a worker come back with a file.

**`submit`, `cancel` and `cancel_all` each return the queued jobs that will now never report**,
taken under the pool's own lock. That is what keeps `State::outstanding` exact and what lets the
loop answer a dropped row instead of stranding it. Reading the queue length and then clearing it in
two calls would race a worker's own pop and leave the count short, which at shutdown means exiting
while a job is still inside a child.

**Shutdown answers the work the client asked for, then cancels.** The plan's text said to
call `cancel_all` before exiting on `quit`; the running code drains first and cancels after,
because `cancel_all` on its own loses the race with the worker that has not popped the job
yet, and the client is told nothing about a row it explicitly requested. Draining also
matters for the shared cache: a worker inside a child owns a `thumbwrite::exclusive_temp`
file there, and only its own return renames that temp into place or removes it. The whole
drain is bounded at `DRAIN_LIMIT`, 25 seconds, which is longer than the pool's own 20-second
job deadline so no single running job can be cut short by it; any row still unanswered when
it runs out is answered with an empty `file`, because the contract is that a client never
waits forever.

**A drain that gives up sweeps this process's own temps.** The one path a worker cannot clean up
after itself is the one where the drain runs out of budget: the process exits and the four worker
threads die inside `run_with_timeout`, after `thumbwrite::exclusive_temp` and before `discard`.
Reproduced with eight hung jobs against four workers under a scratch cache root: four zero-byte
`.flea-<pid>-<hex>.png` files were left behind, which is exactly the ten the operator found in the
real cache. `drain` therefore calls `thumbwrite::sweep_own_temps` on the `large/` directory after
`cancel_all` and only when `outstanding` is still above zero. The order is load bearing: with the
queue emptied first, no worker can start a new job, so the temps on disk at that moment are exactly
the abandoned ones and the sweep cannot race a fresh one. The name carries this process's pid, so
the sweep provably cannot touch a published entry, another application's file, or a concurrent
flea's in-flight temp; a unit test plants all three next to a real temp and asserts only ours goes.
Two alternatives were rejected. Sweeping stale `.flea-*` at STARTUP would put a `readdir` of a
possibly huge shared directory on the product path, which is the one thing this product does not
do, and "stale" needs an age heuristic that races a concurrent flea. Registering each temp in a
shared list would be exact but replaces one function with an invariant that every return path in
`run_one` has to maintain, which is the class of bug this is. Neither this nor any other design
covers a `SIGKILL`; nothing running inside the process can.

**Termination no longer rests on the channel disconnecting.** Before the pool existed the
reader thread held the only `Sender<Event>`, so a reader death ended the loop by
disconnection. The pool's workers and the forwarder now hold senders for the life of the
process, so `rx.recv()` can never return `Err` and the backstop is gone. What replaces it is
that `spawn_reader` sends exactly one terminal event on every exit it has: `Closed` when
stdin ends, `ReadError` when a line will not decode, and nothing at all only when its own
send already failed, which means the loop is gone. All four shutdown paths were exercised
live: `quit`, stdin closed with no `quit`, junk then close, and invalid UTF-8, which still
prints exactly one `{"t":"error","where":"read",...}` line and exits 0.

**The pool is built when the backend starts, not when the first `thumb` arrives, and that
costs.** Measured on the media fixture against the pre-plan tree, the backend child's peak
PSS went from 1004 kB to 1528 kB, three runs each and no overlap, and backend startup went
from about 2.5 ms to about 3.7 ms, slower in 15 of 15 interleaved pairs. Decomposed on the
same fixture: the pre-plan tree runs 1 thread at about 1200 kB, Task 8's reader thread makes
it 2 threads at about 1400 kB, and this task's four workers plus the forwarder make it 7
threads at about 1760 kB. **That measurement predates `8fa64ee`, and the rest of it is gone.** The
second copy of the alias and thumbnailer tables was what carried it, and `Pool::new` now parses
nothing: both tables arrive as `Arc`s from the caller (`src/backend/thumbs.rs:76`,
`src/backend/run.rs:104`), which is the 0.11 MiB recorded above. What eager construction still
costs is four worker threads blocked on a condvar, and a backend whose client never asks for a
thumbnail still pays for those, `flea --backend` driven from a script being exactly that client.
Constructing the pool on the first `thumb` request would give back 0.042 MiB and about 0.32 ms;
it is dropped on its size alone, and the measurement behind those two numbers is in "Backend
memory levers that were measured and dropped".

### Thumbnail requests in the GUI

`ui/Pane.qml` decides which rows are asked about and `ui/js/Thumbs.js` does the arithmetic, as
pure functions with no QML imports so `./tests/js.sh` can redden on a mutation. **`Thumbs.viewport`
is the range rule itself**, the viewport in row indices clamped to the last row of the listing, and
it lives there rather than inline in `requestThumbs` so a mutation reddens `tests/js.sh`: dropping
its clamp fails "a listing shorter than the screen clamps to its last row". **The request
names visible rows and nothing else**, which is the client half of the rule the backend enforces:
nothing prefetches, warms, or asks for the screen ahead.

**`viewport` measures the window in pixels, because a `contentY` that is not row aligned straddles
one more row than the window holds.** `first` is `floor(contentY / rowHeight)` and `last` is
`ceil((contentY + visibleRows * rowHeight) / rowHeight) - 1`, still clamped to `total - 1`. At this
box's constants, a 1312 px list with a 37 px row and `visibleRows` 36, the old
`first + visibleRows - 1` left a 37th row up to 16 px on screen with no thumbnail for every
`contentY mod 37` in 21 to 36. The bound in `tests/ui.sh thumbs` is therefore
`requests * (visibleRows + 1)`. **The extent is derived from `visibleRows` and not from
`list.height`, which the function is not given**, and `visibleRows` is `ceil(height / rowHeight)`,
so the padded extent also over-asks by exactly one row for a `contentY mod 37` in 1 to 20. That is
one decode for the row immediately below the fold, it errs toward the safe direction, and the exact
rule would need the pixel height threaded through for no behaviour anybody can see.

**Two other places compute the same pair and neither is this rule.** `ui/Pane.qml`'s
`ListView.onContentYChanged` clamps the cursor with `first + visibleRows - 1`, where clamping to
fully visible rows is what is wanted, and `requestIfDrifted` uses `firstVisible + visibleRows` with
no `- 1` as a refetch margin heuristic. Do not unify them with `Thumbs.viewport`.

**One settle timer, restarted by every scroll, by every arriving window of rows and by every
viewport change.** A `Timer` runs at `firstSettleMs`, 70 ms, until a listing has issued its first
request and at `settleMs`, 120 ms, after that, and `open()` puts it back to 70 for every new
listing. It is restarted from `ListView.onContentYChanged`, from `onRows` and from
`onVisibleRowsChanged`. While the list is moving, `contentYChanged` fires every
frame and keeps pushing the deadline out, so a fling issues no request until it stops. `tests/ui.sh thumbs` holds that closed with a budget:
one fling across a 200-row fixture must leave the request count between one and two higher than it
started, the upper bound catching a request per scrolled frame and the lower one catching a settle
timer no scroll restarts. Its sampling loop, which watches the cursor move while the count does
not, is corroboration and not the gate. `tests/ui.sh nosweep` asserts a full traversal of the
100,000-file fixture leaves the request count at zero and the shared cache the size it started.
120 ms is a feel decision, confirmed on the box against 60 ms and 250 ms rather than measured.

**The first screen races the compositor's resize, and `firstSettleMs` exists to lose that race on
purpose.** Flea's `FloatingWindow` declares `implicitHeight: 600` at `ui/boot/shell.qml:20`, Hyprland
then tiles it to the full screen, and the viewport a request would name depends on which of the two
arrives first. Before the resize the list is **526 px** tall and `visibleRows` is **15**; both
`ui/Header.qml` and `ui/StatusBar.qml` declare `implicitHeight: Theme.rowHeight`, which the IPC
seam reports as 37 here, so 526 plus 37 plus 37 is exactly the declared 600. After the resize the
list is 1312 px and `visibleRows` is 36.

**The resize latency is a range and the sign is not stable**, measured with `console.log(Date.now())`
stamps inside the UI and read back from the qs log. On a 200-file fixture, where the listing is fast,
the resize landed **4 to 41 ms AFTER the rows in 14 of 20 runs and 34 to 40 ms before them in the
other 6**, and the negatives all clustered at the end of the batch as the box warmed. On the
2001-file media fixture the listing is slow enough that the resize landed **33 to 42 ms before the
rows, 6 of 6**. So neither event can be assumed to be first.

Plan 5 Task 5a first tried removing the timer from the initial listing altogether. The request went
out 9 to 10 ms after `onRows` instead of 134 to 140, and the media `settled` column improved in 9 of
9 pairs by a median 113 ms, **but on a fast listing it named the 15-row viewport and 21 of the 36
rows the user was looking at kept their generic icon until something scrolled**, because nothing
re-requested. `tests/ui.sh thumbs` showed it as `added=51` against base's `added=72`, in 5 of 7 runs
rather than all of them, because it is a race and not a deterministic bug.

**What shipped instead debounces both events rather than betting on either.** `firstSettleMs` is
70 ms, `onVisibleRowsChanged` restarts the settle as well as `onRows`, and `requestThumbs` latches
`settle.interval` to the 120 ms fling debounce the first time it actually runs. Whichever of the two
events is last re-arms the timer, so the request names the final viewport either way. **70 is chosen
against the measured 41 ms worst case with 29 ms of margin**, and the failure mode if that margin is
ever blown is loud rather than silent: the timer fires early, the viewport change re-arms it, and the
first screen takes two requests, which `tests/ui.sh thumbs` fails on. It does not go back to missing
thumbnails.

Measured on the shipped tree: `requests=1` and 36 of 36 rows filled in 8 of 8 runs on the fast
fixture, the request issued at `h=1312 vis=36` with `interval=70` in 10 of 10 probe runs, the
request going out after `onRows` against base's 134 to 140, and the media `settled` column better
in 12 of 18 interleaved pairs across two nine-pair batteries, median to median 40 ms then 24 ms,
pooled median 33 ms per pair. **The time after `onRows` is a range across two batteries and not a
constant**: the second read 83 to 100 ms over 12 runs against the first's 81 to 87, so the honest
span is 81 to 100 ms.

**The media PSS cost this change was first reported to carry did not reproduce, and the honest
statement is that there is no established cost.** The first battery had it 216 KiB higher, 8 of 9;
the second, same comparison and same harness, had it 122 KiB LOWER, 6 of 9. Pooled over 18 pairs it
is 87 KiB higher, 11 of 18, against a within-arm spread of **341 to 586 KiB across all four arms of
the two batteries**. The 437 to 586 first quoted here dropped its own lowest arm, 341, in the
direction that supports the withdrawal it justifies; read it as a range over every arm, not as a
floor. Two batteries flipping the sign majority is the same instability the field benchmark shows,
so treat any sub-megabyte PSS claim from a nine-pair batch as unproven until a second batch agrees
with it.

**`open()` resets the interval, so every listing gets the short settle and not only the first**, and
`requestThumbs` latches only once `work.ask` is non-empty, so a directory it asks nothing about does
not spend the first screen's budget. Both measured, 3 of 3, by logging `settle.interval` on entry
and on exit through three nested directories: images then images then text-only gave entry 70, 70,
70 and exit 120, 120, **70**, with two `thumbRequests` for the three listings.

**Two thresholds, and only one of them is the request count.** Write `g` for the resize's arrival
relative to `onRows`, so `g` is negative when the resize is first. Base fires at `onRows + 120`; the
repair fires at `max(onRows, resize) + firstSettleMs`, which is `onRows + 70` when `g <= 0` and
`onRows + g + 70` otherwise. So the first screen takes **two requests when `g > 70`**, and the
repair is **slower than base when `g > 50`**, by at most 20 ms in the band between. Against the
measured worst `g` of 41 ms that is 29 ms of margin on the first and 9 ms on the second.

**The slower-than-base band does not touch a field column, and that was measured rather than
assumed.** Both field fixtures are slow listings, and `g` came out NEGATIVE in every pair of both
batteries taken. **Read its size as a range across those two batteries and not as a constant:** the
reproduction got 38 to 53 ms negative on the media fixture and 38 to 72 ms negative on the
100,000-file scale fixture, against the first battery's 6 of 6 at 33 to 42 and 37 to 43, so the
honest span is 33 to 53 negative on media and 37 to 72 negative on scale. The scale fixture also
has no thumbnailable row in it, so its request is empty and this timer cannot move its column at
all. The positive-`g` case only appears on a directory small enough to list before the compositor
answers, which is a 200-file fixture here.

**70 is the tunable and 120 is the one-constant rollback.** The yield is exactly `120 - firstSettleMs`
on any slow listing, so setting `firstSettleMs: 120` restores the old behaviour in one line and gives
back the whole latency win. Lowering it widens the two-request margin and narrows the
slower-than-base one; raising it does the reverse. 70 was chosen because both margins clear the
measured 41 ms worst case.

**One known corner comes with it, recorded rather than fixed.** The anti-fling settle is 70 ms
rather than 120 from the listing arriving until a settled viewport actually names an un-asked
thumbnailable row, because `requestThumbs` latches to 120 only when `work.ask` is non-empty
(`ui/Pane.qml:367-368`). A slow wheel scroll started inside that window can issue a request
mid-scroll where it previously would not. **On a text-only listing the window never closes at
all**: nothing is ever asked for, so the interval stays at 70 for that listing's whole life. That
case is verified benign rather than argued: a full 2400-detent traversal reports
`NOSWEEP requests=0` with the cache count unmoved, because `Backend.thumb([])` early-returns and
never sends or counts a request. Either way it is one request naming one viewport, so it breaks no
rule; no test covers the mid-scroll request, and `tests/ui.sh thumbs` cannot reach it because its
fling runs entirely after the latch.

**Do not reach for the two repairs that look obvious and are not.** Gating on the window reaching
its declared size fails, because at 526 px it IS at its declared size. Requesting on the first
`visibleRows` change fails, because on a slow listing that change has already happened before the
rows arrive. And a bare short interval with no `onVisibleRowsChanged` restart is a margin bet
against a 41 ms worst case that was measured at 40 ms twice in twenty runs.

**The request count cannot prove the rule on its own, so the cache does.** `thumbRequests` counts
LINES, not rows, so an implementation that swept a whole directory in one `thumb` naming every row
would score one request and satisfy every count assertion. `tests/ui.sh thumbs` therefore asserts
what `~/.cache/thumbnails/large` grew by against a viewport-derived bound, the requests issued
times `pane.visibleRows`, which the read-only seam reports as `visibleRows()`. Every request names
a subset of one viewport, so the rows generated cannot exceed a screenful a request, and a clean
run sits exactly ON that bound rather than under it. The WINDOW's own height over the row pitch was
tried first and rejected: it exceeds the list's by the header and the status bar, and one request
can never generate more than `MAX_QUEUE` plus the worker count, 74 rows, however large the
directory, so on this box the loose form bounded 74 by 74 and a whole-directory sweep passed it.
The bound is paired with a floor, because `added` is a delta over a cache every application shares
and a warm one makes the ceiling vacuous: the fixture carries the run's pid so its entries cannot
pre-exist, and the floor fails the case if a screenful was never generated at all. Together they
are the only end-to-end witness in the tree that a request names visible rows and nothing else.

**The map has three states and `undefined` is the fourth.** Absent means unknown, `null` means
asked and waiting, a string is the answer, and an empty string is a real answer meaning this row
has no thumbnail. Only the last two are terminal: an answered row is never asked about again for
this listing, and only a row still `null` can be cancelled, because only that row has a job the
backend could drop. `open()` clears the whole map, since an index names a different file after a
new listing.

**The `t` flag over-promises and the renderer absorbs it rather than the wire narrowing.** `t`
is true for every symlink whose name resolves to a declared type, whatever the link points at,
so a symlink to a directory, to a FIFO, to a loop or to nothing at all is asked for like any
other row. Every one of them is answered with an empty `file` in microseconds, because the
request path stats the target and refuses it there, and an empty string is a terminal answer in
the map. `Row.iconSource` reads it as no thumbnail and falls through to the themed icon, so the
row simply keeps the icon it already drew: nothing blinks, nothing waits and no slot is left
holding a gap. That is the deliberate answer to the over-promise recorded in
`docs/protocol.md`, and it is why this plan renders defensively instead of narrowing the flag,
which would be a wire change with its own documentation and test surface.

**`Backend.thumbcancel` never sends an empty `rows`.** That form cancels EVERYTHING queued, so a
viewport-change handler that sent one would strand every row it did not name; `Backend.thumb`
guards the same way so an empty request never leaves the process. `requestThumbs` deliberately
does NOT test the two lengths itself: a caller-side guard makes the guard here dead code, and this
is the class of bug that already cost this project a branch, so the invariant stays on the live
path with exactly one author. `thumbRequests` counts ATTEMPTS, not lines on the wire: the
increment precedes `send`, which may queue the line until the child starts or fail it outright.
It is what the settle gate asserts through the IPC seam.

**`ui/Backend.qml` carries two `// Sample input:` lines and that is deliberate.** `receive`
consumes four shapes, `listed`, `rows`, `error` and `thumbed`, and the two carrying row data are
sampled; each sample is a real line a reader can check the parser against, so folding them into one
comment would cost the thing the comment is for.

**`onThumbed` drops a result while a listing is in flight.** `run.rs` clears `State::asked` while
handling `list` and drops every later result, so on the wire every `thumbed` for a superseded
listing precedes the new `listed` line. The guard drops exactly those. It is argued from the wire
order, not proven by a test: deleting it reddens nothing in a single-directory case.

**`thumbCap` is 240 and bounds a policy bug, not normal use.** Only rows a viewport held are ever
recorded, so seven screens of history at this row height is already generous; the cap exists so a
future handler that records more costs memory slowly rather than without limit.

Three behaviours a later session will meet, each known and none fixed here.

- The cap evicts by insertion order and not by distance from the viewport, so returning to the top
  of a listing after visiting more than 240 rows evicts and re-asks the rows now on screen. It
  self-heals through a cache hit, so it is a flicker and not a loss.
- A window resize that exposes rows without moving `contentY` used to leave them unasked until the
  next scroll. **Task 5a closed this**: `onVisibleRowsChanged` restarts the settle, so a resize is
  debounced exactly like a scroll and the rows it exposes are asked for once the viewport stops
  changing.
- `open()` clears the map, and `Backend.sort` invalidates every row index on the backend side just
  as hard. `sort` has no caller in the shipped UI today; whoever wires the header's sort controls
  has to clear the map there too.

**`case_thumbs`'s own live-sampled fling check is this project's documented known red, and the
root cause is measured rather than assumed.** The check backgrounds `omarchy-drive scroll down
$fling_clicks` and polls `cursor`/`thumbRequests` in a loop, looking for a sample where the cursor
moved and the counter did not. Measured directly on this box: `omarchy-drive scroll down N` takes
at minimum ~140 ms even at the smallest `N` that moves the cursor at all, rising to roughly two
seconds at the fling's own 1500 clicks, and every separate `omarchy-drive ipc` round trip costs a
further ~190 ms on its own. Both figures already exceed the 120 ms settle debounce, so any check
taken through a shell-level IPC call, whether immediately after a scroll command returns or
live-polled during one, races the debounce and reliably loses: by the time the round trip
completes, settle has already fired. This is a property of the CLI tool in this environment, not
of the settle logic it is trying to observe. Task 16's directory-heavy twin to `case_nosweep`
(`ui.sh`, `nosweep-dirs` fixture) hit the identical `during_samples=0` symptom on first write,
reproduced it on unmodified `thumbs` before the twin existed to rule out a Task 16 defect, and
shipped instead with a before/after delta bound (`1 <= delta <= 2`, one settle's worth of requests
per fling rather than a literal zero), the same upper bound this section's own settled-state check
already accepts and for the identical reason.
