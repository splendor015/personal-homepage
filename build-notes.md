# Personal Homepage Build Notes

## Travel globe update

- Replaced the flat Travel map with a Three.js interactive globe.
- Added `three` as a project dependency and added `src/assets/earth-atmos-2048.jpg` as the globe texture so the earth renders as a proper sphere instead of a flat map wrapped with a visible seam.
- Converted Travel locations from flat map coordinates to latitude/longitude values for Chinese cities and visited countries.
- Placed glowing city/country points on the globe; China city points use warm orange, countries use purple.
- Kept the existing click-to-open photo gallery behavior for travel locations.
- Tuned interaction details after browser testing:
  - the globe can be dragged with mouse or touch,
  - auto-rotation pauses on hover/touch for easier clicking,
  - point labels appear on hover/active instead of always occupying large overlapping hit areas,
  - the hint does not intercept pointer events,
  - point selection opens on pointer down so moving markers do not miss clicks.
- Verified with Playwright on `http://127.0.0.1:5184`:
  - desktop screenshot: `output/playwright/travel-globe-desktop.png`,
  - mobile screenshot: `output/playwright/travel-globe-mobile.png`,
  - dragging changes the visible globe position,
  - clicking a lit point opened `Cambodia Gallery`.
- Ran `npm run build` successfully. Vite still reports the expected large chunk warning because Three.js increases the main bundle size.

## 2026-06-08

- User clarified the active workspace has moved to `D:\desktop\vibecodinghomepage`. The first implementation had been created under the old `C:\Users\26872\Desktop\vibecodinghomepage` path, so the project scaffold was copied into the D drive workspace before continuing.
- Re-read the D drive `requirements.md`, which is the correct and more complete version. It specifies iOS-style liquid glass, a Home-first entry screen, and two distinct modes.
- Rebuilt the homepage interaction model:
  - Home now shows the name, core title, identity widget, keyword tags, photo slot, current-status activity, and two mode entrance cards.
  - Work Mode now exposes Work-specific navigation and sections: About, Projects, Skills, Leadership, Honors, Contact.
  - Human Mode now exposes Human-specific navigation and sections: About, Hobbies, Routine, Travel, Food, Music, Family & Friends, Personal Data, Deadline Dodger.
- Reworked the visual system to use rounded iOS-style frosted glass panels, floating cards, soft shadows, backdrop blur, and different color systems for Work Mode and Human Mode.
- Added Human Mode interactions for city map selection, linked food memories, music emotion map selection, avatar status cycling, and a lightweight Deadline Dodger modal game.
- Verified the D drive project with `npm run build`.
- Verified at `http://127.0.0.1:5174` that desktop and mobile render without horizontal overflow.
- Verified on a 390x900 viewport that the Home screen shows the photo area and both `Work Mode` / `Human Mode` entrance labels in the first viewport.

## Homepage simplification update

- Simplified Home to only show the core entry words, name, university, personal image, and current status:
  - `Make it work`
  - `Keep it human`
  - `BuSichen`
  - `Shanghai Jiao Tong University`
- Replaced the previous photo placeholder with `homepage.jpg`, imported through Vite and cropped with CSS to keep the person centered in the iOS-style image card.
- Converted the identity keywords into floating glass bubbles that rise from the bottom and scale up as they move.
- Added bubble double-click behavior: double-clicking a bubble triggers a burst animation and opens `Deadline Dodger`.
- Fixed the game entry path by verifying `Deadline Dodger` opens from the bubble interaction.
- Rebuilt successfully with `npm run build` and verified desktop/mobile screenshots after the update.

## Homepage refinement after reference image

- Updated the Home layout to use two iOS-like translucent gradient columns inspired by `reference.jpg`.
- Adjusted the title layout so `Make it work` stays on one line and `Keep it human` stays on the second line with a small two-character indent.
- Removed the status/live-activity line under the personal image.
- Processed `homepage.jpg` into `src/assets/homepage-portrait-focus.jpg`, using a blurred background and sharper subject area to make the person stand out.
- Reworked keyword bubbles into different-sized circular glass bubbles.
- Bubbles now wait 5 seconds after page load before being released, then rise slowly from the bottom and scale up.
- Double-clicking a bubble opens `Deadline Dodger`; verified with Playwright.
- Ran `npm run build` successfully after the update.

## Dark homepage image update

- Switched the homepage title text to the requested casing:
  - `MAKE it WORK`
  - `KEEP it HUMAN`
- Changed the Home page to a dark background with white text.
- Replaced the image source with `homepage2.jpg`.
- Created `src/assets/homepage2-natural-dark.jpg` from `homepage2.jpg`:
  - kept the original proportions much more closely,
  - avoided stretching or enlarging the person,
  - removed the plate-heavy bottom area with minimal cropping,
  - softened the background and darkened the edges so the photo blends into the surrounding dark card.
- Updated the photo card to preserve the image aspect ratio instead of filling/cropping the card.
- Ran `npm run build` successfully and verified the image loads without horizontal overflow.

## Navigation, homepage, and game polish

- Replaced the `SB` text mark in the mode navigation with the portrait image, cropped as a square avatar.
- Added active-section tracking for Work/Human mode navigation; the current section receives a white rounded pill highlight.
- Restyled the mode navigation bar toward the `reference.jpg` style with gradient glass, pill nav items, and a more dynamic iOS-like surface.
- Added a Home hint: `Try double-clicking a bubble.`
- Added bottom-left Home mode entry buttons for Work Mode and Human Mode.
- Moved the Home page block slightly downward.
- Changed the Home portrait to a square crop and adjusted image positioning so the person sits higher in frame.
- Generated and connected `src/assets/homepage2-natural-dark-v2.jpg` with the crop shifted downward in the source image, making the head appear higher in the square homepage crop.
- Separated the name card from the title glass block and placed it below the title block.
- Reworked `Deadline Dodger` with clearer controls, score/status, item legend, drag/keyboard movement, immediate first falling item, and verified that falling items appear after starting.
- Removed hover lift from non-jump content sections/cards/photo; only real navigation or mode-entry controls keep movement-style hover feedback.
- Added the Home subtitle under the main title: `Engineering ideas into working systems, while keeping space for people, emotions, and the real world.`
- Updated `Deadline Dodger`: bubbles release immediately, the game auto-starts, the close button now says `Back`, rules are shown at the top, Focus-based survival makes play continuous, and the modal is compressed to fit one viewport on desktop/mobile.
- Updated Human Mode: removed Data/Dodger from Human navigation and page sections, and rebuilt Hobbies as a staggered three-layer mosaic with Travel/Food/Music jump cards, Fitness/Clean slides/Citywalk visual cards, and static third-layer interests.
- Revised `Deadline Dodger` item semantics: catch items now include ideas/knowledge/field notes/focus/feedback, avoid items now include deadlines/bugs/absence/procrastination/burnout, and game text on light surfaces is forced to dark colors for readability.
- Replaced Work/Human section titles and subtitles with the `title.md` wording; section main titles now use all-caps content words with function words kept lowercase.
- Intensified mode palettes: Work uses a greener aurora-like background, Human uses a purple sunrise-like background, and each mode has a stable background color so page bottoms no longer fall back to white.
- Refined mode backgrounds again into Apple-like mixed mesh gradients: Work now blends blue and green layers, Human blends orange and purple layers, with body-level fallback colors for non-white page bottoms.
- Integrated the new `图片集` folder with automatic Vite image imports, adding gallery previews/modals for NUS project images, leadership/social-practice/volunteer images, and People galleries.
- Rebuilt the Travel section around clickable map regions: cities inside China and countries outside China are lit as map triggers, with a visible click hint and gallery modals. Beijing, Yunnan, Macau, and Chongqing were added after their folders appeared.
- Added an actual world-map background to the Travel section. Unvisited landmasses now render as darker map shapes, while visited countries and the China region are brighter glowing click targets behind the existing city pins.
- Replaced the hand-drawn abstract Travel map with the user-provided `图片集\世界地图.png`. The real map image is imported through Vite, darkened as the base layer, and visited regions/pins are layered above it with brighter glow states.
- Updated People wording from `Long talks` to `Deep Talks`, kept Teammates explicitly mapped to the `poeple/classmates` gallery, and split social-practice galleries into Jiuquan and Jiangxi sets.
- Added a Jiangxi Social Practice leadership/fieldwork entry with the pink-shirt `Spark Plan` photos, 10+ enterprise visits, Key Outstanding Party-Building Project recognition, and college-level Social Practice Advanced Individual recognition.
- Updated the Travel globe so lit areas are drawn from GeoJSON boundaries instead of dots or ellipses: China locations now fill their province/region outlines, and overseas locations fill country outlines on the rotating globe.
- Reworked the Travel city panel to show a short place introduction and region facts instead of the old food-memory placeholder text.
- Changed Travel gallery modals from multi-image grids to a one-photo-at-a-time viewer with previous/next controls and a thumbnail strip.
- Ran `npm run build` successfully and verified the Travel section with Playwright screenshots:
  - `output/playwright/travel-region-outline-desktop.png`
  - `output/playwright/travel-gallery-one-by-one.png`
  - `output/playwright/travel-region-outline-mobile.png`
- Checked the NetEase Cloud Music report link. The URL returns a mobile web shell with HTTP 200, but the report content is not present in the static HTML, so the Music section was rebuilt from `图片集/music`.
- Replaced the old Music emotion-star placeholder with a compact 2025 listening-report layout:
  - 160 listening days, 9-day streak, 513 mentions of `时光`, and 130 taste score.
  - Annual Top 10 songs, including `The Show`, `Morning Coffee`, `成年`, `人啊`, and `carioca in paris`.
  - Genre signature: Western Pop 43%, Folk 20%, Light Music 17%, Classical 13%, Alternative / Indie 7%.
  - Weekly formula, seasonal city-weather tracks, and 12 foreign-language song types.
  - A clickable full-report source gallery with all 12 screenshots from `图片集/music`, still shown one by one.
- Moved gallery and food modals to a React portal so they remain centered even when opened from later scrolled sections.
- Increased section scroll offsets so fixed navigation no longer covers Work/Human section headings when using the nav.
- Ran `npm run build` successfully and verified Music with Playwright screenshots:
  - `output/playwright/music-report-nav-click.png`
  - `output/playwright/music-report-gallery-v3.png`
  - `output/playwright/music-report-mobile-v2.png`
- Added root-level `图片集/酒泉.jpg` to the Jiuquan Social Practice gallery without moving the original file. The Jiuquan gallery now shows 4 photos and was verified with `output/playwright/jiuquan-gallery-added-image.png`.

- Read `requirements.md` and identified the requested page as a single-page personal homepage with fixed navigation, responsive layout, data-story modules, selected projects, skills, leadership/fieldwork, notes, honors, contact, and several small interactions.
- Current workspace had no runnable frontend project, so I created a Vite + React structure directly in the workspace.
- Kept all page content and placeholder data in `src/data/siteData.js` so songs, links, project details, cities, honors, and status lines can be replaced later without digging through component layout code.
- Left image areas intentionally empty as reserved slots. The hero currently includes a portrait/image placeholder and keyword strip; real images can be added after the layout direction is approved.
- Implemented the first pass of the homepage in `src/App.jsx` and `src/styles.css`.
- During browser verification, the first screenshot rendered blank because JSX needed the React plugin/runtime setup. Added `vite.config.js` with `@vitejs/plugin-react` and made the React import explicit in `src/App.jsx`.
- Ran `npm run build` successfully after the fix.
- Started a local Vite server on `http://127.0.0.1:5173` and verified desktop/mobile rendering with Playwright screenshots.
- Checked mobile width metrics: no horizontal overflow at 390px.
- Verified core interactions: mode toggle, hero note modal, and playlist point selection.

## Implemented interactions

- Human Mode / System Mode toggle in the fixed header.
- Clickable brand/status area that cycles through short personal status lines.
- Clickable `Keep it human.` in the hero title that opens a note-style modal.
- Project card hover notes for behind-the-scenes comments.
- Sleep orbit segment hover/focus notes.
- Playlist emotion map with clickable song points and an enlarged selected-song card.
- City cards with hover/focus detail text.

## Missing or replace-later materials

- Real name or preferred display name.
- Portrait/photo and any project images.
- Real playlist data for the song emotion map.
- GitHub, LinkedIn, and resume PDF links.
- Optional project links, papers, demos, repositories, or screenshots.
- Preferred deployment target: Vercel, Netlify, Cloudflare Pages, or another host.

## 2026-06-11 Travel globe zoom

- Added zoom support to the Travel globe.
- Added glass `+`, `-`, and `1x` controls for zoom in, zoom out, and reset.
- Added mouse wheel / trackpad zoom and touch pinch zoom through multi-pointer distance changes.
- Updated the Travel hint and caption to mention drag, wheel, and pinch interactions.
- Verified with `npm run build` and Playwright:
  - `output/playwright/travel-globe-zoom-controls.png`
  - `output/playwright/travel-globe-zoom-mobile.png`

## 2026-06-11 People label cleanup

- Replaced the abstract People card label `Deep Talks` with `Shared Moments`.
- Kept the gallery mapped to `poeple/friends` so regular friend, gathering, and daily-life photos can be used naturally.
- Verified with `npm run build`.

## 2026-06-11 Music section restructure

- Removed the visible NetEase source-report card, the `160 DAYS of LISTENING` stats card, and the `Seasonal tracks` card from the Music section.
- Rebuilt Music around three visible blocks: Annual playlist Top 10, Genre signature, and Weekly formula.
- Added illustrated cover-style tiles for all 10 top tracks and an interactive VA mood-space map with clickable points.
- Corrected the Top 10 Chinese song titles/artists used in the new visible layout.
- Verified with `npm run build` and Playwright screenshots:
  - `output/playwright/music-refined-top10-va.png`
  - `output/playwright/music-refined-mobile.png`

## 2026-06-11 Gallery collage and People merge

- Replaced the photo gallery slideshow modal with a varied-size collage wall.
- Removed the active-image viewer, previous/next controls, and filmstrip markup/styles.
- The new collage modal is used by Travel, People, and other gallery previews.
- Removed `Shared Moments` from People and merged `Teammates`/classmate photos into `Friends`.
- Verified with `npm run build` and Playwright screenshots:
  - `output/playwright/people-friends-collage.png`
  - `output/playwright/travel-gallery-collage.png`
  - `output/playwright/people-friends-collage-mobile.png`

## 2026-06-11 Food section redesign

- Added three Food entrances sourced from `图片集/food`: Sweet Drinks, Asian Table, and European Bites.
- Rebuilt the Food entrance as a reference-inspired glass carousel with overlapping photo stacks, count chips, and stronger visual hierarchy.
- Replaced the old Food cards with an interactive sheet: one spotlight image, ten floating quick-pick photos, playful tags, and an irregular masonry photo wall.
- Added responsive Food styles so the entrance stacks cleanly and the sheet keeps zero horizontal overflow on mobile.
- Verified with `npm run build` and Playwright:
  - `output/playwright/food-entries-desktop.png`
  - `output/playwright/food-sweet-sheet-top-desktop.png`
  - `output/playwright/food-entries-mobile.png`
  - `output/playwright/food-asian-sheet-mobile.png`

## 2026-06-11 Food view-all ring

- Restored the Food detail sheet to the requested reference structure: left spotlight image and right floating image board.
- Removed the content below the first screen, including the tag row and masonry wall.
- Replaced the `current craving` strip with a `查看所有` button that opens a separate all-photo ring gallery.
- The all-photo ring gallery renders every image in the selected Food category and includes Back plus previous/next controls.
- Tightened desktop and mobile sizing so the main Food sheet fits into one viewport more cleanly.
- Verified with `npm run build` and Playwright:
  - `output/playwright/food-default-view-all-final-desktop.png`
  - `output/playwright/food-default-view-all-final-mobile.png`
  - `output/playwright/food-all-ring-clean-desktop.png`
  - `output/playwright/food-all-ring-clean-mobile.png`

## 2026-06-11 Routine emoji workflow

- Added an emoji day workflow to the lower-left area of the Routine orbit.
- The workflow uses eight compact steps: wake, fuel, class, lunch, research, move, read, and sleep.
- Kept the existing Routine orbit and list intact while adding a small glass workflow panel.
- Verified with `npm run build` and Playwright:
  - `output/playwright/routine-emoji-flow-desktop.png`
  - `output/playwright/routine-emoji-flow-mobile.png`

## 2026-06-11 Food English labels and smooth coverflow

- Replaced visible Chinese labels in Food with English labels: `Desserts & Drinks`, `Asian Cuisine`, `European Cuisine`, and `View All`.
- Changed the Food detail spotlight and quick-pick board to landscape ratios so Asian and dessert sheets fit the first viewport more like European Bites.
- Rebuilt the `View All` gallery as a requestAnimationFrame coverflow: all category photos stay in one smooth orbit, the center card targets 2x scale, side cards stay at normal scale, and nearby side cards sit tighter around the center.
- Removed the fixed foreground image block from the all-photo gallery and kept only a small live counter.
- Verified with `npm run build` and Playwright screenshots:
  - `output/playwright/food-asian-horizontal-english.png`
  - `output/playwright/food-ring-final-smooth-coverflow.png`

## 2026-06-11 Food auto-scrolling photo wall

- Replaced the Food `View All` coverflow with a flat photo wall that preserves each image's original aspect ratio.
- The gallery now duplicates the image list for a seamless vertical auto-scroll, shows about ten photos per desktop viewport, and pauses only on hover.
- Kept click-to-focus behavior so any wall photo can update the spotlight image after returning.
- Verified with `npm run build` and Playwright:
  - animation state: `running`
  - visible desktop photo count: `10`
  - max aspect-ratio delta across sampled images: `0.00007`
  - `output/playwright/food-wall-auto-scroll-final.png`

## 2026-06-11 Routine cute timeline relocation

- Moved the Routine workflow out of the circular schedule graphic and into the left copy column below `a DAY THAT RUNS`.
- Replaced the previous emoji grid with a compact glass timeline: time, action, and short note for each daily stage.
- Removed the old workflow rendering from inside the orbit so the schedule graphic stays clean.
- Verified with `npm run build` and Playwright:
  - old orbit workflow exists: `false`
  - timeline below heading: `true`
  - timeline left of orbit: `true`
  - `output/playwright/routine-cute-timeline-final-verified.png`

## 2026-06-11 Food equal-spacing wall

- Reworked the Food `View All` photo wall from row-based grid layout to column masonry, so landscape photos no longer leave large blank space underneath.
- Kept each food image at its natural aspect ratio while making spacing consistent across the wall.
- Increased the vertical auto-scroll speed slightly.
- Removed hover pause behavior; the wall keeps moving when the mouse enters it.
- Added double-click pause/resume for the whole photo wall, with the current scroll position held when paused.
- Verified with `npm run build` and Playwright:
  - hover animation state remains `running`
  - double-click changes the wall into a paused state
  - paused transform stays fixed over time
  - max sampled image aspect-ratio delta: `0.000068`
  - `output/playwright/food-wall-masonry-dblclick-pause-final.png`

## 2026-06-11 Human mode fixes

- Filled the Music Top 10 cover slots with network album/song artwork URLs from Apple/iTunes search results.
- Kept the previous gradient cover treatment as the fallback layer behind the real images.
- Renamed the People card from `Home` to `Family`.
- Rebalanced People layout so `Family` and `Friends` each occupy half of the row instead of leaving unused right-side space.
- Adjusted Travel region highlighting so Inner Mongolia keeps its clickable point but no longer fills a large northern China area.
- Verified with `npm run build` and Playwright:
  - Music cover count: `10`, loaded cover count: `10`
  - People columns: `582px 582px`
  - screenshots:
    - `output/playwright/human-music-covers-network.png`
    - `output/playwright/human-people-family-friends-half.png`
    - `output/playwright/human-travel-north-area-adjusted.png`

## 2026-06-11 Work Projects modal update

- Reworked Work / Projects cards so they stay collapsed before click and no longer expand inline inside the page.
- Added a dedicated `Project Detail` modal with the full role list, all tags, key results, and project note.
- Removed the NUS photo preview from the Projects section.
- Added the NUS project image source into People / Friends so it appears in the Friends gallery instead.
- Verified with `npm run build` and Playwright:
  - Projects card count: `4`
  - Projects inline detail block present: `false`
  - Projects gallery preview present: `false`
  - NUS project detail modal opens with `5` role items and `4` result chips
  - Friends gallery includes the NUS image
  - screenshots:
    - `output/playwright/work-projects-collapsed-cards.png`
    - `output/playwright/work-project-detail-modal.png`
    - `output/playwright/human-friends-with-nus-image.png`

## 2026-06-11 Bubble game rules and movement

- Updated the Home hint to explicitly say that double-clicking a floating bubble unlocks the mini game.
- Rebuilt `Deadline Dodger` scoring:
  - each catch adds `+2`,
  - every uninterrupted 5-catch streak adds `+10`,
  - each avoid hit subtracts `1` and resets the streak,
  - `50` points wins,
  - score below `0` loses,
  - more than `50` catch appearances without reaching `50` points loses.
- Changed player movement from left/right only to full-stage x/y movement with WASD, arrows, mouse, and touch/pointer movement.
- Changed game items from top-only falling objects to four-edge flying objects with varied speeds.
- Added win/lose outcome states and a confetti animation for winning.
- Synced `gameItems` data scores with the visible rules.
- Verified with `npm run build` and Playwright:
  - Home hint is visible,
  - double-clicking a visible bubble opens the game,
  - player position changes on keyboard and pointer movement,
  - game items enter from page edges,
  - confetti layer renders,
  - screenshots:
    - `output/playwright/game-open-debug.png`
    - `output/playwright/game-free-move-four-edge-confetti.png`

## 2026-06-11 Carrot player

- Replaced the mini-game player dot with a CSS-drawn carrot character.
- Added an orange carrot body, small highlight marks, three green leaves, and a soft glow/drop shadow.
- Kept the existing `.player-dot` selector so movement and collision logic remain unchanged.
- Verified with `npm run build` and Playwright:
  - carrot player exists,
  - carrot body exists,
  - leaf count: `3`,
  - screenshot: `output/playwright/game-player-carrot.png`

## 2026-06-11 Home, Food, Game, Projects, and Routine polish

- Moved the Home double-click bubble hint into the top of the glass home stage so it is visibly present on load.
- Restored the Food detail right-side board to use `图片集\b2e34cd0-0e53-4325-89f8-e38153fcc7ab.png` with `object-fit: contain`.
- Replaced the CSS-drawn game carrot with the actual carrot emoji player.
- Changed the Projects card hint to `Click to view details`.
- Replaced the Routine lower-left timeline with a floating emoji scatter board for daily items: milk, egg, bed, sun, books, pen, study, movement, meal, drink, moon, star, and notes.
- Verified with `npm run build` and Playwright:
  - Home hint visible: `true`
  - Food board source includes `b2e34cd0-0e53-4325-89f8-e38153fcc7ab`
  - Game carrot code point: `1f955`
  - Project hint text: `Click to view details`
  - Routine emoji token count: `13`, with no edge overflow
  - screenshots:
    - `output/playwright/home-visible-bubble-hint-final.png`
    - `output/playwright/food-reference-board-final.png`
    - `output/playwright/game-emoji-carrot-final.png`
    - `output/playwright/work-projects-click-hint-final.png`
    - `output/playwright/routine-emoji-scatter-final.png`

## 2026-06-11 Honors and Food correction pass

- Removed two Honors items:
  - `NUS Summer Project: A-`
  - `Course project on TF-DNA modeling: full marks from reviewers`
- Set the remaining three Honors cards to a balanced three-column layout.
- Corrected the Food detail right side back to the reference-style collage layout instead of showing the reference screenshot itself.
- Added a `Preparing gallery` loading state before the full Food photo wall renders, so the wall no longer flashes into a chaotic partially loaded layout.
- Removed rounded rectangle backplates from the Routine floating emoji tokens, leaving the emojis floating directly with only soft shadows.
- Verified with `npm run build` and Playwright:
  - Honors card count: `3`
  - Honors columns: `382.656px 382.672px 382.656px`
  - Food right collage count: `10`
  - Food reference screenshot present in detail view: `false`
  - Food loading state appears before wall render: `true`
  - Routine emoji token background: transparent; border: `0px`
  - screenshots:
    - `output/playwright/work-honors-three-even.png`
    - `output/playwright/food-right-collage-restored.png`
    - `output/playwright/food-gallery-loading-state.png`
    - `output/playwright/food-gallery-wall-after-loading.png`
    - `output/playwright/routine-floating-emoji-no-backing.png`

## 2026-06-11 Food spotlight fill

- Changed the Food detail left spotlight image from `contain` to `cover` so the main image fills the entire left frame without blank side space.
- Kept the right-side collage images as `contain` so the smaller overlapping photos remain complete.
- Verified with `npm run build` and Playwright:
  - left spotlight frame: `552 x 446`
  - left image box: `552 x 446`
  - left image `object-fit`: `cover`
  - right collage image `object-fit`: `contain`
  - screenshot: `output/playwright/food-left-cover-fill.png`

## 2026-06-11 Image performance and large preview

- Added `scripts/optimize-gallery-images.ps1` to generate compressed gallery assets without modifying the original `图片集` files.
- Generated two optimized image sets:
  - `optimized-images/thumb`: 442 files, 20.6 MB, max side 720px for page/gallery display.
  - `optimized-images/full`: 442 files, 124.9 MB, max side 1920px for large image preview.
  - original imported photo set was about 1966.1 MB before optimization.
- Switched `App.jsx` gallery imports from `图片集` originals to `optimized-images/thumb`, with a thumbnail-to-full mapping for large preview.
- Added global double-click image preview:
  - double-clicking any `<img>` opens a large-image lightbox,
  - the lightbox shows `Loading large image` until the full image is decoded,
  - `Escape` or `Close` dismisses the preview.
- Added gallery loading states:
  - `GalleryModal` preloads optimized thumbnails before rendering the collage,
  - Food `View All` preloads the full optimized thumbnail set before rendering the scrolling grid.
- Verified with `npm run build` and Playwright:
  - Food spotlight thumbnail: `540 x 720`
  - Food double-click large image: `1440 x 1920`, source changed from thumb to full
  - Food wall loading state appeared before the grid
  - Food wall rendered as `grid` with `154` tiles
  - Family gallery thumbnail: `720 x 540`
  - Family gallery double-click large image: `1707 x 1280`, source changed from thumb to full
  - screenshots:
    - `output/playwright/optimized-food-wall-loaded.png`
    - `output/playwright/food-lightbox-full-image.png`
    - `output/playwright/optimized-gallery-loaded.png`
    - `output/playwright/gallery-lightbox-large-loaded.png`
