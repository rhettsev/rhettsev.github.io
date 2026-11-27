# Rhett Severns — Hugo portfolio

A custom Hugo portfolio with responsive white, charcoal, and mint styling, photo-led homepage, and reduced-motion-aware parallax.

## Preview
Install Hugo, then run `hugo server --bind 127.0.0.1` in this folder.

## Pages
- Home
- Projects: 2/4WD Dog Clutch, Differential R&D (in progress), Cable Carousel
- Work experiences: Argonne National Laboratory, CNH Industrial
- Resume: accessible HTML transcription and link to the existing original PDF

Content is stored in JSON front matter in `content/`. Shared page templates are in `layouts/`, styling in `static/css/main.css`, and navigation and parallax behavior in `static/js/main.js`.

The project and work experience content and images were migrated from the corresponding pages at https://sites.google.com/view/rhettseverns. Resume details were transcribed from the PDF embedded in its Resume page. Original confidentiality notices and in-progress status are retained. Expected graduation is December 2028, with availability for summer 2028 internships and a return to school in fall 2028. The externally linked original PDF still needs its older graduation date corrected. No new accomplishments or measurements were invented. The university attribution on the homepage was corrected to Argonne National Laboratory at the site owner's request.

## GitHub Pages
Push this folder to a GitHub repository with `main` as the default branch. Select **GitHub Actions** under repository Settings → Pages. The included workflow builds and deploys Hugo using the Pages-configured base URL. Local navigation and assets also work from a repository subdirectory.

When ready, configure `rhett.severns.net` in GitHub Pages and DNS. The source repository is `rhettsev/rhettsev.github.io`. Custom domain configuration is a separate step.

Typography uses Google Fonts with system fallbacks. No analytics or tracking are included.
