# syawaluddin-portfolio

Personal portfolio website of **Muhammad Syawaluddin Bin Adzran**, a final-year Analytical Economics undergraduate at Universiti Kuala Lumpur (UniKL). It presents data analytics, forecasting and economic research work, and doubles as the portfolio for internship applications and the KrackedDevs Ambassador submission.

**Live site:** https://syawaladon.github.io

**Internship availability:** 1 March to 18 June 2027 (Klang Valley), in Data Analytics, Data Engineering, Data Science and Economic Analysis.

The site was designed and directed by me and built with AI assistance. It is plain static HTML and CSS, hosted on GitHub Pages, with no frameworks, build step or tracking.

---

## Contents

1. [Overview](#overview)
2. [Site structure](#site-structure)
3. [Sections of the homepage](#sections-of-the-homepage)
4. [Project pages](#project-pages)
5. [Repository layout](#repository-layout)
6. [Design system](#design-system)
7. [Buttons and interaction](#buttons-and-interaction)
8. [Media handling](#media-handling)
9. [Accessibility and responsiveness](#accessibility-and-responsiveness)
10. [Asset reference](#asset-reference)
11. [Updating the site](#updating-the-site)
12. [Deployment](#deployment)
13. [Content rules](#content-rules)
14. [Troubleshooting](#troubleshooting)
15. [Contact](#contact)

---

## Overview

The homepage follows the order of my resume: Education, Technical Skills, Projects, Academic Assignments, Leadership, Certifications and Contact. It is kept compact so a recruiter can scan it quickly. Three main projects each have a demo video, a short result and links to a case study, GitHub and, where available, a Power BI file. Every image can be opened full size.

Key features:

- Resume downloads with clean file names, with and without a photo.
- Three main projects with autoplaying muted demo videos and a result summary.
- Download Power BI buttons for Ringgit Reality and EcoSync MY.
- Dean's List certificates in the Education section.
- Five academic assignment cards with click-to-enlarge outputs.
- Leadership and certification cards with photos that open full size.
- A consistent orange-and-black design with a three-level button system.
- Responsive layout checked from 320 px to 1440 px wide, with no horizontal scrolling.

## Site structure

| Page | File | Purpose |
|---|---|---|
| Homepage | `index.html` | Resume-style overview of everything |
| EconsGPT hub | `econsgpt.html` | Explains how the three EconsGPT parts fit together |
| Economic Dashboard | `economic-dashboard.html` | EconsGPT Visualize case study |
| Economic Analysis | `economic-analysis.html` | EconsGPT AI Assistant case study |
| Economic Machine | `economic-machine.html` | EconsGPT Forecast case study |
| Ringgit Reality | `ringgit-reality.html` | Power BI cost-of-living dashboard case study |
| EcoSync MY | `ecosync-my.html` | DOSM Datathon 2026 case study |

All subpages share the brand link `syawaluddin-portfolio`, which returns to the homepage, and the same stylesheet.

## Sections of the homepage

**Hero.** Name, headline, a short introduction with highlighted keywords, and a summary panel with targeting, core tools, leadership and internship dates. Below it are the Download Resume and Download Resume with Photo buttons.

**01 Education.** University, degree, study period, CGPA of 3.66 / 4.00 and Dean's List semesters. An Academic recognition row shows the three Dean's List certificates (October 2024, March 2025, March 2026). Each opens full size.

**02 Technical Skills.** Four groups: programming and machine learning, visualisation and tools, data analytics practice, and econometrics and statistics (coursework).

**03 Projects.** EconsGPT, Ringgit Reality and DOSM Datathon 2026: EcoSync MY. Each shows a video, a caption, a result box, and the Question, Data and method, Tools and My role fields, followed by Case study and GitHub buttons. Ringgit Reality and EcoSync MY also have a full-width Download Power BI button.

**04 Academic Assignments.** Five group assignments: Thai Baht exchange rate volatility, forecasting South Korea's GDP to 2030, inflation determinants across 15 Asian countries, FDI, inflation and U.S. GDP growth, and NBA minutes versus points. Each card has an output image, course, period, objective, finding and methods. Extra EViews outputs open from links on the card. These were group assignments. I carried out the analytical work described and do not claim sole authorship of the reports.

**05 Leadership and Campus Involvement.** Vice President of the Analytics & Economics Association, Project Co-Director of the Python Training-of-Trainers, Project Director of the Python Workshop: Participants Edition, and the club's Iconic Academic Club recognition (2026).

**06 Certifications.** Associate Data Analyst in SQL (DataCamp, August 2026) and Google Data Analytics Professional Certificate (Coursera, December 2026).

**07 Contact.** Email, LinkedIn and GitHub in one row, with the internship availability statement.

## Project pages

**EconsGPT: Economic Intelligence MVP.** An AI-assisted economic data exploration system for G20 economies. It uses World Bank API indicators stored in SQLite, three Ollama assistants (text-to-SQL, economic interpreter and country report), XGBoost forecasts for GDP, unemployment and inflation, a Random Forest recession classifier and K-Means clustering. It is a basic AI-assisted data exploration system, not an autonomous agent. It has three case studies:

- Visualize: an interactive dashboard of GDP, inflation and unemployment (live Streamlit app).
- AI Assistant: plain-language questions turned into SQL and answers, running locally on Ollama.
- Forecast: forecasting, recession classification and clustering (live Streamlit app).

**Ringgit Reality: Malaysian Economic Indicators Dashboard.** A four-page Power BI dashboard on CPI, OPR and fuel prices from OpenDOSM and Bank Negara OpenAPI, with state-level CPI and a DAX-based Reality Calculator that shows how much more salary is needed to hold the same purchasing power.

**DOSM Datathon 2026: EcoSync MY.** A team project built with the team Metric Minds, where I was team leader. It uses 10 official datasets across 16 states and three engines: a weighted readiness ranking, a bidirectional LSTM visitor forecast tested against a naive baseline, and a LightGBM transport cost model explained with SHAP. It is delivered as a five-tab Power BI dashboard with a What-If Planner. The results are reported openly, including that the naive baseline beat the neural network.

## Repository layout

```
syawaladon.github.io/
├── index.html
├── econsgpt.html
├── economic-dashboard.html
├── economic-analysis.html
├── economic-machine.html
├── ringgit-reality.html
├── ecosync-my.html
├── style.css
├── README.md
└── assets/
    ├── muhammad-syawaluddin-bin-adzran-resume.pdf
    ├── muhammad-syawaluddin-bin-adzran-resume-picture.pdf
    ├── downloads/
    │   ├── ringgit-reality-power-bi.pbix
    │   └── ecosync-my-power-bi.pbix
    ├── images/        (screenshots, certificates, photos, assignment outputs)
    └── videos/        (project demo videos, mp4)
```

GitHub Pages is **case sensitive**. Keep every file name lowercase, exactly as listed here.

## Design system

The site has an editorial look: ivory paper, charcoal ink, a single orange accent, serif headlines, sans-serif body text and monospace metadata. It uses system font stacks only, so there are no font downloads.

| Token | Value | Use |
|---|---|---|
| `--paper` | `#F5F1E8` | Page background |
| `--ink` | `#1C1B18` | Main text |
| `--ink-2` | `#47443C` | Body text |
| `--grey` | `#6B655A` | Secondary text |
| `--rule` | `#CFC7B6` | Dividers and borders |
| `--orange` | `#B4541F` | Accent, buttons, highlights |
| `--orange-t` | `#9A4519` | Small orange text (higher contrast) |
| `--orange-dk` | `#8F4217` | Hover state |

Orange is used on purpose: for section labels, project title descriptors, key numbers, selected keywords and buttons. Body text stays dark.

## Buttons and interaction

The button system has three levels, applied by importance of the action:

| Level | Look | Used for |
|---|---|---|
| Primary | Solid orange, white text | Download Resume, Case study, Download Power BI, the email contact |
| Secondary | Orange outline, orange text | Download Resume with Photo, GitHub, live dashboard links |
| Text link | Orange text, underline on hover | Navigation, Back to portfolio, inline links, extra output links |

All buttons share height, padding, corner radius and mono uppercase type. Solid buttons darken on hover. Outline buttons get a faint orange tint on hover. All have pressed and keyboard-focus states, and a 44 px minimum height on touch screens.

The resume buttons use the HTML `download` attribute, so files save as `muhammad-syawaluddin-bin-adzran-resume.pdf` and `muhammad-syawaluddin-bin-adzran-resume-with-photo.pdf`. The Power BI buttons save as `ringgit-reality-power-bi.pbix` and `ecosync-my-power-bi.pbix`.

## Media handling

- **Videos** use `autoplay loop muted playsinline` with native controls, so visitors can pause, replay and unmute. If a browser blocks autoplay, the visitor can press play. There is no JavaScript on the site.
- **Images** sit in fixed-ratio frames so rows stay aligned. Charts, tables and certificates are shown whole. Leadership photos fill their frames with a crop set per photo.
- **Click to enlarge:** images are links that open the full-size file in a new tab. Pictures not yet uploaded show a dashed placeholder with the expected file name.

## Accessibility and responsiveness

- Semantic landmarks, a skip link and descriptive link labels.
- Visible focus rings on every interactive element.
- Text contrast checked against the paper background, with a darker orange for small text.
- Breakpoints at 1179, 1000, 900, 700 and 479 px.
- Tested at 320, 390, 480, 768, 1024, 1180, 1280 and 1440 px with no horizontal scrolling.

## Asset reference

**Videos** (`assets/videos/`): `text-to-sql.mp4`, `economic-interpreter.mp4`, `country-report.mp4`, `reality-calculator.mp4`, `national-overview.mp4`, `category-breakdown.mp4`, `state-map.mp4`, `ecosync-overview.mp4`, `ecosync-business-visitors.mp4`, `ecosync-costs.mp4`, `ecosync-model-results.mp4`, `ecosync-what-if.mp4`.

**Images** (`assets/images/`):

- Assignments: `thai-baht-chart`, `thai-baht-arch-lm`, `thai-baht-garch`, `south-korea-gdp-series`, `south-korea-arima`, `inflation-panel-results`, `inflation-hausman`, `inflation-pedroni`, `us-gdp-regression`, `us-stationarity-tests`, `nba-scatterplot`.
- Dean's List: `dean-list-oct-2024`, `dean-list-mar-2025`, `dean-list-mar-2026`.
- Leadership: `aea-committee`, `python-trainer`, `python-workshop-participants`, `aea-club-recognition`.
- Certifications: `datacamp-sql-certificate`, `google-data-analytics`.
- Project pages: `ecosync-overview` (video poster), `dashboard-gdp-choropleth`, `dashboard-correlation-heatmap`, `dashboard-inflation-unemployment`, `machine-gdp-forecast`, `machine-confusion-matrix`, `machine-cluster-scatter`.

All images are `.png`.

## Updating the site

1. Edit the HTML or CSS in your local clone.
2. Open `index.html` in a browser to check the change.
3. Keep file names lowercase and inside the folders above.
4. Commit and push:

```
git add .
git commit -m "Update portfolio"
git push
```

Adding a new assignment: copy an existing `.ac` card in `index.html`, change the text and image path, and keep the same frame class so alignment holds. Adding a photo: upload a `.png` to `assets/images/` with the exact name shown in its placeholder box.

## Deployment

The site is served by GitHub Pages from the repository root of the `main` branch. The repository must be named exactly `syawaladon.github.io`. After each push, GitHub builds the site in one to two minutes. Check the **Actions** tab for a green "pages build and deployment" run.

The stylesheet link carries a version tag (`style.css?v=20261222`) so browsers fetch new styles. Change the number when you update the CSS and the live site looks stale.

## Content rules

These rules keep the portfolio accurate and safe to publish:

- No phone number on the public site. The resume PDFs in `assets/` are copies with the phone number removed.
- No identity numbers on certificates. The Dean's List images have the student ID line removed.
- No invented projects, results, photos, certificates or links.
- Group work is described as group work, and sole authorship is not claimed.
- EconsGPT is described as a basic AI-assisted data exploration system, not an autonomous agent.
- No em or en dashes in site text.
- The resume is the final authority for roles, dates and awards, for example "Iconic Academic Clubs (2026)".

## Troubleshooting

| Problem | Likely cause and fix |
|---|---|
| Site looks unstyled or old online but fine locally | Old cached CSS. Hard refresh with Ctrl+F5, try a private window, check that `style.css` is in the repo root with the latest content, and bump the `?v=` number |
| An image shows a dashed placeholder | The file is missing or named differently. Upload the `.png` to `assets/images/` using the exact name printed in the box |
| A video shows a blank frame | `assets/videos/` is missing that `.mp4`. Upload it with the exact name |
| Power BI button gives a 404 | The `.pbix` files are not in `assets/downloads/` |
| Works locally but not online | Check capital letters in file names, files in the wrong folder, or uncommitted files |
| Autoplay does not start on a phone | The browser blocked it. Tap the play button |

## Contact

- Email: syawaluddin.adzran@gmail.com
- LinkedIn: https://www.linkedin.com/in/muhammad-syawaluddin-bin-adzran
- GitHub: https://github.com/syawaladon
