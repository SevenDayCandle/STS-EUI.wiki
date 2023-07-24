# STSConfigItem

The STSConfigItem class is a wrapper around SpireConfig that caches values read from and written to its config, which ensures that the value of the config as seen in-game is consistent with the saved value.

The constructor of a STSConfigItem takes two parameters:
- key (String): The string key that will be assigned to this parameter in your mod's spire config file
- defaultValue (T): The value that will be returned from this item if the specified key does not exist in your config file

Name | Parameters | Description
--- | --- | ---
addConfig | `config` (SpireConfig) | Attach a SpireConfig file to this item, updating the value returned by get in the process. This SpireConfig should be a config corresponding to your mod, and it should ideally be called in your mod's initializer method
addListener | `listener` (STSConfigListener<T>) | Add a listener to this item. See below for more details
get | --- | Returns the value read from this item, or defaultValue if no such value existed
set | `value` (T) | Updates the value stored in this item, and writes that value to the config


## Adding Listeners

STSConfigListeners can be attached to STSConfigItems to trigger events whenever the value in that item is updated (i.e. when set() is called). This can be used to refresh game elements that had initialized themselves based on a prior configuration setting and that need to be updated to reflect the new setting. A STSConfigListener must implement the following method

Name | Parameters | Description
--- | --- | ---
onChange | `newValue` (T) | Perform an action based on the `newValue` parameter passed in
onInitialize | `newValue` (T) | Called when the listener is first attached to the config item. Defaults to calling onChange.

