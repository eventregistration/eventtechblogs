# eventtechblog

A minimalist, typography-first Jekyll blog for GitHub Pages, inspired by the simple editorial layout of Burke Holland's site.

## Included

- Responsive homepage with posts grouped by year
- Individual post pages
- About and archive pages
- Atom RSS feed
- Custom CSS; no JavaScript or external theme dependency
- Two sample posts

## 1. Create the GitHub repository

Create a **public** repository named exactly:

`YOUR-GITHUB-USERNAME.github.io`

Replace `YOUR-GITHUB-USERNAME` with your GitHub username.

## 2. Update the site URL

Open `_config.yml` and replace:

`https://YOUR-GITHUB-USERNAME.github.io`

with your actual GitHub Pages URL. For example, if your username is `samplename`, use `https://samplename.github.io`.

## 3. Upload the files

Upload the contents of this folder (not the outer ZIP folder) to the root of your repository. Keep the folder names, especially `_layouts`, `_posts`, and `assets`, unchanged.

You can upload through GitHub:
1. Open your new repository.
2. Choose **Add file → Upload files**.
3. Drag in all files and folders from this project.
4. Commit the files to the `main` branch.

Or use Git locally:

```bash
git clone https://github.com/YOUR-GITHUB-USERNAME/YOUR-GITHUB-USERNAME.github.io.git
# Copy the contents of this project into the cloned repository.
cd YOUR-GITHUB-USERNAME.github.io
git add .
git commit -m "Create eventtechblog"
git push origin main
```

## 4. Enable GitHub Pages

1. In the repository, open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch `main` and folder `/ (root)`.
4. Click **Save**.
5. Wait a few minutes, then visit `https://YOUR-GITHUB-USERNAME.github.io`.

GitHub Pages builds Jekyll sites automatically. The `jekyll-feed` and `jekyll-seo-tag` plugins are supported by GitHub Pages.

## 5. Publish a new article

Create a Markdown file in `_posts` using this filename pattern:

`YYYY-MM-DD-your-post-title.md`

Example:

```markdown
---
layout: post
title: "My new event technology article"
date: 2026-12-31 10:00:00 +0530
author: "Your Name"
---

Your article starts here.

## A section heading

Write in Markdown. You can add **bold text**, links, lists, images, and code.
```

Commit and push the new file. Jekyll automatically adds it to the homepage and RSS feed.

## 6. Personalize the site

- Change `title` and `description` in `_config.yml`.
- Edit `about.md` with your own bio and contact information.
- Change the sample author names in the post front matter.
- Replace or delete the two sample posts in `_posts`.
- Adjust colors, spacing, and typography in `assets/css/style.css`.

## Notes

- The sample content is starter content; replace it with your own before sharing the site.
- The site is static and does not need a database or server.
- For a project repository rather than a user-site repository, set `baseurl` to `"/REPOSITORY-NAME"` and use the matching GitHub Pages URL in `url`.
- GitHub Pages build/deployment documentation: https://docs.github.com/en/pages
