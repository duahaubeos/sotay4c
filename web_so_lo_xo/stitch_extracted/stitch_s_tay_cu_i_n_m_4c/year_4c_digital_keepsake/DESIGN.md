---
name: Year 4C Digital Keepsake
colors:
  surface: '#f9f9ff'
  surface-dim: '#d3daea'
  surface-bright: '#f9f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f0f3ff'
  surface-container: '#e7eefe'
  surface-container-high: '#e2e8f8'
  surface-container-highest: '#dce2f3'
  on-surface: '#151c27'
  on-surface-variant: '#514347'
  inverse-surface: '#2a313d'
  inverse-on-surface: '#ebf1ff'
  outline: '#837377'
  outline-variant: '#d5c2c6'
  surface-tint: '#864d61'
  primary: '#864d61'
  on-primary: '#ffffff'
  primary-container: '#ffb7ce'
  on-primary-container: '#7b4458'
  inverse-primary: '#fab3ca'
  secondary: '#30628a'
  on-secondary: '#ffffff'
  secondary-container: '#a1d1fe'
  on-secondary-container: '#265a81'
  tertiary: '#625e4e'
  on-tertiary: '#ffffff'
  tertiary-container: '#d1cbb6'
  on-tertiary-container: '#595645'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffd9e3'
  primary-fixed-dim: '#fab3ca'
  on-primary-fixed: '#360b1e'
  on-primary-fixed-variant: '#6a364a'
  secondary-fixed: '#cde5ff'
  secondary-fixed-dim: '#9bcbf8'
  on-secondary-fixed: '#001d32'
  on-secondary-fixed-variant: '#104a70'
  tertiary-fixed: '#e9e2cd'
  tertiary-fixed-dim: '#cdc6b2'
  on-tertiary-fixed: '#1e1c0f'
  on-tertiary-fixed-variant: '#4a4737'
  background: '#f9f9ff'
  on-background: '#151c27'
  surface-variant: '#dce2f3'
typography:
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 36px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Be Vietnam Pro
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Be Vietnam Pro
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-sm:
    fontFamily: Be Vietnam Pro
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1.0'
  headline-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 28px
    fontWeight: '700'
    lineHeight: '1.2'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  page-margin: 2rem
  gutter: 1rem
  notebook-padding: 1.5rem
  line-height-grid: 24px
---

## Brand & Style

The brand personality is nostalgic, whimsical, and celebratory—capturing the essence of a primary school year-end. It is designed to evoke the tactile joy of a physical scrapbook through a digital interface. The target audience is students, parents, and teachers of Year 4C, requiring a UI that feels accessible yet special.

The design system utilizes a **Tactile / Skeuomorphic** style mixed with **Minimalism** to ensure usability. It mimics physical stationery: spiral bindings, paper textures, "washi" tape accents, and paper-clip navigation. The emotional response is one of warmth and "cuteness," achieved through soft edges and a pastel-heavy visual language.

## Colors

The palette is derived directly from a soft plaid "school notebook" aesthetic. 

- **Primary (Sakura Pink):** Used for key accents, "important" stickers, and active tab states.
- **Secondary (Sky Blue):** Used for the notebook's cover edges and header containers.
- **Tertiary (Cream/Soft Yellow):** Used for paper backgrounds and secondary decorative elements like "post-it" notes.
- **Neutral (Graphite):** A softened dark grey for text to mimic pencil or ink, avoiding the harshness of pure black.

A **Plaid Pattern Overlay** (pink/blue/white) should be applied to the primary application background to provide the "desk" surface context.

## Typography

The typography strategy balances playful headings with highly legible body text. 

- **Plus Jakarta Sans** is used for headlines. Its rounded, friendly terminals complement the "cute" aesthetic while maintaining a modern, clean structure.
- **Be Vietnam Pro** is used for all body copy and labels. It offers high readability for longer "notebook entries" and provides a warm, contemporary feel.

For titles meant to look like handwriting, use an italicized weight of the headline font or incorporate custom "sticker" assets for decorative headings.

## Layout & Spacing

This design system uses a **Fixed Grid** model centered on the screen to represent the physical notebook. 

- **Desktop:** A 12-column grid is centered within the "notebook page." The page itself is wrapped in a container that mimics a spiral-bound book.
- **Mobile:** The layout reflows to a single-page view. The "spiral" is hidden or moved to the top, and margins are reduced to 1rem to maximize reading space.
- **Vertical Rhythm:** A "ruled line" spacing system of 24px is used for body text to align perfectly with the background notebook lines.

## Elevation & Depth

Hierarchy is established through **Tonal Layers** and **Ambient Shadows** to create a 3D effect.

- **Level 0 (Background):** The plaid desk surface.
- **Level 1 (Notebook Cover):** Soft, diffused shadow (15% opacity, 20px blur) to lift the book off the desk.
- **Level 2 (Paper Pages):** Stacked paper effect created with 1px borders in a slightly darker cream than the page color.
- **Level 3 (Interactive Elements):** Tabs, paper clips, and washi tape are "stuck" on top. These use a tighter, darker shadow to appear flush with the paper surface.

## Shapes

The shape language is consistently **Rounded**. 

- **Notebook Corners:** Use `rounded-xl` (1.5rem) to mimic a premium bound journal.
- **Tabs:** Use a "file folder" shape with `rounded-lg` on the outer corners.
- **Input Fields/Buttons:** Use `rounded-lg` (1rem) for a friendly, approachable feel that avoids sharp edges.

## Components

- **Buttons:** Styled as 3D "stickers" or high-gloss plastic buttons. They should have a slight "press" animation that reduces shadow depth.
- **Tabs (Navigation):** Located at the top or side of the notebook. Each tab uses a different pastel color from the palette. The active tab should physically overlap the notebook page.
- **Cards:** Styled as "Polaroid" photos or "Post-it" notes. They should have a slight 1-2 degree random rotation to reinforce the scrapbook aesthetic.
- **Lists:** Bullet points are replaced with "star" icons or small circular "punch holes."
- **Input Fields:** Designed to look like a subtle underlined "writing line" rather than a boxed container, maintaining the notebook feel.
- **Washi Tape:** Used as a decorative divider or to "hold" images in place. Features a low-opacity texture and jagged "torn" edges.