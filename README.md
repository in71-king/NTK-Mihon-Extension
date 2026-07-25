# NTK Mihon Extension Repository

Personal Mihon repository containing NTK v1.4.33.

Repository URL for Mihon:

```text
https://raw.githubusercontent.com/in71-king/NTK-Mihon-Extension/refs/heads/main/index.min.json
```

## Upload with GitHub Codespaces

Open a Codespace for the `NTK-Mihon-Extension` repository, upload
`ntk-mihon-repository-v1.4.33.zip`, then run:

```bash
unzip -o ntk-mihon-repository-v1.4.33.zip
git add apk icon index.json index.min.json README.md
git commit -m "Publish NTK v1.4.33"
git push origin main
```

The ZIP contains repository contents at its root, so do not place them inside an
extra folder.

## Signing limitation

This APK is signed with the temporary Android debug certificate from the
successful workflow run. The index matches that certificate. A future APK built
in a different workflow run may use a different certificate and therefore may
not update this installation. For reliable future updates, configure a
persistent release signing key before publishing a later version.
