# Saliha Fataliyeva – Personal Website

Personal website for **SITE 1101: Principles of Information Systems** (ADA University). Pages: **Home**, **About** (with the interactive *Explore My World* map) and **Projects**.

**Design:** editorial style on warm cream, with orange, purple and electric-blue accents, hard offset shadows, a large-type hero, an education timeline, an illustrated clickable map with progress tracking, and a full-width story section per project.

**Tech:** HTML5, CSS3, vanilla JavaScript (no frameworks). Google Fonts (Fraunces, Inter) and YouTube embeds are the only external resources.

## Structure
```
portfolio/
├── index.html · about.html · projects.html
├── css/style.css          all styling
├── js/script.js           shared nav/footer, page transitions, scroll reveal, Explore My World
├── images/
│   ├── profile/           profile.jpg
│   ├── projects/          logic-gates-1.jpg, logic-gates-2.jpg, hour-of-code-1.jpg, hour-of-code-2.jpg, robotics-1.jpg, robotics-2.jpg
│   └── volunteering/      ada-volunteer-1.jpg, ada-volunteer-2.jpg
├── .nojekyll · .gitignore
└── README.md
```

## Run locally
Open `index.html` in a browser, or run `python -m http.server 8000` in this folder and visit `http://localhost:8000`.

## Replace images
Save your photos in the folders above using **exactly these filenames** (`.jpg`). Until a file exists, a striped placeholder showing the filename is displayed. For PNG files, change the extension in the matching `<img src>`.

## Update content
- Page text: edit the HTML files.
- Explore My World panel texts: the `WORLD` object in `js/script.js`.
- LinkedIn URL, navigation, footer text: top of `js/script.js`.
- **Check:** the internship *Department* shows `[To be confirmed]` in `about.html` because the source document names two different departments.

## Publish with GitHub Pages
```bash
cd portfolio
git init
git add .
git commit -m "Initial commit: personal portfolio website"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/portfolio.git
git push -u origin main
```
Then on GitHub: **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)` → Save**.
After 1–2 minutes the site is live at `https://YOUR-USERNAME.github.io/portfolio/`.

To publish later changes:
```bash
git add .
git commit -m "Add photos"
git push
```
No command line? Create the repository on github.com, choose **Add file → Upload files**, drag in the *contents* of this folder (including the `images` folders and `.nojekyll`), and commit.
