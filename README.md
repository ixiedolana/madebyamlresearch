# madebyaml

Portfolio site for Anna, design researcher (madebyaml). It's one static page (`index.html`) with no build step, so it runs on GitHub Pages as is.

## Publish on GitHub Pages

1. Create a repo (for example `madebyaml`) and push these files to the `main` branch.
2. In the repo, go to **Settings → Pages**, set **Source** to "Deploy from a branch", then pick `main` and `/ (root)`.
3. Custom domain: `CNAME` holds `madebyaml.com`. Change it if your domain has a different ending, then add the DNS records GitHub lists (A records for the apex domain, or a CNAME record pointing to `<username>.github.io`).

## Make it yours

- **Avatar:** save your image as `assets/avatar.png`. A square image of at least 256×256 px works best. Until that file exists, the page shows the drawn placeholder.
- **What the guide says:** each section has a `data-say="..."` attribute. Edit the text there.
- **Featured case study:** everything inside `<section class="case" id="work">`. The journey chart data is the `stages` array in the script at the bottom of the page.
- **More work:** edit the `projects` array in the script. Each entry is: title, description, methods, year, card colour, handwritten quote.
- **Contact:** update the email, LinkedIn and CV links in `#contact`. Put your CV at `assets/cv.pdf` and set the CV link's `href` to that path.
- Remove the "Sample" lines once your real content is in.

## Accessibility rules this site follows

Keep these in mind when you edit, so the site stays readable (based on WCAG AA):

- **Fonts:** Atkinson Hyperlegible for all reading text. It was designed for low-vision readers and keeps letters like I, l and 1 distinct. The pixel font (Pixelify Sans) is only for the logo and the big panel titles.
- **Sizes:** body text is 17px. Nothing is smaller than 14px.
- **Contrast:** text is at least 4.5:1 against its background (3:1 for large text), in both light and dark mode. Use `--ink`, `--mute`, `--head`, `--link` and `--on-dark` for text instead of raw palette colours. Pink Mist, Muted Teal and Azure Mist are too light for text on white.
- **No text directly on patterns:** text over the header bands or the striped title bars always sits in a solid box.
- **Spacing:** line height 1.6, lines capped at about 66 characters, everything left-aligned, no italics.
- **Links:** say where they go ("Download CV", not "click here").

## Filling in the case studies

The page has two case studies: **Case study 1 (my first project)** and **Case study 2 (my biggest project)**. Search `index.html` for `CASE STUDY 1` or `CASE STUDY 2`.

- Every dashed box that starts with **"To add:"** is a placeholder. Replace the whole `<p class="todo">…</p>` with your own `<p>…</p>`.
- Fact table values marked `class="todo-i"`: replace the text and remove the `class`.
- **Images:** save files in `assets/` (the suggested names are shown in each box, like `assets/case1-cover.jpg`). Then replace `<div class="ph">…</div>` with `<img src="assets/case1-cover.jpg" alt="What the image shows">` and write a real caption in the `<figcaption>`.
- **Process at a glance:** each `<li>` is one phase. Rename, add or remove phases to match what you did.
- Update the two summary cards at the top of the Case studies section too.
