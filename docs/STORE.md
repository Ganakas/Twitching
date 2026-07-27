# Store publish — Chrome & Firefox

Version in both packages should match (currently **0.4.0**). License on listings: **MIT**.

## Status

| Store | Status | URL |
|-------|--------|-----|
| Chrome Web Store | ✅ Published | https://chromewebstore.google.com/detail/twitching/dgjocohogmiejchbpofpgkiggoandgal |
| Firefox AMO | ⏳ Awaiting review | (paste URL after approve) |

Privacy (both): https://ganakas.github.io/Twitching/privacy.html

---

## Chrome Web Store

### Package
- Source: **repo root** (`manifest.json` with `service_worker`).
- Zip: extension files only (`manifest.json`, `_locales/`, `icons/`, `vendor/`, `src/`).
- Exclude: `firefox/`, `*.zip`, dumps, `.git`, logs.

### Listing notes (already used)
- Single purpose: improve Twitch.tv player (click-to-pause, seek bar, on-page recording rewind).
- Permissions: `storage` + Twitch/GQL/Usher/CDN hosts — settings + VOD UI/playback; no Twitching servers.

### Updates
1. Bump `manifest.json` version (keep Firefox in sync).
2. Zip root package → Upload new version in Developer Dashboard.

---

## Firefox (AMO)

Details and test checklist: [`../firefox/README.md`](../firefox/README.md).

### Package
```powershell
.\firefox\pack-amo.ps1
```
Produces `Twitching-<ver>-firefox.zip` at repo root with **forward-slash** zip paths (Windows `Compress-Archive` breaks AMO: `icons\…`).

Includes: `manifest.json`, `_locales/`, `icons/`, `vendor/`, `src/` (no `README`, no `logs/`).

### Manifest must-haves
- `browser_specific_settings.gecko.id`: `twitching@ganakas.github.io` (**never change** after first submit)
- `strict_min_version`: **140.0** (for `data_collection_permissions`)
- `gecko_android.strict_min_version`: **142.0**
- `data_collection_permissions.required`: `["none"]`

### Source-code question on AMO
Answer **No** — our code is not bundled/minified. Only third-party `vendor/hls.min.js` (hls.js). Say so in reviewer notes.

### Reviewer notes (template)
```
TESTING: Firefox 140+ desktop. Live Twitch channel with recording; seek bar → Recording overlay; LIVE to return.
SOURCE: Plain JS/CSS/HTML, no build. Only minified third-party: vendor/hls.min.js (https://github.com/video-dev/hls.js).
PERMISSIONS: storage; scripting+webNavigation (MAIN-world keyboard + HLS); Twitch/GQL/CDN hosts for UI + VOD. data_collection: none.
PRIVACY: https://ganakas.github.io/Twitching/privacy.html
```

### Updates
1. Bump **both** `manifest.json` and `firefox/manifest.json` to the same version.
2. `.\firefox\pack-amo.ps1` → Upload New Version on AMO.
3. Do not change gecko id.

---

## After any store publish

1. Put store URL(s) in root `README.md`, Telegram, `PLANS.md`.
2. Keep a short changelog per version (optional `CHANGELOG.md`).
3. Smoke-test the other browser after shared `src/` changes.
