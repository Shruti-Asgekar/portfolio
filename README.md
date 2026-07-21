# Shruti Asgekar — Portfolio

A minimal, framework-free multi-page portfolio site: a home page with a project gallery, plus a dedicated page per project.

## Folder structure

```
/portfolio
  index.html                     ← home page (hero + project grid)
  /projects
    kreativecart.html
    leaf-disease-cnn.html
    smart-doc-classifier.html
    eduforum.html
  /assets
    /css
      style.css                  ← all styles, shared by every page
    /images
      hero.jpg                   ← profile photo
      kreativecart.svg           ← local illustration (no stock photo used)
  README.md
```

Project pages pull `Leaf Disease Detection`, `Smart Document Classifier`, and `EduForum` images from Pixabay via hotlinked URLs (same images used in the original single-file version), so no extra image files are needed for those three.

## Editing content

- **Home page copy / bio / links** → `index.html`
- **Project card images, names, categories** → the `.card` blocks inside `index.html`
- **Full project write-ups, tech tags, GitHub links** → the individual files in `/projects`
- **Colors, fonts, spacing, hover effects** → `assets/css/style.css` (all pages share this one file, so a change there updates the whole site)

## Deploying

### GitHub Pages
1. Push this `portfolio` folder's contents to the root of a GitHub repository (or push the whole repo with this as the root).
2. In the repo, go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to "Deploy from a branch", pick the `main` branch and `/ (root)` folder.
4. Save — GitHub will publish the site at `https://<your-username>.github.io/<repo-name>/` within a minute or two.

### Netlify
1. Drag and drop the `portfolio` folder onto [app.netlify.com/drop](https://app.netlify.com/drop), or connect the GitHub repo.
2. No build command is needed — this is a static site, so leave the build settings blank and set the publish directory to `portfolio` (or the repo root if that's where these files live).

### Vercel
1. Import the repo at [vercel.com/new](https://vercel.com/new).
2. Framework preset: **Other** (no build step). Leave the output directory as the repo root (or `portfolio` if nested).

All links in the site use relative paths, so it will work correctly regardless of which of the above you choose or what subpath it's served from.
