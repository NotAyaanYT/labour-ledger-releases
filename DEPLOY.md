# LabourLedger download site

This folder is a small static website for Vercel. The website shows the download
button and release notes. The APK itself is hosted on GitHub Releases.

## 1. Create the GitHub release (one time per version)

1. Create a GitHub account if you do not have one.
2. Create a **public** repository, for example `labour-ledger-releases`.
3. Open `version.json` in this folder and replace every
   `YOUR_GITHUB_USERNAME` with your real GitHub username.
4. On GitHub, open the repo → **Releases** → **Create a new release**.
5. Set the tag to the app version, e.g. `v1.0.6`.
6. Attach the APK file, e.g. `LabourLedger-v1.0.6-firebase.apk`.
7. Publish the release.
8. Confirm that the `apkUrl` in `version.json` downloads the file in a browser.

The `apkUrl` must use this shape:

```text
https://github.com/<username>/labour-ledger-releases/releases/download/v1.0.6/LabourLedger-v1.0.6-firebase.apk
```

## 2. Deploy to Vercel

### Option A — Vercel website (no CLI)
1. Sign in to <https://vercel.com> with GitHub.
2. Click **Add New… → Project**.
3. Import the repository that contains this `download_site` folder.
4. Set:
   - Framework: **Other**
   - Root directory: `download_site`
   - Build command: *(leave empty)*
   - Output directory: `.` (or leave default)
5. Deploy.
6. Vercel will give you a URL such as `labourledger.vercel.app`.

If your assigned Vercel URL is different, update `AppUpdateService.defaultManifestUrl`
in `lib/services/app_update_service.dart`, rebuild the APK, and upload that new APK
to the GitHub release.

### Option B — Vercel CLI
From this folder:

```powershell
npx vercel --prod
```

Then open the printed URL and test the download button.

## 3. Publish a new app version

1. In `C:\dev\LabourLedger\pubspec.yaml`, increment `version` (for example `1.0.7+8`).
2. Build: `flutter build apk --release`.
3. Copy the APK to a safe versioned location, e.g.
   `C:\Users\ADI\OneDrive\Documents\Labour Ledger\LabourLedger-v1.0.7-firebase.apk`.
4. Compute SHA-256:
   ```powershell
   (Get-FileHash "path\to\apk" -Algorithm SHA256).Hash
   ```
5. Edit `download_site/version.json` with new `versionName`, `versionCode`,
   `apkUrl`, `releasePageUrl`, `sizeBytes`, `sha256`, `notes`, and `updatedAt`.
6. Upload the APK to a new GitHub release with the matching tag.
7. Redeploy the Vercel site.

The app reads `version.json` from the Vercel site when you open
**Settings → App update**. If the hosted `versionCode` is higher than the
installed app, it shows a Download button. Android still asks the user to
confirm install; normal apps cannot silently install updates.
