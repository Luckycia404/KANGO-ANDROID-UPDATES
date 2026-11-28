# KANGO Android release guide

## Before publishing

- Confirm the app package ID and release version.
- Increase `version_code`; never reuse a version code.
- Build the APK from the approved source tree.
- Sign the APK with the existing production signing configuration.
- Verify the APK installs and launches on a test device.
- Test the in-app updater against a test release first.

## Publish

1. Create a GitHub Release in this repository.
2. Attach the signed APK as a release asset.
3. Copy the direct download URL for that asset.
4. Update `update.json`:
   - Set `enabled` to `true`.
   - Set `version_code` to the new Android version code.
   - Set `version_name` to the displayed version.
   - Set `apk_url` to the direct APK asset URL.
   - Add concise entries to `changelog`.
   - Set `update_size` to a human-readable APK size.
   - Keep `force_update` false unless an urgent, tested release requires it.
5. Validate the JSON and confirm the APK URL is publicly downloadable.

## Rollback

If a release is broken, publish a corrected APK with a higher version code and update the manifest. Do not lower the version code or overwrite a release asset that users may already have downloaded.

## Security

- Never commit keystores, signing passwords, API tokens, or private keys.
- Do not enable the manifest before a real APK is available and tested.
- Treat forced updates as exceptional; they can block users on older versions.
