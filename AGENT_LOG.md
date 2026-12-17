# Agent log

A record of every session with my AI coding agent, as the course syllabus asks for any use of generative AI. Newest entry at the bottom.

**Agent and model:** Claude Code in the Claude desktop app, running locally on my computer, with Claude Opus 5.5.

## 2026-12-16: Plan the site and gather the work

- **Asked:** To read the assignment on Canvas and build the portfolio from my own coursework.
- **Agent produced:** Read the assignment and rubric, then went through my course folders (BADM 554 notebooks, the team repository, the TalentSift workshop and my Website Project Part 2) and listed eight projects with real results I could show.
- **Checked or changed:** Two candidate notebooks (M7 and the week 13 agent log) turned out to be unfilled templates, so they were left out: an item has to show work I actually did. Every number on the site is copied from a notebook output, the team warehouse or my dashboard's summary file.

## 2026-12-16: First version

- **Asked:** A home page with an About section, a contact section and a list of projects; plain HTML and CSS for GitHub Pages.
- **Agent produced:** `index.html`, a first stylesheet, and the first four project pages.
- **Checked or changed:** Rendered the team's final deck to images so the coffee project shows the actual slides. Removed two credit lines that claimed my predictions were written before AI, because the notebooks did not support that claim.

## 2026-12-16: Design rounds

- **Asked:** Make the site presentable to employers, then look at it and improve it.
- **Round 1:** Warm editorial style (Fraunces headings, Inter body text, coffee-brown accent), project cards, and charts, tables and stat blocks built in plain HTML and CSS so each project shows its results on the page.
- **Round 2:** After looking at the home page, the two cards with images sat unevenly next to six without, so the two featured projects now share a wider top row. On the coffee project, the four warehouse totals were buried in a sentence, so they became stat blocks.
- **Round 3 (mobile):** Added a menu button for small screens, single-column cards, and bar charts whose labels sit above the bars. Checked every page at 375 px wide: no page scrolls sideways, no image is broken, and every internal link loads.

## 2026-12-16: Second computer, six projects replaced

- **Asked:** To take over the site on a second computer, search that computer for my past analysis reports, competitions and research, propose candidates, and replace projects only with my approval. Later, to add my BADM 550 practicum from a public-safe brief I wrote, without any company data.
- **Agent produced:** Installed Git, cloned the repo, and read about 1,650 files on the computer to list candidates with their source files, my part in each, and how to show them. Read my resume and application answers to fill in my roles and results. After I chose, wrote six new pages: the private-label pricing practicum, AI maternity insurance (Prudential AI Hackathon), TokenEstate (CTBC FinTech Competition), LEO satellite supply chain, the sustainable ecosystem fund, and event-photo clustering. Exported three slides as images, updated the home page, the About text and every pager, and removed six older pages: the two CTA projects, the NYC taxi audit, population growth, TalentSift and relational vs document.
- **Checked or changed:** I chose which projects to keep, add and remove, and that teammates are described by team size and my role rather than by name. The practicum page shows no company figures, names or slides, and its only numbers are a table labeled as made up; a search of the repository found no company name, teammate names, student numbers or contact details. Numbers are copied from the original decks, reports and spreadsheets. One sentence the agent wrote on the satellite page compared yearly totals with a calculated percentage; it was removed because the source does not state it. In the fund report, the solar income table has a unit mismatch (54,750 vs about 5,430 in ten-thousand NT$), so the page shows the report's IRR and payback figures but not that table. Every page was checked at 375 px and 1,280 px: no sideways scrolling, the menu opens, and all internal links and images load.
## 2026-12-16: Rewrite the introduction from my resume

- **Asked:** To revise the home page so it says what I studied, what I have done and what I do now, using my resume.
- **Agent produced:** A new headline, introduction, About section (now, before, competitions and research, interests), skills and contact line, drawn from my resume: NCCU B.B.A. in Risk Management and Insurance with the FinTech and AI programs, the CTBC Bank internship, competition results, club research and volunteering, and the Illinois MSBA.
- **Checked or changed:** No phone number, email or other private details from the resume were added. The home page still fits 375 px without sideways scrolling.
## 2026-12-17: English only

- **Asked:** To change every piece of Chinese text on the site to English.
- **Agent produced:** Removed the Chinese company names from the Taiwan supplier table on the LEO satellite page, keeping the English names. One supplier had no English name in my source deck, and none could be confirmed, so it is described as a fiber-optic component maker with its stock ticker (7717, from Taiwanese news coverage) rather than a guessed name.
- **Checked or changed:** A search of every page and the README found no Chinese characters left. The page still fits 375 px.
## 2026-12-17: English diagrams and a design pass

- **Asked:** Some slide images were still in Chinese, and the site should look more professional.
- **Agent produced:** Replaced the three Chinese slide images (maternity three stages, maternity app mock-ups, TokenEstate process) with English diagrams built in HTML and CSS. Their wording is translated from the slides, with nothing added. On the home page, added a highlights bar under the headline, cover panels for the six cards that had no picture, and a resume-style About section (education, experience, honors) taken from my resume.
- **Checked or changed:** The card covers use only figures already on the project pages (2nd place, 111 launches in 2025, 3 tranches, 5 scenes, 4 analyses); no practicum data appears. All nine pages were checked at 375 px and 1280 px: no sideways scrolling, the menu opens, no broken links or images, and no Chinese text remains.
## 2026-12-17: Site icon, link previews and a 404 page

- **Asked:** To add a site icon, link previews for social sharing, and a custom 404 page.
- **Agent produced:** A "KL" icon in the site's colors (SVG, plus PNG versions for older browsers and phones); Open Graph and Twitter tags on all nine pages, reusing each page's existing title and description, with one shared preview image; and a 404 page in the site's style that points visitors to the home page and the project list.
- **Checked or changed:** All nine pages still fit 375 px; each page's icons load and its preview tags show the right title and URL. The 404 page uses absolute /portfolio/ paths so it also works for missing pages inside projects/, so it was checked on the live site after pushing.
## 2026-12-17: Line illustrations on the project cards

- **Asked:** To remove the dark number covers on the project cards (I found them ugly) and to give the projects without a picture cute line-art illustrations instead.
- **Agent produced:** Six SVG line drawings generated with a Python script, in the site's colors: a shopping basket with a price tag, a heart shield with a baby bottle and smartwatch, a house with tokens and coins, a satellite orbiting the Earth, a sun with a solar panel and wind turbine, and photos sorted into two groups. They replace the number covers, whose styles were removed.
- **Checked or changed:** The illustrations show only themes, with no data or company details. The highlights bar and resume-style About section were kept. The home page fits 375 px and all seven card images load.
## 2026-12-17: Headings and card text about my own work

- **Asked:** Starlink's 111 launches had nothing to do with me and should not headline a card, and many headings were generic or beside the point.
- **Agent produced:** Rewrote every project card's description to say what I did on that project. Replaced generic headings ("The problem", "The question", "Limits", "Conclusion" and others) with specific ones that name my part where I had one. Changed the home headline to "I turn finance and insurance questions into data-driven decisions." Removed Starlink from the LEO page's search and preview description.
- **Checked or changed:** Each new card sentence repeats only a role already stated on that project page (for example "co-wrote" for the fund, where I wrote my sections with a teammate). No numbers were added and no sections were removed. All nine pages still fit 375 px and 1280 px.
## 2026-12-17: Cards and headings describe the projects

- **Asked:** The cards and headings should say what each project is, not what my part was. My screenshot still showed the "111 Starlink launches" cover.
- **Agent produced:** Rewrote all eight card descriptions as one-sentence summaries of the project. Removed "My part", "My section" and other first-person wording from the section headings (my role stays in each page's information box). Renamed the LEO launch section "Launch activity, 2018–2026".
- **Checked or changed:** The live site had already dropped the 111 cover; the screenshot came from a cached copy in my browser. The card text uses only facts already on each page. All nine pages fit 375 px and 1280 px.
## 2026-12-17: Teammate names hidden and one consistent layout

- **Asked:** To hide my teammates' full names on the coffee project slides, and to make the whole layout consistent.
- **Agent produced:** On coffee slides 1 and 3, covered each teammate's name with the slide's own background color and wrote "Teammate" in the slide's font; my own name stays. On the coffee page, the team is now "Four students" in both the information box and the credit. Added line illustrations for the coffee and home-price projects so all eight home-page cards share one size and style in a four-column grid. Every project page now opens with its illustration as a banner, and every information box starts with "Team" and "My role". Two eyebrows were aligned to the "type · context · year" pattern.
- **Checked or changed:** No teammate names remain in the repository's pages or slide images. All nine pages fit at 375, 800 and 1280 px, the menu opens, and every image loads.
## 2026-12-17: Cache-safe stylesheet links

- **Asked:** A screenshot of the home-price card showed "$889k$410k$230k" as plain text over an empty white box.
- **Agent produced:** Found that the live site was already correct. My browser had combined a cached copy of an older home page (GitHub Pages lets browsers keep pages for 10 minutes) with the newer stylesheet, which no longer styles that old block. Added a version tag (?v=20261217) to the stylesheet and script links on all ten pages, so a page always loads the stylesheet version it was published with.
- **Checked or changed:** All nine pages still load the styles, open the menu and fit 375 px.