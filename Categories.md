# Creating a Category

Now we will learn how to create a category.
``` Java
public class ExampleConfig {  
    private final static IntConfigSetting cooldown = new IntConfigSetting(  
            "cooldown",  
            TimeArgumentType.time(0),  
            60 * 20,  
            value -> value >= 0  
    );  
    public static int getCooldown() {  
        return cooldown.get();  
    }  

    private final static IntConfigSetting delay = new IntConfigSetting(  
            "delay",  
            TimeArgumentType.time(0),  
            30,  
            value -> value >= 0  
    );  
    public static int getDelay() {  
        return delay.get();  
    }  
  
    public static ConfigCategory category = new SimpleConfigCategory("example") 
            .add(cooldown)
            .add(delay);  
}
```
- First create a class, it is not necessary but I recommend you create an extra class for each category
- Then you add your desired `ConfigSettings`, here I used a different `IntegerArgumentType` (TimeArgumentType is a fabric built-in ArgumentType) for the setting
- Also I added a getter method for each setting
- At the end we create a `SimpleConfigCategory` with the name of the category in the constructor 
- And add the `ConfigSettings` to the category using the `add()` method (you can use method chaining)
- **Note:** ConfigCategory is an interface and SimpleConfigCategory is the implementation
# Initializing the Category
The last step is to include it in your `ConfigManager`:
```
public class ExampleMod implements ModInitializer {  
    public static final String MOD_ID = "example_mod";  
    public static final Logger LOGGER = LoggerFactory.getLogger(MOD_ID);  
  
    @Override  
    public void onInitialize() {  
       new ConfigManager(MOD_ID)
	       .add(ExampleConfig.category)
	       .initialize();  
    }  
}
```
- You simply add the category from our new class like you would added the `ConfigSetting` before


# 
Continue with [[Setting types]]