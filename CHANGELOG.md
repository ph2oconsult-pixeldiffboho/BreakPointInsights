# Changelog

The version shown in the site footer and in `<meta name="version">` on every page is the one Vercel is serving. Compare it with this file to see whether the live site is current.

## 4.2.3 · 30 Dec 2026
- "Cheap" replaced with "lower cost" in the load-bearing assumption article.

## 4.2.2 · 30 Dec 2026
- "Cheapest" replaced with "prudent" on the homepage and /services.

## 4.2.1 · 29 Dec 2026
- Photos stored in `assets/photos/` (WebP, four sizes); the Unsplash rewrites are removed.

## 4.2.0 · 29 Dec 2026
- Photography of treatment plants on the homepage and eight page headers, free Unsplash licence, credited on /about.
- Photos are served at /photos/ through rewrites to Unsplash (`vercel.json`). Before launch, save the files into `assets/` and remove the rewrites.

## 4.1.0 · 29 Dec 2026
UX pass (Lighthouse, Impeccable, device and keyboard tests).
- Opening screen now says what BreakPoint does; "See how we help" skips the opening sequence, which is about a third shorter.
- Opening text no longer collides with the curve on short laptops and small phones; static layout on very short screens and under reduced motion.
- Contact button always visible in the top bar on phones.
- Product names link to their own entry; optional form fields labelled; larger checkbox; heading levels complete; portraits load first on profile pages.

## 4.0.0 · 29 Dec 2026
Short and bold.
- Homepage rebuilt as one message per screen (`assets/home-4.css`); the opening sequence follows the breakpoint curve as the visitor scrolls. Copy cut from about 2,750 words to about 340.
- Previous homepage sections moved to their own pages: /services, /experience, /products, /method and /about.
- Earlier versions kept as branches: saved-1.13.3-original, saved-2.0.5-first-redesign, saved-3.0.0-whole-site.

## 3.0.0 · 29 Dec 2026
Whole-site redesign.
- Shared design layer, `assets/site-3.css`, on every page: dark navigation and footer, larger type, wider layout.
- Inner pages: navy headers carrying the breakpoint curve; larger portraits, pull quotes and case study figures.
- Homepage: evidence classes shown as a ladder with definitions; contact form beside the contact details.
- Fonts hosted on the site instead of Google Fonts; privacy statement updated to version 1.2 accordingly.

## 2.0.5 · 29 Dec 2026
- Aurecon roles restored to both career histories, ending 2026.

## 2.0.4 · 29 Dec 2026
- Clients, plants and identifying locations replaced with descriptions on every page.
- Partner career histories shortened.
- "Previous roles" becomes "other roles" where projects are described.

## 2.0.3 · 29 Dec 2026
- ModelPoint chart and its three headline figures removed pending corrected data.
- Hero curve visibly labelled "schematic, not to scale".
- Consistency: case study count, three partners rather than both principals, "Former Associate Editor" on Peter's page, ModelPoint in the footer product list, Charles Taylor in the structured data, 404 wording.

## 2.0.2 · 29 Dec 2026
- Enquiry form connected: Web3Forms access key added.

## 2.0.1 · 29 Dec 2026
- "Meet the team" button in the top bar on every page (replaces the About link), in the phone menu, and in the homepage hero on phones; links to the partner profiles.

## 2.0.0 · 29 Dec 2026
Homepage redesign.
- Hero: dark, with an interactive schematic breakpoint chlorination curve (pointer, touch and keyboard; static under reduced motion).
- The three client problems follow the hero, each linking to its engagement.
- "Before the threshold" and "Engagements" merged; each engagement is an expandable row. The heading "Defined engagements with clear outcomes." is retired.
- Services lead with the client's question.
- Experience: two featured projects, eight expandable rows.
- Partner portraits sit beside the text on phones.

## 1.15.0 · 29 Dec 2026
Impeccable audit pass.
- Contrast: muted text darkened (#6B7780 to #5F6C75) on every page; amber and teal text on the Capacity and quantified-risk pages now meets WCAG AA.
- Fixed: a chart style leaked across the homepage, rendering the hero label "the breakpoint" near-white and delaying the "Adaptive dose" legend.
- Fixed: anchor links left a strip of the previous section under the nav on desktop (introduced in 1.14.0).
- Column text no longer touches its divider lines; headings no longer butt against the paragraph below.
- ModelPoint chart: "Target 10" label moved clear of the lines; text alternative corrected to match the bars.
- Form errors scroll into view; nav highlight clears outside its sections.
- Heading levels on the Insights and Case Studies indexes no longer skip from h1 to h3.

## 1.14.0 · 29 Dec 2026
- Fixed: About section overflowed the viewport on phones (horizontal scroll across the whole page). The partners diagram now stacks below 600px.
- Anchored sections no longer land under the sticky nav (`scroll-margin-top` on every page).
- Nav highlights the section in view (scrollspy, aria-current), on the homepage.
- Buttons answer on press (80ms scale) site-wide; respects reduced motion.
- Enquiry form: busy state keeps full contrast and width with a spinner, success and error messages are announced and focused.
- ModelPoint stat tiles stack on narrow phones; hero backdrop softened on phones so gridlines don't cut through the headline.
- Preconnect to fonts.gstatic.com on every page (faster first text paint).
- `overflow-x: clip` safety on body, every page.

## 1.7.1 · 7 Sep 2026
- Peter Hillis portrait added (homepage card and biography page), responsive sizes, alt text.

## 1.13.3 · 9 Sep 2026 (corrected)
- Fix: the 1.13.3 commit only updated the version stamp on casework/index.html; the other 15 pages were still marked 1.13.2, causing the footer to show different numbers on different pages. All pages now consistently stamped 1.13.3. · 9 Sep 2026
- Case Studies index page redesigned. Replaced the plain text-row list (shared styling with the Insights list) with dedicated case-study cards: a pulled headline stat as the visual anchor (24h \u2192 40h; 21.2% \u2192 7.6%), amber top accent, engagement tags as pills, and a clear "Read the case study" link. The index now visually reflects the work inside each case study rather than looking like an ordinary list.

## 1.13.2 · 9 Sep 2026
- "Quantified risk, defensible investment" case study substantially enriched against the full source material: replaced the flat four-item list with a connected five-box flow diagram (Raw-water quality → Plant production → Seasonal demand → Storage response → Service risk), matching the source presentation's actual visual structure. Added the specific sizing year (2051) and absolute capacity figure (132.5 ML/d) that were in the source speaker notes but not previously used. Added a paragraph on model-version provenance discipline. Expanded the stats row from two to three figures. Fixed a text-contrast bug in the new diagram (title text was invisible against its own box due to a CSS specificity conflict).

## 1.13.1 · 9 Sep 2026
- "Casework" renamed to "Case Studies" in all visible text: nav (desktop and mobile), page titles, Open Graph/Twitter titles, and section kickers on all three case study pages. URL paths (/casework/...) unchanged to avoid breaking existing links and the sitemap.

## 1.13.0 · 9 Sep 2026
- Casework added as a top-level nav item (desktop and mobile) on every page, next to Insights, so both case studies are reachable directly rather than via a small link under Experience. Fixed a mislabeled nav link on the Casework index page itself (linked to /casework/ but was labelled "Insights"; it now has correct separate Insights and Casework links).

## 1.12.1 · 9 Sep 2026
- How we reason: one line added after the evidence-class badges clarifying that an evidence class is a judgement, not a rule a document passes or fails.

## 1.12.0 · 9 Sep 2026
- Second case study added: "Quantified risk, defensible investment", a supply-demand and service-risk model for a pretreatment capacity decision (Peter Hillis, previous role). Linked from the Casework index and the homepage Experience section.

## 1.11.3 · 9 Sep 2026
- ModelPoint chart: gridlines and axis extended to the full chart width; all labels set to bold white for contrast.

## 1.11.2 · 9 Sep 2026
- ModelPoint figure rebuilt as two stacked charts: PAC dose (fixed vs adaptive, bars) and filtered-water geosmin outcome, with stronger colour separation (cyan actual line, red target line, amber dose bars) so the dose-reduction story is visible, not just the water-quality outcome.

## 1.11.1 · 9 Sep 2026
- ModelPoint chart redrawn: axis labelled with numbers, target label no longer clips, legend moved below the plot instead of floating over it.

## 1.11.0 · 8 Sep 2026
- ModelPoint added as the first Process Twin, a second decision-product family alongside the four decision engines. PAC dosing digital twin for geosmin, with the illustrative case and figures, clearly labelled illustrative. Status: built, pre-release.

## 1.10.1 · 8 Sep 2026
- Privacy statement v1.1 after legal review: controllers identified (pH2O for the website and Australia, Scienqua for the UK), UK lawful bases, international transfer mechanism, expanded UK rights with the right to object, deletion exceptions, one-month response, breach wording, Australian framing. "Collected silently" removed.

## 1.10.0 · 8 Sep 2026
- New homepage section "Prepare for success. Minimise risk.": the two moments clients engage, before a commitment and when something is wrong, with the seven engagements mapped onto them. Section rhythm adjusted (Services now on paper).

## 1.9.0 · 8 Sep 2026
- Privacy statement at /privacy, linked from every footer and from the enquiry form. Entity names, ABN and UK company number are placeholders pending confirmation.

## 1.8.6 · 8 Sep 2026
- Audit fixes: single main landmark on the Capacity page; h1 on the Insights and Casework index pages and the 404; three meta descriptions trimmed under 160 characters.

## 1.8.5 · 8 Sep 2026
- Brendan Gladman portrait replaced (environmental background, matching the other partners); new filename to bypass cache.

## 1.8.4 · 8 Sep 2026
- Brendan Gladman portrait added. All three partner portraits now in place.

## 1.8.3 · 8 Sep 2026
- Charles Taylor portrait files renamed (-v3) so the updated image is not served from the one-year asset cache.

## 1.8.2 · 8 Sep 2026
- Charles Taylor portrait replaced with the updated image.

## 1.8.1 · 8 Sep 2026
- Charles Taylor portrait brightened and colour-corrected.

## 1.8.0 · 8 Sep 2026
- Charles Taylor: portrait, six projects with scale and outcome, first-author publication, location, phone and LinkedIn. No placeholders remain on his page. Denitrification case added to the homepage Experience section; UK phone in the contact card.

## 1.7.5 · 7 Sep 2026
- About diagram: intersection restored to "Decision intelligence" with "evidence-calibrated judgement" as the descriptor.

## 1.7.4 · 7 Sep 2026
- Charles Taylor: business email in contact card and bio; Scienqua stated as on the DWI List of Consultants for Regulation 31.

## 1.7.3 · 7 Sep 2026
- "In the United Kingdom" copy replaced with Peter's wording; Brendan's Scottish Water period added.

## 1.7.2 · 7 Sep 2026
- Charles Taylor: publications section and published-researcher credential from ResearchGate record.

## 1.7.0 · 7 Sep 2026
- Dr Charles Taylor, Partner, UK Water and Regulatory Science: homepage card, biography page (project outcomes, memberships and contact pending), three-way About diagram meeting at evidence-calibrated judgement, "In the United Kingdom" block.
- Technology Assessment now four readiness tests: technology, evidence, regulatory, commercial. Independent Assurance mentions DWI Regulation 31.
- Proof band "Australia and the United Kingdom"; contact card carries Australia and UK lines; footer states delivery through pH2O Consulting (AU) and Scienqua (UK).

## 1.6.0 · 7 Sep 2026
- Engagement page /engagements/capacity: five capacities, envelope, two lenses, six stages, three tiers, pattern-level experience, engagement sheet download. Linked from the Capacity engagement card; enquiry form pre-selects capacity when arriving from the page.

## 1.5.0 · 7 Sep 2026
- Brendan Gladman: full biography page from CV (career, credentials, roles, twelve projects, publications); homepage card rewritten; three of his projects added to the Experience section; About intro rebalanced.

## 1.4.0 · 7 Sep 2026
- Casework section: /casework/ index and first case study, "The pipeline is the reactor", with evidence-class table; linked from the Experience section and mobile menu.

## 1.3.4 · 7 Sep 2026
- Contact card: "Founded in Australia. Serving the world." as an italic tagline on its own line; WhatsApp icon spacing restored.

## 1.3.3 · 7 Sep 2026
- Contact card: "Founded in Australia, serving the world."

## 1.3.2 · 7 Sep 2026
- Proof band: "FRSC, MPhil" item replaced with "Physics, maths, chemistry: reaction kinetics, hydraulics, mass transfer, applied statistics".

## 1.3.1 · 7 Sep 2026
- "with every assumption on the page" becomes "with the assumptions that matter on the page", consistent with the evidence-class scoping.

## 1.3.0 · 7 Sep 2026
- Insights moved to /insights/<slug> with an /insights/ archive page; old URLs redirect permanently. Done before indexing so no legacy URLs accumulate.
- Mobile navigation: hamburger menu below 900px with all sections, the CTA and LinkedIn; keyboard and screen-reader accessible.
- og:image:alt and twitter:image on every page.

## 1.2.1 · 7 Sep 2026
- Commissioning audit fixes: skip-to-content link and main landmark on every page; custom 404 page; JSON-LD structured data (organisation, persons, articles); og:locale; honeypot hidden from assistive tech; contrast fixes on version line and amber graphic labels; larger tap targets on inline links.

## 1.2.0 · 7 Sep 2026
- Version stamp in footer and page metadata; this changelog.
- Partners diagram rebuilt with HTML labels so "Decision intelligence" cannot clip in any font.
- Enquiry form (Web3Forms relay to peter.hillis@ph2oconsult.com) and WhatsApp link in the contact section.
- Insights 4 and 5 co-authored by Brendan Gladman and Peter Hillis; listed on Brendan's page.

## 1.1.0 · 7 Sep 2026
- Insights 3, 4 and 5 published; all five linked from the homepage; Read-next chain; sitemap and share images.

## 1.0.1 · 7 Sep 2026
- Partners diagram canvas widened (first attempt at the clipping fix).
- README points at the BreakPointInsights repository.

## 1.0.0 · 7 Sep 2026
- Rev 3 design freeze: homepage, two partner pages, Insights 1 and 2, share images, favicon, robots, sitemap, Vercel config.
