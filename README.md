# NPTEL Revision (Big Data Analytics + Photonics)

Mobile-friendly revision page. Single `index.html`, no build step, no dependencies.

- **Big Data Analytics**: 110 past questions, Weeks 1-10
- **Photonics**: 96 past questions (Weeks 1-4 and 6-9, Week 5 light-sources questions pending)
- **My Notes**: Photonics short notes in points (formulas, past-question maps, traps). Big Data notes coming.

Practice mode shows green/red instantly with explanation. Quick revision mode shows answers directly. Weak list is saved in the browser (localStorage).

## Deploy

**Vercel**: import this repo, Framework Preset = Other, leave build command and output directory empty, Deploy.

**GitHub Pages**: Settings, Pages, Source = Deploy from a branch, Branch = main, folder = / (root).

**Local**: just open `index.html`.

## Adding more questions

Question data lives inside `index.html`: `Q` (Big Data) and `PQ` (Photonics) arrays, week names in `WEEKS` / `PWEEKS`. Notes live in the `NOTES` object.
