# Peak Labs: Setup 1 website kit

A product page for **Setup 1**: the **Halo** head module plus two **Tenax** grippers, a kit for recording
human demonstrations for robot learning. Audience: robot-learning labs and data-collection teams.

## Two setups (show both on the page)
- **Setup 1, available now:** Halo six-camera head + two Tenax grippers with a **mono** wrist camera. This is the main page and the brochure.
- **Setup 2, coming soon:** **stereo** head + two Tenax grippers with a **stereo** wrist camera. Show it as a "Coming soon" card next to Setup 1; no specs yet.

**Light on text, heavy on pictures.** Show specs as labelled pictures and big-number tiles, like the brochure.

## What's in this zip
| File | What | Use |
|---|---|---|
| `COPY.md` | All the words, section by section | Use as written |
| `PeakLabs_Setup1_brochure.pdf` | The 3-page Setup 1 brochure | Look and layout to follow; also a download link on the page |
| `reference/page1_front.png`, `page2_tenax.png`, `page3_halo.png` | The brochure pages as pictures | Where the labels go on each picture |
| `images/setup1_kit.png` | Halo + 2 Tenax, transparent background, light shadows | Hero, on white |
| `images/tenax_gripper.png` | One Tenax, transparent background | Tenax section, with the labels from COPY.md |
| `images/halo_head.png` | Halo, transparent background | Halo section, with the labels from COPY.md |
| `models/setup1_kit.glb`, `tenax_gripper.glb`, `halo_head.glb` | 3D models | Optional spin viewers |

3D models: glTF binary, metres, Y-up, **Draco-compressed** (`<model-viewer>` reads them as is; three.js needs
`DRACOLoader`). Colours are set: black body, steel rail, white fingers, printed tags.

## Look
- White page, no grey behind the hero. Light grey `#F2F3F4` only for tiles and picture panels.
- Text `#16181B`, secondary `#5A6068`, lines `#D9DCDF`, one accent `#FF6A1A` (orange: label dots, one highlight per section).
- Fonts (Google Fonts): **Space Grotesk** 600/700 for headlines and numbers, **Inter** 400/500/600 for text.
- Labels on pictures: short title + one grey line, thin black leader line, orange dot on the part.
- Names: **Peak Labs** (company), **Halo** (head module), **Tenax** (gripper).

## Page order
1. Hero: headline, one line, kit picture, *Request a demo* button.
2. Four numbers.
3. Two setups: Setup 1 (available) and Setup 2 (coming soon) cards.
4. In the kit (3 items).
5. Tenax: labelled picture, 8 tiles, "Tenax vs stock UMI" (3 tiles).
6. Halo: labelled picture, 6 tiles.
7. The full kit together: 4 tiles.
8. Brochure download + contact.

## Still to come from us
- Contact address and the button's target.
- Setup 2 details and pictures (for now: "Coming soon").
