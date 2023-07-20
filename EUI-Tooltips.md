# Introduction

EUITooltip is an alternative to the base game's PowerTip class for rendering tooltips. It offers a number of benefits over the original tip class:
- Rendering is more efficient due to tooltip height being pre-calculated and cached, and due to usage of EUISmartText
- EUISmartText offers additional text formatting functionality

# Types of EUITooltip

There are a number of flavors of EUITooltip for more specialized needs

- **EUIHeaderlessTooltip**: Tooltip that has no title
- **EUIKeywordTooltip**: Tooltip that represents a basegame keyword. These can have icons next to their names, as well as headers from the mods that they originate from.
- **EUIPaginatedTooltip**: Tooltip with multiple pages of descriptions, which can be cycled through by pressing Ctrl (this key can be configured).
- **EUITourTooltip**: Tooltip used in interactive tutorials

# Rendering Tooltips

# EUIKeywordTooltip

An EUIKeywordTooltip is generated for every keyword that gets registered through BaseMod. Every EUIKeywordTooltip is given an ID that matches the identifier that would be used in a card description to reference that keyword. For example, if your mod was called mymod and it introduced a keyword called Help Me, the ID of the generated EUIKeywordTooltip would be `mymod:Help_Me`. Base game keywords do not have prefixes (e.g. the ID for Vulnerable would simply be `Vulnerable`).

To find a particular EUIKeywordTooltip, you can use one of two methods:

Name | Parameters | Description
--- | --- | ---
EUIKeywordTooltip.findByID | `id` (String) | Returns the EUIKeywordTooltip with the given id
EUIKeywordTooltip.findByName | `name` (String) | Returns the EUIKeywordTooltip matching the given name. These names are pulled from the `NAMES` property of the keyword that was used to create this tooltip, and should be in lowercase.

# Notes

EUITooltips do NOT extend PowerTip. This means that you cannot store EUITooltips in existing lists that check for PowerTip or use them with base game tip rendering methods.