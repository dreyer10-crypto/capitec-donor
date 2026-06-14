# Tap2Protect × Capitec — Donor Journey (demo)

Single-page, self-contained donor demo. All assets (Tap2Protect logo, Capitec
logo, fonts via CDN) are embedded — no build step, nothing to compile.

The QR code for the deck must point at the **live URL** this deploys to.
Deploy first, confirm the URL, then regenerate the QR to match.

---

## Deploy on GitHub Pages (recommended: public repo — free, no paid plan)

**1. Create the repo** (in the `dreyer10-crypto` org)
   - Name: `capitec-donor`
   - Visibility: **Public**  ← keeps Pages free and avoids the private-repo paywall

**2. Push these files** from this folder:

```bash
cd capitec-donor-site
git init
git add .
git commit -m "Capitec donor journey demo"
git branch -M main
git remote add origin https://github.com/dreyer10-crypto/capitec-donor.git
git push -u origin main
```

**3. Turn Pages on**
   - Repo → **Settings → Pages**
   - **Source:** Deploy from a branch
   - **Branch:** `main`  •  **Folder:** `/ (root)`  → **Save**

**4. Live URL** (ready in ~1 min):
```
https://dreyer10-crypto.github.io/capitec-donor/
```

`index.html` at the repo root is served automatically. The `.nojekyll` file
tells Pages to serve the HTML as-is (no Jekyll processing).

---

## Updating the page later
Edit `index.html`, then:
```bash
git add index.html && git commit -m "update" && git push
```
Pages redeploys automatically within ~1 minute.

---

## Custom domain (optional)
Settings → Pages → Custom domain → e.g. `give.tap2protect.co.za`,
then add a CNAME record at your DNS pointing to `dreyer10-crypto.github.io`.

## Notes
- **Commercial-use caveat:** GitHub Pages' terms discourage primarily-commercial
  sites. Fine at demo/pitch scale; if this becomes a high-traffic live donation
  endpoint, move it to Netlify (already hosting the activities site) or Cloudflare Pages.
- **Compliance:** the Section 18A tax language on this page is in the *conditional*
  (counsel-pending) form. Do not switch it to hard deduction claims before sign-off.
