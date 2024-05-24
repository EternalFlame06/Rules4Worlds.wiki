# Using the ConfigManager class

1. Add a ConfigManager instance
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
> Including this in your own mod does not add any configuration options on its own, but it serves as the foundation for your entire config. \
> Always ensure that you initialize the `ConfigManager`. Not initializing the  `ConfigManager` could be the reason why your configuration is not working properly.

**Important:** Only call the initialize() method during the initialization of the mod \
**Note:** There is no need to save the instance to a variable.

Continue with [[]]