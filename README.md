# madebyaml

Portfolio site for Anna, design researcher (madebyaml). It's one static page (`index.html`) with no build step, so it runs on GitHub Pages as is.

## Publish on GitHub Pages

1. Create a repo (for example `madebyaml`) and push these files to the `main` branch.
2. In the repo, go to **Settings → Pages**, set **Source** to "Deploy from a branch", then pick `main` and `/ (root)`.
3. Custom domain (optional, later): once you own a domain, add a file named `CNAME` containing it (e.g. `madebyaml.com`) and add the DNS records GitHub lists under Settings → Pages.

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

## Case studies

The page has two case studies: **UW CUBE: charity donation app** (search `index.html` for `CASE STUDY 1`) and **CxC hacker dashboard** (`CASE STUDY 2`). Their screens are in `assets/` (`cube-hifi.jpg`, `hacker-*.jpg`).

- They are short on purpose for now. To go deeper later, add chapters inside each case study's `<section>` using the same pattern: `<div class="chapter"><h4>Heading</h4><div>...</div></div>`.
- Useful chapters to add: research and users, process at a glance, findings with evidence, iteration based on feedback, and outcome.
- Images: `<figure class="slot"><img src="assets/file.jpg" alt="What it shows"><figcaption>Caption</figcaption></figure>`. Use `<div class="compare">` around two figures to show rough and final side by side.
- Update the summary cards at the top of the Case studies section if you change a project's title or summary.

## Two versions

- **Jobs version** (main link): `index.html`, served at `https://ixiedolana.github.io/madebyamlresearch/`
- **Hackathon version:** `hackathons/index.html`, served at `https://ixiedolana.github.io/madebyamlresearch/hackathons/`

They share `assets/` (the hackathon page uses `../assets/`). They are separate files, so a change to shared content (a case study, the timeline, contact details) needs to be made in both. The hackathon version differs in its status bar, About text, the Hackathon projects list (moved near the top), the menu order and the contact text.

Résumés (web copies without the phone number):
- `assets/cv-jobs.pdf`: work résumé, linked from the jobs version
- `assets/cv-hackathons.pdf`: hackathon résumé, linked from the hackathon version
