# 🌈 Orbital ARMv7 build notes

## 🌈 Portability audit

The core Orbital compositor/display implementation currently contains no
architecture-specific inline assembly or x86-only module selection. The main
H3 compile-time concerns are the Redox target/toolchain and the third-party
crate graph, not a known ARM instruction dependency in Orbital's source.

The crate's Redox display path uses `graphics-ipc` and the DRM interface.
That is architecture-neutral at the Rust source level, but the H3 runtime
still requires a working Redox DRM/display provider and a framebuffer or GPU
device. This repository does not add that driver.

## 🌈 Feature split for initial H3 build

The `wayland` frontend is optional in `Cargo.toml`. The Redox recipe now
builds ARMv7 with `--no-default-features`, retaining Orbital's native Redox
graphics/client path while deferring the optional Smithay/Wayland frontend.
Other architectures keep the existing default feature set.

The GitLab CI adds a `redoxer build --no-default-features` compile check so
the minimal path is exercised independently of the full default-feature
test.

## 🌈 Fork dependencies

- The crate's repository metadata points to `danimesq/orbital`.
- `graphics-ipc` and `inputd` are fetched from `danimesq/base` at the
  explicit revision `4e9c7c4b7eff2a4b2637b94a599b75feda662527`.
- `Cargo.lock` pins all five transitive packages from that same base commit
  (`common`, `daemon`, `graphics-ipc`, `inputd` and `scheme-utils`),
  keeping `cargo --locked` aligned with the fork URL and revision.
- `redox-log` remains on its upstream repository because no
  `danimesq/redox-log` fork exists in the current account repositories.
- `orbclient` remains a crates.io dependency; no maintained fork is assumed.

## 🌈 What this does not prove

This preparation does not prove that the crate compiles for ARMv7 today.
The Redox Rust target and target-specific relibc/GCC sysroot are still
prerequisites. The minimum build command, once that toolchain is installed,
is:

```sh
TARGET=armv7-unknown-redox redoxer build --no-default-features
```

Nor does a successful compile prove that Orbital can start on the H3. Runtime
acceptance requires a working DRM/display scheme and input devices. The H3
kernel's current interrupt proof is not yet a graphics-driver proof.
