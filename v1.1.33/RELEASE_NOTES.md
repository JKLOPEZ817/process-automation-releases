# MTC MoveMint v1.1.33

- New devices stay pending until an administrator approves them.
- The Windows launcher downloads the core engine after a live approval check and verifies it before loading.
- Revoked devices cannot download the engine or renew the license. Windows removes the session copy after normal app exit.
- Startup requires internet access. Previous installer downloads may still contain an embedded engine.

Production checks confirmed pending registration, delivery to an approved test device, a valid signed lease, and denial after revocation. The released executable was checked for embedded engine content and tested offline.
