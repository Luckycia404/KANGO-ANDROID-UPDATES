# KANGO Android Updates

Public update metadata and release instructions for the KANGO Android application.

## Repository contents

- `update.json` — update manifest consumed by the Android app.
- `docs/release-guide.md` — checklist for publishing a release safely.

## Update process

1. Build and sign the Android APK from the approved KANGO Android source.
2. Publish the signed APK as an asset on a GitHub Release.
3. Put the direct APK asset URL and matching version details in `update.json`.
4. Validate the JSON and download URL.
5. Test the update flow on a test installation before announcing the release.

## Important

The manifest is deliberately disabled until a real, tested APK release is published. Never commit signing keys, passwords, access tokens, or private configuration here.
