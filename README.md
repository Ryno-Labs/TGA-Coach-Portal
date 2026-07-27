# The Growth Academy — V1 Demo PWA

A working, installable demo that walks a coaching client through three academy phases:

1. **Orientation / Introduction** — learn core theories, expectations and baseline standards.
2. **Drills / Repetition** — practice skills repeatedly with checks and coach feedback.
3. **Qualification / Testing** — complete complex assignments under evaluation to prove the standard.

The demo includes assignments, completion checks, progress, coach feedback, sequential unlocking and a lightweight coach view.

## Upload to GitHub Pages

1. Create a new GitHub repository, such as `growth-academy-demo`.
2. Upload **all files in this folder to the root of the repository**. Do not upload the outer folder as a single nested directory.
3. Open the repository's **Settings**.
4. Select **Pages** under **Code and automation**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch **main** and folder **/(root)**, then save.
7. Wait for GitHub to publish the site. The normal project URL is:
   `https://YOUR-USERNAME.github.io/growth-academy-demo/`

The project uses relative asset paths, so it works from a normal GitHub Pages project subfolder.

## Install on iPhone or iPad

1. Open the published URL in Safari.
2. Tap **Share**.
3. Tap **Add to Home Screen**.
4. Confirm **Add**.

The included `icon-180.png` is the Apple home-screen icon.

## Install on Android

1. Open the published URL in Chrome.
2. Tap the browser menu.
3. Choose **Install app** or **Add to Home screen**.

The manifest includes standard and maskable Android icons.

## Demo flow

1. Open **Current Reality Audit**.
2. Complete and submit the assignment.
3. Open **Coach View** from the confirmation screen or menu.
4. Select **Alex Morgan**.
5. Add feedback and choose **Review & Advance Client**.
6. Return to the client view to see updated progress and the next unlocked assignment.

## Local test

A service worker requires HTTP or HTTPS. From this folder run:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080`.

## Important demo limits

- This version uses `localStorage`; it does not have a production backend.
- It contains fictional demo clients and no real client data.
- Use **Reset Demo** in the app menu to restore the starting journey.
- GitHub Pages supplies HTTPS, which is required for installation and service workers.

## Main files

- `index.html` — complete demo interface and client/coach workflow
- `manifest.webmanifest` — installation metadata and Android icon references
- `sw.js` — offline app-shell caching
- `brand-mark.svg` — simplified mark based on The Growth Academy logo
- `icon-180.png` — Apple home-screen icon
- `icon-192.png` and `icon-512.png` — standard Android/PWA icons
- `maskable-192.png` and `maskable-512.png` — Android adaptive/maskable icons
- `.nojekyll` — tells GitHub Pages to serve the static files directly
