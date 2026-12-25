# Android Signing And Distribution

I use GitHub Actions to build a signed APK for GitHub Releases. The release workflow refuses to build Android for distribution if any of the four signing secrets are missing. The separate Google Play workflow remains available for a future signed AAB upload.

## 1. Create A Release Keystore

Run once on your machine:

```powershell
keytool -genkeypair -v -keystore crispybills-release.keystore -alias crispybills -keyalg RSA -keysize 2048 -validity 10000
```

Keep this file safe. Losing it can block updates to the same Play Store app identity.

## 2. Convert Keystore To Base64

From the folder where the keystore exists:

```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes(".\crispybills-release.keystore")) | Set-Clipboard
```

## 3. Add GitHub Repository Secrets

In GitHub repository settings, add these secrets:

- ANDROID_KEYSTORE_BASE64: base64 content of the keystore file
- ANDROID_KEYSTORE_PASSWORD: keystore password
- ANDROID_KEY_ALIAS: key alias (example: crispybills)
- ANDROID_KEY_PASSWORD: key password

## 4. Build a release

I create or select an existing `vX.Y.Z` tag whose version matches `VERSION`, then run [Release Build (Windows + Android)](../.github/workflows/release-build.yml) from the Actions tab. I choose Android or both targets and `verify-only` to check the build without publishing. The `draft` option attaches the verified package and checksum to a draft release. I select `publish` only when I want to make the release or new assets public. No existing downloads are overwritten.

## 5. Use APK vs AAB

- APK: direct install/testing and GitHub downloads
- AAB: Google Play Store upload format

The [manual Google Play workflow](../.github/workflows/play-upload.yml) handles the separate AAB when I am ready to distribute through Play. The GitHub release workflow generates no AAB.

## 6. Versioning For Store Releases

Before Play upload, update Android app version fields in [ CrispyBills.Mobile.Android/CrispyBills.Mobile.Android.csproj ](CrispyBills.Mobile.Android/CrispyBills.Mobile.Android.csproj):

- ApplicationDisplayVersion (user-facing version, example: 1.2.0)
- ApplicationVersion (monotonic integer, must increase each upload)
