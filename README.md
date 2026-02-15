# GitHub Website (static)

This is a minimal static site scaffold you can publish with GitHub Pages.

Local preview

1. Open a terminal and change to the project folder:

```powershell
cd "c:\Users\eshik\Documents\General\CodingProjects\github-website"
```

2. Start a quick local server (requires Python):

```powershell
python -m http.server 8000
```

Open http://localhost:8000 in your browser.

Publish to GitHub

1. Create a repository on GitHub (or reuse an existing one).
2. In this folder run:

```powershell
git init
git add .
git commit -m "Init website"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

3. The included GitHub Actions workflow (`.github/workflows/deploy.yml`) will run on push to `main` and publish the site to GitHub Pages. Allow a minute or two for the Pages deployment to complete.

Notes

- To use a custom domain, add a `CNAME` file at the repository root and configure your DNS.
- If you prefer a generator (Jekyll, Hugo), I can convert this scaffold into that workflow.
