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




