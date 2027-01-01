<picture>
  <source media="(prefers-color-scheme: dark)" srcset="press/night.svg">
  <img src="press/day.svg" width="100%" alt="PrintLayout Pro · توزيع التصاميم وترقيم النسخ">
</picture>

<p dir="rtl"><strong>جهّز ورقة كاملة من تصميم واحد، واضبط تسلسل الأرقام وعلامات القص قبل التصدير.</strong></p>

Impose artwork, number each copy and export CMYK sheets as PDF or TIFF.

<p align="center">
  <a href="https://saif97o.github.io/PrintLayout-Pro/?lang=en"><img src="press/action.svg" width="360" alt="جهّز ورقة الطباعة · Lay out a sheet"></a>
</p>

<p align="center"><code>HTML · JavaScript · CMYK</code></p>

[English guide](README.md) · [الدليل العربي](README.ar.md)

## Built for print shops

PrintLayout Pro transforms one artwork into a precise, numbered print run. Define the physical sheet and artwork dimensions in millimetres, control the margins and gaps, preview the layout and deliver four-channel CMYK files — locally in your browser.

<a href="https://saif97o.github.io/PrintLayout-Pro/?lang=en"><img src="assets/preview-en.jpg" alt="Actual English PrintLayout Pro interface, artwork settings, print sheet and export controls" width="100%"></a>

| Production task | Capabilities |
| --- | --- |
| Sheet imposition | Presets or custom sizes, automatic grid, margins, gaps and alignment |
| Serial numbering | Continuous ranges, leading zeroes, prefixes, suffixes and number placement |
| Prepress | Crop marks, image-fit controls, artwork resolution warnings |
| Export | CMYK PDF, TIFF and ZIP of individual TIFF pages; all, current or selected sheets |
| Accessibility | Arabic RTL and English LTR, light/dark themes and optional glass effect |
| Privacy | Files are processed on your device, not uploaded to a server |

## Quick start



1. **Upload artwork** — choose or drag in an image, or click **Try sample** to practise.
2. **Set dimensions** — choose the sheet preset or enter its width and height; enter the finished artwork size, margins and gaps in mm.
3. **Number the copies** — open Numbering, enter the start and end, then select the number position, appearance and order.
4. **Review & export** — check the sheet count, page preview and effective image resolution. Select the DPI and page range, then export PDF or TIFF.

<details open>
<summary><strong>Practical example: number 100 stickers</strong></summary>

| Setting | Value |
| --- | --- |
| Sheet | 185 × 220 mm |
| Finished artwork | 35 × 35 mm |
| Margins | 0 mm |
| Horizontal / vertical gap | 15 mm |
| Serial numbers | 1–100 |

**Result:** 4 columns × 4 rows = 16 stickers per sheet. Seven sheets are required: six full sheets and four stickers on the last one.

</details>

<details>
<summary><strong>Language and display settings</strong></summary>

Select **عربي** or **EN** in the site header. The workspace switches direction and translates instructions, controls and output messages. Your selection is remembered in the same browser. The design and production settings stay in place. Use the theme and glass buttons to adjust the display; the exported print layout is unaffected.

</details>

<details>
<summary><strong>Artwork and offline operation</strong></summary>

Use PNG, JPEG, WebP, BMP, SVG or GIF (static rendering). To run offline, download the repository ZIP or the standalone <a href="https://raw.githubusercontent.com/Saif97o/PrintLayout-Pro/main/index.html">index.html</a> and open it in a modern browser. The included color conversion runs locally. Large jobs may need smaller export ranges or lower DPI.

</details>

## Print specifications

- **Physical sizes:** millimetres; PDF retains the configured sheet dimensions.
- **Color:** four actual CMYK channels with an embedded FOGRA39L Coated ICC profile. The screen preview remains RGB.
- **Resolution:** 150, 200, 300, 400 or 600 DPI, subject to browser memory and page-size limits.
- **PDF:** raster-based pages; not editable vector artwork or certified PDF/X.
- **TIFF:** CMYK raster output with a profile and resolution metadata. Export individual pages in a ZIP or a multi-page TIFF as appropriate.

> **Before printing:** verify physical dimensions, effective source resolution, crop allowance and the ICC profile with your print provider. FOGRA39L Coated may not be appropriate for all substrates or printing systems.

## Ownership

**© 2026 [Saif Salah](https://github.com/Saif97o) — All rights reserved in the original project.**

The public repository is not an open-source license. Users may generate and print their own layouts; other rights are reserved under [LICENSE](LICENSE), subject to applicable law and GitHub platform terms. Third-party materials retain their notices — see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

---

<p align="center"><sub>Designed &amp; Developed by Saif S. Seead &nbsp; · &nbsp; GitHub: @saifiv</sub></p>
