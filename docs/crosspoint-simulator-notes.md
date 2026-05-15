# CrossPoint Simulator Notes

Observed from `uxjulia/crosspoint-simulator` on May 15, 2026.

Useful concepts:

- PlatformIO native `platform = native` environment
- SDL2 display backend
- host-backed `fs_/` storage folder
- host-backed HTTP fetching and web server shims
- non-destructive OTA/flashing stubs
- simulator-specific `run_simulator` PlatformIO target
- X4 default panel with optional X3 build flag
- compatibility patches for firmware assumptions that differ on 64-bit hosts

Marginalia-specific differences:

- package manager flows should be first-class from milestone one
- simulator storage must include `/.marginalia/*`
- future package runtime tests should run without flashing hardware
- implementation should avoid copying source until licensing is explicit
