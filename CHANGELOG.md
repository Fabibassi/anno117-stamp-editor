# Changelog

All notable changes to the Anno 117 Stamp Editor are documented here.

## [0.2.6] — 2026-12-01

### Fixed

- Field relocate / arrow-nudge no longer drops tiles after erase (connectivity filter skipped on re-paint)
- Clipboard rotate (R / Shift+R) matches world Y-up, same as selection rotate
- Selection-group recall drops stale road/field cells that no longer exist
- Arrow-nudge with only roads selected shows a status hint instead of a silent no-op
- Library error strings and pack/stamp copy suffixes follow English defaults / UI language

## [0.2.5] — 2026-11-22

### Added

- Selection groups: `Ctrl+Shift+0–9` store, `Ctrl+0–9` recall
- Flip selection / clipboard hand horizontally (`H`) and vertically (`V`); `Shift+V` for land/marsh
- Align / Distribute in the Edit menu (left/right/top/bottom, horizontal/vertical)
- File → Export as PNG… (software raster of stamp bounds)
- Top-bar **Hotkeys** button (same sheet as F1)

### Changed

- Full DE/EN pass: status and UI strings go through i18n (no leftover German hardcodes in EN UI)
- Hotkey hint strip removed from the status row (use Hotkeys / F1 instead)
- Icon extract status messages follow the selected UI language

### Fixed

- Flip H/V now mirrors footprint tiles (not pivot Pos), so mixed buildings stay aligned
- Selection groups cleared on pack/stamp switch (no stale indices)
- Align/Distribute no longer push empty undo entries
- `V` matches Edit → Flip vertical when a selection is active

## [0.2.4] — 2026-11-19

### Added

- QoL hotkeys: Esc deselect, Ctrl+A, zoom-to-cursor, nudge, multi-rotate, tool keys, panel toggles, F1 cheatsheet
- Recent packs in the library
- Live outgoing coverage preview while a building is in hand
- Field brush synthesizes a SubTileGrid on blank stamps (no prior field polygon required)

### Fixed

- PlantFarm field painting (click/drag) actually places tiles again
- Field overlay / brush for PlantFarms that omit `ModuleLimits` in assets (e.g. Roman Hemp, Celtic Herbs)
- Field brush button: selectable toggle instead of confusing “(aktiv)” label
- Library deletes stay deleted (tombstone + remove Documents mirror; seed skips suppressed packs)
- Ghost coverage less laggy; placing on roads blocked
- Blank stamps no longer keep leftover aqueduct mesh from the seed pipette
- Apiary meadow flower fields count toward coverage area efficiency
- Oysterbed / harbor BuildBlocker pivot alignment

## [0.2.3] — 2026-11-15

### Changed

- README: clearer library vs Documents stamps sync (auto mirror vs Import/Export)
- README: missing icons without DLC / without game folder are expected (text/`GUID` fallback)
- README: SmartScreen note without internal OV/hobby aside
- Removed `scripts/build-release.ps1` (release steps documented in README)

### Fixed

- `_gamedata` lookup also checks repo root from `target/release` (catalog / construction menu / icons)

## [0.2.2] — 2026-11-15

### Changed

- Public docs and screenshots switched to **English** (README, crate README, issue template)

### Fixed

- Removed machine-specific `C:\Users\…` / Steam-drive hardcodes from editor sources, tools, and tests (portable `_gamedata` lookup only)
- Dropped personal one-shot example/patch scripts from the public tree

## [0.2.1] — 2026-11-15

### Added

- **First-run setup wizard**: choose game install (icons), game stamps folder, and editor library before anything else runs
- Portable config next to the EXE (or `%LOCALAPPDATA%\Anno117StampEditor`) so a standalone ZIP works without Python
- Menu entry **File → First-time setup…** to re-open the wizard
- README screenshots (setup, main window, File menu) + clearer Ubisoft vs. MIT rights split

### Fixed

- No auto-import of Documents stamps / library seed **before** setup is confirmed (empty library until Finish)
- Dimmed modal overlay so the wizard cannot be missed on first launch
- Catalog path resolution for release EXE vs. local `_gamedata` without hardcoding one PC

## [0.2.0] — 2026-11-15

### Added

- Dual library workflow: safe library outside Documents + mirror into game stamps
- Aqueduct editing: MinGround / MaxGround, coalesced mesh spans, cistern inlet hints
- Pipette encode compatible with in-game stamps (zlib footer / modern Variation rules)
- Residence tier tags **T1–T4** on canvas + build strip; tier-tinted footprints
- Zoom-aware coverage chips (dots when zoomed out instead of text spam)
- MaxGround aqueduct tiles drawn in blue family (not beige)
- Y-up canvas mapping for Anno stamp space
- German/English UI strings (`i18n`)

### Fixed

- **Aqueduct cistern +1 tile offset**: BuildBlocker pivot sits 1 tile left of the geometric center (`Pos` for flush TL is `1.5`, not centered `2.5`). Size is forced to 3×3. Known cistern GUIDs (19753 / 29526) always win over catalog `blocker_min`. GUID-swap re-anchors Pos. **Load-time migrate** rewrites legacy centered `Pos` (road-flush heuristic / unmarked → decentered) and marks `RusticusCisternPivot`; open sets dirty so Save persists the fix. CLI: `cargo run -- --fix-cisterns <dir|pack.json>` batch-rewrites packs.
- Ghost roads after naïve Y-reflect (full mesh wipe before rewrite)
- Inverted tile rects after Y-up flip (footprints/roads invisible)
- Cistern `Variation=0` rejected by game — cisterns omit Variation
- Half-tile aqueduct stubs / tower spam — centre-to-centre coalesce + MaxGround over roads
- Half-tile paste offset (clipboard uses footprint top-left deltas)
- PlaceRect grid sized by clipboard group span (not primary footprint alone)
- Delete removes selected roads as well as buildings
- Badge colors: ≥100% always green for seeds and affected peers alike

### Notes

- Game blueprints often store only the T1 residence GUID; higher tiers may not round-trip from in-game stamps.
- `_gamedata/` remains local-only (regenerate from your game install).

## [0.1.0] — initial snapshot

- Stamp pack open/edit/save (FileDB V3 round-trip)
- Building palette, coverage over roads, production-chain panel
- ComplexOwner / farm modules, library, build menu, radial actions
- Repo hygiene: no unpacked game UI / catalogs on GitHub
