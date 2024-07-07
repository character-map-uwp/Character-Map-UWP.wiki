Smart collections are automatically updating collections that you define with search filters. The syntax follows the [Font Family Search Syntax](https://github.com/character-map-uwp/Character-Map-UWP/wiki/Font-Family-Search-Commands).
- A smart collection can contain multiple active filters
- Only one value can be active for each filter
- You cannot manually add a font family to a smart collection

To create a new smart collection, go to **Settings -> Collections -> Create New**.

-------------

## Filters


------------

### File Path Filter `filepath:` 
Search for fonts by file path. Performs partial matching on the file path, if the font has one.

#### Example filters
Example Name | Filter Value | Description 
--- | --- | --- 
User Installed Fonts | `\APPDATA\LOCAL\MICROSOFT\WINDOWS\FONTS\`| Find font families containing font files installed to the users local windows account, and not for all windows users.
Global Installed Fonts | `C:\WINDOWS\FONTS\` | Find font families containing font files installed to Windows on the C:\ drive for all users to use.
Adobe CC Fonts | `\ROAMING\ADOBE\CORESYNC\` | Find font families containing font files installed to the local users account by Adobe Creative Cloud. 
Microsoft Store Fonts | `WINDOWSAPPS` | Find font families containing font files installed from the Microsoft Store app


------------
### Foundry Filter `foundry:` 
Search for fonts by Foundry/Manufacturer. Performs partial matching of the fonts foundry/manufacturer metadata field.

#### Examples Filters

Example Name | Filter Value | Description 
--- | --- | --- 
Monotype | `monotype` | Returns font families containing font files that have `monotype` inside their manufacturer metadata field.
Microsoft | `microsoft` | Returns font families containing font files that have `microsoft` inside their manufacturer metadata field.

------------
### Designer Filter `designer:` 
Search for fonts by Designer. Performs partial matching of the fonts designer metadata field.

------------
### Character Filter `char:`
Searches for font families that contain font faces with all of the specified glyphs

Examples:
Filter Value | Description 
--- | --- 
`abc` | Returns font families containing font files that have all the letters `a`, `b` and `c`
`←↗` | Returns font families containing font files that have both the glyphs `←` and `↗`
`嘉` | Returns font families containing font files that contain the ideograph `嘉`