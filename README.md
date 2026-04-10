# IFI Icon Library

SVG icon library for **IFI — Informasjonskontoret for farge og interiør**, designed for [ifi.no](https://ifi.no).

A set of 95 handcrafted icons covering general web/app UI and specialised icons for IFI's B2C, B2B, and Pro (renovation & construction) audiences.

---

## Icon Categories

| Folder | Category | Icons |
|--------|----------|-------|
| `01-general-ui/` | General UI — universal web & app icons | 31 |
| `02-navigation/` | Navigation — menus, wayfinding, arrows | 7 |
| `03-consumer-b2c/` | Consumer (B2C) — inspiration, colour, home improvement | 14 |
| `04-business-b2b/` | Business (B2B) — trade, procurement, specifications | 12 |
| `05-pro-construction/` | Pro / Construction — tools, trades, technical | 17 |
| `06-ifi-colour-interior/` | IFI Colour & Interior — colour theory, materials, finishes | 14 |

**Total: 95 SVG icons**

---

## SVG Spec

All icons follow a consistent spec for easy theming:

```
viewBox: 0 0 24 24
stroke-width: 1.5
stroke-linecap: round
stroke-linejoin: round
fill: none
stroke: currentColor
```

Using `currentColor` means icons inherit color from their parent element — no hardcoded values.

---

## Usage

### Inline SVG

Copy the SVG source directly into your HTML:

```html
<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24"
  fill="none" stroke="currentColor" stroke-width="1.5"
  stroke-linecap="round" stroke-linejoin="round">
  <!-- path data -->
</svg>
```

### As an `<img>` tag

```html
<img src="01-general-ui/search.svg" width="24" height="24" alt="Search" />
```

> Note: `currentColor` won't work via `<img>` — use inline SVG or CSS `mask-image` for color control.

### CSS mask (for tinting)

```css
.icon {
  display: inline-block;
  width: 24px;
  height: 24px;
  background-color: currentColor;
  -webkit-mask-image: url(01-general-ui/search.svg);
  mask-image: url(01-general-ui/search.svg);
  -webkit-mask-size: cover;
  mask-size: cover;
}
```

---

## Brand Context

IFI's icon style reflects the brand personality: **warm, trustworthy, expert but accessible**. Rounded stroke caps and a 1.5px weight keep the set friendly without being playful. The icons pair with IFI's terracotta red (`#DD3B26`) and Nordic paper neutrals.

---

## License

© IFI — Informasjonskontoret for farge og interiør. All rights reserved.
