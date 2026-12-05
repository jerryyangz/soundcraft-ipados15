# SoundCraft for iPadOS 15.1

Same approach as `wordcraft-ipados15`: a minimal Objective-C WKWebView shell plus the
official upstream SoundCraft WebAssembly bundle.

- Native shell: `shell/` (no Swift ABI, deployment target 15.1)
- Web bundle: downloaded in CI from `storytold/soundcraft` v0.20.1
- iPadOS 15 fixes:
  - `.at()` polyfill (`patch_index.py`) — Safari 15.4+ API used by wasm-bindgen
  - native file picker via `WKUIDelegate` (`Browse...` button)
  - streaming local HTTP server with Range/CORS support
  - SoundCraft's own AudioContext resume wrapper in `index.html` is preserved
- Re-sign the resulting IPA with Sideloadly before installing.
