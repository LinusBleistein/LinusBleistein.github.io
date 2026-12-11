# linusbleistein.github.io

Edit any file on github.com (open it, click the pencil, then **Commit changes**). The site updates itself about a minute later.

| I want to… | Do this |
|---|---|
| Add a paper or a summary | Copy a block in [`_data/publications.yml`](_data/publications.yml) |
| Add news | Add two lines at the top of [`_data/news.yml`](_data/news.yml) |
| Update the CV | Edit [`_data/cv.yml`](_data/cv.yml) |
| Add a talk | Add a block at the top of [`_data/talks.yml`](_data/talks.yml) |
| Write a blog post | Create `_posts/2026-12-31-my-title.md` and paste in [`_drafts/template.md`](_drafts/template.md) |
| Change the home page text | Edit [`index.md`](index.md) |
| Change the photo | Replace `assets/img/linus.webp` |
| Change the colours | Edit the first lines of [`assets/css/main.css`](assets/css/main.css) |

## If the site doesn't update

Open the **Actions** tab on GitHub: a red cross means the last edit has a mistake. It is nearly always a missing quote or wrong indentation in a `_data` file. Compare with the block above it. Until you fix it, the previous version stays online.

A post dated in the future stays hidden until its date, and appears at the next edit after it.
