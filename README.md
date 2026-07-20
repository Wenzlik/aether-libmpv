# aether-libmpv

A **Lua-free** build of `libmpv` (LGPL) as an `xcframework`, used by [Aether](https://aetherplayer.com)'s **Mac App Store** build.

## Why
MPVKit's stock macOS `libmpv` links **LuaJIT**, which JIT-compiles executable memory at runtime. The Mac App Store's hardened runtime forbids unsigned executable memory, so a LuaJIT-linked `libmpv` is killed on playback (`OS_REASON_CODESIGNING` — "app is damaged"). This build disables Lua — matching MPVKit's iOS/tvOS/visionOS builds — so it runs on the Mac App Store.

## Provenance
Built from [mpvkit/MPVKit](https://github.com/mpvkit/MPVKit) @ **0.41.0** (LGPL variant), with the macOS build flag changed from `-Dlua=luajit` to `-Dlua=disabled` and the `Libluajit` dependency dropped. All other components (FFmpeg, libplacebo, libass, dav1d, …) are the stock MPVKit 0.41.0 LGPL builds.

## License
`libmpv` and `FFmpeg` are **LGPL-2.1-or-later**. Corresponding source and build scripts: <https://github.com/mpvkit/MPVKit> (this artifact is that project built with `-Dlua=disabled` for macOS). Third-party license notices: see MPVKit's `THIRD_PARTY_NOTICES`.

## Use (SwiftPM)
Each release hosts `Libmpv.xcframework.zip` (all Apple-platform slices; the macOS slice is Lua-free). Consume via `.binaryTarget(name: "Libmpv", url: "<release-asset-url>", checksum: "<sha256>")`.
