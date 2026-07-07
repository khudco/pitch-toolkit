# Brand Style

Your default deck aesthetic. The Pitch Toolkit skills load this file and apply it whenever they build a deck for you. You can redirect for a specific project and the skill treats the redirect as the new default for that project only.

Delete the examples once you fill this in.

---

## Palette

Hex codes for your five brand colors. Give the skill exact codes so builds stay consistent across pitches.

- **Primary field**: `#RRGGBB` (example: `#083D27` deep green)
- **Dark anchor**: `#RRGGBB` (example: `#02100A` near-black)
- **Light surface**: `#RRGGBB` (example: `#EAEAE3` cream)
- **Secondary neutral**: `#RRGGBB` (example: `#AAB4A6` sage)
- **Accent**: `#RRGGBB` (example: `#DFB500` gold)

## Typography

- **Display font**: (example) Playfair Display
- **Display font render stand-in**: (example) Lora. Used when the render environment cannot rasterize Playfair Display. The `.pptx` still sets Playfair as the true font.
- **Body font**: (example) Calibri
- **Body font substitute**: (example) Carlito

## Signature background motif

The visual treatment that makes a slide look like it came from you at first glance.

- **Dark-slide field**: (example) deep green base with a diagonal gradient into a slightly lighter forest, plus a soft gold radial glow in one corner and a light vignette at the edges.
- **Light-slide field**: (example) cream base with a diagonal gradient into a warm sage-cream at the bottom-right, plus a warm gold glow lower-right and a light bloom upper-left.
- **Corner motif**: (example) faint sage circuit traces in the top-left and bottom-right corners, with a few small gold sparkle glints scattered across the field.
- **Card motif**: (example) rounded cards with a thin green-to-gold gradient accent bar near the top edge.

## Header and footer

- **Running header**: (example) centered, small caps, tracked +3, in accent color, flanked by two short horizontal lines with small filled dots at the inner ends. Text is your studio name.
- **Footer left**: (example) small caps studio wordmark in accent color plus one line below in muted color naming the pitch or event.
- **Footer right**: (example) page number `NN / NN` in muted color.

## Photo treatment

- **Default framing**: (example) full-bleed on the right side of the slide, bleeding to the top, right, and bottom edges. Feathered on the left with a soft alpha-gradient fading into whatever slide background sits behind it.
- **Framed alternative**: (example) rounded panel with a thin accent-color border and a small gradient accent bar near the top edge.
- **Do not**: (example) center-mount photos in a hard rectangle without treatment.

## Notes

- Any redirect you give for a specific project overrides these defaults for that project only.
- If a target font is unavailable in the render environment used for the PDF export, set the true font in the `.pptx` and note the render stand-in in the delivery notes.
