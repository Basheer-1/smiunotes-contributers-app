# SMIUNotes Contributors — Android

Native Android Flutter application connected to the existing SMIUNotes student identity, notes database, and private Cloudflare R2 media storage.

For the website, Student app, and shared infrastructure, start with the [project handover and fork guide](https://github.com/Basheer-1/cyphernotes/blob/main/docs/HANDOVER-AND-FORK.md). For pull requests, see [CONTRIBUTING.md](CONTRIBUTING.md).

## Current implementation

- Native Student ID/password and Cloudflare Turnstile login through existing SMIUNotes mobile authentication.
- Encrypted persistent session with lazy JWT refresh and in-memory access tokens. A temporary server outage never erases the saved login; explicit sign-out erases local credentials.
- Server-enforced approved contributor or administrator roles.
- Native dashboard, own-note counts, draft creation, scoped subject picker, draft edit/delete (with confirmation), original PDF picker, watermark and WebP page conversion (Android PdfRenderer), progress/reset/private preview.
- Native profile, account avatar, contributions history, notifications (read, clear), pull-to-refresh.
- No admin publishing UI. **Only administrators can approve/publish through the existing website.**

## Where to find the code

| Path | Responsibility |
| --- | --- |
| [lib/main.dart](lib/main.dart) | App entry point and account screens |
| [lib/contributor_api.dart](lib/contributor_api.dart) | Shared API client and session handling |
| [lib/contributor_conversion_page.dart](lib/contributor_conversion_page.dart) | Conversion and preview workflow |
| [MainActivity.kt](android/app/src/main/kotlin/com/smiunotes/smiunotes_contributers_app/MainActivity.kt) | Native Android PDF rendering bridge |
| [test/](test/) | Session, widget, and preview cache tests |

## Backend API

The route implementations are in the [website repository](https://github.com/Basheer-1/cyphernotes/tree/main/src/app/api/mobile/v1). Paths below are relative to `/api/mobile/v1`. Verify route availability and access on your target environment before relying on these flows.

| Routes | Used for |
| --- | --- |
| `/auth`, `/session`, `/challenge` | Sign-in, session handling and security challenge |
| `/contributor-workspace`, `/contributor-notes/[id]` | Workspace and note management |
| `/contributor-media`, `/contributor-render` | Upload, conversion and private preview |
| `/notifications`, `/avatar` | Inbox and avatar |

## Android QA

The workflow [Contributors Android QA APK](.github/workflows/android-apk.yml) uses Flutter 3.50.1 to run analysis, tests, and a **debug** APK build. Download the APK from the corresponding completed GitHub Actions run's artifact. Debug signing is not appropriate for production release.

On a test phone:

1. Sign in with a verified contributor/admin account.
2. Force-stop/reopen the app; verify persistent session without a second login.
3. Check dashboard, own-note list, profile and inbox; verify data is current after Refresh.
4. On a test backend with the media APIs deployed, create a private draft and upload a PDF under 20 MiB with 1–60 pages.
5. Verify watermarked WebP pages, privacy, page preview, conversion reset, draft editing/deletion and admin review.
6. Test expired token recovery, offline restart, explicit logout, unauthorized roles, and own-note-only access.

If a backend route is missing, check the website deployment and route availability before troubleshooting account credentials.

## Security and restrictions

The app never contains R2 secret keys, Supabase service-role keys or Turnstile secrets. The mobile API and Postgres RLS must validate every user and ownership, including admins' own notes. Signed R2 URLs are short-lived; the private original is never publicly readable. Testers must not paste session tokens or passwords into issue reports.

## Build

Use Flutter 3.50.1, Java 17 and an Android SDK to match CI. Run from the repository root. The workflow generates the Android scaffold around the tracked native rendering bridge:

```sh
flutter create --platforms=android --org com.smiunotes .
flutter pub get
flutter analyze
flutter test
flutter build apk --debug
```

For a local build, add `android.permission.INTERNET` and `android.permission.POST_NOTIFICATIONS` to the generated manifest before building the APK. The CI workflow handles them automatically. For production, use a dedicated package identifier, release key, and Play/App Signing configuration; do not distribute debug build as final.


## Independent deployment and reuse

This repository currently has no license file. Ask the copyright holder for permission before reusing or distributing its source in another project.

With permission, set up an independent website backend first. This client currently uses the SMIUNotes production domain in its API, avatar, Turnstile challenge and navigation code. Review all occurrences with `rg -n 'smiunotes\.com' lib .github`, including strict HTTPS host checks and workflow build metadata. Use one configured HTTPS origin consistently while preserving the host validation rules for your own service. If you change the Android application ID, align the native Kotlin bridge and generated scaffold, then test sign-in, draft upload, rendering and preview with the resulting APK.
