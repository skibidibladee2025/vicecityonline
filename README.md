# ViceCityOnline

This is a static HTML/JS/WebAssembly port of Vice City for browser hosting.

## Run locally

From the project folder, start a simple HTTP server and open `index.html`:

Using Python:

```powershell
python -m http.server 8000
```

Then open:

```text
http://localhost:8000/index.html
```

## Deploy to GitHub Pages

1. Create a GitHub repository.
2. In this folder:

```powershell
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

3. On GitHub, open `Settings` → `Pages`.
4. Choose `Branch: main` and folder `/(root)`, then save.
5. Your site should appear at:

```text
https://<your-username>.github.io/<repo-name>/
```

## Notes

- `index.html` is the main launch page.
- The redirect check now allows GitHub Pages hosts.
- If GitHub Pages does not load the WASM file, ensure the site is served over HTTPS and not via `file:///`.
