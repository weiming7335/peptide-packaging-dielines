# Peptide Container Label Sizes & Free 1:1 Box Dielines (SVG / PDF / JSON)

Open-source packaging reference dataset and millimeter-accurate 1:1 vector box dielines for **research peptide vials (2 mL, 3 mL, 5 mL, 10 mL, 20 mL)**, **10 mL metered nasal spray bottles**, and **3 mL / 4 mL injection pens**.

- **Interactive Label Size Tool & Instant Blank SVG Generator**: https://yilipeptide.com/resources/peptide-vial-label-size-chart/
- **Free Lab Reconstitution Concentration Calculator**: https://yilipeptide.com/resources/peptide-reconstitution-concentration-calculator/
- **Custom Packaging Lines (MOQ 20 sets/spec on stock tooling)**:
  - [Custom Peptide Vial Boxes](https://yilipeptide.com/products/custom-peptide-vial-boxes/)
  - [Custom Nasal Spray Boxes](https://yilipeptide.com/products/custom-nasal-spray-boxes/)
  - [Custom Peptide Pen Boxes](https://yilipeptide.com/products/custom-peptide-pen-boxes/)

> **Reference Disclaimer:** Container outer diameters, glass vial shoulder radii, nasal spray pump collars, and pen housings vary by **0.5–3 mm** across molding factories. Treat every measurement and template below as an engineering starting reference and verify physical container fit before mass printing.

---

## 1. Peptide Container & Flat Label Size Chart (mm & inches)

All machine-readable dimensions are available in [`specs/peptide-container-label-specs.json`](./specs/peptide-container-label-specs.json).

| Container | Ref OD × Height | Flat Label Trim (mm) | Flat Label Trim (in) | Artboard w/ 2 mm Bleed | Recommended Box & Insert |
|---|---:|---:|---:|---:|---|
| **3 mL Lyophilized Vial** | Ø 16 × 38 mm | `40 × 20 mm` | `1.57 × 0.79 in` | `44 × 24 mm` | Reverse tuck-end (`41 × 21 × 66 mm`) or 10-vial rigid EVA box |
| **10 mL Peptide / Diluent Vial** | Ø 22 × 50 mm | `50 × 30 mm` | `1.97 × 1.18 in` | `54 × 34 mm` | Reverse tuck-end (`45 × 27 × 75 mm`) or dual-vial kit |
| **2 mL Compact Glass Vial** | Ø 16 × 35 mm | `38 × 16 mm` | `1.50 × 0.63 in` | `42 × 20 mm` | Compact tuck-end carton or multi-vial EVA rigid box |
| **5 mL Mid-Size Glass Vial** | Ø 22 × 40 mm | `50 × 20 mm` | `1.97 × 0.79 in` | `54 × 24 mm` | Custom tuck-end, sliding drawer, or EVA kit mailer |
| **20 mL Large Research Vial** | Ø 30 × 58 mm | `75 × 32 mm` | `2.95 × 1.26 in` | `79 × 36 mm` | Heavyweight tuck-end, rigid lid-and-base, or mailer |
| **10 mL Metered Nasal Spray** | Ø 22 × 94 mm | `65 × 28 mm` | `2.56 × 1.10 in` | `69 × 32 mm` | Vertical tuck-end (`45 × 25 × 120 mm` ref w/ paperboard insert) or 3-piece mailer |
| **3 mL Single-Chamber Pen** | Ø 16 × 160 mm | `42 × 52 mm` | `1.65 × 2.05 in` | `46 × 56 mm` | Sliding drawer / two-piece rigid + EVA foam or slim tuck-end |
| **4 mL Dual-Chamber Pen** | Ø 18 × 175 mm | `46 × 55 mm` | `1.81 × 2.17 in` | `50 × 59 mm` | Two-piece rigid lid-and-base + EVA foam or drawer box |

---

## 2. Free 1:1 Vector Box Dielines (`dielines/`)

All vector files open at true **1:1 millimeter scale** in Adobe Illustrator, Affinity Designer, Inkscape, or Figma.

| Template | Finished Size | Status | Structure | Files |
|---|---:|---|---|---|
| **3 mL Single-Vial Box** | `41 × 21 × 66 mm` | Confirmed Factory Dieline | Reverse tuck-end carton | [1:1 SVG](./dielines/yili-3ml-single-vial-box-41x21x66mm.svg) · [Preview](./previews/vial-3ml-single-dieline-preview.webp) |
| **10 mL Single-Vial Box** | `45 × 27 × 75 mm` | Confirmed Factory Dieline | Reverse tuck-end carton | [1:1 SVG](./dielines/yili-10ml-single-vial-box-45x27x75mm.svg) · [Preview](./previews/vial-10ml-single-dieline-preview.webp) |
| **3 mL Dual-Vial Box** | `58 × 20 × 58 mm` | Confirmed Factory Dieline | Reverse tuck-end carton | [1:1 SVG](./dielines/yili-3ml-dual-vial-box-58x20x58mm.svg) · [Preview](./previews/vial-3ml-dual-dieline-preview.webp) |
| **10 mL Stock Nasal Spray + Insert** | `45 × 25 × 120 mm` | Reference Layout (`Ø 22 × 94 mm` bottle) | Reverse tuck-end + folded white paperboard insert | [Ref SVG](./dielines/yili-10ml-nasal-spray-box-45x25x120mm-ref.svg) · [Preview](./previews/nasal-spray-10ml-stock-ref-dieline-preview.webp) |
| **10 mL Tall Nasal Spray + Insert** | `49.5 × 28 × 132 mm` | 1:1 Factory CAD Example (`Ø 25 × 105 mm` bottle) | Reverse tuck-end + folded white paperboard insert | [1:1 PDF](./dielines/yili-10ml-nasal-spray-49.5x28x132mm-box-and-insert.pdf) · [1:1 SVG](./dielines/yili-10ml-nasal-spray-49.5x28x132mm-box-and-insert.svg) · [Preview](./previews/nasal-spray-10ml-factory-dieline-preview.webp) |

### Visual Previews

| 3 mL Single Vial (`41 × 21 × 66 mm`) | 10 mL Single Vial (`45 × 27 × 75 mm`) | 3 mL Dual Vial (`58 × 20 × 58 mm`) |
|---|---|---|
| ![3 mL Single Vial Box Dieline](./previews/vial-3ml-single-dieline-preview.webp) | ![10 mL Single Vial Box Dieline](./previews/vial-10ml-single-dieline-preview.webp) | ![3 mL Dual Vial Box Dieline](./previews/vial-3ml-dual-dieline-preview.webp) |

| 10 mL Stock Nasal Spray Ref (`45 × 25 × 120 mm`) | 10 mL Tall Nasal Spray 1:1 CAD (`49.5 × 28 × 132 mm`) |
|---|---|
| ![10 mL Stock Nasal Spray Dieline](./previews/nasal-spray-10ml-stock-ref-dieline-preview.webp) | ![10 mL Tall Nasal Spray 1:1 Factory CAD Dieline](./previews/nasal-spray-10ml-factory-dieline-preview.webp) |

---

## 3. Prepress Artwork Checklist

1. **Line Conventions**: Outer solid strokes mark die-cut edges; inner lines mark fold/crease scores. Keep the dieline on a locked non-printing top layer.
2. **Bleed & Safe Zone**: Extend background artwork **2–3 mm** outside all cut lines; keep logos, compound names, and SKU codes at least **2 mm** inside crease lines.
3. **CMYK + Outlined Vector Type**: Convert RGB mockups to CMYK and convert small `5–6 pt` text to vector outlines before export.
4. **Viewing Gap on 3 mL Vials**: Leave a `5–10 mm` open vertical strip when wrapping 3 mL vials (`40 × 20 mm` on a `~50 mm` circumference) so lyophilized cakes remain inspectable.

---

## 4. Programmatic JSON Usage

```js
import specs from "./specs/peptide-container-label-specs.json" with { type: "json" };

for (const item of specs.containers) {
  console.log(`${item.id}: label ${item.labelWidthMm}x${item.labelHeightMm} mm (+${item.bleedMm} mm bleed)`);
}
```

Need a **1:1 custom dieline (AI / PDF)** for two-piece rigid lid-and-base boxes, sliding drawer EVA kits, corrugated mailers, injection pen kits, or non-standard bottle heights? Submit your container dimensions here: https://yilipeptide.com/request-a-quote/?service=custom-dieline

---

## License & Attribution

Published by [Yili Peptide](https://yilipeptide.com/) under [CC BY 4.0](./LICENSE). Free to use, adapt, and share for commercial or non-commercial packaging design projects with attribution to https://yilipeptide.com/resources/peptide-vial-label-size-chart/.
