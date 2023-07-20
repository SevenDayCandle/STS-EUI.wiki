# Registering Components

EUI provides a number of hooks to register modules that can customize the card pool, filters, and card library screens.

Name | Parameters | Description
--- | --- |---
EUI.addGlobalCustomBlightFilter| `element` (CustomFilterModule<AbstractBlight>) | Add a blight filter module
EUI.addGlobalCustomBlightLibraryModule| `element` (CustomPoolModule<AbstractBlight>) | Add a blight library module
EUI.addGlobalCustomCardFilter | `element` (CustomCardFilterModule) | Add a card filter module
EUI.addGlobalCustomCardLibraryModule | `element` (CustomCardPoolModule) | Add a card library module
EUI.addGlobalCustomCardPoolModule | `element` (CustomCardPoolModule) | Add a card pool module
EUI.addGlobalCustomPotionFilter| `element` (CustomFilterModule<PotionInfo>) | Add a potion filter module
EUI.addGlobalCustomPotionPoolModule| `element` (CustomPoolModule<PotionInfo>) | Add a potion pool module
EUI.addGlobalCustomRelicFilter| `element` (CustomFilterModule<RelicInfo>) | Add a relic filter module
EUI.addGlobalCustomRelicPoolModule| `element` (CustomPoolModule<RelicInfo>) | Add a relic pool module

There are also hooks to register modules to be shown for only certain characters

Name | Parameters | Description
--- | --- |---
EUI.setCustomCardFilter | `color` (AbstractCard.CardColor), `element` (CustomCardFilterModule) | Add a card filter module to be shown on the filters menu when playing as a character with that card color, or in the library for that card color
EUI.setCustomCardLibraryModule | `color` (AbstractCard.CardColor), `element` (CustomCardPoolModule) | Add a card library module to be shown on the selected card color's compendium page
EUI.setCustomCardPoolModule | `color` (AbstractCard.CardColor), `element` (CustomCardPoolModule) | Add a card pool module to be shown on the filters menu when playing as a character with that card color
EUI.setCustomPotionFilter| `color` (AbstractCard.CardColor), `element` (CustomFilterModule<PotionInfo>) | Add a potion filter module to be shown on the filters menu when playing as a character with that card color
EUI.setCustomPotionPoolModule| `color` (AbstractCard.CardColor), `element` (CustomPoolModule<PotionInfo>) | Add a potion pool module to be shown on the filters menu when playing as a character with that card color
EUI.setCustomRelicFilter| `color` (AbstractCard.CardColor), `element` (CustomFilterModule<RelicInfo>) | Add a relic filter module to be shown on the filters menu when playing as a character with that card color
EUI.setCustomRelicPoolModule| `color` (AbstractCard.CardColor), `element` (CustomPoolModule<RelicInfo>) | Add a relic pool module to be shown on the filters menu when playing as a character with that card color

# CustomFilterModule

CustomFilterModule<T> (and its subclass for AbstractCard, CustomCardFilterModule) allows you to add additional filtering mechanisms to their respective filter menus. Your filter module must implement the methods shown below:

Name | Parameters | Return Value | Description
--- | --- | --- | ---
isEmpty | --- | `boolean` | Returns true when all of the filters defined in this module are inactive
isHovered | --- | `boolean` | Returns true if any of the UI elements in this module are hovered
isItemValid | `c` (T) | `boolean` | Determines whether an item passes the filters defined in your module
initializeSelection | `items` (Collection<? extends T>) | `void` |  Initializes your filters and their available options depending on the possible items on the screen
reset | --- | `void` | Reset all your filters to their default values

Since CustomFilterModule extends IUIElement, you will also need to implement the methods in that interface.

# CustomPoolModule
CustomPoolModule<T> (and its subclass for AbstractCard, CustomCardPoolModule) allows you to add additional UI elements to their respective library and mid-run pool menus. Your module must implement the methods shown below:


Name | Parameters | Return Value | Description
--- | --- | --- | ---
open | `items` (ArrayList<? extends T>), `color` (AbstractCard.CardColor), `payload` (Object) | `void` | Initializes your module with the items currently present on-screen. The `payload` parameter can be set when opening this module manually (e.g. if you are using your module to change the items shown on screen, sending a flag through this parameter can help avoid infinitely-recursing calls to your module)
onClose | --- | `void` | Called when the respective pool screen is closed

Since CustomPoolModule extends IUIElement, you will also need to implement the methods in that interface.

Since this class can be accessed both inside a run (through the pool screen) and out of it (through the library), you should avoid making explicit references to objects in AbstractDungeon or CardCrawlGame.mainMenuScreen without checking to see if you are in a run first via `EUIGameUtils.inGame()`.