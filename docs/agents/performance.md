# Performance and rendering

## The seven load-bearing rules

1. **Every per-file operation stays scoped to the viewport.** Icons, MIME sniffing and
   thumbnails all stay inside the visible rows. The whole margin over the field is that
   the competition stats every entry in the directory and Flea stats only the ones a
   screen can hold. Measured: the field stats 100,000 entries, Flea's first window
   stats 350. `ui/Pane.qml` owns the viewport-sized held window and calls
   `ui/Backend.qml`'s `window(start, count)` request only when that window drifts.

2. **The QML model is an integer count, never a list.** `ui/Pane.qml` binds its
   `ListView` to `model: root.total`, so it instantiates and recycles only the delegates
   the viewport needs. A `Repeater` over a fetched window was tried first and dropped
   220 of 480 frames, because swapping the window destroys every delegate it held.

3. **`list` answers with the first screenful, unasked.** `ui/Backend.qml` sends one
   `list` request and emits its `listed` and initial `rows` replies; `ui/PaneSwap.qml`
   consumes those replies as a pair before accepting the new held window. Making the
   client ask for it separately costs a full round trip that lands mid first-paint.
   Measured: 64 ms if asked for afterward, 4 ms riding along with the listing.

4. **Prewarm stays disabled until it is both safe and faster.** The `flea --prewarm`
   producer exists, but the proposed UI reader measured a 485 ms median against 439 ms
   for the live path. After its removal, ignored experimental generation measured
   469 ms against 437 ms live. Production `ui/WindowBody.qml` intentionally calls only
   `pane.open(start)`, and `tools/flea-first-paint` preserves the comparison. The reader
   was rejected as slower and stale-capable; it remains disabled until the prewarm file
   can prove it is still fresh and a new measurement proves a real win.

5. **Vulkan where the loader can deliver it, lazy multimedia later.** `src/gui.rs` sets
   `QSG_RHI_BACKEND=vulkan` when the user did not choose a renderer and `src/vulkan.rs` has
   created a throwaway instance and seen a device, which costs 2.4x less memory than the OpenGL
   default and initialises 35 ms faster, with identical frame timing. The same probe now reads
   each device's PCI id and matches it against `/sys/class/drm` connectors whose `status` is
   `connected`. Flea sets `VK_DRIVER_FILES` and `VK_ICD_FILENAMES` to the ICD whose `library_path`
   belongs to the display GPU when Vulkan lists a display GPU beside one that owns no connector and
   that other GPU's PCI vendor differs. The vendor condition is load bearing: an ICD list is vendor
   granular, so two cards from one vendor, an AMD APU beside a Radeon or an Intel iGPU beside an Arc,
   cannot be separated by one, and a pin there would claim a restriction it did not make.
   That is the hybrid-GPU blank window: Hyprland compositing on NVIDIA while Qt
   opens Intel, which presents a mapped window with no buffer. An index pin (`QT_VK_PHYSICAL_DEVICE_INDEX`)
   cannot be used: this box enumerates NVIDIA then Intel to `vkEnumeratePhysicalDevices` and
   Intel then NVIDIA to QRhi, so the index Flea would hand Qt is the other GPU. Restricting the
   ICD list does not care about order. Forcing the NVIDIA ICD on every NVIDIA laptop would blank
   classic Optimus, where the compositor sits on Intel and the connected connector is Intel's.
   An explicit `QSG_RHI_BACKEND=vulkan` now runs the full probe too, where before this merge an
   explicit renderer skipped it entirely: measured on a quiet box, 25 interleaved pairs of the whole
   launch to a stub `qs`, the explicit Vulkan arm takes 10.0 to 10.6 ms against 1.9 to 2.0 ms for the
   explicit OpenGL arm, so it pays the same roughly 8 ms the automatic arm already paid.
   An explicit `VK_DRIVER_FILES` or `VK_ICD_FILENAMES` is the operator's, and an exported-but-empty
   one is absent, the same rule `QSG_RHI_BACKEND` follows. The pin is said once on stderr and names
   the chosen GPU's PCI pair and the ICD path, because a silent device change is the defect the
   OpenGL downgrade already refused to hide, and a hybrid box whose display GPU matches no ICD file
   says that instead and pins nothing. A connected connector is only a proxy for the compositor's
   render device, so a lid-closed box whose one connected panel hangs off the other GPU is a shape
   this heuristic can get wrong; the operator's own `VK_DRIVER_FILES` is the escape, and this box is
   single-GPU so neither the heuristic nor its limit can be validated here. The pin belongs to Qt and
   to nothing else Flea starts, so it carries a marker, `FLEA_VK_PIN`, and `src/open.rs` and
   `src/terminal.rs` drop the pair and the marker together when it is set. Without the marker they
   drop nothing, because an operator who exported a list of their own must keep it in the program
   they opened. A rival GPU must also own a DRM card: a software ICD such as lavapipe is a Vulkan
   device owning no connector, and without that condition it would make a plain single-GPU box pin.
   A box whose
   every Vulkan device owns a connected connector, or that has no DRM connectors at all, leaves
   the loader's default and says nothing. A loader that cannot
   deliver one is given `opengl` before `qs` starts at all, because Quickshell hands
   `QRhi::create` a `QVulkanInstance` it never created and SIGSEGVs there rather than raising
   the scene-graph error the QML arm listens for, issue #14 on a QEMU Virtio GPU. That downgrade
   is not silent: `usable()` answers with the call or library that refused, and with the
   extensions in the two arms that asked for them, and `src/gui.rs` prints that as one sentence
   on stderr, because a 2.4x memory regression the operator cannot see is the defect and not the
   report of it. The probe is `dlopen` plus `vkCreateInstance` plus `vkEnumeratePhysicalDevices`,
   and it costs an implicit launch roughly 8 ms on this box, so about a quarter of that init
   advantage is what buys the crash out; dropping the device count would save only 2 of those
   milliseconds and would stop catching a loader that creates an instance and then lists nothing.
   A scene-graph failure after launch still relaunches once with OpenGL and drains the failed
   backend; an explicit `QSG_RHI_BACKEND` is never replaced, and
   an exported-but-empty one is absent rather than a choice, the same rule `paths::has_display()`
   applies. What the probe proves is exactly what it asks the loader for: an instance carrying
   `VK_KHR_surface` and the session's own surface extension, `VK_KHR_wayland_surface` here and
   `VK_KHR_xcb_surface` where only `DISPLAY` is set, plus a physical device. Those three names are
   Qt's own: `libQt6Gui.so.6`, `libQt6XcbQpa.so.6` and `libQt6WaylandClient.so.6` here carry exactly
   those and no other surface name. The request is not satisfiable without a driver either: with
   every ICD hidden this loader enumerates 5 instance extensions and no surface one, and
   `vkCreateInstance` answers `VK_ERROR_INCOMPATIBLE_DRIVER`. What it does not prove is that a
   device can present, which an instance-level request cannot ask and this probe never does. The
   cost is measured against a probe-free build of the same tree, 25 interleaved pairs of the whole
   implicit launch to a stub `qs`, timed in microseconds: 10.6 to 11.6 ms with the probe against
   2.6 to 3.2 ms without it, medians about 8 ms apart, so the probe is most of that launch rather
   than a component hidden inside it. An earlier note here read 11 to 12 ms in both arms, which is
   wrong: only the probe arm is near that, and a 1 ms instrument resolves this gap eight times over.
   The retry arm is covered in two halves, because no whole of it can be driven here.
   `ui/js/Renderer.js` is the decision and the argv, driven by `tests/js/renderer.js`; the signal
   reaching that decision is driven by `tests/ui.sh renderer`, which starts Qt's GL backend with
   no EGL vendor file to load. That is the one scene-graph failure found to be raisable on this
   box: a broken Vulkan loader cannot stand in for it, because the shell dies first, which is the
   whole of issue #14. Measured here with every ICD hidden, `qs` warns `No QVulkanInstance set for
   QQuickWindow` and exits 255 without raising anything; the SIGSEGV is issue #14's own report on a
   QEMU Virtio GPU. `bodyLoader.Window.window` is null while `ui/boot/shell.qml` loads and holds
   the `QQuickWindow` once it exists, and that same `Connections` was measured receiving
   `sceneGraphInitialized`, the signal Qt raises at the phase `sceneGraphError` replaces. What no
   test reaches is the positive arm, a Vulkan failure leaving `QVulkanInstance` valid and failing
   at `QRhi::create`, which no environment variable here was able to produce.
   **`ui/boot/shell.qml` no longer carries the `//@ pragma DefaultEnv QSG_RHI_BACKEND=vulkan`
   line**, so `src/gui.rs` is the only thing that chooses a renderer for a launch, the one OpenGL
   relaunch in `ui/boot/shell.qml` aside, and a direct `qs -p ui/boot` launch bypasses it entirely:
   `tools/flea-metrics-gate`, `tests/ui.sh`, `tests/drag.sh` and the
   `README.md` dev loop each state `QSG_RHI_BACKEND` for themselves, so their numbers stay on the
   Vulkan baseline they were recorded against. A direct launch now bypasses two more things the
   launcher does, `FLEA_FIRST_PAINT` and the gtk3 trade of "The first window", so anything that
   TIMES a launch goes through `$FLEA_BIN --gui` instead: `tools/flea-field-bench` always did, and
   `tools/flea-first-paint` was moved onto it when this landed. `tools/flea-metrics-gate` starts
   nothing and times nothing, it reads the token seam over IPC from a Flea the operator started, and
   the four direct `qs` launches in `tests/ui.sh` assert a cursor, a selection, a scene-graph error
   and the retry helper's argv rather than a duration, so each is still the right launch for its job.
   Preview and QtMultimedia are now in the tree and the laziness held: `ui/PreviewMedia.qml`
   is the only file that imports QtMultimedia, reached through a `Loader` built by the first
   press of play, because QtMultimedia costs 20 MB before it plays anything.

6. **A hidden view is not a free view.** `visible: false` does NOT stop a QML view doing
   model work: it keeps its geometry, stays bound to the listing, and pays per row. All
   three views were instantiated unconditionally and hidden with `visible:` alone, and
   the cost was measured at **110 bytes a row with one view instantiated, 232 with two
   and 262 with three**, on the 100,000 file fixture. Gating the two non-default views
   behind `Loader`s was MEASURED to recover 14.7 MB at 100k and take the listing from 264
   to 147 bytes a row, and was then **REVERTED and is not in the tree**. The repair needs
   `Pane.qml` split first, because two `Loader`s inline exceed the 400-line hard cap, and
   that split broke `tests/ui.sh` to 20 of 30 and then 27 of 30: worse after a fix is the
   signal to stop. It is a deferred ticket with a measurement attached rather than a
   shipped change. The recovery figure is also a list-view number and not a whole-product
   one, taken on a build whose other two views did not render. **The same fact
   had already appeared as a keyboard bug** and been patched at the symptom: a hidden
   view holding focus swallowed the keys the visible one should have had, which is why
   `focus:` is toggled explicitly beside `visible:`. A hidden view that can steal a
   keystroke is a hidden view that is fully alive.

7. **The media bracket got a real rival on 2026-09-03, and two columns felt it.** Measuring
   `strata`'s work properly moved it from unranked into the table, and Flea's placements moved
   with it: memory went from fifth of six to **sixth of seven** at 112.6 MiB against strata's
   **70.3 MiB**, and the CPU lead, which read 3.61x over `nemo`, is now **1.28x over strata**,
   1.42 s against 1.82 s. Both columns Flea wins are still won, settled listing first of six and
   CPU first of seven, and the 100,000 file bracket did not move at all. The operator ruled this
   acceptable with an optimization pass to follow, so it is a deferred ticket and not a defect.
   Item 6 above is the first place to look: its `Loader` gating was MEASURED to recover 14.7 MB at
   100k and is not in the tree, and memory is the column that actually lost a place. Read its
   caveat first, because that figure is a list-view number rather than a whole-product one, and
   the split it needs broke `tests/ui.sh` twice. The CPU figures in this rule predate 0.3.2 and are the
   reaped-tick column, which counted no sandboxed decode for Flea or strata; see "Testing" for the
   control-group column that replaced it.
