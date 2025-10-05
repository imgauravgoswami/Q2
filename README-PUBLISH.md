SSD course site (newssd)

This folder contains a modernized single-page site for the CS6.302 SSD course.

Files:
- newssd.html  — main page (ready to be served as root)
- newssd.css   — styles
- newssd.js    — scripts
- tracker.js   — tracking script

How to publish on GitHub Pages (two options):

1) Project Pages (recommended if you have a repository for this site)

- Create a repository on GitHub (for example: "ssd-course-site").
- In your local terminal run:

  cd "/Users/gauravgoswami/Downloads/5th oct ssd/q2"
  git remote add origin git@github.com:<YOUR-USERNAME>/<REPO>.git
  git push -u origin gh-pages

- On GitHub: go to the repository Settings → Pages and ensure Branch is set to "gh-pages" and root /. The published site will be at: https://<YOUR-USERNAME>.github.io/<REPO>/newssd.html or if you set index.html as the site root it will be at https://<YOUR-USERNAME>.github.io/<REPO>/

2) User/Organization Pages (if you want the site to be at https://<YOUR-USERNAME>.github.io)

- Create a repository named exactly: <YOUR-USERNAME>.github.io
- Push the site files to the default branch (usually `main`):

  cd "/Users/gauravgoswami/Downloads/5th oct ssd/q2"
  git remote add origin git@github.com:<YOUR-USERNAME>/<YOUR-USERNAME>.github.io.git
  git push -u origin main

- The site will be available at https://<YOUR-USERNAME>.github.io/newssd.html (or root if you rename to index.html).

Notes:
- If you want the site to open directly at the root (no /newssd.html), rename `newssd.html` to `index.html` before committing/pushing.
- If you prefer to push over HTTPS, replace the git@github.com: URL with https://github.com/<USERNAME>/<REPO>.git. You may need to provide credentials or use a personal access token.

If you want, I can (with your OK):
- Rename `newssd.html` to `index.html` and commit the change so the site opens at the repo root.
- Ask for your GitHub repo URL and push the `gh-pages` branch for you (you'll have to provide credentials or run the final push command locally).
