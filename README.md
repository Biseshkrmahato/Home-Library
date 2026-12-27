# LibraryIQ (Home-Library)

A responsive, single-file **Personal Library Manager** modeled after FuelIQ's architecture—featuring Google Identity Services OAuth 2.0 sign-in, Google Drive `appDataFolder` cloud sync, `localStorage` fallback, dark/light themes, and interactive Chart.js analytics across phone, tablet, and desktop.

## Live URL
Once GitHub Pages is enabled, your app will be live at:
`https://biseshkrmahato.github.io/Home-Library/`

## Files Included
- `index.html` — Complete self-contained web application (HTML + CSS + JS)
- `README.md` — Setup and GitHub Pages deployment guide configured for `Biseshkrmahato/Home-Library`
- `LICENSE` — MIT License
- `.gitignore` — Standard Git ignore rules

## Deploy to GitHub Pages
1. Open your repository: `https://github.com/Biseshkrmahato/Home-Library`.
2. If you are on a free GitHub plan and the repository is **Private**, switch it to **Public** under **Settings → General → Danger Zone → Change repository visibility**.
3. Upload `index.html`, `README.md`, `LICENSE`, and `.gitignore` to the root of the `main` branch (replacing existing files).
4. Go to **Settings → Pages**.
5. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, then click **Save**.
6. Wait 1–2 minutes and open `https://biseshkrmahato.github.io/Home-Library/`.

## Enable Google Drive Sync (OAuth 2.0)
1. Go to [Google Cloud Console](https://console.cloud.google.com/) and create or select a project.
2. Enable the **Google Drive API**.
3. Configure the **OAuth consent screen** (External) and add your Gmail address as a test user.
4. Go to **Credentials → Create Credentials → OAuth client ID** and choose **Web application**.
5. Under **Authorized JavaScript origins**, add:
   ```text
   https://biseshkrmahato.github.io
   ```
   *(Do not add a trailing slash or `/Home-Library`.)*
6. Paste the generated **Client ID** into the LibraryIQ sign-in screen and click **Sign in with Google & Sync Drive**.

## Local / Demo Mode
Click **Continue in Local / Demo Mode** to start immediately without OAuth. All changes save automatically to your browser's `localStorage`, and you can export/import JSON or CSV backups anytime from **Sync & Data**.
