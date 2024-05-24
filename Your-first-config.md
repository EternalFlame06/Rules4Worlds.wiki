# Using the ConfigManager class

## Code Example
First we will create our first ConfigManager instance in a main entrypoint of the mod:
```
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
- Including this in your own mod does not add any configuration options on its own, but it serves as the foundation for your entire config. \
- Always ensure that you initialize the `ConfigManager`. Not initializing the  `ConfigManager` could be the reason why your configuration is not working properly.

- **Important:** Only call the initialize() method during the initialization of the mod \

# Adding a setting
## Code Example
```
public class ExampleMod implements ModInitializer {  
    public static final String MOD_ID = "example_mod";  
    public static final Logger LOGGER = LoggerFactory.getLogger(MOD_ID);  
  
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

- Below the onInitialize() method we are creating a static IntConfigSetting
- The constructor takes in multiple parameters:
	1. The name of the setting
	2. The argument type to use for the command (any Argument type where the generic type is an Integer))
	3. The default value
	4. Optional: Predicate as a validator (used when loading the value from a config file, should match the min and max of the argument type)
- These parameters are the same for all built-in setting types , except for the boolean setting (misses the validator) \
  and the enum setting type (only has the name and default value)
- After you created the Setting, you need to add it to the ConfigManager
- You can simply use method chaining like I did in the example

Now simply start your mod and try it. 
You can access the config using the command you specified: 
- /base_command settingName to get the value
- /base_command settingName {value} to set the value
  
Please ensure that you have operator permissions to set the value

Continue with [[Categories]]