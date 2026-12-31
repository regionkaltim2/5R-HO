# Zett5R+S — GitHub Pages PWA Wrapper

Folder ini berisi wrapper **Progressive Web App (PWA)** ringan untuk membuka Web App Google Apps Script **Zett5R+S** melalui domain **GitHub Pages** (`https://<username>.github.io/<repo>/`) sehingga dapat di-install ke layar utama Android, iOS, maupun Desktop Windows (Chrome/Edge) layaknya aplikasi native.

## Isi Folder
- `index.html` — Wrapper full-screen PWA (splash screen, deteksi offline, prompt install PWA, penerusan query parameter `?mode=live&lt=...`).
- `manifest.webmanifest` — Konfigurasi PWA (`standalone`, warna tema biru-indigo, ikon 192px & 512px).
- `sw.js` — Service Worker khusus cache shell lokal (tidak mengganggu traffic GAS).
- `icons/icon-192.png` & `icons/icon-512.png` — Ikon aplikasi Zett5R+S.

## Cara Deploy ke GitHub Pages
1. Pastikan Google Apps Script sudah di-deploy sebagai **Web App**:
   - *Execute as:* **Me** (`USER_DEPLOYING`)
   - *Who has access:* **Anyone** (`ANYONE_ANONYMOUS`)
   - Salin URL `/exec` hasil deployment.
2. Buka file `github-pages/index.html`, cari baris:
   ```js
   var GAS_WEB_APP_URL = "PASTE_GAS_EXEC_URL_DISINI";
   ```
   Ganti dengan URL `/exec` Anda yang utuh.
3. Upload seluruh isi folder `github-pages/` ke root repository GitHub Anda (atau branch `gh-pages` / folder `/docs`).
4. Aktifkan **Settings → Pages → Deploy from a branch** di repository GitHub Anda.
5. Buka URL GitHub Pages di Chrome Android / Microsoft Edge / Safari iOS:
   - **Android / Desktop Chrome & Edge:** Ketuk banner **Install Zett5R+S** di bagian bawah layar.
   - **iOS Safari:** Ketuk ikon **Share** → **Add to Home Screen**.
