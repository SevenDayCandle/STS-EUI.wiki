The extendedui.debug package contains DEUIBase objects, which are Object representations of various ImGUI components included with ModTheSpire. These representations cache values obtained from ImGUI calls that they make, providing a clean and containerized method for managing ImGUI updates and renders.

Note that ImGUI must be enabled to make use of these components.

# Components

All DEUIBase objects take in an ID (String) parameter, which is used to identify that object in ImGUI. Most DEUIBase objects accept a callback in their rendering method that activates if its ImGUI component is interacted with

### DEUIButton

DEUIButton is a wrapped around ImGUI.button

Name | Parameters | Description
--- | --- | ---
render | `onClick` (ActionT0) | Triggers the callback specified by `onClick` if the button is clicked

Name | Description | Rendering Callback
--- | --- | ---
DEUIButton | Wrapper around ImGui.button | ActionT0
DEUICombo | Wrapper around ImGui.beginCombo | ActionT0
