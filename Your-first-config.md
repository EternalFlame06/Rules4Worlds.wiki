# Using the ConfigManager class

## Code Example
First we will create our first ConfigManager instance in a main entrypoint of the mod:
``` Java
public class ExampleMod implements ModInitializer {  
    public static final String MOD_ID = "example_mod";  
    public static final Logger LOGGER = LoggerFactory.getLogger(MOD_ID);  
  
    @Override  
    public void onInitialize() {  
       new ConfigManager(MOD_ID).initialize();  
    }  
}
```

There are multiple constructors available:
1. `(String modID)`:
   - The provided string serves as the base command for the in-game config and \ 
     as the file name where the gamerules of the world are saved.

2. `(String modID, String baseCommand)`:
   - The provided `modID` is used for the file name where the gamerules of the world are saved.
   - `baseCommand` serves as the base command for the in-game config.
3. +2, which will be explained later

And then calling the initialize method.
## Notes
- There is no need to save the instance to a variable.
- Including this in your own mod does not add any configuration options on its own, but it serves as the foundation for your entire config.
- Always ensure that you initialize the `ConfigManager`. Not initializing the  `ConfigManager` could be the reason why your configuration is not working properly.

- **Important:** Only call the initialize() method during the initialization of the mod

# Adding a setting
Below is an example of how to create and use a static `IntConfigSetting` in your code. I’ve broken down the process into steps for better understanding:
``` Java
public class ExampleMod implements ModInitializer {  
    public static final String MOD_ID = "example_mod";  
  
    @Override  
    public void onInitialize() {  
       new ConfigManager(MOD_ID)
	       .add(intSetting)
	       .initialize();  
    }
    
    private final static IntConfigSetting intSetting = new IntConfigSetting(  
        "intSetting",  
        IntegerArgumentType.integer(0, 10),  
        0,  
        value -> value >= 0 && value <= 10 
    );
}
```

1. **Creating the Setting:**
    - In your code, locate the `onInitialize()` method.
    - Below this method, create a static `IntConfigSetting` using the following constructor parameters:
        - **Setting Name**: Choose a descriptive name for your setting (e.g., “MaxPlayersSetting”).
        - **Argument Type**: Specify an argument type that accepts integer values (e.g., any Argument type where the generic type is an `Integer`).
        - **Default Value**: Set the default value for your setting (e.g., 10).
        - **Optional Validator (Predicate)**: If needed, you can add a validator (predicate) to ensure that the loaded value from a config file falls within a specific range (e.g., between 1 and 100).

2. **Common Parameters for Built-in Setting Types:**
    - The parameters mentioned above (name, argument type, default value, and optional validator) apply to all built-in setting types except for:
        - **Boolean Setting**: Boolean settings do not require a validator.
        - **Enum Setting Type**: Enum settings only need the name and default value.

3. **Adding the Setting to ConfigManager:**
    - After creating the setting, add it to the `ConfigManager`. You can use method chaining to make this process concise.

4. **Accessing the Config Value:**
	1. **in-game:**
		- In your mod, start the game and test the configuration.
	    - Use the specified command to access the config value:
	        - To get the value: `/base_command settingName`
	        - To set the value: `/base_command settingName {value}`
	    - Ensure that you have operator permissions to modify the value.
	2. **in-code:**
		- Create a getter method:
		``` Java
			[...]
			public static int getIntSettingValue() {
				return intSetting.get();
			}
		```
		- We’ve added a `getIntSettingValue()` method, which is marked as `static`.
		- Since the setting itself is also `static`, you can access this method without creating an instance of the class.
		- The method returns the current value of the `intSetting`.
		- Make sure to choose a descriptive name for the method so that it’s clear which setting’s value it returns.
		- All built-in setting types provide the `get()` method to retrieve the current value (might not be the case, for more complex setting types)
5. **Additional Notes:**
    - The setting is declared as `final` because it shouldn’t be overwritten.

# 
Continue with [[Categories]]