# tsarikahin.github.io

A one-page portfolio for Tarik Sahin, built with plain HTML and CSS.

## Preview locally

Double-click `index.html` to open it in your browser. No build step or dependencies are required. To preview over HTTP instead, run `python -m http.server 8000 --bind 127.0.0.1` from the repository root (requires Python), then open <http://127.0.0.1:8000>.

## Update the site

- Edit `index.html` to change the introduction, education, work experience, or selected publications.
- Keep each Work Experience bullet in its own list item and in the same order as the CV.
- Edit `styles.css` for layout and typography. The colors are grouped at the top. When publishing CSS changes, increment the `?v=` number in the stylesheet link in `index.html` so returning visitors request the new styles.
- The profile card uses `images/tarik-sahin.jpg`. After replacing it, check the crop on mobile and desktop.
- To add a research or personal project, copy an `<article>` in `#projects`. Give it a unique `id`, label the topic, and explain the problem, approach, and result. Link to the paper, code, or demo when available.
- Put web-sized figures in `images/`. Include dimensions, descriptive alt text, and a caption. Use the digital twin's `<details>` pattern for optional animations.
- The PINN project uses `images/pinn-workflow.svg` and four silent WebM simulations in `videos/`. Keep each video paired with its JPG poster, descriptive label, and caption. Native controls let visitors play them independently.
- Add publication or profile links when you have the exact URLs, rather than linking to publisher or platform homepages.

## Publish with GitHub Pages

Push the site files to `main`. In the repository's **Settings → Pages**, choose **Deploy from a branch**, then select **main** and **/(root)**. Save and wait for GitHub Pages to report the published URL.