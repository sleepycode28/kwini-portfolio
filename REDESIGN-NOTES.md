# Editorial portfolio redesign — isolated branch

Branch: `redesign/editorial-portfolio-2026`
Base: `main` (unchanged)
Live hosting: not deployed or modified.

## Source and deployment audit
- Existing project is a static HTML/CSS/JavaScript Firebase Hosting site.
- Existing pages share legacy styles and scripts; several pages contain placeholder project content and old navigation patterns.
- `firebase.json` publishes the repository root and uses a catch-all rewrite to `/index.html`.
- `.firebaserc` has an empty `projects` mapping. The live URL suggests a Firebase project ID, but the live site could not be fetched during this audit and the repository does not establish a verified deployment target. Do not deploy until Firebase project ownership, target, and preview workflow are confirmed.
- The deployed site and current default branch have not been proven to be synchronized. Treat the live deployment as protected.

## Changes in this branch
- New editorial homepage in `index.html`.
- Shared responsive styles in `portfolio.css`.
- Lightweight navigation/year script in `portfolio.js`.
- New selected-work page in `projects.html`.
- New about/experience page in `about.html`.
- Existing project assets reused; original legacy pages and assets retained.

## Content accuracy
- Functional QA Specialist is included as the current role, without inventing employer, start date, testing tools, or responsibilities.
- Existing Kumazon, Sparkly Maid, and Spaceduck details are retained from the repository CV/about page. The Kumazon end date/current status needs confirmation if it is not still active.
- Zenita metrics are labelled as a historical snapshot from the existing case study, not current results.
- Newer initiatives such as Kumazon Command Center, AEO/GEO intelligence, and CALLSHIELD are not represented as shipped case studies in this initial implementation.

## Safety / release
- No changes to `main`.
- No Firebase deployment or production configuration change.
- Before release: verify current live source, confirm role chronology and QA details, review all image paths and resume link, run mobile/desktop link and accessibility checks, then configure an isolated Firebase preview channel.
