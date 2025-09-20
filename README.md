# Hugo Hello World for GitHub Pages

This repository contains a minimal Hugo "Hello World" site and a GitHub Actions workflow to build and deploy it to GitHub Pages (gh-pages branch).

Quick start (Windows PowerShell):

1. Install Hugo (extended not required). Download from https://gohugo.io/getting-started/install/ and ensure `hugo` is on your PATH.

2. Serve locally:
```powershell
hugo server -D
```

3. Build the static site:
```powershell
hugo -D -d public
```

4. The included GitHub Actions workflow builds and deploys to `gh-pages` when you push to `main`.


Customize the site by editing files under `content/` and `layouts/`.

Important: update `config.toml`'s `baseURL` value to your repository URL, for example:

```
baseURL = "https://your-username.github.io/your-repo"
```

Testing locally:

```powershell
# run Hugo server and open http://localhost:1313
hugo server -D
```

Build for production locally:

```powershell
hugo -D
# output will be in ./public
```

Files added:
- `config.toml` - Hugo configuration (update baseURL)
- `content/_index.md` - Home page content
- `layouts/_default/baseof.html` - Base layout
- `layouts/index.html` - Homepage template
- `static/css/styles.css` - Minimal styling
- `.github/workflows/gh-pages.yml` - Build & deploy workflow

Enjoy!
