# Introduction

EUITooltip is an alternative to the base game's PowerTip class for rendering tooltips. It offers a number of benefits over the original tip class:
- Rendering is more efficient due to tooltip height being pre-calculated and cached, and due to usage of EUISmartText
- EUISmartText offers additional text formatting functionality. See https://github.com/SevenDayCandle/STS-EUI/wiki/Smart-Text-Rendering

# Types of EUITooltip

There are a number of flavors of EUITooltip for more specialized needs

- **EUIHeaderlessTooltip**: Tooltip that has no title
- **EUIKeywordTooltip**: Tooltip that represents a basegame keyword. These can have icons next to their names, as well as headers from the mods that they originate from.
- **EUIPaginatedTooltip**: Tooltip with multiple pages of descriptions, which can be cycled through by pressing Ctrl (this key can be configured).
- **EUITourTooltip**: Tooltip used in interactive tutorials

# Rendering Tooltips

To render EUITooltips on the screen, you should call one of the various tooltip queueing methods on EUITooltip in an update or render method. There are a number of variants available depending on your particular use case

Name | Parameters | Description
--- | --- | ---
queueTooltip | `tooltip` (EUITooltip) | Queue the given tip for rendering at your mouse cursor's position
queueTooltip | `tooltip` (EUITooltip), `x` (float), `y` (float) | Queue the given tip for rendering at the given x/y coordinates
queueTooltips | `tooltips` (Collection<? extends EUITooltip>) | Queue the given tip collection for rendering at your mouse cursor's position
queueTooltips | `tooltips` (Collection<? extends EUITooltip>), `x` (float), `y` (float) | Queue the given tip collection for rendering at the given x/y coordinatesposition
queueTooltips | `creature` (AbstractCreature) | Queue tips derived from the target creature's intent and powers at that creature's position
queueTooltips | `card` (AbstractCard) | Queue tips derived from the target card at that card's position
queueTooltips | `blight` (AbstractBlight) | Queue tips derived from the target blight
queueTooltips | `potion` (AbstractPotion) | Queue tips derived from the target potion
queueTooltips | `relic` (AbstractRelic) | Queue tips derived from the target relic

Note that only the first call to queueTooltips in an update/render cycle will get rendered. Tooltip rendering will occur AFTER CardCrawlGame's normal rendering cycle (i.e. it will always appear above other rendered elements unless that rendered element was rendered with EUI's priority or post-priority rendering methods).

# TooltipProvider

TooltipProvider is an interface that lets a AbstractCreature/AbstractCard/AbstractBlight/AbstractPotion/AbstractRelic control what tips are queued in their respective queueTooltips methods. It has the following methods:

Name | Parameters | Return Value | Description
--- | --- | --- | ---
getTips |  | List<? extends EUITooltip> | List of EUITooltips associated with this object. To maximize performance, this list should be cached. **You are required to implement this.**
getTipsForRender |  | List<? extends EUITooltip> | List of EUITooltips that should be rendered with queueTooltips. This defaults to getTips, but this may be customized if you wish to render additional tips in queueTooltips.

## KeywordProvider

KeywordProvider is a variant of TooltipProvider whose tooltips are guaranteed to be EUIKeywordTooltips.

Name | Parameters | Return Value | Description
--- | --- | --- | ---
getTips |  | List<? extends EUIKeywordTooltip> | List of EUIKeywordTooltips associated with this object. To maximize performance, this list should be cached. **You are required to implement this.**
getTipsForRender |  | List<? extends EUIKeywordTooltip> | List of EUIKeywordTooltips that should be rendered with queueTooltips. This defaults to getTips, but this may be customized if you wish to render additional tips in queueTooltips.
getTipsForFilters |  | List<? extends EUIKeywordTooltip> | Used to determine what keywords are present on the object when filtering them with compendium filters. This defaults to getTips, but this may be customized if you wish to add or remove keywords from this object in the filter (e.g. removing the leading name tooltip from relics and potions)

# EUIKeywordTooltip

An EUIKeywordTooltip is generated for every keyword that gets registered through BaseMod. Every EUIKeywordTooltip is given an ID that matches the identifier that would be used in a card description to reference that keyword. For example, if your mod was called mymod and it introduced a keyword called Help Me, the ID of the generated EUIKeywordTooltip would be `mymod:Help_Me`. Base game keywords do not have prefixes (e.g. the ID for Vulnerable would simply be `Vulnerable`).

To find a particular EUIKeywordTooltip, you can use one of two methods:

Name | Parameters | Description
--- | --- | ---
EUIKeywordTooltip.findByID | `id` (String) | Returns the EUIKeywordTooltip with the given id
EUIKeywordTooltip.findByName | `name` (String) | Returns the EUIKeywordTooltip matching the given name. These names are pulled from the `NAMES` property of the keyword that was used to create this tooltip, and should be in lowercase.

# Notes

EUITooltips do NOT extend PowerTip. This means that you cannot store EUITooltips in existing lists that check for PowerTip or use them with base game tip rendering methods.