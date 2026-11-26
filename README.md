# Cutout Animator (desktop app)

Desktop version of **Cutout Animator P-22**: rig, cut and animate cutout characters.
It is the original single-file web app (`app/index.html`) wrapped in Electron, so it runs
offline in its own window with its own icon.

## Get the app

Go to the **Releases** page of this repo and download:

| System  | File |
|---------|------|
| Windows | `Cutout-Animator-Setup-x.y.z.exe` (installer) or `Cutout-Animator-Portable-x.y.z.exe` (no install) |
| macOS   | `Cutout-Animator-x.y.z-arm64.dmg` (Apple Silicon) or `-x64.dmg` (Intel) |
| Linux   | `Cutout-Animator-x.y.z.AppImage` (`chmod +x` then run) |

The builds are not code-signed, so the first launch shows a warning:
- **Windows:** SmartScreen, click *More info → Run anyway*.
- **macOS:** right-click the app, choose *Open*, then *Open* again.

## Make a new release

1. Change `"version"` in `package.json` (for example `22.1.0`).
2. Commit and push.
3. Tag and push the tag:
   ```
   git tag v22.1.0
   git push origin v22.1.0
   ```
4. GitHub Actions builds all three systems and attaches the installers to a Release.
   You can also run **Actions → Build desktop app → Run workflow** to get test builds as downloadable artifacts.

## Run it from source

```
npm install
npm start
```

## Updating the app itself

Replace `app/index.html` with the newer version and release again.
The full user guide is in `docs/USER-GUIDE.txt`.

## Your saved characters

Characters and animations are stored inside the app (separate from your browser's copy).
To move work from the browser version, use **Export** on the Saved Characters page in the browser
and **Import** in the desktop app. Use Export regularly as a backup.

## Notes

- Export MP4 uses the built-in video encoder (WebCodecs). It works on Windows and macOS.
  On Linux it depends on the system and may be unavailable.
