# Portfolio evidence inventory

Prepared 2026-12-17. This is a local review build, not a deployment.

## Project cards

- ALLWRAPS: `C:/Users/Skywalker/Desktop/allwraps website/Allwraps`. Description based on README and built `site/`. Screenshot captured from the actual homepage served locally. Public deployment not verified.
- Leadgen: `C:/Users/Skywalker/Desktop/Leadgen`. Description based on README, package.json and React source. Screenshot captures the existing built frontend without a connected Python API/PostgreSQL; its offline message is intentionally retained. No customer database or credentials copied.
- Wrap Leads EJ: `C:/Users/Skywalker/Desktop/Wrap-Leads-EJ`. Description based on README and app.py. Actual application launched with a separate empty preview SQLite database, without running an external search or sending messages.

Screenshots are stored under `assets/images/projects/`. The cards link to full-size captures; no fake GitHub or demo links are used.

## Certificates

Original source: `C:/Users/Skywalker/Desktop/Certificates`.
All five PDFs are copied unchanged to `assets/certificates/`. PNG previews were rendered from page 1 with Poppler and visually checked.

- IBM SkillsBuild: Cloud Computing Fundamentals, issued 2026-12-09. Credly link copied from the PDF; remote validity has not been checked.
- Claude Code Build Day Astana: participation, 2026-12-02. HCK-2026-8YA28164 and HCK-2026-Z3WXG21Q describe the same event and recipient, so share one card with links to both originals.
- Skills Enbek: Python data analysis and forecasting with AI, 36 hours, 2026-10-12. Abylkas Saginov Karaganda Technical University.
- FinIQ 2026: participation in the republican financial security dictation. No exact day/month is printed on the document.

## Content maintenance

Card markup is in `index.html`; translations in `js/portfolio-content.js` cover EN, RU, KZ, DE and JA. Presentation is in `css/evidence.css`.
Old illustrative project cards and unsupported AI/Docker certificate cards were replaced. The template employment/education section is retained in source but hidden pending owner confirmation; its navigation link now opens certificates. Other existing biography and skills claims have not been independently verified by this update.
