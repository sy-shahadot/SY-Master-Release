# Publishing a new SY Master version

The in-app updater reads this repository's GitHub Releases. Follow these steps exactly and every installed copy finds
the new version by itself.

1. In the source project, build the final APK (only after it was tested):
   `./gradlew assembleRelease -PfinalRelease` → copies `SY-Master-v<version>.apk` into `release-files/` here.
2. Update the **Latest version** line in `README.md`, then commit and push this repository (APKs are never committed).
3. On GitHub: **Releases → Draft a new release**
   - **Tag:** `v<version>` (for example `v1.0.11`), created on publish.
   - **Title:** `SY Master v<version>`
   - **Description:** what's new, a few short lines. The app shows this text on its Updates page.
   - **Attach:** `release-files/SY-Master-v<version>.apk` (keep this exact file name).
   - Leave "Set as a pre-release" OFF and "Set as the latest release" ON, then **Publish release**.

Notes
- The version in the tag must be higher than the installed one (1.0.11 > 1.0.10).
- The APK must be signed with SY Master's release key, or the app refuses to install it.
- Drafts and pre-releases are invisible to the updater.
