# Academic Website

Replica-style academic portfolio inspired by Anil Ozturk's layout and customized with Muhammad Ibrahim Qasmi's data.

## Structure

- `index.html` - About
- `education.html`
- `experience.html`
- `projects.html` - selected AI projects, project archive, and technical skills
- `competitions.html` - Kaggle competitions
- `coding-competitions.html`
- `hackathons.html`
- `publications.html` - published papers, preprints, and research in progress
- `community-leadership.html`
- `assets/styles.css`
- `assets/script.js`
- `assets/portrait.jpg`
- `assets/translations.js`, `assets/translations-extra.js`, `assets/interface-translations.js` - the nine other languages

## Notes

- Old pages are preserved as redirects:
  - `local-competitions.html` -> `hackathons.html`
  - `patents.html` -> `community-leadership.html`
  - `certifications.html` -> `publications.html`

- The CV buttons open the research CV on research.ibrahimqasmi.com. `vercel.json` sends the old address `/assets/My_CV.pdf` there too.
- The translations find a text by its position on the page. Put a new entry after the old ones, or give it the class `paper`, so that the others keep their place.

## Run

Open `index.html` in any browser.
