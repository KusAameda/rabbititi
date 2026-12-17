# Rabbititi website development memo

8 December 2026

The homepage banner and social strip are implemented in the local checkout. The next pass is to approve the public character roster and chapter coverage, then replace the placeholder copy and art on the Characters and Series pages.

## Open work

| Item | Decision or remaining work |
|---|---|
| Character review | Pick the characters to show publicly, confirm their names and roles, and approve a short description and portrait for each. The current gallery contains temporary character cards, sample copy, and Roman numerals in place of art. |
| Chapter review | Confirm the chapter names, order, spoiler limits, and one-sentence summaries. Decide whether to show them under Rabbititi on the Series page or give them a dedicated section. The current site has a Series page with game entries. |
| Series and About copy | Replace the sample text in the Series intro, title cards, and About section. Confirm which future entries are ready to show. |
| Homepage and recruitment copy | Replace the internal layout description in the bottom section. Confirm the public wording for beta access, recruitment, and sponsor benefits after the Afdian banner removal. |
| Steam and Discord | The Characters page links to the generic Steam storefront in three places. Replace those with Rabbititi’s product URL when available. Discord is marked Coming soon. Add the invite once the server opens. The YouTube and X account links are in place. |
| Publish | Review the three pages with the final copy and artwork, then publish the approved changes from the local checkout. |

## Website image delivery sizes

Dimensions are width × height in pixels. The character and chapter entries below are proposed export targets for the site’s responsive cards.

| Image | Deliver at | Composition and format |
|---|---:|---|
| Standard character card | **1200 × 1500 px** (4:5) | Portrait. Keep the face and ears clear of the edges. Export transparent WebP or PNG for a cutout over the card background. |
| Featured character card | **1600 × 1000 px** (8:5) | Landscape crop for the double-width card. Keep the face and main silhouette clear when viewed in a single column on mobile. |
| Chapter or world cover | **1600 × 900 px** (16:9) | Landscape environment or scene. Keep the subject toward the center for responsive cropping. Deliver one per approved chapter. |
| Series title card | **1200 × 1500 px** (4:5) | Portrait key art for the tall lead card. Keep any title text in HTML so it stays readable across layouts. |
| Homepage stage background | **3840 × 2160 px** (16:9) | Current source size. Supply a text-free background and keep key scenery near the center for narrow screens. The site uses a WebP export. |
| Foreground character cutout | **960 × 2160 px** | Current source size. Use a transparent PNG. The homepage places it at one-third of the banner height. |
| Follow artwork | **640 px wide**, proportional height | Preserve transparency. The current WebP is 640 × 597 px. |
| Favicon and navigation icon | **256 × 256 px** | Square PNG with transparent corners and centered circular artwork. |

Keep the **2800 × 6000 px Illustrator artboard** for character production. Export separate website crops from that master.

Pages under review are [Home](index.html), [Characters](characters.html), and [Series](series.html).
