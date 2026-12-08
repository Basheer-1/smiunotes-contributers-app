# Contributing to SMIUNotes Contributors

1. Open an issue for a bug or proposal. Include the app commit or APK build, Android version, the affected screen and reproducible steps. Use synthetic files and redacted screenshots.
2. Fork the repository for your pull request workflow, create a branch, and follow the [local build instructions](README.md#build). Use approved staging accounts for connected tests.
3. Run `flutter analyze` and `flutter test`. For changes to Android rendering, uploads, navigation or authentication, also build a debug APK and run the relevant [device checks](README.md#android-qa).
4. Open a focused pull request with what changed, how you verified it, and any website API dependency. Link paired website changes and note which version needs to ship first.

Keep student data, private PDFs, passwords, tokens and signed URLs out of issues, commits and CI logs. Report a suspected vulnerability using the [project security policy](https://github.com/Basheer-1/cyphernotes/blob/main/SECURITY.md).
