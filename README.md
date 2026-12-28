# CEF for Windows

Builds the [Chromium Embedded Framework](https://github.com/chromiumembedded/cef) 158.0.7 for Windows x64 and ARM64 from the official CEF and Chromium sources, with these patches:

- `0001-platform-aac-decoders.patch`: H.264 and AAC are decoded by Windows itself. No H.264 or AAC decoders are compiled in.
- `0002-toast-app-id.patch`: notifications use the application's own identity.
- `extension-tabs`: extensions can see and use the tabs of Alloy style browsers that the application marks with `extension_tab` in `extra_info`, within their own profile only.
- `extension-profiles`: each profile loads only the unpacked extensions listed in its `cef.profile_extensions` preference.
- `extension-lockdown`: extensions that are not listed for the profile are never loaded. Off-the-record contexts have no extensions.
- `extension-sites`: the `cef.profile_extension_blocked_hosts` preference lists hosts that an extension can't access in this profile.
- `client-data-key`: the application can supply the key that encrypts cookies with `cef_set_client_data_key`. Existing cookies stay readable.

The patches in `patches/chromium-after-cef` change the same files as CEF's own patches and are applied after them.

Actions → Check compiles only the patched files, and the Chromium files that `enable_playready=true` adds.

Started by hand: Actions → Build. The build is a chain of jobs, because one job may run for six hours at most. The result is the artifact `cef-distrib-<platform>` with its SHA-256.

Based on [vetra-browser/cef-builds](https://github.com/vetra-browser/cef-builds), MIT licence, see `LICENSE`. CEF and Chromium keep their own licences. Not affiliated with CEF, Chromium or Google.
