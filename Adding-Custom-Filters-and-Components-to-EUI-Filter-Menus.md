EUI provides a number of hooks to customize the card pool, filters, and card library screens for specific characters

Name | Parameters | Description
--- | --- |---
EUI.setCustomCardFilter | `color` (AbstractCard.CardColor), `element` (CustomCardFilterModule) | Add a card filter module to be shown on the filters menu when playing as a character with that card color, or in the library for that card color
EUI.setCustomCardLibraryModule | `color` (AbstractCard.CardColor), `element` (CustomCardPoolModule) | Add a card library module to be shown on the filters menu for the selected card color's page
EUI.setCustomCardPoolModule | `color` (AbstractCard.CardColor), `element` (CustomCardPoolModule) | Add a card pool module to be shown on the filters menu when playing as a character with that card color
EUI.setCustomPotionFilter| `color` (AbstractCard.CardColor), `element` (CustomPotionFilterModule) | Add a potion filter module to be shown on the filters menu when playing as a character with that card color
EUI.setCustomPotionPoolModule| `color` (AbstractCard.CardColor), `element` (CustomPotionPoolModule) | Add a potion pool module to be shown on the filters menu when playing as a character with that card color
EUI.setCustomRelicFilter| `color` (AbstractCard.CardColor), `element` (CustomRelicFilterModule) | Add a relic filter module to be shown on the filters menu when playing as a character with that card color
EUI.setCustomRelicPoolModule| `color` (AbstractCard.CardColor), `element` (CustomRelicPoolModule) | Add a relic pool module to be shown on the filters menu when playing as a character with that card color