# ZLAPS

A minimal Android starter app using Gradle 7.5, Android Gradle Plugin 7.4.2, and Kotlin 1.8.22.

## Local setup

Install Java 17, Android SDK platform 33 and build-tools 33.0.2, and Gradle 7.5.
This repository does not include the Gradle wrapper, so the commands use the
`gradle` executable installed on your machine.

Build a debug APK from the repository root:

```sh
gradle --no-daemon :app:assembleDebug
```

The APK is written to `app/build/outputs/apk/debug/app-debug.apk`.

To install and launch it on a running Android emulator or connected device:

```sh
gradle --no-daemon :app:installDebug
```

## GitHub Actions build

The GitHub Actions workflow builds a debug APK on pushes and pull requests targeting `main`. The APK is available from the workflow run's artifacts.

## Signed releases

Manual releases build and publish a signed release APK. Create and back up an Android upload keystore securely; do not commit it or share it in chat. For example:

```sh
keytool -genkeypair -v -keystore upload-keystore.jks -alias zlaps-upload -keyalg RSA -keysize 2048 -validity 10000
base64 -w 0 upload-keystore.jks
```

In the repository's **Settings → Secrets and variables → Actions**, add these repository secrets:

- `ANDROID_KEYSTORE_BASE64`: the base64 output for `upload-keystore.jks`
- `ANDROID_KEYSTORE_PASSWORD`: the keystore password
- `ANDROID_KEY_ALIAS`: `zlaps-upload` (or the alias you chose)
- `ANDROID_KEY_PASSWORD`: the key password

Then run **Android build and release** from the Actions tab with a release tag (for example, `v0.2.0`). The workflow fails with a clear error if any required secret is missing. Keep a secure backup of the keystore and passwords; future updates must use the same signing key.
