# Mladá Vlna redesign: where things stand

Working notes for whoever continues this redesign. Last updated 16 November 2026 (the new design moved to the site root).

## What this is

A redesign of mladavlna.github.io, the site of Mladá Vlna, a Slovak civic association that runs Erasmus+ youth exchanges. Since 16 November 2026 the new design is the site itself, at the repository root (it was built in `redesign/` on the branch `redesign`). The old site's pages are forwarding pages now (see Old addresses below); its other files (Bootstrap css, fonts, flags, language, uploads, style.css, js/all.js, js/custom.js, js/hoverdir.js, contact.php) are no longer used by any page and can be removed. It is plain HTML, CSS and JavaScript with no build step; three.js loads from a CDN.

## The approved direction

`index.html` (it was `redesign/home2.html`) is the homepage. The owner said of it: "we are finally on a good path".

- **Hero:** a scroll-driven 3D scene of a sunny Slovak spruce forest full of litter (clear blue sky, warm low sun, only a light haze; made sunnier and less foggy on 15 November 2026 at the owner's request, posters re-captured to match), with a snow-capped mountain behind. Scrolling walks the visitor down a trail and the litter ahead lifts away, leaving the forest clean.
- **Walk length (16 November 2026):** the owner wanted a shorter scene at the old scrolling speed. The trail is now 22 m (`START_Z` 12 to `END_Z` -10 in `js/hero-forest.js`, was -26), the last tree moved with it, and the hero is 255vh tall (was 330vh) with `WALK_END` 0.672, which keeps about 21 m of trail per screen of scrolling and the dive's old length (half a screen). Litter and plants are scaled down with the trail, so it is as dense as before. The poster images still show the old opening view and should be re-rendered (see Known weak spots).
- **People:** five realistic volunteers walk to real litter pieces, crouch, pick them up with grabber sticks and carry rubbish bags.
- **The walk ends inside a tree:** the last fifth of the scroll turns you to a big spruce beside the end of the trail and walks you into its trunk, with a slight push in; the screen goes black, and the mission section below starts in that same black (an earlier tree-ring transition was rejected by the owner and removed).
- **Volunteers wear hi-vis vests** (mostly yellow, one orange) with two reflective bands, **and dark work gloves.**
- **Style (from 15 November 2026, "natural, not vibe coded"):** below the hero the page is clean off-white paper (`--paper` #f5f4ef, faint contour lines) with deep blue-green ink for the dark sections (`--forest` #0e1f26), chosen on 15 November 2026 so the logo blue belongs on both. The earlier warm cream and green-black palette can still be seen with `?palette=warm`. The film grain is switched off (`--grain: none`). No pill boxes: the top bar is plain words over the forest and becomes a full-width paper strip once the page turns to paper; buttons are a solid paper button plus an underlined text link. Labels are plain tracked words (the trail-marker icons were removed at the owner's request). One accent: the logo blue `#225c92` (`--accent`), with a lighter tint `#7fb0e0` (`--accent-light`) for text and lines on dark backgrounds. The name is written "Mladá Vlna" with a capital V. Headings are Schibsted Grotesk (chosen by the owner on 16 November 2026 over Bricolage Grotesque, which was hard to read), with looser letter and line spacing; body Inter Tight.
- **Mission first (owner, 15 November 2026):** the organisation is about young people being active in their own community in eastern Slovakia; Erasmus+ is one tool, not the whole story. Three focus areas: **environment** (clean-up actions in Košice and Prešov), **digital skills** for young people with fewer opportunities (AI, vibe coding as tools of education, 3D printing for creativity), and **mental health** (what connects everything: helping young people connect and overcome challenges).
- **Sections:** mission (dark, starts in the hero's black: headline, two paragraphs, the three focus areas as links); environment (paper, clean-up photo); digital skills (the 3D printer and three tools: AI, vibe coding, 3D printing); mental health (sharing-circle photo); Erasmus+ projects; photo prints strip; how to join (still about exchanges); contact under a spruce treeline. The top bar is a dark strip over the mission and a paper strip over the paper sections.
- **The 3D printer** (`js/printer.js`): a printer built in three.js prints the real Mladá Vlna logo (traced from `images/logos/logo.png` by `tools/trace-logo.py` into `models/logo-shape.json`) layer by layer: the bed steps down, the blue head traces each layer's outline, the fan spins and the spool turns, a little screen counts the percentage. When done the head parks, the bed lowers, the logo stands up and turns once, then it prints again in the next colour (blue, green, orange, dark). It is built in an idle moment once the section is within about 1,400 px, drawn only while on screen, still for reduced motion, and replaced by the flat logo if WebGL is missing.
- **Smooth scrolling:** Lenis 1.1.13 from unpkg (wheel only, off for reduced motion); in-page links glide to their section.

The older, rejected first homepage (`redesign/index.html`, with `css/main.css`, `js/hero.js`, `js/site.js` and three images) was removed when the design moved to the root; it is in the git history.

## Files

| File | What it does |
|---|---|
| `index.html`, `css/home2.css`, `js/home2.js` | The page (litter drawings and trail marker are inline SVG symbols at the top of the body), its styles, and the SK/EN switch, Lenis smooth scroll, top bar state, phone menu, litter pick-up and scroll reveals |
| `js/hero-forest.js` | The forest scene: sky, mountain, ground, trees, plants, light, litter, scroll walk, quality control |
| `js/forest-volunteers.js` | Realistic rigged characters and their walk, idle and crouch behaviour (loads glTF with GLTFLoader + MeshoptDecoder) |
| `js/printer.js`, `models/logo-shape.json`, `tools/trace-logo.py` | The 3D printer in the digital skills section, the traced logo outline it prints, and the script that traces it (needs Pillow and NumPy) |
| `js/forest-people.js` | Simple hand-built figures, used only as a fallback if the character files fail to load |
| `models/*.glb` | Five Microsoft Rocketbox characters (MIT licence, text included) as meshopt-compressed glTF, mesh and skeleton only, 150–220 KB each |
| `models/anims.glb` | All motion in one file: idle, crouch down, stand up, female walk, male walk (bone rotations and hip position only) |
| `models/*.webp` | Character textures, 512 px WebP (body, head, and hair with alpha) |
| `img/logo-mark.png` | The round wave mark from `images/logos/logo.png` without the wordmark, used in the top bar (46 px, 40 px on phones) |
| `img/hero-poster*.avif/.jpg` | Still of the opening view, shown before the 3D is ready and instead of it for visitors who get no 3D |
| `img/grain.png`, `img/litter.jpg`, `img/city.jpg` | Film grain tile; the last two are used only by the old `index.html` |

## Running it

Module scripts need a web server. From the repository root:

```bash
python -m http.server 8123
```

Then open `http://localhost:8123/`.

Test switches on that address:

- `?debug` exposes `window.__forest` (litter pieces, people, scene, renderer, per-frame timings, and a `view` hook to move the camera).
- `?cold` makes every drawing program look new, to imitate a first-ever visit.
- `?tier=low`, `?tier=medium`, `?tier=high` force a quality tier (otherwise it is picked from the graphics chip, memory, cores and screen width). `window.__forest.tier` and `.gpu` show what was picked.
- `?ratio=1` pins the drawing resolution and turns off dynamic resolution (for screenshots).
- `?seed=N` makes the random layout of the forest repeat exactly, so two versions can be compared picture by picture. `?people=N` sets how many volunteers load (0 to 5). `?pbr` puts back the physically based material on bark, needles, plants, moss and stone (for comparing with the cheaper default).
- With `?debug`, `window.__forest.time = 12.5` freezes the wind and mist at that moment.
- With `?debug`, setting `window.__forest.snap = true` makes the camera jump to the scroll position at once (no easing), for screenshots along the walk and the dive.
- `tools/responsive-audit.js` checks the page layout at the current window size (sideways overflow, things off screen, smallest text, clipped headings, hero text position, and whether the whole phone menu fits). Run it in the browser console; the first line of the file shows how. Checked on 15 November 2026 at 320×568, 390×844, 667×375, 768×1024, 1000×700 and 1920×1080 with no problems.
- `?still` shows the poster only, as visitors with reduced motion, data saver or a 2G connection see it.
- With `?debug`, `window.__forest.ms` also reports `ratio` (current resolution), `locked` (true when held at a steady 30 fps), `frame` (smoothed ms per frame) and `refresh` (the screen's pace).

## How the hero stays light

- **Tiers** (top of `hero-forest.js`, `TIERS`): high = everything; medium (Intel, Apple, Mali/Adreno, ≤4 GB or ≤4 cores) = slightly fewer trees, plants and litter, resolution up to 1.25; low (old Intel HD/UHD 5xx–6xx, weak phone chips, software rendering, ≤2 GB) = fewer of everything, no people, no antialiasing, held at 30 fps. Phones narrower than 800 px keep the smaller counts they always had.
- **Dynamic resolution** replaces the old one-off quality steps: the pixel ratio moves between 0.6 and the tier's maximum in small steps, with a ceiling that drops if a step up didn't hold. If even a reduced picture can't keep up, it locks to a steady 30 fps.
- **Geometry:** spruces more than 13 m from the walk are about 300 triangles each (were about 1,900); those closer, and the last tree, use a finer shape (about 900) and are grouped in 12 m slices so slices behind you or outside the shadow area are skipped. Nothing is built more than 85 m from the walk (the mist hides it). Ferns and grass are sliced the same way.
- **Two passes:** the sky and the mountain are drawn first with their own deep camera; the forest camera stops at 110 m.
- **Cheaper lighting on rough surfaces:** bark, needles, ferns, grass, moss, ground and stones use Lambert lighting instead of the physically based material, with the faint environment light they used to get added back in the shader. Picture by picture against `?pbr` the difference is about 2 to 4% in average colour. Litter, people and the mountain keep their materials.
- **Shadows:** only trees, logs and people cast them; the shadow area is 68 m across (the mist hides shadows further out); the map is 2048 px on high, 1536 on medium, 1024 on low; it is redrawn every other frame and when the sun area steps along (PCF, not soft PCF).
- **People are culled** when off screen or outside the shadow area (a fixed, generous bounding sphere per body).
- **No forced layout per frame:** the hero's scroll length is measured on resize, and CSS variables are written only when they change.
- **No hitch when the volunteers appear:** their textures finish downloading and are uploaded to the graphics chip, and their drawing programs compiled, before they join the scene.
- **Litter** matrices are only recomputed when the walk moved, a piece is in the air, or a volunteer bagged one.
- **Loading:** the poster shows at once; the forest fades in over it; the volunteers (about 1.5 MB) load only after the forest is on screen, and not at all on the low tier or a 3G connection.
- **Measured in headless Chromium (software rendering, so no meaningful fps):** high tier about 0.55 million triangles and about 150 draw calls per frame, down from 1.71 million triangles. Hero download about 1.9 MB of local files (plus three.js from the CDN), down from about 14 MB.

## Slow devices and networks (16 November 2026)

- **People:** 4 on the high tier, 3 on medium and on phones, none on the low tier, on 3G or when the connection reports under 1.5 Mbit/s. Only the people shown are downloaded (the first entries of `CAST` in `js/forest-volunteers.js`).
- **three.js:** the page loads `three.module.min.js` (about half the size of the unminified file it used before), with a `modulepreload` and a `preconnect` so it downloads alongside the stylesheet.
- **No freeze while building:** `start()` is async and pauses (`breathe`) between its steps, and between the graphics check and creating the renderer, so the page keeps scrolling while the forest is prepared behind the poster. With `?debug`, each step leaves a `forest:<step>` performance mark.
- **The poster takes over when the 3D can't run well** (`fallBack` in `js/hero-forest.js`, class `hero-fallback`): an error while building, a lost graphics context, a device that never gets steady while warming up (under about 7 fps after 8 s), or one still under 12 fps for 4 s at the lowest resolution and a steady 30. `?ratio` pins the resolution and switches these checks off (for tests).
- **Dynamic resolution reacts faster:** frames over 250 ms used to be ignored as pauses, so the slowest devices never adapted; now they count, and frames about three times over budget drop straight to the lowest resolution at a steady 30 instead of stepping down for a minute.
- **3D printer:** weak devices (2 GB or less, 2 cores or less), data saver and 2G get the flat logo instead of a second 3D scene; a lost graphics context also switches to the logo.
- **Posters re-rendered** for the shorter walk (1280×720 and 720×1280; AVIF 48 and 59 KB, JPG 88 and 92 KB).
- **How this was tested in the cloud:** three 0.160.0 from npm (downloaded with the owner's approval) served in place of the CDN with Playwright, on SwiftShader software rendering. Frame times there are not meaningful (no graphics chip), but errors, downloads, tiers, people, main-thread blocking and the fallbacks are. Still worth a check on a real slow phone.

## Known weak spots

- **The vest and gloves are painted in the shader** from which bones move each part of the body (chest and shoulders: vest; hands: gloves), so their edges follow the mesh, not a sewn seam. The hood of a hoodie partly turns vest-coloured. A modelled vest would be cleaner.
- **The dive into the tree uses a separate, finer bark texture** on a slightly wider trunk; it is painted at start-up like the other textures.
- **Frame rate after the November optimisation is unmeasured on real hardware.** The cloud has no graphics chip. Check on the owner's laptop (Intel Iris Xe, picked as the medium tier) with `?debug`: watch `__forest.ms.ratio`, `locked` and `frame`.
- **Tier detection is a guess from the graphics chip name.** Browsers that hide it (some Firefox and Safari settings) fall back to memory and core counts. Wrong guesses can be checked with `?tier=`.
- **Removing the far trees uncovers a little more of the mountain's base** than before; compare with the old build if it looks different.
- **Texture painting (floor, bark, needles, ferns) still runs on the main thread** at start-up; the low tier paints 40% of the strokes. Moving it to a worker with OffscreenCanvas was not done.
- **Intermittent collapses to 2 or 3 frames per second were seen during development** and could not be reproduced on demand. The scene now prepares its graphics in the background before showing, and overlay effects were lightened, but the original trigger was never proven.
- **Loading over a real network is still untested;** only the sizes were measured. The FBX files and original PNG/JPG textures were removed (they are in git history, commit 1de0b27).
- **The poster is a single random moment** (people placement differs per load; re-rendered 16 November 2026 after the walk was shortened). Re-render it after changing the scene with Playwright: load `?debug&tier=high&ratio=1` with the page overlays and `.hero__poster` hidden, screenshot `.hero__stage` at 1600×900 and 720×1280, then save AVIF and JPG under 100 KB with Pillow.
- **All Slovak and English wording was written during the redesign** and needs a native check. The stats (5 exchanges, 9 countries) were counted from the old site and need confirming.
- **Photos are the original large files** from `Projekty/`.
- **Blog and documents pages:** the old blog forwards to the projects page (the posts were folded into the project pages) and the old documents page to the documents section of About us.

## What the owner has asked for and rejected

- Wants it unique, polished, animated, detailed and fairly realistic.
- Rejected: cartoon low-poly objects, a realistic ocean, a tsunami intro, a wave of photos, a litter-to-city photo dissolve, a realistic trash wave, a glossy 3D wave of bottles, and hand-built human figures ("too weird").
- Reference sites the owner built and likes: cetplatformbg.com, iyacbulgaria.com, patrzglobalnie.org, initiative-sociale.ro. Mladá Vlna should not copy them.

## Project pages (15 November 2026)

- `projects/index.html` lists every Erasmus+ exchange (photo-led rows, newest first); `projects/<slug>.html` is one page per project: full-screen cover photo, a short lead with the facts (dates, place, countries, participants, venue), then the photo gallery (opens full screen: arrows, keys, swipe), an **All materials of the project** button to the project's Google Drive folder where there is one, the info pack, a short "How it went" story, and links to the previous and next project.
- **Generated:** the pages are built by `tools/build-projects.py` from the content in that file (Slovak and English side by side). Edit the content there and run `python tools/build-projects.py` from the repository root; it also makes web-sized, upright copies of the photos in `img/projects/<slug>/` (42 MB of originals down to 9.7 MB, and a page loads only the 900 px versions). Styles are in `css/pages.css`, the photo viewer in `js/gallery.js`.
- **Content:** taken from the old project pages (Slovak) and blog posts (two Slovak, two English), condensed into a lead and 2–4 short chapters so the photos lead. Both languages need a native check.
- **Confirmed:** CTRL + ALT + RIGHTS ran 14–21 June 2025 (the old blog's "July" was wrong).
- **Confirmed:** Smart & Sustainable ran 27 December 2025 – 4 January 2026: seven days of programme plus two travel days, so its page says "seven days" with those dates. The travel days are deliberately not mentioned.
- **To confirm with the owner:** CTRL + ALT + RIGHTS countries (the old page says 4 in one place and 6 in another; the page uses the 4 named: Bulgaria, Romania, Poland, Slovakia; the owner confirmed 4 on 16 November 2026). Only ReToy and Smart & Sustainable have a Drive folder; Populism 101 and The Masters of Puppets show just the info pack. CTRL + ALT + RIGHTS shows no info pack: the owner said it should not be public (16 November 2026).
- **EU emblem (owner, 16 November 2026):** the "Co-funded by the European Union" emblem goes only on the pages of the projects themselves: each `projects/<slug>.html` shows it under the facts (`img/eu-cofunded.png`, a 640 px copy of `images/eu.png`). Not on the homepage, the projects list or the old site's main pages (removed there on 15 November 2026 on purpose; the old pages in `Projekty/` keep theirs).
- **Countries as flags (16 November 2026):** the Countries fact shows flags instead of names: flat inline SVGs drawn in `tools/build-projects.py` (`FLAGS`, `FLAG_CODE`; add a country there before using it in a project), with the country name as each flag's accessible label. The glossy PNGs in `flags/` were too small and dated.
- **Info packs:** only Populism 101 has one. The other four (CTRL + ALT + RIGHTS, Smart & Sustainable, The Masters of Puppets, ReToy) were deleted from the repository on 16 November 2026 at the owner's request, together with the links to them on the old project pages in `Projekty/`; they remain in git history (owner, 16 November 2026).
- The language choice now carries from page to page within a visit (`sessionStorage`), opening in Slovak by default.

## Mediterranean Catwalk (10 December 2026)

- **A youth exchange where Mladá Vlna was a partner** (it sent the Slovak team), hosted by Waves of Change (T.T.K.S. Waves of Change Ltd., Cyprus) in Paphos, 15–23 September 2026: fast fashion, a clean-up, outfits made from the rubbish (with AI design tools and VR), and a catwalk with a photo exhibition on the Paphos seafront. Text written from the info pack and the Erasmus+ application, checked with the owner: it took place in Paphos (the application planned Perivolia near Larnaca), the Slovak team led a workshop (not to be named) and hosted a Slovak night, and plans a clean-up with a mini catwalk at home. No info pack or Drive link on the page (owner).
- **Photos:** 23 from the owner, in `Projekty/MediterraneanCatwalk/` as `photo-01` to `photo-23` in story order (clean-up, making the outfits, the catwalk); the cover is the last one (the group with the Stop Fast Fashion banner).
- **Cyprus flag** added (`cy`). The homepage grid now starts with Mediterranean Catwalk, and ReToy left the homepage (still on the projects list).
- **Still to add:** Community Solutions Lab.

## Project page layout (10 December 2026)

- **Story beside its photos (owner: the text was too far down the page):** the separate photo gallery and the "How it went" block at the bottom are gone. Each chapter now sits beside its own photos: on wide screens the text stays in view while its photos scroll past, and on phones the text comes first, then its photos. A project's `chapter_photos` (photo numbers per chapter, 1-based) chooses which photos go with which chapter; without it the photos are shared out in order. Photos not in any chapter go under "More photos" at the end. Only Mediterranean Catwalk has its own `chapter_photos` so far; the others share their photos out in order and could be matched more closely.
- **The photo viewer** (`js/gallery.js`) steps through the photos of all chapters in page order.
- **Covers:** a deeper shade and stronger text shadows so the title reads on bright photos; the tag bubbles were removed from the covers (they stay on the projects list).

## A Taste of Europe (9 December 2026)

- **A project where Mladá Vlna was a partner** (it sent the Slovak team): an Erasmus+ training course for youth workers hosted by IYAC Bulgaria in Stara Zagora, 10–18 August 2026. Text and the 16 photos come from the host's page, https://iyacbulgaria.com/atasteofeurope.html (the owner built that site and approved using it). The originals are in `Projekty/ATasteOfEurope/`.
- **New options in `tools/build-projects.py`:** `kind` overrides "Erasmus+ youth exchange" under the title; `who=None` leaves out the Participants fact (the numbers are not known for this one); Greece has a flag (`gr`).
- **Venue:** Youtopia, Stara Zagora (owner, 9 December 2026).
- **Homepage:** the grid shows the five newest projects, so A Taste of Europe came in first and CTRL + ALT + RIGHTS left the homepage (it is still on the projects list).
- **Build fixes:** the script now runs on Python 3.10 (one nested f-string needed 3.12), and it finds original photos in `OLD/Projekty/` when they are not in `Projekty/` (the "backup of old website" commit moved most of them there).
- **Broken links fixed:** the backup commit had moved files the new site still links to into `OLD/`. Copies are back where the pages link to them (the copies in `OLD/` stay): `images/logos/logo_small.png` (the tab icon on every page), `images/logos/logo.png` (the printer's fallback), the three PDFs in `Documents/` (About us) and `Projekty/Populism101/Infopack.pdf`.
- **Link checker fixed for Windows:** `tools/check-links.py` built paths with backslashes there, so it stopped at the homepage. It now crawls all 10 pages and reported no problems on 9 December 2026.

## About page (16 November 2026)

- `about/index.html`, built by `tools/build-projects.py` (`about()`, texts in `TEAM`, `ABOUT_FOCUS`, `ABOUT_VALUES`, `ABOUT_TEXT`): who we are, what we do (the three focus areas plus Erasmus+), how we work, the team, and the association's details. "About" in every top bar now opens it (it used to scroll to the mission).
- Content comes from the old `about-us.html`, the old homepage FAQ, the statutes in `Documents/` and the new homepage. Team photos are cropped from `images/Nika.jpg`, `Lukas.jpg`, `Adam.jpg` into `img/team/` (Adam's number plate cropped out).
- More context from the owner (16 November 2026, text from an Erasmus+ application): the TrashCan volunteer clean-up, ReToy as our own exchange, the partner network, intercultural dialogue and inclusion, the team's full names (the page shows first names only and no roles, at the owner's request).
- **Footer (16 November 2026):** Documents opens the About page's documents section (`about/index.html#documents`, which lists the PDFs in `Documents/`), Projects opens the projects list; the Blog and First version links were removed.
- **To confirm with the owner:** whether the team is current and complete; the IČO and founding year (not on the page yet).

## Contact page (16 November 2026)

- `contact/index.html`, built by `tools/build-projects.py` (`contact()`, texts in `CONTACT_TEXT`, feed photos in `IG_FEED`). No form, at the owner's request. Instagram comes first (the page header), then the email address in big letters (tap to write, or the copy icon, `js/contact.js`, which turns into a tick), then phone, address and Instagram as facts. Instagram is a tilted phone showing the profile, a slowly scrolling feed of real project photos and floating hearts; the whole phone links to the account. Motion stops for reduced motion. "Contact" in every top bar now opens this page.

## Fixed: volunteers disappearing (15 November 2026)

- **They sometimes never loaded:** their loading waited for an idle moment with no deadline, and with the forest, the smooth scroll and the printer all drawing, that moment could fail to come. It now has a 1.5 s deadline (`whenIdle` in `js/hero-forest.js`).
- **They vanished at the edge of the picture:** the compressed models' own bounds are a 2 cm dot at the feet, so a person was skipped as soon as their feet left the frame or the shadow area. They are now drawn always until posed, then measured with their bones and given a sphere 1.45 times the body's (`fitBounds` in `js/forest-volunteers.js`).

## Old addresses and link previews (16 November 2026)

- **Old addresses keep working:** `tools/make-redirects.py` turns each old page into a tiny forwarding page (sent on at once, with `noindex` and a canonical link for search engines): `about-us.html` to About us, `projects.html` and `blog.html` to Projects, `contact.html` to Contact, `documents.html` to the documents section of About us, the old template's `features.html` and `testimonials.html` to the homepage, and each project's two old pages under `Projekty/` (the page and its blog post) to its new project page. The mapping is at the top of that script. `Projekty/` still holds the original photos (the build makes the web copies from them) and the Populism 101 info pack; `Documents/` holds the PDFs linked from About us.
- **Link previews:** every page has a canonical address and Open Graph tags (title, description, a 1200 x 630 picture, `sk_SK` with `en_GB`), so a shared link shows a card. The pictures are in `img/share/`, cut by `tools/build-projects.py` (`share_image`, `preview_tags`): the forest for the homepage and Contact, the ReToy sharing circle for About us, the ReToy smart-city model for Projects, and each project's cover photo. The homepage's tags are written by hand in `index.html`. The site address is `SITE_URL` (https://mladavlna.github.io/); change it there and in `index.html` if the site gets its own domain.

## Before release

- **Link check:** `python3 tools/check-links.py` (from the repository root) crawls the new pages from `index.html` and reports any missing file, missing #section or link to an old page. It reported no problems on 16 November 2026; run it again before merging.
- **Scroll cue:** the hero shows a ringed arrow that nudges downwards on every screen size (`.hero__hint`, `.hero__arrow`): bottom right with the text and progress bar on wide screens, centred under the hero text with the text on phones and tablets, and just the arrow in the corner on short landscape screens. It fades as the walk goes dark.
- **Phone top bar:** below 981 px the EN / SK switch sits in the bar beside the burger (it is outside `<nav>`, in `.top__end`), and the burger shows only its lines; the word "Menu" stays for screen readers. While the menu is open the bar has no backdrop filter, which otherwise shrank the menu sheet to the bar's height.
- **Default language: Slovak** (confirmed by the organisation). `DEFAULT_LANG = 'sk'` in `js/home2.js`, `<html lang="sk">` in `index.html` and the generated pages. A visitor's choice of English is kept for the rest of the visit.
- Have the Slovak and English wording checked, especially the new mission and focus-area text. The environment photo is from an exchange in Rymanów, Poland; swap in a photo from a Košice or Prešov clean-up when there is one. The "How to join" steps still describe exchanges only.

## Rules agreed with the owner

- Never push or merge to `main` unless explicitly asked, and confirm once more before doing it.
- Ask before downloading any file, stating the name, source and size.
- Image generation through Higgsfield is not available: the workspace has no credits.
