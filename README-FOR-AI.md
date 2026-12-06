# Avery Liu — Portfolio site (handoff for an AI editor)

Live: https://averyliu03.github.io/Avery-s-portfolio-/  
Repo: github.com/AveryLiu03/Avery-s-portfolio- (branch `main`, GitHub Pages serves the repo root)

## Files
- `index.html` — the whole site: CSS in `<style>`, HTML, and several `<script>` blocks at the end. No build step, no framework.
- `img/` — all images. `docs/` — PDFs linked from the site.
- To preview: open `index.html` in a browser (fonts load from Google Fonts).

## How the page works
- One HTML file acting as a multi-page site. Each page is a `<div class="view" id="...">` (or `<main id="home">`); a hash router shows one at a time with a page-cut transition (`data-fx` picks the effect).
- Two "cuts" switch on the home page: **Marketer's Cut** (Marketing, Content, White Paper) and **Director's Cut** (On Set, Photography, Sound Design, Production Design, Film & TV Analysis). Order lives in the `CUTS` object in the engine script. Nav items carry `data-only="marketing|directors"`. Share links: `#marketing-cut`, `#directors-cut`.
- All motion is off under `prefers-reduced-motion` (the `motion` class on `<html>`).
- CSS has been appended in layers over time; later rules override earlier ones. Search for a section comment (e.g. `/* ===== atelier`) before editing.

## Pages (ids)
home · aboutv (About + "The toolkit" skills) · strategy (Marketing: `#kona`, `#burberry`) · content (Xiaohongshu pet account `#rednote`, with Diudiu the walking dog) · healthv (White paper `#health`) · filmv (On Set: BPI, `#lock`, `#checkmate`) · photov · soundv · designv · analysisv · contact

## Marketing case studies (most recent work)
- **Kona Village** (`#kona`): editorial spread; a sticky scroll scene `.sc-ig` = a day of Instagram Stories (sky changes sunrise→night, stories advance with scroll, posting-plan list); "What we found" five research findings; recommendation slides; one "on request" line.
- Kona interview guide `#ivGuide`: tape timeline of the 30-min guide (6 sections, one sample question + probe each, from the team guide), "Blind by design" redaction bars, and a tap-to-rank E1 exercise; "What we found" (#konaFound) stays hidden (.locked) until all six cards are ranked.
- **Burberry** (`#burberry`): editorial spread; `.sc-burb.sc-box` Heritage→Rewritten curtain; **Atelier** (`#atelier`): sewing machine sews a name into an embroidered patch (4 shapes, size slider), drag it onto a model (woman/man, coats, scarves, extras), then "Walk the runway" (perspective catwalk, side seating, front photographers with fixed-position shutter lights, soft synthesized sound). Patches: × on the selected patch or Delete key removes one.
- **Gentle Monster** (`#gentle`): Bakery Squishy, AI-assisted campaign plan (USC Annenberg, team of 4). `#gmPoster` editorial poster (concept-store bg img/gm-store.jpg with dark gradient, grain, serif wordmark, No. 001 product card, No. 002 squeeze charm with + pill switcher; stats `#gmAfter` appear after first squeeze); editorial spread `.ed-gm`; `#gmBuild` PR box builder (unboxed: blends into page paper, underline selection; frame × charm pairing with anchor points per frame, up to 3 charms on a steel tray, creator handle note, Seal → brioche box with tag); AI concept rail; full deck on request. Assets: `img/gm-frame-*.webp`, `img/gm-charm-*.webp`, `img/gm-brioche-box.webp`.
- **White paper** (`#health`): receipt print hook, "Licensed = protected" strike-through scroll scene.

## Content rules (from Avery)
- Copy in English; tone confident, warm, concise, professional (no chatty jokes in text).
- Never invent numbers, results or details. Kona: research was done by the whole team of five; recommendations, all AI visuals and the film-festival (HIFF) idea are Avery's.
- Show previews only; full decks/reports are "on request" (mailto ayhliu03@gmail.com).
- No brand logos/mascots drawn; Burberry/Kona imagery is labeled as class concept work.
- Must work on phone and desktop.

## Home moodboards
- Under the hero, `#mbReel` is a film-strip "moodboard reel": six boards (Film, Social, Content, Marketing, Sound, Story), each a text frame in Avery's own words (written in Chinese, translated by Claude) followed by 4–5 image frames. It auto-scrolls in a loop (track duplicated; JS nudges scrollLeft), pauses on hover/focus, can be dragged (mouse) or swiped, and the tabs above jump to a board.
- Images are hotlinked from the Unsplash CDN (images.unsplash.com, free under the Unsplash License). They show on GitHub Pages; the claude.ai artifact preview blocks remote images, so frames there stay as dark tints. To make them work everywhere, save the files into img/ and swap the src.
- No portfolio work is referenced inside the moodboards (by Avery's request).
