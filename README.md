# GitHub Pages package

This package is ready to upload to a GitHub repository and publish with GitHub Pages.

## Contents
- `index.html` — the shareable web app
- `assets/marron-rijst-rapport.pdf` — the PDF version
- `assets/marron-rijst-rapport.md` — the markdown report

## Publish in a few clicks

### Option 1 — GitHub web interface
1. Create a new repository on GitHub, for example `marron-rijst-app`.
2. Upload all files from this folder to the root of the repository.
3. Go to **Settings** → **Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then click **Save**.
6. Wait about 1–3 minutes. GitHub will show your public site URL.

### Option 2 — drag and drop with GitHub Desktop
1. Create a new local repository in GitHub Desktop.
2. Copy these files into that repository folder.
3. Commit the files.
4. Publish the repository to GitHub.
5. In GitHub, open **Settings** → **Pages** and choose **main** + **/(root)**.

## Expected URL format
Your URL will look like:
`https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`

## Notes
- The PDF button inside the app is already linked correctly.
- No build step is needed.
- This is a static site, so GitHub Pages works well.
