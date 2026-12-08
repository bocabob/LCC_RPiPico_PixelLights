# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

See [../LCC_RPiPico_Common/LCC_NODE_STANDARD.md](../LCC_RPiPico_Common/LCC_NODE_STANDARD.md) for cross-project conventions (toolchain, board versioning, dual-core contract, CDI/EEPROM handling, naming). This file documents only what is specific to this node.

## Build Environment

- **Board family/revision**: Node board family — `LCC_BOARD_NODE_V30` (the generic v3.0 Node board) is current (`ProjectConfig.h`); v2.5–v2.9 supported
- **Node Standard revision**: 33 (`StandardVersion.h`); SNIP software version 33.1 (§7.3). `CDI.xml`'s `<softwareVersion>` mirrors it, so a new patch or revision changes both and regenerates `_cdi_data[]`
- No display driver (this node has no display)
- No project-specific libraries beyond the family standard (`ACAN2517`, `I2C_eeprom`, `NeoPixelBus`, `Wire`); the firmware upgrade uses the core's `LittleFS` and `PicoOTA`
- Tools > Flash Size must be "4MB (Sketch: 2MB, FS: 2MB)": `node_firmware.cpp` stops the build otherwise (§10.1)

## Architecture

This is an OpenLCB (LCC) node that controls up to four NeoPixel LED strings (up to 20 pixels each). It translates LCC events received over CAN into per-pixel/per-channel lighting effects, group on/off, luminosity changes, and time-based scheduling driven by the LCC broadcast fast clock.

### Key Module Responsibilities

| File | Role |
|---|---|
| [LCC_RPiPico_PixelLights.ino](LCC_RPiPico_PixelLights.ino) | Entry point, node init, consumer/producer registration, serial CLI |
| [NPlights.cpp](NPlights.cpp) | NeoPixel string/group effects, scheduling, luminosity |
| [callbacks.cpp](callbacks.cpp) | OpenLCB event handlers (consumed/produced), fast clock receive, 100ms timer |
| [config_mem_helper.cpp](config_mem_helper.cpp) | I2C EEPROM config storage, CDI-driven memory map; `static_assert`s `config_mem_t` against `cdi_layout.h` |
| [cdi_layout.h](cdi_layout.h) | Generated from `CDI.xml` by `cdi_to_c_array.py --layout`; never edited by hand |
| [node_firmware.cpp](node_firmware.cpp) | Firmware upgrade over LCC (§10.1): image checks, identity marker, console `f` |
| [node_watchdog.cpp](node_watchdog.cpp) | Hardware watchdog over both loops (§8.1), console `w`/`W0`/`W1` |
| [src/pico/rpi_pico_can_drivers.cpp](src/pico/rpi_pico_can_drivers.cpp) | This node's CAN driver (§10.2), not vendored library code |
| [BoardSettings.h](BoardSettings.h) | All hardware pin and storage definitions |
| [NodeConfig.h](NodeConfig.h) | Functional pin assignment layer (NeoPixel_PinA/B/C/D, button pins) |

### Key Data Flow

1. **Lighting control**: LCC consumed event (string/group on/off/toggle, effect, luminosity) → `callbacks.cpp` → `NPlights.cpp`
2. **Time-based scheduling**: LCC broadcast fast-clock event → `callbacks.cpp` → `NPlights.cpp` group schedule check → on/off per group

### Important Implementation Notes

- Dual-core: Core 0 runs LCC/CAN stack; Core 1 runs NeoPixel pixel processing
- `MAX_STRINGS` (4) and `MAX_LIGHTS` (20) in `BoardSettings.h` are also duplicated in `NPlights.cpp` and the `.ino` — keep all three in sync if changed, and update the event table accordingly
- Node ID range `05.01.01.01.94.xx` (Bob Gamble / Southern Piedmont)
- Implements the protected NVM node identity block described in the standard's §7.1 (`NodeIdentity.h`/`.cpp`, `CONFIG_MEM_SIZE` reduced to `32704`, `'N'`/`'Y'` serial provisioning commands) — now also implemented identically in Turntable, Roundhouse, and Clock_Lights.
- `LCC_BOARD_NODE_V30` (generic v3.0 Node board) is now selectable in `ProjectConfig.h`; the existing `NodeConfig.h` button defines (`BLUE_BUTTON_PIN`/`GOLD_BUTTON_PIN`) are `#ifndef`-guarded since the v3.0 board header defines them directly (gp5/gp28) unlike earlier Node boards.
- **A `CDI.xml` change regenerates two files** with `cdi_to_c_array.py` (§7): `_cdi_data[]` in `openlcb_user_config.c` (splice the rows) and `cdi_layout.h` (written whole). Change `config_mem_t` to match: the `static_assert`s stop the build until struct and CDI agree. Bump `EEPROM_VERSION`; for a change that only appends settings at the end, `EEPROM_VERSION_APPENDED_FROM`/`EEPROM_APPENDED_ADDR` in `BoardSettings.h` keep the configuration (§7.1). The event states, not in the CDI, sit after it at `CDI_SPACE_253_END` (3700).
- **The watchdog resets the board 3 s after either loop stops.** Anything new that stays in one turn of `loop()` or `loop1()` for over a second must call `NodeWatchdog_feed()` as it goes. Console `w` shows the longest turn of each loop.
- **Firmware upgrade:** `NodeFirmware_hold()` is the default no-op here; the lights keep running during an upgrade. The image's identity marker comes from `NODE_SNIP_MANUFACTURER`/`NODE_SNIP_MODEL` (`openlcb_user_config.h`) and the board selection, so a build that changes either is refused over LCC by a node still running the build before it: load that one over USB.
- **Vendored OpenLcbCLib** (`src/openlcb/`, `src/drivers/canbus/`, upstream `76957356`): don't change it to suit this node; a genuine library error is the one exception, under §10's rules (minimal, marked, ledger in `upstream_fixes/README.md`, sent upstream when the user says so).
- Node-specific console commands (§11): `t` shows the fast clock's time, `q` sends a fast clock query.
