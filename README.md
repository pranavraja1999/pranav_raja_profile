# Pranav Raja: personal website (single file)

The whole site is ONE file: `index.html`. The six "pages" (Home, Research, Try it, Journey, Talks, Contact) switch inside it, with their own addresses such as `yourname.github.io/#/research`. The back button works.

## Put it on GitHub Pages
1. Create a public repository named `YOUR-USERNAME.github.io`.
2. Click Add file > Upload files and drag in `index.html` (and the `assets` folder if you add files to it).
3. Commit. In Settings > Pages, choose "Deploy from a branch", branch `main`, folder `/ (root)`.
4. After a minute the site is live at https://YOUR-USERNAME.github.io

## Optional extras (the site works without them)
Create a folder called `assets` in the repository and upload:
- `photo.jpg` (portrait, about 480 x 600)
- `Pranav_Raja_CV.pdf`
- `Pranav_Raja_Research_Statement.pdf`
Keep these exact names, or the buttons and photo will not appear.

## Demo notes
"Try it" collects nothing. Task 3's hint is wrong on purpose and is disclosed afterwards; set `FLAWED_HINT_TASK = null` in index.html to turn that off.
