# Marginalia Simulator

Desktop simulator roadmap and host runtime for Marginalia firmware.

The goal is to run Marginalia firmware flows on macOS and Linux without flashing an Xteink device. This repo starts as a
clean-room simulator plan because the existing CrossPoint simulator does not currently declare a license. We can still
learn from its public interface shape, but Marginalia-owned code should be implemented here deliberately.

## Target Capabilities

- Native PlatformIO environment for `marginalia-firmware`
- SDL2 e-ink framebuffer window
- Xteink X4 default panel, with X3 switch
- Host-backed SD card folder at `fs_/`
- Keyboard mapping for reader buttons
- Host-backed HTTP/WebSocket shims for the web file/package manager
- OTA and firmware flashing stubs that are non-destructive on desktop
- Package store inspection for `/.marginalia/inbox`, `/.marginalia/packages`, and `/.marginalia/package-state`

## First Milestone

The first useful simulator does not need full reader rendering. It should compile enough of the firmware to exercise:

1. boot to home/settings
2. web server on localhost
3. `/packages` web package manager
4. upload/install/enable/disable/uninstall package folders against a host-backed `fs_/`

That makes the simulator directly useful for the Marginalia package ecosystem before package execution exists.

## Relationship To `uxjulia/crosspoint-simulator`

`uxjulia/crosspoint-simulator` demonstrates the right category of tool: native PlatformIO build, SDL2 display, host
storage, host network shims, and simulator-specific compatibility stubs. This repo should not copy its source while it
has no explicit license. If licensing is clarified later, we can decide whether to fork, vendor, or port pieces with
attribution.

## Proposed Firmware Integration

The firmware should eventually grow a simulator environment similar to:

```ini
[env:simulator]
platform = native
build_flags =
  -std=gnu++2a
  !sdl2-config --cflags --libs
  -DSIMULATOR
  -DMARGINALIA_SIMULATOR
  -DCROSSPOINT_VERSION=\"dev-simulator\"
  -DENABLE_SERIAL_LOG
  -DLOG_LEVEL=2
lib_deps =
  simulator=https://github.com/marginalia-os/marginalia-simulator
```

The simulator library should own host shims. The firmware repo should only need small `#ifdef SIMULATOR` boundaries where
hardware behavior cannot be represented cleanly through existing HAL classes.
