# Diwakar Edits — portfolio site

Single-file static site (GitHub Pages ready). Everything you need to change is in the `CONFIG` block near the bottom of `index.html`.

- **Name / roles / bio / toolkit**: `name`, `brand`, `roleA`, `roleB`, `aboutHTML`, `toolkit`
- **Contact**: `email`, `whatsappDisplay`, `whatsappNumber` (country code, no +), `instagram`, `igHandle`, `youtube`, `ytHandle`
- **Contact form**: set `formspree` to your Formspree endpoint, or leave empty to open the visitor's email app
- **Photos**: put files in `images/` and set `PHOTO_URL: "images/hero.jpg"`, `ABOUT_PHOTO: "images/about.jpg"`
- **Projects**: either add `videos/<v>.mp4` + `posters/<v>.jpg`, or add `yt:"<YouTube id>"` to a project
- **Stats, services/prices, skills, tools**: edit the arrays

## Publish on GitHub Pages
1. Create a repo named `<username>.github.io`
2. Upload `index.html` plus the `images/`, `videos/`, `posters/` folders
3. Settings → Pages → Deploy from branch `main` → `/root`
