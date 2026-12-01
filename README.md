# Research and professional portfolio

A static academic-style website for PhD and full-time job applications. Open `index.html` in a browser to preview. No installation, JavaScript, or build step is required.

## Edit your information

Your full name was not included in the supplied profile, so `Your Name` remains a placeholder. Replace it in every HTML file, including page titles and the shared header. The header keeps the name on one line. Contact details, employers other than Fraunhofer, universities, and dates have not been invented. Add any of those you wish to display.

The home page follows this order: introduction, Research Interests, Projects & Work, Background. The research interests text is preserved as supplied. There is no portrait, CV download, skills section, or hiring section.

## Project pages

Every title in the home page's project list links to a separate static HTML page:

- `projects/generative-medical-imaging.html` — master's thesis.
- `projects/agentic-route-choices.html` — road toll simulation.
- `projects/eit-reconstruction.html` — EIT reconstruction.
- `projects/automotive-parts-detection.html` — RF-DETR detection.
- `projects/multi-omics-prediction.html` — biological prediction.

Each page includes an overview, research question, approach, outcomes, and links back to the project list and to another project. Links navigate in the current tab, so visitors can use the browser Back button normally. All pages work independently, including when opened directly.

Edit the corresponding HTML file to add further details, results, or links to your repository. Add only figures and materials you want to make public. To add a project, copy one of these pages, update its title, description, content, and navigation, then add a linked entry to `index.html`. Shared styling is in `styles.css`.

## Publish on GitHub Pages

1. Create a public repository named `YOUR-USERNAME.github.io`, substituting your GitHub username. Preserve any existing files you need before replacing an existing site.
2. Upload the extracted ZIP contents to the repository root. Keep the `projects` folder intact alongside `index.html`, `styles.css`, and `favicon.svg`.
3. Commit the files, then open Settings → Pages.
4. Choose Deploy from a branch, your default branch (usually `main`), and `/ (root)`. Save.
5. Wait for the Pages deployment. The actual URL and status appear in Settings → Pages.

For a repository with another name, the site address is `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`. Relative links support both root and project sites. Future commits to the publishing branch deploy automatically. The `.nojekyll` marker is included; private repository hosting depends on your GitHub plan.

You can also preview locally by running `python3 -m http.server 8000` in this directory, then visiting http://localhost:8000.

The website has no download footer, footer label, or footer divider. A separate download page is available through the chat link and is excluded from the exported portfolio.

## Edit GitHub links

HTML comments marked EDIT identify example links. Visible “placeholder” badges have been removed. Changing an `href` URL does not change link text; the buttons keep their normal labels (GitHub and Code). The URLs are still examples until you replace them.

Replace `https://github.com/YOUR-USERNAME` in all six HTML files with your GitHub profile URL. For each project, replace its repository URL in both the homepage and its detail page. To omit a repository button, remove its `a.repository-link` from the homepage and the corresponding `div.repository-links` block from the detail page. Keep the Read more link, which opens the project description.

## Edit contact links

In `index.html`, replace `mailto:your.name@example.com` with your real email link and `https://www.linkedin.com/in/YOUR-PROFILE/` with your LinkedIn URL. No form service or backend is needed. The email button opens the visitor's email app. Your name and actual contact URLs are still examples because you have not supplied them.

## Grid and contact icons

Every project card takes one equal-width grid cell. Six projects automatically form three rows of two on desktop; narrow screens use one column. Add a project by copying an article inside `div.project-grid` and creating its detail page. The Email and LinkedIn controls use inline SVG symbols, accessible labels, and hover titles; their URLs remain editable in `index.html`.
