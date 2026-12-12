# 🌸 Nidhi's Little Universe

A dreamy pastel personal website — welcome screen, demo login, and a dashboard
with music player, books, photos, food diary, dreams, routines, memories,
journal, wishlist, self-care, a secret letter and a dream garden.

Demo login: **username** `nidhi` (or `nihdi`) · **password** `262`

> ⚠️ Frontend-only demo. Login is NOT secure. Data is stored in `localStorage`.
> For real auth / sync / private photos, connect Supabase or Firebase later.

## 🚀 Deploy on GitHub Pages

1. Create a **new repository** on GitHub (e.g. `nidhis-universe`).
2. Upload **all files** from this folder:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icon.svg`
   - `make-icons.html`
   - `README.md`
3. **Generate icons (one-time):**
   - Open `make-icons.html` in your browser
   - Click both buttons → get `icon-192.png` and `icon-512.png`
   - Upload both PNGs to the repo root
4. Go to **Settings → Pages**
   - Source: **Deploy from a branch**
   - Branch: `main` / `root` → **Save**
5. Wait ~1 minute. Your site will be live at:
   `https://<your-username>.github.io/<repo-name>/`
6. Open it on your phone → **Add to Home Screen** for the full app feel.

## 📲 Making it "installable"

The `manifest.json` + `sw.js` make the site a **PWA**, so browsers will offer
*"Add to Home Screen"*. The service worker also caches the app so it loads
offline (data is still in `localStorage`).

## 🎨 Customizing

- **Name:** edit `D.name` in `index.html` (default `"Nidhi"`).
- **Letter:** tap the envelope → *Edit letter* (or change `D.letter` in the seed).
- **Password:** edit the `doLogin()` function in `index.html`.
- **Songs:** Music tab → ➕ → upload your own audio or paste a URL.
  (Songs can't be bundled for copyright reasons.)

## 📝 Notes

- All data lives in **your browser** only. Nothing is uploaded.
- Resetting the site → Settings → *Reset all data*.
- If `localStorage` fills up, use smaller photos (the app auto-compresses to ~700px).

Made with ❤️ — for Nidhi.
