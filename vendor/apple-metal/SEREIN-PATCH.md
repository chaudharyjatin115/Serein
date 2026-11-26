# macOS 15 SDK and Command Line Tools compatibility

Source: crates.io `apple-metal` 0.9.0, upstream commit `82b461e08b80f6dd8631876f1e201301c15f31f0`. Original registry archive SHA-256: `0d9d69a493f77b6e46d0cfa3ceee063d415109472eddec46bf1211d5faa7871f`. Retains upstream source, manifest provenance, and MIT/Apache-2.0 licenses.

`State.swift` uses `MTLSamplerReductionMode` and `MTLSamplerDescriptor.lodBias` inside an `if #available(macOS 26.0, *)` block without a compile-time SDK check, which breaks builds against the macOS 15 SDK. `build.rs` also only searched the full Xcode toolchain directory for Swift runtime libraries, missing `{xcode-select -p}/usr/lib/swift/macosx` on Command Line Tools hosts when linking on `x86_64-apple-darwin`.

`build.rs` now checks `xcrun --sdk macosx --show-sdk-version` and passes `-DAPPLE_METAL_HAS_MACOS26_SDK` only on SDK 26+, and adds the Command Line Tools Swift library path when present. `State.swift` wraps the macOS 26 sampler properties in `#if APPLE_METAL_HAS_MACOS26_SDK`. Upstream `Cargo.lock` and `.cargo-ok` are omitted because the workspace lockfile controls resolution.

Remove this patch once an upstream `apple-metal` release gates macOS 26 SDK symbols at compile time and searches Command Line Tools Swift library paths.
