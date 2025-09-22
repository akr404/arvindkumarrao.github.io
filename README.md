# Notes Site (Jekyll + GitHub Pages)

A minimal, content‑first personal site with sections for **System Design**, **Algorithms**, **Low‑Level Design**, and **Papers**.

## 1) Create the GitHub repo
- Name it **`yourusername.github.io`** (replace with your GitHub username).

## 2) Build locally (optional)
```bash
# in this folder
bundle install
bundle exec jekyll serve
# open http://localhost:4000
```

## 3) Push to GitHub
```bash
git init
git add .
git commit -m "Initial site"
git branch -M main
git remote add origin git@github.com:yourusername/yourusername.github.io.git
git push -u origin main
```

GitHub Pages will auto‑build and publish at `https://yourusername.github.io/`.

## 4) Custom domain (optional)
- In repo **Settings → Pages**, set your domain (e.g., `notes.yourdomain.com`).
- Create a DNS **CNAME** that points to `yourusername.github.io`.
- Add a file named `CNAME` at repo root containing just your domain:
```
notes.yourdomain.com
```

## 5) Adding content
- **Blog posts:** `_posts/YYYY-MM-DD-title.md`
- **Collections:**
  - `_system_design/*.md`
  - `_algorithms/*.md`
  - `_lld/*.md`
  - `_papers/*.md`

Each file is Markdown with front matter:
```yaml
---
title: My Title
tags: [tag1, tag2]
---
Your content here…
```
