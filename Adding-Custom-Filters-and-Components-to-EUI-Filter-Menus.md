# Registering Components

EUI provides a number of hooks to register modules that can customize the card pool, filters, and card library screens.

Name | Parameters | Description
--- | --- |---
EUI.addGlobalCustomCardFilter | `element` (CustomCardFilterModule) | Add a card filter module
EUI.addGlobalCustomCardLibraryModule | `element` (CustomCardPoolModule) | Add a card library module
EUI.addGlobalCustomCardPoolModule | `element` (CustomCardPoolModule) | Add a card pool module
EUI.addGlobalCustomPotionFilter| `element` (CustomPotionFilterModule) | Add a potion filter module
EUI.addGlobalCustomPotionPoolModule| `element` (CustomPotionPoolModule) | Add a potion pool module
EUI.addGlobalCustomRelicFilter| `element` (CustomRelicFilterModule) | Add a relic filter module
EUI.addGlobalCustomRelicPoolModule| `element` (CustomRelicPoolModule) | Add a relic pool module

There are also hooks to register modules to be shown for only certain characters

Name | Parameters | Description
--- | --- |---
EUI.setCustomCardFilter | `color` (AbstractCard.CardColor), `element` (CustomCardFilterModule) | Add a card filter module to be shown on the filters menu when playing as a character with that card color, or in the library for that card color
EUI.setCustomCardLibraryModule | `color` (AbstractCard.CardColor), `element` (CustomCardPoolModule) | Add a card library module to be shown on the selected card color's compendium page
EUI.setCustomCardPoolModule | `color` (AbstractCard.CardColor), `element` (CustomCardPoolModule) | Add a card pool module to be shown on the filters menu when playing as a character with that card color
EUI.setCustomPotionFilter| `color` (AbstractCard.CardColor), `element` (CustomPotionFilterModule) | Add a potion filter module to be shown on the filters menu when playing as a character with that card color
EUI.setCustomPotionPoolModule| `color` (AbstractCard.CardColor), `element` (CustomPotionPoolModule) | Add a potion pool module to be shown on the filters menu when playing as a character with that card color
EUI.setCustomRelicFilter| `color` (AbstractCard.CardColor), `element` (CustomRelicFilterModule) | Add a relic filter module to be shown on the filters menu when playing as a character with that card color
EUI.setCustomRelicPoolModule| `color` (AbstractCard.CardColor), `element` (CustomRelicPoolModule) | Add a relic pool module to be shown on the filters menu when playing as a character with that card color

# CustomFilterModule

Each of the three types of CustomFilterModule (CustomCardFilterModule, CustomPotionFilterModule, CustomRelicFilterModule) allows you to add additional filtering mechanisms to their respective filter menus. Your filter module must implement the methods shown below:

Name | Parameters | Description
--- | --- | ---
isEmpty | --- | Should return true when all of the filters defined in this module are inactive
isHovered | --- | Should return true if any of the UI elements in this module are hovered
isItemValid | `c` (T) | Determines whether an item passes the filters defined in your module
initializeSelection | `items` (Collection<? extends T>) | Initializes your filters and their available options depending on the possible items on the screen
reset | --- | Reset all your filters to their default values

Since CustomFilterModule extends IUIElement, you will also need to implement the methods in that interface.

# CustomPoolModule
Each of the three types of CustomFilterModule (CustomCardPoolModule, CustomPotionPoolModule, CustomRelicPoolModule) allows you to add additional UI elements to their respective library and mid-run pool menus. Your module must implement the methods shown below:


Name | Parameters | Description
--- | --- | ---
open | `items` (ArrayList<? extends T>), `color` (AbstractCard.CardColor), `payload` (Object) | Initializes your module with the items currently present on-screen. The `payload` parameter can be set when opening this module manually (e.g. if you are using your module to change the items shown on screen, sending a flag through this parameter can help avoid infinitely-recursing calls to your module)
onClose | --- | Called when the respective pool screen is closed

Since CustomPoolModule extends IUIElement, you will also need to implement the methods in that interface.

Since this class can be accessed both inside a run (through the pool screen) and out of it (through the library), you should avoid making explicit references to objects in AbstractDungeon or CardCrawlGame.mainMenuScreen without checking to see if you are in a run first via `EUIGameUtils.inGame()`.