# WORKLOG

## 2026-10-27T16:33Z · d06f8d1
- Replaced `assets/pdf/Ibrahim_Resume.pdf` with the Oct 25 2026 resume (146,313 B, LaTeX/PDFTeX, 1p A4). Same path keeps `/assets/pdf/Ibrahim_Resume.pdf` nav link stable.
- Pushed to `main`; GitHub Pages build `d06f8d1` = `built`.
- Verified: live PDF HTTP 200, 146,313 bytes, sha256 `9040fb4…0e5466` identical to repo file; homepage nav still emits the PDF link.
- Worked. No site-content changes needed (resume referenced only by `_data/navigation.yml`).

## 2026-10-29T17:41Z · profile bio rewrite
- `_data/profile.yml`: replaced the abstract operator-level `short_bio` with a 95-word bio naming the research as function-space analysis of sequence models, defining it (operator a network's parameters denote, how it acts on inputs, not the arrangement of weights), then use (explore/design modifications, establish preservation of behaviour) and scope (conditioning, low-precision training, MoE routing, PEFT).
- Dropped "under the data's native measure", "coordinate frame", "invariant a transformation must respect", "empirical hope"; no em or en dashes.
- Verified locally: `jekyll build` clean, rendered index.html carries the new string, 0 dash characters.
- Worked.

## 2026-12-07T00:00Z · profile bio rewrite to Efficient Sequence Modeling and Efficient ML
- `_data/profile.yml` line 26: replaced the function-space framing with Efficient Sequence Modeling and Efficient ML, hardware-software co-design. Structure: cost reduced by construction, then low-precision arithmetic and kernels that carry the reduction to real hardware without destabilising training, closing on "a reduction in cost that does not survive execution is not yet a reduction, so the two are designed together."
- Dropped per-project naming (MaRK, BXINT4) and the operator/function-space framing per user direction; dropped the applications list (conditioning, low-precision training, MoE routing, PEFT) because only two of those are instantiated.
- Bio body 74 words. `jekyll build` needed `bundle exec` (gem rake 13.3.1 vs Gemfile 13.4.2 raised Gem::LoadError under bare `jekyll build`).
- Verified: `bundle exec jekyll build` clean in 0.303s; `_site/index.html` and `_site/index_layout2.html` each carry the new string once, old "function-space analysis" 0 matches, 0 em/en dash characters in the rendered bio.
- Worked. Not committed or pushed.

## 2026-12-07T16:00Z · monochrome two-theme restyle, frosted panels, phone-first layout — DEPLOYED
- `assets/css/global.css` rewritten on one neutral token set: `--page-bg`, `--text`, `--glass*`, `--border`. Light is white field with near-black ink, dark is true black. Link and icon colour, coloured ambient blobs, Lato/Fira load and all legacy glass tokens removed; body type is the system UI stack, Source Code Pro stays on the address.
- Frosted panels restored on top of the monochrome palette: `--glass` fill, `backdrop-filter: blur(20px) saturate(1.3)`, bright top/bottom inset sheen, lift shadow, grain in the panel's own background layer (never an overlay pseudo-element, so text is never crossed). Measured from rendered pixels at dsf=2: light card L=247 against field L=238, dark card L=27 against field L=2. `@supports not (backdrop-filter)` falls back to an opaque surface.
- Sticky bar at 0.66 / 0.58 alpha with a 24px blur: content visibly ghosts under it when scrolled, nav text still legible.
- Phone layout: no hamburger. Two rows below 768px (name + theme toggle, then Home / Publications / Projects / CV spread edge to edge), one row above. Body 16px/1.66, metadata 14px (was 12.8), section labels 11px, headings rebalanced, cards on a 16px gutter, bio left-aligned instead of justified.
- Publications on phones: cover moved below the text, abstract clamped to 4 lines with a "Show more" text toggle distinct from the link chips, tap-sized chips, no clipped figures. Projects: title and language badge on one row, tags as a quiet dot-separated meta line with correct casing, dot markers, chip links. News: uniform left edge, dates baseline-aligned, year labels in small caps.
- Restored `<i class="fas fa-award news-flag">` on `highlight: true` news items in `_includes/widgets/news_card.html`, monochrome so it survives both themes (5 render on `index.html`).
- `projects.html` had lost its front matter and was printing raw Liquid; restored, 6 entries render. `pub: "ArXiv"` corrected to `arXiv`, `ProjectPage:` label to `Project page:`.
- `assets/js/bubble_visual_hash.js`: coverless publications draw monochrome dots in the panel's ink instead of the 10-colour matplotlib palette.
- Trap: Bootstrap 4 utilities are `!important`, so a declarative `.project-title-row` rule loses to `d-block`/`mt-2`. Needed `!important` on the children; documented in the CSS.
- Verified: `bundle exec jekyll build` clean; page overflow 0 and the address on one line at 320/390/576/768/900/1024/1440; light and dark screenshotted at 390 and 1440; bio string present once, old framing 0, 0 em/en dashes.
- Deployed as `449be61`, rebased over `cfc306b` (a remote citation-count update that landed while this was in progress). GitHub Pages build for `449be61` = `built` in 50.6s.
- Verified against the live origin: `/`, `/publications`, `/projects`, `/blog` all HTTP 200; homepage bio carries "cost is reduced by construction" once and "function-space analysis" zero times; served CSS returns `--glass: rgba(255,255,255,0.66)` and `backdrop-filter: blur(20px) saturate(1.3)`; 5 `.news-flag` badges in the live HTML; phone toolbar renders as two rows at 390px.

## 2026-12-07T16:16Z · link and award-badge colours restored
- `--link` / `--link-hover` back to the pre-restyle blue: `#0063d1` / `#0044a0` light, `#6fb2ff` / `#a6cdff` dark. The email, bio links, publication chips, citation badges, project links and card-head actions inherit it.
- `--highlight-border` back to `#dcae3a` (dark override `#e3b341` on `.news-flag`), so the award mark on highlighted news is gold again instead of inheriting ink.
- Explicit ink overrides that survived the restyle were the reason not everything recoloured: `.abstract-links a`, `.project-links a` and `.card-head a` each set `color: var(--text)`. All three now use the link palette; `.card-head a` wins over a `.card-head-link` class rule on specificity (0,1,1 against 0,1,0), which is why the action link needed the colour on the child selector.
- Unchanged on purpose: navbar links and the scholar summary brand stay ink (they read as chrome, not prose), and `.text-muted a` stays muted because it did before.
- Verified: computed colours in both themes, email `rgb(0,99,209)` / `rgb(111,178,255)`, chips and card-head actions the same, badge `rgb(220,174,58)` / `rgb(227,179,65)`, nav ink.

## 2026-12-07T17:02Z · social logo brand colours restored
- `.social-link*` back to per-platform brand colour: GitHub `var(--gh-ring)` (`#10151b` / `#e8eef6`, re-added as a token, it had been dropped), Google Scholar `#4285f4` / `#8ab4f8` dark, LinkedIn `#0a66c2`, alphaXiv `#a83a3c` / `#d07175` dark, ORCID `#a6ce39`.
- Hover no longer recolours to ink (that is what erased the brands): base `.social-link:hover` is `opacity: 0.75`, and each brand rule pins `:hover`/`:focus` to its own colour so the platform keeps its identity on hover.
- Verified from rendered pixels of the icon row, not just computed styles: light shows ORCID green `rgb(144,192,48)`, LinkedIn `rgb(0,96,192)`, alphaXiv `rgb(168,48,48)`, Scholar `rgb(48,120,240)`, GitHub `rgb(0,0,24)`; dark shows the lightened set. Five distinct hues in both themes.
- Known trade-off kept from before: ORCID green on white is ~1.9:1, low for a lone glyph. Left as the brand value because the alternative is a colour ORCID does not use.

## 2026-12-08T16:00Z · site was 404, rebuilt Pages
- Symptom: `https://ibitec7.github.io/` returned GitHub Pages "Site not found" (HTTP 404) although the Pages API said `status: built` for `966d0c6` and the last deployment status was `success` (2026-12-08T04:43Z). Resume PDF also 404.
- Cause not confirmed by GitHub. Build records looked healthy, so the site itself was never broken, only the published artifact was gone from the edge.
- Fix: `POST /repos/ibitec7/ibitec7.github.io/pages/builds` to rebuild from `main`. Build `966d0c6` reached `built` in 38.9s.
- Verified live: `/` 200, `/publications`, `/projects`, `/blog` 200, `/assets/css/global.css` 200, `assets/pdf/Ibrahim_Resume.pdf` 200 with sha256 equal to the local file (7221aa06…), homepage bio carries "cost is reduced by construction" and "Efficient Sequence Modeling", `/mark/` sub-site link present.
- No commits made; working tree still only has the two pre-existing untracked files.

## 2026-12-12T14:45Z · experience: Huawei HKRC Research Intern + badge
- `_data/profile.yml`: new first `experience` entry, Huawei Hong Kong Research Center (HKRC) / Research Intern / `Dec. 2026 - Present`, logo `/assets/images/badges/huawei.png`. Uncommitted.
- `assets/images/badges/huawei.png` (512x512): official Huawei lockup (petal flower + HUAWEI wordmark, both `#CE0E2D`) stacked on a white disc, transparent outside the circle, to match the CityU badge treatment. Source vectors: flower from simple-icons, flower+wordmark from worldvectorlogo (`huawei-2.svg`); paths re-laid-out and recoloured, logo group centered in the disc (top/bottom white margins equal at ~129px, 18px below the wordmark baseline).
- Verified: `bundle exec jekyll build` clean; built `index.html` emits `<img src="/assets/images/badges/huawei.png">` inside the Experience list ahead of NVIDIA; rendered page screenshot shows the red circular badge at 18px, where the wordmark reads as a red bar (unavoidable at that size) and the flower stays legible.
- Note: `jekyll` without `bundle exec` fails on a rake 13.3.1 vs 13.4.2 Gemfile mismatch; use `bundle exec`.

## 2026-12-12T15:15Z · Huawei badge: original colours (black wordmark), circle cutout
- Correction to the previous entry: the badge had both paths recoloured to Huawei red. The official lockup is a red flower with a near-black wordmark, so the wordmark is back to its source colour `#24272A` and only the flower keeps `#CE0E2D`. Both are the original fills from the downloaded vector, not chosen colours.
- Rebuilt `assets/images/badges/huawei.png` (512x512): white disc, logo group wrapped in `<clipPath>` circle so nothing can escape the disc, lockup enlarged (flower 270px wide, wordmark 380px, 21px gap) to match the optical weight of the NVIDIA and CityU marks at 18px.
- Verified numerically: ink bbox x 66..446, y 111..400 (centred on 255.5), max ink radius 238.5 vs disc radius 255.5, zero ink pixels outside the disc; exact fills present in the PNG histogram: `(206,14,45)` flower, `(36,39,42)` wordmark, plus white disc and transparent corners.
- Verified on the rendered page in both themes (headless Chromium against a local build): light and dark both show the red flower with the dark wordmark in the Experience list, entry reads Huawei Hong Kong Research Center (HKRC) / Research Intern / Dec. 2026 - Present.
- Known limit: at 18px the wordmark degrades to a dark bar in both themes; the red flower stays legible. Same loss of detail the CityU and NVIDIA marks show at that size.

## 2026-12-12T15:40Z · deployed to Pages
- Committed `bba28f6` (path-scoped: `_data/profile.yml`, `assets/images/badges/huawei.png`, `logs/WORKLOG.md`; the two unrelated untracked files left alone) and pushed to `main`.
- Pages build for `bba28f6` reached `built` in 48.3s. Verified live: `/` 200 (42201B) containing the Huawei entry and `badges/huawei.png`; `/assets/images/badges/huawei.png` 200 with sha256 `8f95a6145a10d44f…` identical to the local file, and the served PNG carries both `(206,14,45)` flower and `(36,39,42)` wordmark pixels; `/assets/pdf/Ibrahim_Resume.pdf` 200 (154800B).
- `/publications`, `/projects`, `/blog` all 200; `/publications/`, `/projects/`, `/blog/` with a trailing slash are 404 — that is how this legacy Jekyll build serves top-level pages (links in the nav are extensionless), not a regression from this change.

## 2026-12-12T15:35Z · link preview set to the portrait, bio reworded
- Found the cause of the "MaRK figure" thumbnail: the site had no Open Graph or Twitter tags at all, so scrapers fell back to the first large image in the DOM, which is the MaRK publication cover. `grep -rn "og:image"` over the tree returned nothing and the live head carried only charset/viewport/theme-color.
- Added `_includes/social_meta.html` (og:type/site_name/title/description/url/image + width/height/alt, `twitter:card=summary_large_image`), included from both heads (`_layouts/default.html` and `_layouts/blog_post.html`, which duplicate the head). `page.og_image` overrides the default per page; `og:type` is `article` for posts.
- Added `url: https://ibitec7.github.io` to `_config.yml` so `absolute_url` yields real absolute URLs; `og:title` is the person's name on the root page (the front matter title there is "Homepage", which would have shipped as the preview headline).
- New `assets/images/social-preview.jpg` (1200x630, 149935 B): centre crop of `assets/images/photos/portrait.jpg` (source band y 180..761 of 1107) so the 1.91:1 card frame is chosen by us, not by each platform's cropper. Head and chin fully inside the frame.
- Bio per user instruction: "and a research-track Student Ambassador at the NVIDIA AI Technology Center Hong Kong." became "and a researcher at NVIDIA AITC and Huawei HKRC." Rest of the paragraph untouched.
- Verified on the local build: home emits og:title "Syed Ibrahim Omer", og:image absolute to social-preview.jpg, og:description carrying the new bio; a post emits og:type article with its own title/url; publications emits its own title/url; 14 preview metas on the page; rendered bio shows the new sentence.

## 2026-12-12T15:52Z · deployed preview + bio
- Committed `9675f4a` (path-scoped) and pushed; Pages build `9675f4a` `built` in 32.3s.
- Verified live with a scraper user agent (`facebookexternalhit/1.1`): 14 preview tags on `/`, `og:image` absolute to `social-preview.jpg` with width 1200 / height 630 / type image/jpeg / alt, `twitter:card=summary_large_image`, `og:title` "Syed Ibrahim Omer", `og:description` carrying the new bio sentence.
- `https://ibitec7.github.io/assets/images/social-preview.jpg` 200, `image/jpeg`, 149935 B, sha256 `7f0029be35d0a110…` identical to the local file.
- Live homepage carries "and a researcher at NVIDIA AITC and Huawei HKRC" three times (body plus the two preview descriptions). The phrases "Student Ambassador (Research Track)" and the 2025 news item about joining as a research-track ambassador are left as they were: they are the experience title and a dated news record, not the bio.
- Caveat: social platforms cache previews by URL. LinkedIn needs its Post Inspector to re-scrape; Slack, WhatsApp and X may show the old (or no) card for a previously shared link.

## 2026-12-12T16:20Z · regression fix + bio wording + rendered-surface gate
- Regression I shipped in `9675f4a`: `_includes/social_meta.html` opened with `{# ... #}`, which is Jinja/Twig, not Liquid. Jekyll emitted it verbatim, the browser closed `<head>` at that text, so the 14 preview metas landed in `<body>` (DOM read: `ogInHead` 0, `ogInBody` 10) and the comment printed above the navbar. Fixed in `545606d` with `{% comment %} ... {% endcomment %}`; built and live HTML now have 10 og + 4 twitter tags before `</head>` and no stray text.
- Bio per user instruction: "an undergraduate in Data Science", dropping "researcher" (`178ef0b`). Live HTML: new sentence 3x (body + two preview descriptions), "undergraduate researcher" 0x.
- Rendered-surface gate, live site, cache disabled (`Network.setCacheDisabled` plus cache-busted URL): desktop 1440x900, tablet 768x1024, mobile 390x844 @2x.
  - No horizontal overflow at any width: `scrollWidth == clientWidth` (1425/1425, 753/753, 390/390); zero elements extending past the right edge.
  - Bio block: 641px / 7 lines at 1440, 385px / 11 lines at 768, 319px / 13 lines at 390; per-line rects at 390 span x 35..350 inside the card's 35..355 box, so nothing is clipped at the edge. Justified at >=768, left-aligned at 390.
  - Preview metas in the parsed DOM: 10 og + 4 twitter in `<head>`, 0 in `<body>`; `document.body.innerText` starts at the navbar, not at code.
  - Desktop and mobile screenshots read: navbar, profile card, ABOUT ME, EDUCATION & EXPERIENCE with all three badges (Huawei, CityU, NVIDIA) intact, no overlap.
  - Pre-existing, not caused here: the 7 elements reporting clipped scroll dims are `pub-abstract` (deliberate height clamp) and `katex-mathml` (screen-reader math), and navbar links are 20px tall touch targets on mobile.
- Verification trap to remember: the first DOM read after the fix still showed the old broken state because the browser served the cached HTML. Re-check with the cache disabled before calling a deploy fixed.
