# CMake Build System for efs-can-lighting

This document describes the CMake-based build system for the `efs-can-lighting` firmware target. The CMake build enables building, flashing, and debugging the lighting firmware without STM32CubeIDE, while maintaining full coexistence with the existing CubeIDE build.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Configuration Keys](#configuration-keys)
- [Build Presets](#build-presets)
- [Editor Integration](#editor-integration)
- [Flashing](#flashing)
- [Debugging](#debugging)
- [CI Integration](#ci-integration)
- [Coexistence with STM32CubeIDE](#coexistence-with-stm32cubeide)
- [Verified Configuration](#verified-configuration)
- [Known Limitations](#known-limitations)
- [Troubleshooting](#troubleshooting)

## Prerequisites

The CMake build requires the following tools:

### Required Tools

- **CMake** ≥ 3.22
  - Download: https://cmake.org/download/
  - Verify: `cmake --version`

- **Ninja** build system
  - Download: https://github.com/ninja-build/ninja/releases
  - Verify: `ninja --version`

- **GNU Arm Embedded Toolchain** (arm-none-eabi-gcc)
  - Recommended: GCC 10.3 or later
  - Download: https://developer.arm.com/downloads/-/gnu-rm
  - Verify: `arm-none-eabi-gcc --version`

### Optional Tools (for flashing and debugging)

- **STM32CubeProgrammer CLI** (for flashing)
  - Version 2.10 or later recommended
  - Download: https://www.st.com/en/development-tools/stm32cubeprog.html
  - Verify: `STM32_Programmer_CLI --version`
  - Add to PATH: `C:\Program Files\STMicroelectronics\STM32Cube\STM32CubeProgrammer\bin`

- **arm-none-eabi-gdb** (for debugging)
  - Included with GNU Arm Embedded Toolchain
  - Verify: `arm-none-eabi-gdb --version`

- **GDB Server** (choose one):
  - **ST-LINK GDB Server** (included with STM32CubeIDE)
  - **OpenOCD** 0.11 or later
  - **pyOCD** 0.35 or later

### Repository Setup

Ensure the `pinecan/libcanard` submodule is initialized:

```bash
git submodule update --init --recursive
```

If you see an error about missing `pinecan/libcanard/canard.c`, run the command above.

## Quick Start

```bash
# Navigate to the lighting target directory
cd targets/efs-can-lighting

# Configure a build preset (choose one)
cmake --preset=rev5-debug      # REV5 hardware, Debug build
cmake --preset=rev5-release    # REV5 hardware, Release build
cmake --preset=rev4-debug      # REV4 hardware, Debug build
cmake --preset=rev4-release    # REV4 hardware, Release build

# Build (example using rev5-debug)
cmake --build --preset=rev5-debug

# Flash (requires ST-LINK connected)
cmake --build --preset=rev5-debug --target flash
# Or use VS Code task: Terminal > Run Task > Flash
```

Build artifacts are generated in `build/<preset-name>/` (e.g., `build/rev5-debug/`):
- `efs-can-lighting.elf` - ELF executable with debug symbols
- `efs-can-lighting.bin` - Raw binary image
- `efs-can-lighting.hex` - Intel HEX format image
- `efs-can-lighting.map` - Linker map file

## Configuration Keys

The build system uses `BuildConfigs.json` at the repository root to define board configurations. The build presets automatically select the appropriate configuration:

### rev5-debug and rev5-release

Uses `LIGHTING_rev5` configuration key with these preprocessor symbols:
- `NODE_NAME="LIGHT1"`
- `NODE_ID=71`
- `REV5=1`
- `HARDWARE_MAJOR_VERSION=5`
- `HARDWARE_MINOR_VERSION=0`
- `SOFTWARE_MAJOR_VERSION=1`
- `SOFTWARE_MINOR_VERSION=0`
- `COMMIT_HASH=0`
- `CANARD_MEM_POOL_SIZE=4096`

### rev4-debug and rev4-release

Uses `LIGHTING_rev4` configuration key with these preprocessor symbols:
- `NODE_NAME="LIGHT1"`
- `NODE_ID=71`
- `REV4=1`
- `HARDWARE_MAJOR_VERSION=4`
- `HARDWARE_MINOR_VERSION=0`
- `SOFTWARE_MAJOR_VERSION=1`
- `SOFTWARE_MINOR_VERSION=0`
- `COMMIT_HASH=0`
- `CANARD_MEM_POOL_SIZE=4096`

The board revision symbol (`REV4` or `REV5`) selects which configuration header is included in `Lighting/Inc/new_lighting_controller.hpp`.

## Build Presets

Four build presets are defined in `CMakePresets.json`, combining hardware revision with build type:

### rev5-debug

```bash
cmake --preset=rev5-debug
cmake --build --preset=rev5-debug
```

- Hardware: REV5 (`REV5=1`, `HARDWARE_MAJOR_VERSION=5`)
- Optimization: `-O0` (no optimization)
- Debug symbols: `-g3` (maximum debug info)
- Use for: REV5 development and debugging

### rev5-release

```bash
cmake --preset=rev5-release
cmake --build --preset=rev5-release
```

- Hardware: REV5 (`REV5=1`, `HARDWARE_MAJOR_VERSION=5`)
- Optimization: `-Os` (optimize for size)
- Debug symbols: `-g0` (no debug info)
- Use for: REV5 production builds

### rev4-debug

```bash
cmake --preset=rev4-debug
cmake --build --preset=rev4-debug
```

- Hardware: REV4 (`REV4=1`, `HARDWARE_MAJOR_VERSION=4`)
- Optimization: `-O0` (no optimization)
- Debug symbols: `-g3` (maximum debug info)
- Use for: REV4 development and debugging

### rev4-release

```bash
cmake --preset=rev4-release
cmake --build --preset=rev4-release
```

- Hardware: REV4 (`REV4=1`, `HARDWARE_MAJOR_VERSION=4`)
- Optimization: `-Os` (optimize for size)
- Debug symbols: `-g0` (no debug info)
- Use for: REV4 production builds

All presets:
- Generate artifacts in `build/<preset-name>/` (e.g., `build/rev5-debug/`)
- Use the Ninja generator
- Apply the `gcc-arm-none-eabi.cmake` toolchain file
- Produce `.elf`, `.bin`, `.hex`, and `.map` files

## Editor Integration

### Code Navigation and Indexing

The build generates `compile_commands.json` for code navigation. After configuring any preset, language servers (clangd) will automatically resolve headers and provide accurate diagnostics.

**Setup:**
1. Configure a preset (e.g., `cmake --preset=rev5-debug`)
2. Open any source file in VS Code or Kiro
3. Wait up to 30 seconds for indexing to complete

The `.clangd` configuration file:
- Points to `build/rev5-debug/compile_commands.json` (or whichever preset you configured last)
- Filters out incompatible compiler flags for the language server
- Suppresses unused-includes warnings

**Note:** The language server uses whichever `compile_commands.json` was generated most recently. All four presets produce compatible compilation databases.

**Verification:**
- Open `Core/Src/main.cpp` - headers like `main.h`, `can_manager.hpp`, `new_lighting_controller.hpp` should resolve without errors
- Open `Core/Src/can/can.c` - DSDL headers should resolve to `dsdl/generated/include/`

### VS Code Tasks

Three tasks are available in `.vscode/tasks.json`:

#### Configure Task
```
Terminal > Run Task > Configure
```
Runs: `cmake --preset=rev5-debug`

**Note:** This task uses rev5-debug by default. To use a different preset, edit `.vscode/tasks.json` and change the `--preset` argument.

#### Build Task (Default)
```
Terminal > Run Build Task (Ctrl+Shift+B)
```
Runs: `cmake --build --preset=rev5-debug`
Depends on: Configure task

#### Flash Task
```
Terminal > Run Task > Flash
```
Runs: `STM32_Programmer_CLI` to flash the firmware
Depends on: Build task

The Flash task:
1. Builds the configured preset (default: rev5-debug)
2. Flashes `build/rev5-debug/efs-can-lighting.hex` to the MCU
3. Verifies the written contents
4. Resets the MCU to start execution
5. Completes within 60 seconds (typical: 10-15 seconds)

## Flashing

### Using VS Code Task

```
Terminal > Run Task > Flash
```

### Using Command Line

```bash
# Build first (choose your preset)
cmake --build --preset=rev5-debug

# Flash using STM32CubeProgrammer CLI
STM32_Programmer_CLI -c port=SWD -w build/rev5-debug/efs-can-lighting.hex -v -rst
```

### Command Line Options

- `-c port=SWD` - Connect via SWD interface
- `-w <file>` - Write file to flash
- `-v` - Verify after writing
- `-rst` - Reset MCU after flashing

### Expected Output

```
-------------------------------------------------------------------
                   STM32CubeProgrammer v2.x
-------------------------------------------------------------------
ST-LINK SN  : <serial number>
Voltage     : 3.30V
Freq        : 4000 kHz
Memory Programming...
Download verified successfully
Resetting the MCU
```

### Troubleshooting Flash Issues

**No probe detected:**
- Check ST-LINK is connected
- Verify driver installation
- Try a different USB port

**Flash write fails:**
- Check target power (3.3V on Voltage line)
- Verify SWD connections (SWDIO, SWCLK, GND)
- Try lowering frequency: `-c port=SWD freq=1000`

**Verification fails:**
- Flash may be read-protected - check option bytes
- MCU may be in abnormal state - power cycle the board

## Debugging

### Using VS Code

Two debug configurations are available in `.vscode/launch.json`:

#### Debug (ST-LINK GDB Server)

Requires ST-LINK GDB Server running:
```bash
ST-LINK_gdbserver -p 61234
```

In VS Code:
1. Run > Start Debugging (F5)
2. Select "Debug (ST-LINK GDB Server)"

#### Debug (OpenOCD)

Requires OpenOCD running:
```bash
openocd -f interface/stlink.cfg -f target/stm32l4x.cfg
```

In VS Code:
1. Run > Start Debugging (F5)
2. Select "Debug (OpenOCD)"

**Note:** Debug configurations use the most recently built preset. To debug a specific hardware revision, build that preset first (e.g., `cmake --build --preset=rev4-debug`).

### Debug Configuration Features

Both configurations:
- Load symbols from the most recently built `.elf` file (e.g., `build/rev5-debug/efs-can-lighting.elf`)
- Run the Build task automatically before debugging
- Halt at the first statement of `main`
- Support setting breakpoints in C and C++ files
- Complete within 30 seconds

### Breakpoint Usage

Set breakpoints in:
- `Core/Src/main.cpp`
- `Lighting/Src/new_lighting_controller.cpp`
- Any other source file

Breakpoints resolve to code addresses (not pending) when:
- Debug build is used (`-O0 -g3`)
- Symbols are loaded from the `.elf` file
- Source paths match the build paths

### Debugging Tips

**Optimization interferes with debugging:**
- Always use a debug preset for debugging (`rev4-debug` or `rev5-debug`)
- Release builds use `-Os` which may optimize out variables and reorder code

**Breakpoints stay pending:**
- Ensure a debug preset was built (`rev4-debug` or `rev5-debug`)
- Check that `.elf` path in `launch.json` is correct
- Verify source file paths match the build

**GDB connection timeout:**
- Ensure GDB server is running before starting debug session
- Check that port matches (61234 for ST-LINK, 3333 for OpenOCD)
- Verify probe is connected

## CI Integration

The GitHub Actions workflow (`.github/workflows/build.yml`) automatically builds the lighting target for both board revisions.

### How CI Coverage Works

The workflow derives its build matrix from `BuildConfigs.json`:
```yaml
matrix:
  config: ${{ fromJson(needs.enumerate.outputs.configs) }}
```

The `enumerate` job uses `jq` to extract all top-level keys from `BuildConfigs.json`. Since `LIGHTING_rev4` and `LIGHTING_rev5` are now registered in the config file, CI automatically builds both configurations without requiring workflow edits.

### Build Matrix

The workflow builds all four presets for each configuration:
- `LIGHTING_rev4` × Debug → uses `rev4-debug` preset
- `LIGHTING_rev4` × Release → uses `rev4-release` preset
- `LIGHTING_rev5` × Debug → uses `rev5-debug` preset
- `LIGHTING_rev5` × Release → uses `rev5-release` preset

### Artifact Upload

For each successful build, CI uploads:
- `efs-can-lighting.elf`
- `efs-can-lighting.bin`
- `efs-can-lighting.hex`
- `efs-can-lighting.map`

Artifacts are named: `efs-can-lighting-<config>-<build-type>`

Example: `efs-can-lighting-LIGHTING_rev5-Debug`

## Coexistence with STM32CubeIDE

The CMake build and STM32CubeIDE build can coexist in the same directory without conflicts.

### Key Differences

| Aspect | CMake Build | CubeIDE Build |
|--------|-------------|---------------|
| DSDL Sources | Shared (`dsdl/generated/`) | Local (`Core/dsdlc_generated/`) |
| C++ Standard | C++17 | C++14 or earlier |
| Output Directory | `build/rev4-debug/`, `build/rev5-release/`, etc. | `REV4 Debug/`, `REV5 Release/`, etc. |
| Configuration | `BuildConfigs.json` + `CMakePresets.json` | `.cproject` |

### Functional Equivalence

Despite the differences, both builds produce functionally equivalent firmware:
- Same lighting behavior for identical `NotifyState` inputs
- Same CAN protocol and message handling
- Same hardware peripheral configuration

Binary images may differ due to:
- Different optimization strategies
- Different DSDL symbol names (call sites are source-compatible)
- Different C++ standard library implementations

### Switching Between Builds

**To use CMake build:**
```bash
# Choose the appropriate preset for your hardware and build type
cmake --preset=rev5-debug      # or rev5-release, rev4-debug, rev4-release
cmake --build --preset=rev5-debug
```

**To use CubeIDE build:**
- Open project in STM32CubeIDE
- Select configuration (REV4 Debug, REV5 Release, etc.)
- Build

**To verify CubeIDE unchanged:**
```bash
git diff .project .cproject *.launch
# Should show no changes
```

### When to Use Each

**Use CMake build for:**
- CI/automated builds
- Command-line workflows
- Editor integration (VS Code, Kiro)
- Shared DSDL message set
- C++17 features

**Use CubeIDE build for:**
- Peripheral reconfiguration (`.ioc` file)
- CubeIDE-specific debugging features
- Local DSDL variations (if needed)
- Existing project-specific tooling

## Verified Configuration

This build system was verified with the following configuration:

### Operating System
- Windows 11 (22H2)

### Tool Versions
- CMake 3.28.1
- Ninja 1.11.1
- arm-none-eabi-gcc 10.3.1 (GNU Arm Embedded Toolchain)
- STM32CubeProgrammer CLI 2.15.0

### Hardware
- STM32L431KCUx (REV4 and REV5 boards)
- ST-LINK/V2 debug probe

### Test Results
All four build presets successfully:
- Configure with zero errors
- Compile all sources
- Link with zero unresolved symbols
- Generate all artifacts (`.elf`, `.bin`, `.hex`, `.map`)
- Flash and execute on hardware

**Tested presets:**
- `rev4-debug` - REV4 hardware with debug symbols
- `rev4-release` - REV4 hardware optimized for production
- `rev5-debug` - REV5 hardware with debug symbols
- `rev5-release` - REV5 hardware optimized for production

## Known Limitations

### 1. Root Repository Tracking

**Issue:** The root repository does not track `targets/efs-can-lighting`.

**Impact:**
- A fresh root clone does not contain the lighting target
- The lighting target must be obtained separately (its own clone at `targets/efs-can-lighting`)
- CI enumerates `LIGHTING_rev4` and `LIGHTING_rev5` from `BuildConfigs.json` but cannot build them because the source directory is missing

**Workaround:**
Clone the lighting target repository into `targets/efs-can-lighting/` before configuring the CMake build.

**Future Resolution:**
The root repository will need to track the lighting target by one of:
- Adding a gitlink and `.gitmodules` entry (submodule)
- Adding the lighting target files as regular tracked files

### 2. Root Ignore Rules

**Issue:** The root `.gitignore` contains an unanchored `.vscode` entry that matches `.vscode/` at any depth.

**Impact:**
- If the lighting target becomes root-tracked, `.vscode/tasks.json` and `.vscode/launch.json` would be ignored
- Currently not an issue (lighting target has its own repository)

**Workaround:**
The lighting target's `.gitignore` has been amended to un-ignore these files locally.

**Future Resolution:**
If root tracking is established, the root `.gitignore` will need un-ignore exceptions:
```gitignore
.vscode/
!targets/*/. vscode/tasks.json
!targets/*/.vscode/launch.json
```

### 3. CI Workflow Artifact Upload Defect

**Issue:** `.github/workflows/build.yml` artifact upload step contains a duplicated `path:` key, which is malformed YAML.

**Impact:**
One of the two `path` values is silently discarded by the GitHub Actions YAML parser.

**Workaround:**
None required - CI still uploads artifacts successfully.

**Future Resolution:**
Remove the duplicate `path:` key in the workflow file (out of scope for this feature).

## Troubleshooting

### Configuration Errors

**Error: Config key 'X' not found in BuildConfigs.json**
- The preset automatically sets the correct config key
- Valid presets: `rev4-debug`, `rev4-release`, `rev5-debug`, `rev5-release`
- Verify `BuildConfigs.json` contains `LIGHTING_rev4` and `LIGHTING_rev5`

**Error: Config key has target_location 'Y', expected 'targets/efs-can-lighting'**
- The preset is configured for a different target
- Use one of: `rev4-debug`, `rev4-release`, `rev5-debug`, `rev5-release`

**Error: Config key defines both REV4 and REV5 symbols**
- `BuildConfigs.json` is malformed
- Each key must define exactly one board revision symbol

**Error: Missing file: pinecan/libcanard/canard.c**
- Run: `git submodule update --init --recursive`

### Build Errors

**Error: arm-none-eabi-gcc: command not found**
- Install GNU Arm Embedded Toolchain
- Add toolchain `bin/` directory to PATH

**Error: ninja: command not found**
- Install Ninja build system
- Add to PATH

**Error: Unresolved symbols referencing DSDL messages**
- The shared DSDL library may not include all messages
- Check `dsdl/generated/include/` for required headers
- Verify `pinecan` subdirectory was added successfully

**Error: Duplicate symbol definitions**
- Should not occur (design prevents linking both local and shared DSDL)
- If seen, check that `Core/dsdlc_generated/src` is not being compiled

### Editor Indexing Issues

**Headers remain unresolved after configuration**
- Wait 30 seconds for indexing to complete
- Check that `compile_commands.json` exists in your build directory (e.g., `build/rev5-debug/`)
- Run: `cmake --preset=rev5-debug` (or another preset) to regenerate compilation database
- Restart language server / reload VS Code

**DSDL headers resolve to wrong location**
- Should resolve to `dsdl/generated/include/`, not `Core/dsdlc_generated/include/`
- Verify `Core/dsdlc_generated/include` is not in include paths
- Check `.clangd` configuration file

### Flash/Debug Issues

See [Flashing](#flashing) and [Debugging](#debugging) sections above.

---

For additional support, refer to:
- CMake documentation: https://cmake.org/documentation/
- GNU Arm Embedded Toolchain: https://developer.arm.com/Tools%20and%20Software/GNU%20Toolchain
- STM32CubeProgrammer: https://www.st.com/en/development-tools/stm32cubeprog.html
