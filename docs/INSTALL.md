# Installation

1. Open the repository's Releases tab and select the published beta release.
2. Download its signed APK to your Android device.
3. Open it using your trusted file manager. If prompted, allow that app to install unknown apps.
4. Install FrameForge, then disable the temporary installation permission if desired.
5. Launch FrameForge and create a project.

## Compatibility

The inspected v0.7.6-alpha source specifies Android 8.0 (API 26) minimum, target API 34 and compile API 35. Confirm these against the final beta APK before publishing. A pressure-sensitive stylus is optional; supported devices provide pressure input. No universal RAM requirement or device compatibility guarantee has been established.

## Updating from alpha

Export editable project ZIP backups before updating. Android only supports an in-place update when package identity and signing certificate match and version rules are satisfied. Preview and original builds may have different identities. Do not uninstall an existing build until backups are verified. Import copies of backups into the beta if an in-place update is not supported.

If installation fails, report the device, Android version, previous app version and exact error. Do not disable device-wide security protections.
