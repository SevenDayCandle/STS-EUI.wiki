# Introduction

EUITooltip is an alternative to the base game's PowerTip class for rendering tooltips. It offers a number of benefits over the original tip class:
- Rendering is more efficient due to tooltip height being pre-calculated and cached, and due to usage of EUISmartText
- EUISmartText offers additional text formatting functionality

# Types of EUITooltip

There are a number of flavors of EUITooltip for more specialized needs

- **EUIHeaderlessTooltip**: Tooltip that has no title
- **EUIKeywordTooltip**: Tooltip that represents a basegame keyword. These can have icons next to their names, as well as headers from the mods that they originate from. Note that EUIKeywordTooltips are generated for every keyword registered through BaseMod.
- **EUIPaginatedTooltip**: Tooltip with multiple pages of descriptions, which can be cycled through by pressing Ctrl (this key can be configured).
- **EUITourTooltip**: Tooltip used in interactive tutorials
