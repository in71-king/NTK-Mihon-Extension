# NTK Mihon Extension Repository

Personal Mihon repository containing NTK v1.4.34.

Repository URL for Mihon:

```text
https://raw.githubusercontent.com/in71-king/NTK-Mihon-Extension/refs/heads/main/index.min.json
```

## Version 1.4.34

Both sources now use https://toki45.com. Catalog requests retry connection resets up to three times. Complete interactive verification in Mihon WebView when prompted.

## Signing change

This build uses a different Android debug signing certificate from 1.4.33. Back up Mihon first. Remove the old NTK extension only and install the new version. If Mihon rejects the changed repository key, remove and re-add the repository after checking the new certificate.

Certificate SHA-256 `10a6b25482c63827665e618c242e4c3046fa31847e8a0b44382559c1380607d0`

APK SHA-256 `220d6bd4571b49b7b585d843ead0a960bc818c747c36a60f8180268591dbe3fd`
