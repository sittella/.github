# Sittella / Dive

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="artwork/dark/banner.png">
  <img src="artwork/light/banner.png" alt="Sittella — Dive" width="100%">
</picture>

[Logos](logos) · [App and IDE icons](icons) · [Avatar](avatar.png) · [Motion](motion) · [Still poses](still) · [Design tokens](tokens)

[Download the profile and identity kit](https://github.com/sittella/.github/archive/refs/heads/main.zip) or [watch the seven agent states](states.mp4).

![Sittella app icons and the seven poses for idle, thinking, searching, working, multiple agents, completed and error](identity-sheet.png)

Open [guide.html](guide.html) locally. Use the moon/sun button for light and dark, choose any bird to inspect it and use the arrow keys to change state. “Still poses” previews a non-moving status. The guide embeds its own Latin type specimens and makes no network requests.

## Artwork

- `approved/` is the original selected concept, unchanged. Treat `approved/mark.svg` and `approved/lockup.svg` as the reference shapes. Their original peck is the **brand reveal**, separate from UI activity.
- For new work, choose `logos/light/` on Paper and `logos/dark/` on Ink. The light/dark labels always describe the surrounding UI. These versions have a true transparent eye, the same contours as the reference, and font-independent path outlines. Do not typeset the wordmark. Its two joined t’s are intentional. Preserve the angle and gap. Give the lockup half a symbol box of clear space on each side, measured from its painted edges. Use it at 120 CSS px wide or more. Minimum stand-alone mark: 32 px. Use the small drawing at 16–24 px.
- `artwork/` contains separate flowering-gum backgrounds and composed banners. Reserve foliage for covers or headers, never the toolbar, and avoid placing lettering on the leaves.
- Use Paper `#F5F0E5`, Ink `#1E211D` and Flare `#F8491C` as the core colours. Keep Flare on the wing, not in body copy. Text accent: Rust `#AA3215` on Paper and Apricot `#FF9069` on Ink. Ratios in the guide are calculated against the specified canvas, not images.

## Icons

- `icons/light/` has the Paper tile and dark toolbar glyph; `icons/dark/` has the Ink tile and light glyph. `launcher` includes rounded corners. `square` fills the canvas so the operating system can supply a mask. Leave a full-bleed 1024 square unrounded for an OS that rounds it. For PNG export below 32 px, the launcher uses a larger optical cut. The toolbar is transparent. `icons/tint.svg` uses currentColor for inline SVG; `icons/mask.svg` is a solid silhouette with a clear eye and wing gap for a CSS mask. External image files do not inherit currentColor from a containing document.
- The ICO files carry multiple sizes; ICNS contains the artwork at multiple desktop resolutions. Treat these as design exports: installer packaging, signing, platform tests and IDE integration are separate.

## Agent motion

Use `motion/{light,dark}/<state>.svg` at 32 px or larger as an image rather than pasting the SVG source repeatedly into the DOM. Each file has isolated CSS animations and transitions to an informative still if the user prefers reduced motion. `still/` supplies motion-free SVGs and PNGs for editors that ignore CSS and users who opt out. Use `motion/states.json` for timings, labels and playback policy. WebP files have transparent backgrounds but cannot respond to OS motion preferences. The two terminal states play **once**; replace them only after the state changes. Retain an accessible text label beside the icon, do not rely on motion or colour, and use a static small toolbar symbol below 32 px. Error must also include an explanation and next action from the product.

Example for a light surface, with text announcing the state rather than repeating the illustration:

```html
<span role="status">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="still/light/searching.svg">
    <img alt="" width="40" height="40" src="motion/light/searching.svg">
  </picture>
  Searching
</span>
```

## Type and tokens

Load `type/fonts.css` and `tokens/sittella.css` from their respective folders. Set `data-sittella="light"` or `data-sittella="dark"` on the document element to force a theme. Leave it unset to follow the OS. Example: `font: var(--st-body); color: var(--st-ui-text); background: var(--st-ui-canvas)`. The parallel JSON uses palette names as theme references. Type triples plus tracking are `[size px, line-height px, weight, letter-spacing em]`. Use Lato Heavy 800 for headings and controls, Lato Regular 400 for text, and Noto Sans Mono Regular for commands and file paths. Honour the user's editor font in code. The three supplied TTF files are the unmodified system distributions. See their SIL OFL 1.1 notices in `type/`. The custom lettering is not a font.
