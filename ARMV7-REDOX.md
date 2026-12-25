# Redox ARMv7 Orbital porting notes

This document tracks the work needed to validate Orbital, the Redox display
server, window manager, and compositor, on ARMv7-A / AArch32. The initial
physical target is the Allwinner H3 / Cortex-A7 Orange Pi One, with QEMU used
for early integration.

## Project dependencies and architecture-sensitive checks

Orbital depends on Redox graphics and input services from `base`, OrbClient,
Redox syscall/scheme/event interfaces, and graphics-related crates. These
components must be tested together on AArch32.

The manifest currently pins `ab_glyph_rasterizer` with a comment about
improper x86 CPU feature detection. This is a reminder to validate CPU feature
detection and fallback behavior on ARM, rather than assuming that a workaround
for x86 is sufficient for Cortex-A7.

## Porting and validation checklist

- Build Orbital and its dependency graph for the Redox ARMv7 target.
- Verify the graphics and input services supplied by `danimesq/base` and the
  Redox-specific OrbClient backend on AArch32.
- Confirm which display backend is available on H3; do not assume that a PC
  DRM/KMS device exists on the Orange Pi One.
- Validate display mode discovery, framebuffer or DRM setup, buffer layout,
  pixel formats, synchronization, and input event delivery.
- Audit CPU feature detection and font rasterization dependencies for ARMv7.
- Test window creation, compositor redraw, focus, launcher, background,
  keyboard, pointer, and application lifecycle in QEMU before physical-board
  testing.
- On the Orange Pi One, select a display mode from EDID and avoid hardcoding
  1080p; use the currently documented fallback order up to 1280x720.

## Status

**Orbital's Redox ARMv7 path is not yet validated.** A successful build of
Orbital alone is insufficient: its graphics, input, display, and userspace
dependencies must work together in the target image.
