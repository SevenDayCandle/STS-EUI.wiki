Compendium Filters provides a customized module for writing smart text, located in EUISmartText. This library can be used to render colored text, icons, and dynamically formatted text in a variety of places, such as power descriptions and FTUEs.

# Using EUISmartText

To write text with EUISmartText, call the following command:
```
EUISmartText.Write(sb, BitmapFont font, String text, float x, float y, float lineWidth, float lineSpacing, Color baseColor, boolean applyFontScaling)
```

Parameters:
- `sb` (SpriteBatch): Spritebatch used to render the text
- `font` (BitMapFont): Font used to render the text
- `text` (String): Text you are rendering
- `x` (float): X-coordinate at which to start rendering
- `y` (float): Y-coordinate at which to start rendering
- `lineWidth` (float, optional): The text cannot be wider than the specified number of pixels (overflowing text will be placed on the next line). If omitted, there is no horizontal limit
- `lineSpacing` (float, optional): Spacing in pixels between text lines. If omitted, this is set to the current height of the font being used
- `baseColor` (Color, optional): LibGDX color that defines the color of the text. If omitted, this is set to WHITE
- `applyFontScaling` (boolean, optional): If true, icons rendered with this function will use the same scale as the font. Defaults to false

# Special Semantics

When composing descriptions to be rendered with EUISmartText, you can use the following notation to modify the visual output:

- `#XY`       Change the text color of the word Y to the color X. This is identical to the basegame color rendering, but the following additional colors - `are supported:    #o (Orange), #i (Indigo), #k (Pink), #l (Lime)
- `{#X:Y}`    Change the text color of the entire text block Y to the color X. Unlike the previous notation, this formatting supports any number of words, as long as they are contained in the brackets. Additionally, if X is longer than one character, the color will be read as an RGBA color. If #X is omitted, the block will be colored Gold.
- `[X]`       Render the icon for the EUITooltip with ID X (See Setting up Tooltips for Icon Rendering for more details)
- `$X$`       Render the dynamic text block X (See Dynamic Text Blocks for more details)
- `|`         Render a newline
- `^`         Render a tab


# Setting up Tooltips for Icon Rendering

To render a EUITooltip with Smart Text, it must have been registered with an ID and it must have an icon associated with it. Register a Tooltip with the following command:

`EUITooltip.RegisterID(id,tooltip)`

Parameters:
- `id` (String): The tooltip ID. Ensure it is unique or it will override whatever tooltip was registered beforehand
- `tooltip` (EUITooltip): The Tooltip object to register

Below is an example on how to do this:

```
EUITooltip myTooltip = new EUITooltip("Yay", "Something");
myTooltip.SetIcon(StSLib.BADGE_RETAIN); // You can use any Texture
EUITooltip.RegisterID("Yay",myTooltip);
``` 


# Dynamic Text Blocks

This feature is largely based off of the Dynamic Text Blocks feature for cards included with Basemod (https://github.com/daviscook477/BaseMod/wiki/Dynamic-Text-Blocks), but it has been modified to be compatible with non-card text. It is recommended to read the original guide linked above to get the gist of the terminology and concept before continuing. There are important syntax differences to note:

- Blocks start and end with $
- Checks start and end with @
- The variable section accepts any arbitrary integer, which should be passed in via formatting (i.e. JavaUtils.Format)

The basic syntax of an EUI Dynamic Text Block looks like this:

```
$Variable@Check1@Check2$
```

### Variable

This value may be any arbitrary integer. The parsed number will be used to determine which of the checks will be passed.

### Check

A check specifies a condition to be run on the variable. If passed, its associated text will be rendered. Checks are defined with this syntax, where C is a character denoting which condition to use and n is an integer fed into the condition:
```
@Cn:My Text here@
```
Conditions must always be terminated with ':'. Any text following it which precedes the final '@' will only be rendered if the condition is satisfied.

The following conditions are available:
- `>n`   If variable is greater than n
- `<n`   If variable is less than n
- `?n`   If variable is equal to n
- `%n`   If variable is divisible by n
- `&n`   If variable is ends with n
- `!n`   If variable is not equal to n


You may also chain together multiple conditions. In this case, all conditions must be for the text block to be rendered. The following example will pass if the variable is greater than 2 but less than 5:

```
@>2<5:My text@
```

You may also leave the condition empty to treat it as the default case.

```
@:I pop up if nothing else passes@
```

Note that conditions are evaluated from left to right, so the leftmost condition that passes will render and terminate the parsing of the smart block. This means that your default condition should always come last in the dynamic text block.

```
$5@:A@>2:B@<2:C$ // The default condition comes first so this will always print out A regardless of what number 5 is replaced with
$5@>2:B@<2:C@:A$ // Now A will only show up if the variable is equal to 2
```






