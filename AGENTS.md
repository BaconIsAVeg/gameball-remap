# Agent Guide for Gameball Remap

This document provides coding agents with essential information about the Gameball Remap codebase.

## Project Overview

A lightweight C program for remapping mouse buttons on a Gameball trackball. Uses `libevdev` to create a virtual input device with custom button mappings. The program grabs the physical device and emits remapped events through a virtual device.

## Build System

### Build Commands

```bash
# Build the program
make

# Build and install system-wide (requires root)
sudo make install

# Clean build artifacts
make clean

# Show help
make help

# Uninstall (requires root)
sudo make uninstall
```

### Build Configuration

- **Compiler**: gcc
- **Flags**: `-Wall -Wextra -O2 -I/usr/include/libevdev-1.0`
- **Dependencies**: libevdev (libevdev-dev on Debian/Ubuntu)
- **Output**: Single binary `gameball-remap`
- **Install location**: `/usr/local/bin/`

### Running the Program

```bash
# Run with sudo (requires input device access)
sudo ./gameball-remap

# Or add yourself to input group and relogin
sudo usermod -aG input $USER
```

## Testing

**Note**: This project has no automated test suite. Testing is manual.

### Manual Testing Process

1. Build the program: `make`
2. Run: `sudo ./gameball-remap`
3. Test button presses match expected remappings shown in startup output
4. Test with `evtest` on the virtual device to verify events
5. Kill with Ctrl+C when done

### Finding Your Device

```bash
# List input devices
evtest

# Check /dev/input/
ls -l /dev/input/by-id/
```

## Code Style Guidelines

### File Organization

- **config.h**: All user-configurable settings, constants, and remapping definitions
- **gameball-remap.c**: Main program logic - keep this focused on event processing
- Keep functions small and single-purpose

### C Style

**Formatting:**
- Indent with 2 spaces (not tabs)
- Opening braces on same line for control structures
- K&R style for functions (opening brace on new line)
- Maximum line length: ~80 characters preferred, 120 hard limit

**Naming Conventions:**
- Functions: `snake_case` (e.g., `direction_matches`, `get_event_type`)
- Variables: `snake_case` (e.g., `remapped_wheel`, `event_handled`)
- Constants/Macros: `SCREAMING_SNAKE_CASE` (e.g., `DEFAULT_DEVICE`, `NUM_EVENT_REMAPS`)
- Structs: `snake_case` with `struct` keyword (e.g., `struct event_remap`)

**Types:**
- Use explicit unsigned types: `unsigned int` for event codes
- Use `int` for return codes and direction values
- Use `size_t` for array sizes when appropriate
- Prefer explicit types over implicit conversions

**Comments:**
- Use `//` for single-line comments
- Use `/* */` for multi-line comments and block explanations
- Document non-obvious logic and platform-specific behavior
- Include helpful examples in config.h for users

### Includes

**Order:**
1. System headers (standard C library)
2. External library headers (libevdev)
3. Local headers (config.h)

**Example:**
```c
#include <fcntl.h>
#include <stdio.h>
#include <string.h>
#include <unistd.h>

#include <libevdev/libevdev.h>
#include <libevdev/libevdev-uinput.h>

#include "config.h"
```

### Error Handling

**Principles:**
- Check all system calls and library functions for errors
- Use `perror()` for system call errors
- Use `strerror(-rc)` for libevdev errors (note: negate the error code)
- Print helpful hints for common errors (e.g., device not found)
- Clean up resources before returning on error
- Return non-zero exit codes on failure

**Pattern:**
```c
fd = open(device_path, O_RDONLY);
if (fd < 0) {
    perror("Failed to open device");
    fprintf(stderr, "Tip: Find your device with 'evtest'\n");
    return 1;
}
```

### Variables

- Declare variables at the top of functions (C89/C90 style preferred for compatibility)
- Initialize variables where possible
- Use descriptive names over abbreviations
- Keep scope as narrow as possible
- Use `const` for array definitions that shouldn't be modified

### Configuration

**All user configuration belongs in config.h:**
- Device paths
- Virtual device naming
- Event remapping arrays
- Direction constants and aliases
- Documentation for available event codes

**Never hardcode values in the main program** - use defined constants.

## Architecture Notes

### Event Flow

1. Program opens physical device (`/dev/input/eventX`)
2. Creates virtual device via uinput with same capabilities
3. Grabs physical device (prevents duplicate events)
4. Reads events from physical device in loop
5. Checks each event against remapping table
6. Emits transformed (or original) events to virtual device

### Key Components

- **event_remaps[]**: Array defining all remappings (from_code, from_direction, to_code)
- **direction_matches()**: Checks if event value matches required direction (ANY/UP/DOWN)
- **get_event_type()**: Determines EV_KEY vs EV_REL from event code
- **Main event loop**: Processes events, handles special cases (scroll->button, hi-res suppression)

### Special Handling

- **REL to KEY conversion**: Generates press+release on scroll events
- **Hi-res scroll suppression**: Blocks REL_WHEEL_HI_RES/REL_HWHEEL_HI_RES after remapping regular scroll
- **SYN_REPORT tracking**: Resets state flags at event batch boundaries

## Common Tasks

### Adding New Button Remapping

1. Edit `config.h`
2. Add entry to `event_remaps[]` array: `{FROM_CODE, ANY, TO_CODE}`
3. Rebuild: `make`
4. Test remapping

### Adding Scroll Remapping

1. Edit `config.h`
2. Add directional entry: `{REL_WHEEL, UP, BTN_SIDE}` or `{REL_HWHEEL, LEFT, BTN_BACK}`
3. Rebuild and test

### Debugging

- Use `printf()` debugging - this is a simple program
- Check startup output shows expected remappings
- Use `evtest` on virtual device to see actual events
- Check device paths are correct in config.h

## Important Notes

- **Root required**: Program needs permission to grab input devices
- **No hot-reload**: Must restart program after rebuilding
- **Device paths vary**: Users must update DEFAULT_DEVICE in config.h
- **Keep it simple**: This is intentionally minimal - avoid feature creep
- **Memory footprint**: Goal is minimal memory usage (~20KB binary)
