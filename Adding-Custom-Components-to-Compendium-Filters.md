To add a custom component to be rendered for your character on the Card Filters menu, call the following command:

`EUI.SetCustomCardFilter(AbstractCard.CardColor color, CustomCardFilterModule module)`

Example:

```
AbstractCard.CardColor color; // Your character's card color
CustomCardFilterModule module; // A custom module that can filter cards
EUI.SetCustomCardFilter(color, module);
```
