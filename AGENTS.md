# AGENTS of the ESP-IDF component project

## Build
The ESP32 build environment is provisioned with **eim**, the
[ESP-IDF Installation Manager](https://docs.espressif.com/projects/idf-im-ui/en/latest/cli_commands.html);
the project's `idf_component.yml` declares the minimum supported IDF version.

1. `eim list` — list installed IDF versions; the currently `eim select`ed one is
   marked (e.g. `v6.1 (selected)`) and is what the version-less build uses.
2. Build (default uses the selected version; pass a version as the 2nd argument
   and set the chip via `IDF_TARGET` for a specific cell):
   ```bash
   eim run "idf.py build"
   eim run "IDF_TARGET=esp32s3 idf.py build" v5.4
   ```
3. Flash and monitor:
   ```bash
   eim run "idf.py flash monitor"
   ```
The supported **version × chip** matrix is defined in
[`.github/workflows/build.yml`](.github/workflows/build.yml) — refer to it for
the current lists (it evolves with the project and IDF).

## Build scope
- **Simple changes** (docs, comments, example-only tweaks, or anything that does
  not touch the driver API): a single build with the current version and chip is
  enough — `eim run "idf.py build"`. Do **not** run the full matrix.
- **Full matrix** (every installed version × every supported chip, mirroring the
  CI in `.github/workflows/build.yml`): catches cross-version / cross-chip
  incompatibilities. **Never run it without the user's explicit authorization.**
  - **Decide by inspecting `git diff` first.** Review the diff against the base
    branch: if it touches anything that can affect compatibility across IDF
    versions or chips — public API headers (`include/`), the implementation
    (`src/`), `Kconfig`, `idf_component.yml`, or build files — **remind the user
    and ask for permission** to launch the full build. If the diff is limited to
    docs/comments/example-only changes, skip the prompt.
  - Also offer it proactively before a release or when the user asks to "verify
    everything".

## Success criteria
- `eim run "idf.py build"` exits 0 and produces `build/*.bin`, `build/*.elf`,
  `build/bootloader/bootloader.bin`, and `build/partition_table/partition-table.bin`.
