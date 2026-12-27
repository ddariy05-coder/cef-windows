# CEF for Windows

Builds the [Chromium Embedded Framework](https://github.com/chromiumembedded/cef) 158.0.7 for Windows x64 and ARM64 from the official CEF and Chromium sources, with two patches:

- `0001-platform-aac-decoders.patch`: H.264 and AAC are decoded by Windows itself. No H.264 or AAC decoders are compiled in.
- `0002-toast-app-id.patch`: notifications use the application's own identity.

Started by hand: Actions → Build. The build is a chain of jobs, because one job may run for six hours at most. The result is the artifact `cef-distrib-<platform>` with its SHA-256.

Based on [vetra-browser/cef-builds](https://github.com/vetra-browser/cef-builds), MIT licence, see `LICENSE`. CEF and Chromium keep their own licences. Not affiliated with CEF, Chromium or Google.
