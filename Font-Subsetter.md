# Font Subsetter Guide & Limitations

The **Font Subsetter** in Character Map UWP is a lightweight, MVP (Minimum Viable Product) tool designed primarily for subsetting, merging, and customizing basic icon fonts (such as *Segoe MDL2 Assets*, *Segoe Fluent Icons*, or *Google Material Icons*). 

It allows developers to create optimized, lightweight font packages containing only the specific glyphs needed for their applications, or merge custom SVG icons into a single font file.

Although it _can_ technically work with most monochromatic font files it is not currently a fully-tested font subsetter, and only tested to work properly with Microsoft icon fonts.

> [!TIP]
> See a full walkthrough for [creating an icon font here](https://github.com/character-map-uwp/Character-Map-UWP/wiki/Guide:-Creating-an-Icon-Font-for-UWP-WinUI3-from-SVG's)

---

## How to Use the Subsetter

1. **Open the Subsetter**: Navigate to the **Subsetter** tab or view in the application.
2. **Add Source Fonts**: Import the fonts containing the glyphs you want to merge or subset.
   * The first font in the list of source files acts as the **Base Font**. 
   * The output `.ttf` file will inherit its metrics (em-size, ascender, descender, line spacing, etc.) from this base font. 
> [!TIP] 
   > You can hold and drag to re-arrange fonts.

> [!TIP]
   > For Windows UI development, have a Segoe MDL2 or Fluent Icons font listed first to maintain metric alignment.

4. **Choose Glyphs**: Check the checkboxes next to the specific characters/glyphs you want to include in the output subset.
5. **Import Custom SVGs (Optional)**:
   * The `Add SVG` button allows you to include custom SVG files in the font. See below for restrictions.
6. In the sidebar, enter your `Desired Name` (Font Family Name) and `Version String` for the output font.
7. Click `Preview` to see a summary of the font to be generated
   * You can remove glyphs from the output font here by tapping on a glyph and selecting `Remove`
8. **Generate Font**: Click **Save** to export the new TrueType (`.ttf`) file. 
   * You can open the font directly in Character Map UWP click clicking `Open Font` in the export notification

---

## Important Quirks and Limitations

In it's current early state, the Subsetter has several technical constraints.

### SVG Import Requirements
SVG glyph import support bacic, single fill, outline only shapes. Imported SVG's should be monochromatic, single-path / compound path files.

* **Simplified Path Parsing**: The SVG parser extracts outline data directly using simple XML tag parsing. It looks for `<path d="..." />` elements and processes their path syntax directly.
* **Ignored Attributes**: Complex SVG tags, visual styling (colors, fills, strokes), gradients, embedded bitmap images, and layout groups (`<g>`) are ignored.
* Ensure your SVGs are flattened to single or multiple standard paths with coordinates defined relative to the viewbox. Elements marked with `display:none` or `fill:none` are filtered out.

### Unsupported Font Features
To guarantee a clean output structure, the Subsetter discards several advanced OpenType/TrueType tables:
* **Hinting Tables**: Tables like `cvt`, `fpgm`, and `prep` are stripped.
* **Layout and Kerning**: OpenType layout tables like `GPOS` (Glyph Positioning), `GSUB` (Glyph Substitution), and `kern` (kerning values) are discarded. Consequently, the output font will not support ligatures, contextual alternates, or complex script shaping.
* **Glyph Names**: Internal glyph names are discarded to keep the file format simple.
* **Color Fonts**: Layered color glyphs (like Segoe UI Emoji) are not supported.
* **Bitmap Fonts**: Embedded PNG/Bitmap glyphs are stripped.
* **Variable Fonts**: Variable font axes (weight, slant, width interpolation) are not supported; the output font is always generated as a static, single-variant font face.#
* **Composite Glyphs**: Standard fonts often reuse sub-shapes (e.g. combining an accent mark and a base letter to form a composite glyph). The Subsetter **flattens** all composite glyphs into simple, independent outline paths. This can result in minor file size increases compared to the raw glyph size.

### Lack of UI Error Notifications
* If the Subsetter runs into formatting errors such as a corrupted font file, unsupported vector parameters, or unparseable SVG coordinates, it will currently silently skip the problematic glyph or file rather than showing any form of error.  


