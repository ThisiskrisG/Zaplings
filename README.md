# ZLAPS

A minimal Android starter app using Gradle 7.5, Android Gradle Plugin 7.4.2, and Kotlin 1.8.22.

## Build

The GitHub Actions workflow builds a debug APK on pushes and pull requests targeting `main`. The APK is available from the workflow run's artifacts.

To publish a GitHub Release, run **Android build and release** from the Actions tab and provide a release tag (for example, `v0.1.0`). The release contains a debug-signed APK; configure Android release signing before distributing a production build.
