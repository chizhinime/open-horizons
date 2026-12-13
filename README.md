# Open Horizons — Global Opportunities MVP

A responsive, mobile-first global opportunity discovery website built with **HTML, CSS and vanilla JavaScript**. It is designed around the agreed MVP: worldwide audience, manually curated listings, detailed funding information, searchable directories, bookmarks stored on-device and links to official application sources.

## Run locally

This project uses `fetch()` to read `data/opportunities.json`, so run it through a local web server rather than opening `index.html` directly as a `file://` URL.

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

## Pages

- `index.html` — homepage and category discovery.
- `explore.html` — all-opportunities directory with search and filters.
- `scholarships.html` — scholarship directory.
- `internships.html` — internship directory.
- `programmes.html` — fellowships, conferences, exchanges, research, training and volunteering.
- `opportunity.html?id=...` — opportunity details page, generated from the selected JSON record.
- `saved.html` — visitor's locally saved opportunities.
- `about.html` — purpose, verification approach and contact information.
- `privacy.html` — starter privacy policy for the current local-storage-only MVP.

## Current MVP functionality

- Search by title, organization, destination, category and description.
- Filter by category, funding type, destination and education/career level.
- Filter for flight/travel coverage and accommodation coverage.
- Filter for listings with eligibility information and a supplied deadline.
- Sort by recently added or soonest deadline.
- Show deadline date and status (applications open, closing soon or deadline passed) when a deadline is supplied.
- Save and unsave listings using browser `localStorage`; no account is required.
- Link to an official application URL only when a valid HTTPS URL is supplied and the listing is not sample content.
- Responsive navigation, empty states, accessible form labels, keyboard focus styles and reduced-motion support.

## Opportunity publishing workflow

You will supply a PDF, official programme page or another source link. Review the source and create/update one object in `data/opportunities.json`. The site is deliberately set up for manual curation in this first version.

### Important publishing rules

1. Do not label a listing `fully-funded` just because tuition is covered.
2. Mark flight, accommodation, meals, stipend and tuition independently. Use `unspecified` when the source does not say.
3. Do not invent a deadline, age range, nationality list, stipend amount or required document.
4. Prefer the official provider's page or PDF as the source and application link.
5. Set `status` to `published` only after the content has been reviewed. Keep sample data visibly marked.
6. Check the deadline and whether the application is still open before publishing and periodically after that.

The current JSON includes three deliberately fictional **sample preview records** to demonstrate the interface. They are not active opportunities and have no application links. Replace them with verified listings before public launch.

## Design direction

The visual system takes cues from the supplied retro scrapbook/web illustration: warm ivory canvas, pastel pink/lavender/yellow/mint accents, dark outlined components, dotted dividers, bold slab display headings, browser-window details and small decorative stars. The layout is adapted for an international opportunities service: clear content hierarchy, legible information, accessible controls and funding details that are easy to compare.

## Before launch

- Replace the sample listings with reviewed, real opportunities.
- Replace the demonstration contact address in `about.html` with a real monitored inbox.
- Review the privacy policy with the real operator details and applicable privacy requirements.
- Add a real domain and test all routes on the production host.
- Add a sitemap, robots file, canonical URLs and unique metadata for production opportunity pages.
- Apply for Google AdSense only after the site has substantial original, useful content and complies with current AdSense policies. Ads are not included or configured in this project.

## Technology

No build step and no third-party JavaScript dependencies. Google Fonts are loaded from Google Fonts.
