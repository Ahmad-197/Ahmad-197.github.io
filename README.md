# Graduate research & professional portfolio

A restrained academic personal website for a recent master's graduate applying to PhD programs and full-time roles. It has space for a thesis, projects, research interests, education, relevant experience, skills, a CV, and contact details. Plain HTML and CSS; no dependencies, JavaScript, or build step.

## Files

- `index.html` — all content, navigation, and page metadata.
- `styles.css` — responsive layout, colors, typography, and print styling.
- `favicon.svg` — browser-tab initials.
- `.nojekyll` — optional GitHub Pages static-file marker.

## Personalize the content

Open `index.html` in a text editor. HTML comments marked `EDIT` and `OPTIONAL` show where to make common changes. Every bracketed field is placeholder content.

| Location | What to replace |
| --- | --- |
| Page title and description in `<head>` | Your name, field, and a brief summary |
| Profile sidebar | Name, degree field, university, location, initials, and profile links |
| About me | Your interests, thesis topic, and a short description of your background |
| Interest tags | Three specific research or professional interests |
| Master's thesis | Title, year, university, question, methods, your contribution, and main finding |
| Project entries | Relevant coursework, independent work, or team projects and your own contributions |
| Education | Degree title, university, dates, and optional relevant coursework |
| Relevant experience | Internships, employment, assistantships, or substantial team projects |
| Skills & methods | Methods, tools, and working skills that you can demonstrate |
| Contact & CV | Email and the link to your actual CV |
| Footer | Your name and the year |

The introductory wording is written for both research and industry opportunities. Edit it to suit your field. Remove sections you do not need rather than leaving them empty. If you remove a main section, remove its corresponding sidebar navigation link as well.

### Add a portrait

Place `portrait.jpg` next to `index.html`. Replace the `<div class="portrait-placeholder" ...>...</div>` with:

```html
<img class="portrait" src="./portrait.jpg" alt="Your Name" width="132" height="132">
```

Alternatively, keep the initials block and change `YN` to your initials. Update the initials in `favicon.svg` as well.

### Add profile, thesis, and project links

Link placeholders are plain text until you add real URLs, so they do not lead to missing pages. Replace the corresponding `<span>` with an `<a>`:

```html
<a href="https://github.com/YOUR-USERNAME">GitHub ↗</a>
<a href="https://www.linkedin.com/in/YOUR-PROFILE/">LinkedIn ↗</a>
<a href="./thesis.pdf">Thesis PDF ↗</a>
<a href="https://github.com/YOUR-USERNAME/YOUR-PROJECT">Code ↗</a>
```

Put PDFs in the same folder as `index.html`, and use the exact filename in the link. Delete links you do not need. Copy a full `<article class="work-entry">...</article>` block to add a project, or remove a block to show fewer.

### Add email and CV

Replace the `email-placeholder` paragraph with your real address:

```html
<a class="email" href="mailto:you@example.com">you@example.com</a>
```

Place your CV in this folder as `cv.pdf`. Replace the `cv-placeholder` span with:

```html
<a class="cv-link" href="./cv.pdf">Curriculum vitae (PDF) ↗</a>
```

### Optional experience and education

Delete the `background-group` headed “Relevant experience” if you do not need it. Copy the education `record` block to add another degree. Describe real work and outcomes; project and thesis entries do not depend on having formal publications or teaching experience.

## Change the design

The variables at the top of `styles.css` control colors and fonts. The page uses local system fonts and makes no external requests. It includes a mobile layout, keyboard skip link, focus outlines, reduced-motion support, and print styles.

## Publish at YOUR-USERNAME.github.io

1. Create a GitHub repository named **YOUR-USERNAME.github.io**, replacing YOUR-USERNAME with your actual GitHub username. If it already exists, preserve any existing files you still need before replacing your site.
2. Extract this ZIP and upload its contents to the repository root. `index.html`, `styles.css`, and `favicon.svg` must sit together at the root, not in another folder. Include `.nojekyll` if your upload method supports hidden files; this template also works without it.
3. Commit the files to your default branch.
4. Open **Settings → Pages** in the repository.
5. Under **Build and deployment**, select **Deploy from a branch**. Choose **main** (or your actual default branch) and **/ (root)**, then save.
6. Once deployment completes, visit **https://YOUR-USERNAME.github.io/**. GitHub's Pages settings show the actual URL and deployment status.

For a differently named repository, the same settings publish to **https://YOUR-USERNAME.github.io/REPOSITORY-NAME/**. Relative asset and document paths work at either address. Future commits to the selected branch deploy automatically. GitHub Pages support for private repositories depends on your GitHub plan.

## Preview locally

Double-click `index.html` to open it in a browser. Or run this from the extracted folder:

```sh
python3 -m http.server 8000
```

Open http://localhost:8000. No installation or build is required.

## Finish your version

Replace bracketed fields, update metadata and initials, and add your actual CV and contact links. Remove unused entries. Check the result on a phone-sized screen and verify that the PDFs and links open correctly. The hosted template's download footer is omitted from this exported website.
