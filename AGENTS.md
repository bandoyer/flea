# Flea

The fastest GUI file manager on Linux, keyboard first, native to Omarchy.
P0 is the local browser, and remotes, search, disk operations and Flea's own terminal
interface (`flea --tui`, `src/tui`) have since landed on top of it. Encryption is a later
phase and is not in this tree yet.

## The seven load-bearing rules

1. Limit per-file work to the visible rows and their bounded margin.
2. Bind the QML model to the total integer count. Recycle delegates as the window moves.
3. Return the first screenful with the listing, without another request.
4. Keep prewarm disabled until it is both safe and faster.
5. Respect renderer choices, probe Vulkan on the display GPU and defer multimedia loading.
6. Hidden views still do work and can take focus. Test all views and keyboard paths after changes.
7. Compare the same workloads and CPU accounting. Keep historical measurements separate from current results.

## Checks

Read [Testing](docs/agents/testing.md) before selecting checks. Keep debug and release builds and test targets warning-free. Use `./tests/run-all.sh` for the headless suites. It rebuilds both profiles and reports which checks need additional resources. Run applicable checks outside that set separately. Respect [file budgets and generated keys](docs/agents/budgets.md).

## Read for the task

Source comments referring to sections of AGENTS.md use the headings indexed below. Paths in these notes are relative to the repository root. Read the relevant constraints and measurements before changing a subsystem.

- [Performance and rendering](docs/agents/performance.md) · The seven load-bearing rules.
- [Directory listing and memory](docs/agents/listing.md) · Two-phase listing, The open directory is watched, The listing swap, Why the listing is an arena, The listing arena returns to the OS.
- [Startup, paths and state](docs/agents/startup.md) · Prewarm, The first window, Predictable path writes, The state file.
- [Desktop integration and updates](docs/agents/integration.md) · Modes, The file chooser portal, Show in folder, Updates, Make Flea the default, in Settings > About.
- [Module map and UI structure](docs/agents/structure.md) · Module map, Where the backend binary comes from, Every component needs a qmldir line, Where the UI patterns come from, How the list renders, The list model.
- [File budgets and key generation](docs/agents/budgets.md) · File budget, The key table is generated.
- [Testing and fixtures](docs/agents/testing.md) · Testing, Fixtures.
- [MIME and thumbnail pipeline](docs/agents/thumbnails.md) · MIME aliases, Thumbnail cache, Thumbnailer specs, Thumbnail sandbox, Thumbnail worker, Thumbnail pool, Thumbnail trace, Thumbnail requests, Thumbnail requests in the GUI.
- [Dragging, memory experiments and undo](docs/agents/operations.md) · A drag does not survive a workspace switch, Backend memory levers that were measured and dropped, Write operations and the undo journal.
- [Deliberate corners](docs/agents/behavior.md) · Size formatting, huge pages, opening files, trash, themes, key bindings, MIME globs and icons.
- [Menus, storage and view behavior](docs/agents/interaction.md) · Shared menus, keyboard focus, FileView races, mount paths, captions, memory and thumbnail decoding.
- [Network, places and shutdown](docs/agents/network.md) · Share browsing, mounts, authentication, translations, rail actions, URI normalization, saved places, deadlines and cancellation.
