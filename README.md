# Nextwork — dual job-portal UI demo
Two distinctly designed responsive static prototypes using fictional data. No real accounts, payments, AI calls, applications, credentials or backend integration.

- `/apex/`: immersive Apple-inspired discovery and career workflows.
- `/folio/`: editorial job-first workspace with side rail and job digest.
- Candidate, employer, admin, saved roles, sample applications, search, match breakdown and career tools.
- Locally hosted Inter and Motion; responsive WebP images, fluid transitions, keyboard access and reduced motion.
- Legacy `?design=apex` and `?design=folio` links are supported.

## Deploy on Vercel
Import this repository, select Other framework, root directory repository root, output directory `public`; no build or environment variables are necessary. Vercel will serve the two routes under the selected project's deployment domain. The root opens Apex by default.

To run locally: `python3 -m http.server 8080 --directory public`, then open /apex/ or /folio/.

FOLIO v2 follows Apple's [Design principles](https://developer.apple.com/design/human-interface-guidelines/design-principles/) and [Motion guidance](https://developer.apple.com/design/human-interface-guidelines/motion), using the existing MIT-licensed [Motion](https://github.com/motiondivision/motion) JavaScript animation engine for scene entrances, spring-driven cards, visible profile-fit progress, and section transitions. APEX is kept visually unchanged. Respecting reduced motion removes decorative effects.
