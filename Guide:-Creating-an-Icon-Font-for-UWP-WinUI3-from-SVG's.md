This guide will show you how to create a custom icon font for use in UWP/WinUI3 applications that is metrically compatible with Segoe MDL2 Assets.

## Prerequisites
- Character Map UWP
- Affinity by Canva (Free) (or similar free SVG editor)
- Some monochromatic SVG vector icons that you want to use in your app.

## Steps

### 1. Open the Subsetter
1. Go to Settings > Advanced > "Enable Segoe Icons Subsetter".
2. Close Settings and open the main menu in the top left, and select `Segoe Icons Subsetter` under "Do More"


<img alt="e1" src="https://github.com/user-attachments/assets/a1490aba-256e-449e-a3d3-106fbc5de1fb" />
<ol type="A">
<li>Open Existing Font button, to edit an existing font you've created</li>
<li>Active font selector. This will also your choose base metric font if you are creating a font purely with SVG glyphs</li>
<li>Button to add individual SVG characters</li>
<li>Export name of the font. This will also be the Font Family name used to XAML after the file path to declare the FontFamily resource
(i.e. `<FontFamily x:Key="IconFont">myfontfile.ttf#My Font Name</FontFamily>`</li>
</ol>

> [!IMPORTANT]
> **Selecting a Base Font**  
> The Subsetter tool does NOT create a new font file from scratch. It creates a copy of an existing font, borrowing it's calculated metrics, and inserts glyphs into it.  
>The donor font is the first font with glyphs selected from it; or if the font is entirely composed of SVG glyphs, it will be the current selected font at **B**  
> For creating UWP/WinUI3 icon fonts, Segoe Fluent Icons or Segoe MDL2 icons are ideal donor fonts, and will probably be selected by default.


### 3. Prepare your SVG files
1. Complex SVG's should be combined and flattened into a single paths with no clipping masks.
   - In Affinity this can be achieved achieved through various means. One example is selecting all layers, right clicking on the canvas and selecting `Geometry` -> `Merge Curves`
2. Remove any colours, bitmap fills, effects, clipping masks.
3. Clip to the bounds of the SVG
   - If you don't do this, the exported font characters will appear smaller than the default Windows icons
4. Export your SVG. For Affinity the recommended SVG settings are:
   - `Rasterise`: **Nothing**
   - `Export text as curves`: **Enabled**
   - `Relative Coordinates`: **Disabled**
   - `Use Hex Colors`: **Enabled**
   - `Flatten transforms`: **Enabled**
   - `Set Viewbox`: **Enabled**

> [!IMPORTANT]
> Make sure you clip your SVG canvas to the shape bounds if your intention is to match the sizing of standard MDL2/Fluent icons.  
> SVG's will be imported including any whitespace around them - so if you don't want the whitespace, get rid of it now.
   

### 4. Import your SVGs
1. Use the `Add SVG` button and select your SVG
2. Inspect the preview. Character Map UWP will attempt to convert your SVG into a path usuable inside a font, which may result in glyph looking different that the SVG preview.
<img alt="SVG Import Preview Screen" src="https://github.com/user-attachments/assets/30101752-f4e5-4433-bbd5-1a25455516a8" />  

3. If you're happy, press `Add`, otherwise go back to step 3.  
4. Your list of imported glyphs will show in the list at **A**.  
Don't worry, if you need to remove a glyph you can do it in the next step.
<img alt="Screen with added glyphs" src="https://github.com/user-attachments/assets/b73f1855-9a3c-49c9-a76f-0b6b98e8673e" />


### 5. Preview
Once you've added all your characters, press `Preview` to see your chosen selection.
<img alt="Preview Screen" src="https://github.com/user-attachments/assets/11c7f285-033f-4cfc-be6c-7695922dc6a1" />
<ol type="A">
<li>Your list of chosen characters, both SVG and from other fonts</li>
<li>Hidden TextBox for naming glyphs on each item</li>
<li>Code generation button. Only available when glyphs have been named</li>
</ol>

Character Map UWP can generate code classes to use in your application, but to do this, you must first name your glyphs.

1. Click in the bottom area **B** of the glyph you want to name. This will focus a hidden textbox. Enter your name here, and continue for all glyphs.
2. Naming any glyph will enable the `Code` **C** button. Click this to generate code.
3. In this Window you can choose from various code formats. `C# UWP Markup Extension` is recommended for UWP/WinUI 3 apps.
4. Copy or save the code to use later.

### 6. Generate Code
<img alt="Generate Code Popup" src="https://github.com/user-attachments/assets/58a914c0-b09e-4311-b299-9e177cfe19df" />
<ol type="A">
<li><i>Named glyphs are required</i></li>
<li>Copy to clipboard, or Save to a code file</li>
</ol>  

> [!TIP]
> You can generate the code at any time after exporting a font by reopening the subsetter, opening exported font file, selecting ALL the glyphs, and then clicking `Preview` -> `Code`

### 7. Export
1. Click `Save` to export your font file.
2. After export, click `Open Font File` to preview the ACTUAL exported font file if you desire.

> [!NOTE]
> Upon exporting, three additional Unicode characters will be added to the font to ensure correct usability: `NULL`, `CARRIAGE RETURN`, and `SPACE` . These will show as blank glyphs. This is expected behaviour.


<img alt="Exported notification" src="https://github.com/user-attachments/assets/8169686d-3438-4fa6-9387-9ce66509ba47" />
<img alt="Previewing an exported font" src="https://github.com/user-attachments/assets/976bd125-0a98-4c48-8483-06fd88614728" />


### 8. Editing your font
To edit your exported font, open a new Subsetter window and select the "Load Font" button and open your exported font. 
Here you can continue to add or remove glyphs.

> [!IMPORTANT]
> Make sure to press `SELECT ALL` on the toolbar to reselect your glyphs. No glyphs are selected by default when reopening a font.
