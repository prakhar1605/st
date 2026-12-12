# NPTEL Revision (Big Data Analytics + Photonics)

Mobile-friendly revision page. `index.html` plus a `pdfs/` folder, no build step, no dependencies.

- **Big Data Analytics**: 110 past questions, Weeks 1-10
- **Photonics**: 96 past questions (Weeks 1-4 and 6-9, Week 5 light-sources questions pending)
- **My Notes**: Photonics and Big Data short notes in points (formulas, definitions, tables, past-question maps, traps), with search and a traps-only filter.
- **Mind Maps**: last-minute week-wise mind maps, Photonics (12 weeks, Q / star / trap filters, Numericals and Naam batao sections) and Big Data (11 weeks, PYQ / HIGH / Quick fact filters, Last 15 minute page). Search and open-all included. The original PDFs are in `pdfs/` and linked from the page.

Practice mode shows green/red instantly with explanation. Quick revision mode shows answers directly. Weak list is saved in the browser (localStorage).

## Deploy

**Vercel**: import this repo, Framework Preset = Other, leave build command and output directory empty, Deploy.

**GitHub Pages**: Settings, Pages, Source = Deploy from a branch, Branch = main, folder = / (root).

**Local**: just open `index.html` (the Original PDF links need the `pdfs/` folder next to it).

## Adding more questions

Question data lives inside `index.html`: `Q` (Big Data) and `PQ` (Photonics) arrays, week names in `WEEKS` / `PWEEKS`. Notes live in the `NOTES` object, mind maps in the `MM` object.
