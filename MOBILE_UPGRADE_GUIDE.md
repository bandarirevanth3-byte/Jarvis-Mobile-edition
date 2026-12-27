# JARVIS Mobile Edition – Mobile-first upgrade

This upgrade preserves the existing Android WebView shell, voice recognition service,
camera/share handling, tool routing, desktop pairing code and conversation UI.

## What changed
- Gemini calls now go through `POST /api/ai/chat` on the backend.
- Gemini API credentials are read only from backend environment variables.
- One-time activation codes pair a browser/device with a 30-day signed session.
- `/api/command` now requires a paired device session.
- Android WebView native bridge permission checks are restricted to the exact HTTPS
  origin configured in `JARVIS_START_URL`; external web links open outside the app.
- Added PWA manifest, service worker and JARVIS app icons.
- Android app display name and mobile UI branding changed to JARVIS.

## 1. Backend environment
Set these variables in Render (or your backend host):
- `PORT` (provided automatically by Render)
- `JARVIS_API_TOKEN`: long random admin token (32+ characters)
- `JARVIS_SESSION_SECRET`: independent random secret (32+ characters)
- `GEMINI_API_KEY`: Google AI Studio API key
- `GEMINI_MODEL`: model enabled for your Google AI Studio project, default `gemini-2.5-flash`
- `ALLOWED_ORIGIN`: exact frontend origin, e.g. `https://vamshi-vfx.github.io`

Do not commit `.env`. Use `.env.example` only as a template.

Generate secrets in PowerShell:
```powershell
[Convert]::ToBase64String([Security.Cryptography.RandomNumberGenerator]::GetBytes(48))
```

## 2. Backend deploy
```powershell
cd backend
npm install
npm start
```
The backend requires Node.js 20+ (global `fetch` is used). Health check:
`https://YOUR-BACKEND.onrender.com/api/health`

Set `ALLOWED_ORIGIN` to the origin only (no path and no trailing slash).
For GitHub Pages, set the origin to `https://YOUR_GITHUB_USERNAME.github.io` (no repository path). Replace the placeholders in the Android workflow/build configuration with your own published frontend URL before building the APK.

## 3. Generate a one-time mobile activation code
Use the admin token only from your trusted computer. Never place it in frontend code.
```powershell
$headers = @{ Authorization = "Bearer YOUR_JARVIS_API_TOKEN" }
Invoke-RestMethod -Method Post `
  -Uri "https://YOUR-BACKEND.onrender.com/api/admin/activation-keys" `
  -Headers $headers
```
Copy the returned `key`. It is one-time and currently held in server memory; if the
backend restarts before redemption, generate another key. The mobile app exchanges it
for a 30-day signed session token.

## 4. Configure and publish frontend
Edit `frontend/config.js`:
```js
window.JARVIS_CONFIG = Object.freeze({
  API_BASE_URL: "https://YOUR-BACKEND.onrender.com"
});
```
Publish the repository's `frontend/` directory to GitHub Pages or another HTTPS static host.
PWA installation requires HTTPS (localhost is allowed for local development).

Open the frontend on Android Chrome, open Settings, paste the activation code and tap
**Pair this device**. Then test chat and a tool command.

## 5. Android APK build
The repository's GitHub Actions workflow can build a debug APK:
1. Push the upgraded repository to GitHub.
2. Open Actions → Android APK → Run workflow.
3. Keep the configured HTTPS frontend URL (or set your deployed frontend URL).
4. Download `jarvis-debug-apk`, extract it and install `app-debug.apk`.

Local build (Android SDK + Java 17 + Gradle 8.10.2 installed):
```powershell
cd android
gradle --no-daemon assembleDebug `
  -PJARVIS_START_URL="https://YOUR-FRONTEND-URL/"
```
APK output:
`android/app/build/outputs/apk/debug/app-debug.apk`

This is a debug APK. For public distribution, configure a private signing key and
a release signing workflow. Never commit signing credentials.

## 6. PWA installation
On Android Chrome:
1. Open the deployed `frontend/` URL.
2. Wait for the page to load.
3. Chrome menu → Install app (or Add to Home screen).
4. Launch JARVIS from the home screen.

The service worker caches the application shell only. API calls and AI responses are
not cached. Offline mode therefore opens the shell but cannot generate cloud AI replies.

## Security notes and remaining production work
- Activation keys are currently stored in process memory and are invalidated by backend
  restarts. Use a persistent database and expiry/rate limiting before multi-user release.
- The 30-day session token is stored in browser LocalStorage. For higher-risk deployments,
  move to secure HttpOnly cookies or native Android encrypted storage.
- Add per-device revocation, persistent activation records and rate limiting before public release.
- The existing desktop-agent service is preserved but is outside this mobile-first patch.
- Existing `api/interaction/*` analysis endpoints remain non-actioning and do not expose secrets.
- Android wake-word service is preserved; test on a physical device. Android background
  microphone policies and battery optimization can interrupt listening.
- Replace any legacy KALKI product/website branding separately if you intend to publish the
  entire website, not just the mobile app.
