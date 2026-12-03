# Digital Media Portfolio · Isabella Havens

Six projects from my Fundamentals of Digital Media class at the University of Cincinnati.

## What's in here

- `index.html`: the main page (cover, contents, and a preview of each project)
- `projects/`: one page per project, all using the same layout
- `css/styles.css`: every style for the whole site. Project colors are at the top under `:root`.
- `assets/images/`: project images
- `assets/video/`: `animated-name.mp4`, the Lab 9 animation. It plays on the project page, and the home page shows its final frame as a still image.

## Publish on GitHub Pages

1. Create a new public repo on GitHub, for example `digital-media-portfolio`.
2. Upload everything in this folder (keep the folder structure).
3. In the repo, go to **Settings → Pages**. Under "Branch," choose `main` and `/ (root)`, then save.
4. After a minute or two, the site is live at `https://havensir.github.io/digital-media-portfolio/`.

## Editing tips

- **Change text:** open the page's `.html` file and edit the words between the tags.
- **Swap an image:** replace the file in `assets/images/` with a new one using the same name.
- **Change a project's color:** edit its `--c-XX` value at the top of `css/styles.css`.
- **Add process images:** each project page without a gallery has a commented-out gallery block you can uncomment and fill in.
