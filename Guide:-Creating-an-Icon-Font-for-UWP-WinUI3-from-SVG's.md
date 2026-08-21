This guide will show you how to create a custom icon font for use in UWP/WinUI3 applications that is metrically compatible with Segoe MDL2 Assets.

## Prerequisites
- Character Map UWP
- Affinity by Canva (Free) (or similar free SVG editor)
- Some monochromatic SVG vector icons that you want to use in your app.

## Steps

### 1. Open the Subsetter
1. Go to Settings > Advanced > "Enable Segoe Icons Subsetter".
2. Close Settings and open the main menu in the top left, and select `Segoe Icons Subsetter` under "Do More"


### 2. Selecting a Base Font
It is important to note that the Subsetter tool does NOT create a new font file from scratch. It creates a copy of an existing font, borrowing it's calculated metrics, and inserts glyphs into it.

The donor font is the first font will glyphs selected from it; or if the font is entirely composed of SVG glyphs, it will be the current selected font.

For creating UWP/WinUI3 icon fonts, Segoe Fluent Icons or Segoe MDL2 icons are ideal donor fonts, and will probably be selected by default.


### 3. Prepare your SVG files
1. Complex SVG's should be combined and flattened into a single paths with no clipping masks.
   - In Affinity this can be achieved achieved through various means. One example is selecting all layers, right clicking on the canvas and selecting `Geometry` -> `Merge Curves`
2. Remove any colours, bitmap fills, effects, clipping masks.
3. Export your SVG. For Affinity the recommended SVG settings are:
   - `Rasterise`: **Nothing**
   - `Export text as curves`: **Enabled**
   - `Relative Coordinates`: **Disabled**
   - `Use Hex Colors`: **Enabled**
   - `Flatten transforms`: **Enabled**
   - `Set Viewbox`: **Enabled**
   

### 4. Import your SVGs
1. Use the `Add SVG` button and select your SVG
2. Inspect the preview. Character Map UWP will attempt to convert your SVG into a path usuable inside a font, which may result in glyph looking different that the SVG preview.
3. If you're happy, press `Add`, otherwise go back to step 3.

### 5. Preview & Generate Code
Once you've added all your glyphs, press `Preview` to see all the glyphs you've added.

Character Map UWP can generate code classes to use in your application, but to do this, we must first name your glyphs.

1. Click in the bottom area of the glyph you want to name. This will focus a hidden textbox. Enter your name here, and continue for all glyphs.
2. Naming any glyph will enable the `Code` button. Click this to generate code.
3. In this Window you can choose from various code formats. `C# UWP Markup Extension` is recommended for UWP/WinUI 3 apps.
4. Copy or save the code to use later.

### 6. Export
1. Click `Save` to export your font file.
2. After export, click `Open Font File` to preview the ACTUAL exported font file if you desire.

> **Note**
>  Upon exporting, three additional Unicode characters will be added to the font to ensure correct usability: `NULL`, `CARRIAGE RETURN`, and `SPACE` . These will show as blank glyphs. This is expected behaviour.

### 7. Editing your font
To edit your exported font, open a new Subsetter window and select the "Load Font" button and open your exported font. 
Here you can continue to add or remove glyphs.
