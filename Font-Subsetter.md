# Font Subsetter Guide & Limitations

The **Font Subsetter** in Character Map UWP is a lightweight, MVP (Minimum Viable Product) tool designed primarily for subsetting, merging, and customizing icon fonts (such as *Segoe MDL2 Assets*, *Segoe Fluent Icons*, or *Google Material Icons*). 

It allows developers to create optimized, lightweight font packages containing only the specific glyphs needed for their applications, or merge custom SVG icons into a single font file.

Although it technically works with most monochromatic font files, it has only be designed with Microsoft Icon fonts in mind, and is not currently a fully-tested font subsetter.

---

## How to Use the Subsetter

1. **Open the Subsetter**: Navigate to the **Subsetter** tab or view in the application.
2. **Add Source Fonts**: Import the fonts containing the glyphs you want to merge or subset.
3. **Select Base Metrics**: 
   * The first font in the list of source files acts as the **Base Font**. 
   * The output `.ttf` file will inherit its metrics (em-size, ascender, descender, line spacing, etc.) from this base font. 
   * *Tip:* For Windows UI development, make sure a Segoe font is listed first to maintain metric alignment.
4. **Choose Glyphs**: Check the checkboxes next to the specific characters/glyphs you want to include in the output subset.
5. **Import Custom SVGs (Optional)**:
   * You can add custom icons by importing SVG files directly into virtual slots.
6. **Configure Output Options**: Enter a **Desired Name** (Font Family Name) and **Version String** for the generated font.
7. **Generate Font**: Click **Save** or **Generate** to export the new TrueType (`.ttf`) file.

---

## Important Quirks and Limitations

While the Subsetter is highly effective for custom icon sets, it has several technical constraints due to its lightweight implementation:

### 1. SVG Import Requirements
SVG glyphs should be monochromatic, single-path / compound path files.

* **Simplified Path Parsing**: The SVG parser extracts outline data directly using simple XML tag parsing. It looks for `<path d="..." />` elements and processes their path syntax directly.
* **Ignored Attributes**: Complex SVG tags, visual styling (colors, fills, strokes), gradients, embedded bitmap images, and layout groups (`<g>`) are ignored.
* **Quirks**: Ensure your SVGs are flattened to single or multiple standard paths with coordinates defined relative to the viewbox. Elements marked with `display:none` or `fill:none` are filtered out.

### Quirks
* **No Composite Glyphs**: Standard fonts often reuse sub-shapes (e.g. combining an accent mark and a base letter to form a composite glyph). The Subsetter **flattens** all composite glyphs into simple, independent outline paths. This can result in minor file size increases compared to the raw glyph size.

### Advanced OpenType Tables Discarded
To guarantee a clean output structure, the Subsetter discards several advanced OpenType/TrueType tables:
* **Hinting Tables**: Tables like `cvt`, `fpgm`, and `prep` are stripped.
* **Layout and Kerning**: OpenType layout tables like `GPOS` (Glyph Positioning), `GSUB` (Glyph Substitution), and `kern` (kerning values) are discarded. Consequently, the output font will not support ligatures, contextual alternates, or complex script shaping.
* **Glyph Names**: Internal glyph names are discarded to keep the file format simple.

### 5. Lack of UI Error Notifications
* If the Subsetter runs into formatting errors—such as a corrupted font file, unsupported vector parameters, or unparseable SVG coordinates—it may silently skip the problematic glyph or file rather than prompting with a detailed error popup. 
* *Recommendation:* Verify the output font in Character Map UWP after generation to ensure all expected glyphs were compiled successfully.

### 6. Unsupported Features
* **Color Fonts**: Layered color glyphs (like Segoe UI Emoji) are not supported.
* **Bitmap Fonts**: Embedded PNG/Bitmap glyphs are stripped.
* **Variable Fonts**: Variable font axes (weight, slant, width interpolation) are not supported; the output font is always generated as a static, single-variant font face.
