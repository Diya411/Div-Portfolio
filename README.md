# Divya M Gurav – Portfolio

A responsive, single-page portfolio built with plain HTML, CSS and JavaScript. There is no framework, no build step and no dependencies apart from Google Fonts. Everything lives in one file.

**Live site:** `https://diya411.github.io/<repo-name>/` (after you enable GitHub Pages, see below)

## Sections

- **Hero:** introduction, animated girl-with-laptop illustration, and Contact Me and View / Download CV buttons.
- **About:** short bio, plus an "Open to roles" block for entry-level / graduate fresher roles (Software Engineer, Full-Stack / Backend Developer, Business Analyst / Analytics Engineer, Machine Learning / Data Engineer).
- **Education:** cards showing class and percentage or CGPA. Hover or tap a card to see the college, board and year.
- **Skills:** hover or tap any skill to see which project(s) it was used in.
- **Projects:** Community Healthcare Website, VITAL-CORE, and AI Doctor with Vision & Voice.
- **Extra-curricular Activities:** Google Developer Group (GDG) On Campus Council.
- **Contact Me:** icon links for Email, LinkedIn, GitHub and Phone. Hovering an icon shows the actual address or number.

## Features

- Light and dark themes with a toggle in the nav bar. The choice is saved in `localStorage` and follows the device setting on the first visit.
- Smooth scroll animations: sections slide in from alternating sides, headings get an animated underline, the nav highlights the current section, and a progress bar runs along the nav.
- Fully responsive layout, with keyboard focus styles and tooltips that stay on screen on small devices.
- Respects `prefers-reduced-motion` by turning animations off.

## Project structure

```
.
├── index.html   # the whole site (HTML + CSS + JS)
└── README.md
```

If your file is named `portfolio.html`, rename it to `index.html` so GitHub Pages serves it as the home page.

## Customising

### Change colors and fonts

All design tokens are at the top of the `<style>` block, in `:root` (light theme) and `[data-theme="dark"]` (dark theme). Both use the **same variable names**, so you only edit values.

| Variable | Used for |
| --- | --- |
| `--bg` | Page background |
| `--surface` | Cards, nav bar, tooltips |
| `--text` | Main text (muted text is derived from it) |
| `--accent` | Buttons, links, highlights |
| `--font-display` | Headings and name |
| `--font-body` | Body text |
| `--font-script` | Handwritten "Hi, I'm" touch |

If you change a font, also update the Google Fonts `<link>` in the `<head>`.

### Add your CV link

1. Upload your CV PDF to Google Drive and set sharing to **Anyone with the link**.
2. Copy the file ID from the link. For `https://drive.google.com/file/d/ABC123/view`, the ID is `ABC123`.
3. In the `<script>` section, set:

   ```js
   const CV_FILE_ID = "ABC123";
   ```

Both CV buttons (hero and contact) will open the file in Drive's viewer, which also has a download option.

### Edit which projects a skill links to

In the `<script>` section, edit the `skillGroups` list. Each skill maps to an array of project names. An empty array shows "Not tied to a specific project yet."

```js
"Python (Basic)": [VC, AI],
```

### Update projects, education and roles

These are plain HTML blocks in the matching `<section>`. Edit the text directly.

## Run locally

Open `index.html` in any browser. No server is needed.

## Deploy with GitHub Pages

1. Push `index.html` and `README.md` to a GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. After a minute, your site is live at `https://<username>.github.io/<repo-name>/`.

## Tech

HTML5 · CSS3 (custom properties, grid, flexbox, keyframe animations) · vanilla JavaScript (`IntersectionObserver`, `localStorage`) · Google Fonts (Bricolage Grotesque, Literata, Caveat)

## Contact

- Email: [divyagurav107@gmail.com](mailto:divyagurav107@gmail.com)
- LinkedIn: [linkedin.com/in/divyamsgurav](https://linkedin.com/in/divyamsgurav)
- GitHub: [github.com/Diya411](https://github.com/Diya411)
