# Marginalia Simulator Architecture

## Core Shape

Marginalia should treat the simulator as a PlatformIO native library dependency. The firmware keeps its production code
paths. The simulator provides host implementations for hardware and networking seams.

```text
marginalia-firmware
├── src/
├── lib/
└── platformio.ini [env:simulator]
        │
        ▼
marginalia-simulator
├── HAL shims
├── display window
├── host-backed storage
├── host-backed network
└── run target
```

## Host Services

### Display

- SDL2 window
- grayscale framebuffer
- X4 default size
- X3 mode via build flag
- simple full-refresh rendering first

### Input

- arrow keys for navigation buttons
- Return for confirm
- Escape for back
- `P` for power
- `S` for simulated sleep

### Storage

Map firmware paths to a local folder:

```text
fs_/
├── books/
├── .crosspoint/
└── .marginalia/
    ├── inbox/
    ├── packages/
    ├── package-state/
    └── staging/
```

The package manager milestone depends on this mapping.

### Network

Expose firmware web routes on localhost:

- HTTP: `http://127.0.0.1:8080/`
- WebSocket: `ws://127.0.0.1:8081/`

The first network goal is the package manager, not full browser/WebDAV parity.

## Package-Specific Test Flow

1. Start simulator.
2. Open `http://127.0.0.1:8080/packages`.
3. Upload a folder from `marginalia-examples`.
4. Confirm it appears in `fs_/.marginalia/inbox`.
5. Install it.
6. Confirm it moves to `fs_/.marginalia/packages`.
7. Toggle enabled state.
8. Confirm `fs_/.marginalia/package-state/<id>.json` updates.
9. Uninstall it.

## Clean-Room Boundary

Do not copy source from unlicensed simulator implementations. Acceptable inputs:

- public behavior observed through docs and CLI usage
- firmware compile errors produced by our own build attempts
- independently written shims matching Marginalia's codebase needs

If upstream licensing changes, revisit this boundary.
