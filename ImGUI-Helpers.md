The extendedui.debug package contains DEUIBase objects, which are Object representations of various ImGUI components included with ModTheSpire. These representations cache values obtained from ImGUI calls that they make, providing a clean and containerized method for managing ImGUI updates and renders.

Note that ImGUI must be enabled to make use of these components.

# Components

All DEUIBase objects take in an ID (String) parameter, which is used to identify that object in ImGUI. Most DEUIBase objects accept a callback in their rendering method that activates if its ImGUI component is interacted with

### DEUIButton

DEUIButton is a wrapper around ImGUI.button

Name | Parameters | Return Value | Description
--- | --- | --- | ---
render | `onClick` (ActionT0) | `void` | Triggers the callback specified by `onClick` if the button is clicked


### DEUICombo

DEUICombo is a wrapper around ImGUI.beginCombo

Name | Parameters | Return Value | Description
--- | --- | --- | ---
DEUICombo (Constructor) | `id` (String), `items` (ArrayList<T>) , `stringFunc` (FuncT1<String, T>) | DEUICombo | Sets up a combo list with the specified items. Labels in the list are determined by `stringFunc`.
get | | `T` | Returns the item selected in this combo
render | `onClick` (ActionT0) | `void` | Triggers the callback specified by `onClick` if the button is clicked

_TODO: Describe more components_
