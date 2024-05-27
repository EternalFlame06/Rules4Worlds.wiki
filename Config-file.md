# Adding a Config file
Adding a config file is very easy. You just need to add a new parameter to your mod manager.
## Example
For this we are modifying the example from the our first config.
The config file will be created in the config directory of your game. You may already know the folder from other mods.

``` Java
public class ExampleMod implements ModInitializer {  
    public static final String MOD_ID = "example_mod";  
  
    @Override  
    public void onInitialize() {  
       new ConfigManager(MOD_ID, new JsonConfigFactory(MOD_ID + "_config"))
	       .add(intSetting)
	       .initialize();  
    }
    
    [...]
}
```

- Here we are using a `JsonConfigFactory` to pass in the type of `ConfigFileManger` we want to use
- The constructor of the factory takes a `String` as the name of the config file, with the extension provided by the specific factory (in this case, JSON).
- Currently, only the `JsonConfigFactory` is available for this purpose.

- In addition to the constructors we’ve already discussed, there are two more constructors for the `ConfigManager`.
- These new constructors include an additional parameter: the `ConfigFactory`.

# 
> [!WARNING]
> You are entering the advanced section. Continue at your own risk ;)


# Custom Factories and Managers
- You simply need to create two new class for each purpose
- One of them must implement the `ConfigFactory` interface and the other the `ConfigFileManager` interface

## ConfigFactory
- There is only one method you need to implement which is the `create` method

``` Java
ConfigFileManager create(Function<Map<String, Object>, Boolean> configValidator) {
	[...]
}
```

- This method is used to create a `ConfigFileManager` from the `ConfigFactory` passed to the `ConfigManager`
- The parameter is used to validate a config map and change it if necessary
	- Most config file readers return the file as a map of keys and values
	- This is then passed into the `configValidator` function, which iterates through the categories and settings
	- it checks if the value type fits the setting, if the value is inside the bounds of the setting and 
	  if the values exist in the category in the right order 
	- It returns true if anything needed to change
- The `create` method calls the constructor of the `ConfigFileManager` with the `configValidator` and the `configFileName` as the parameters

### Example
``` Java
public class JsonConfigFactory implements ConfigFactory {
	private final String configFileName;
	
    public JsonConfigFactory(String configFileName) {  
        this.configFileName = configFileName;  
    }  
  
    @Override  
    public ConfigFileManager create(Function<Map<String, Object>, Boolean> configValidator) {  
        return new JsonConfigFileManager(configFileName, configValidator);  
    }  
}
```

## ConfigFileManager
This interface also includes only one method

``` Java
Map<String, Object> getConfig() {
	[...]
}
```

- A `ConfigFileManager` class creates, reads and changes the config file
- In the `getConfig` method it should create the file if it doesn't exist or read it if it does
- After it read the file it needs to validate the map using the `configValidator` and save the changes to the config file if any have been made
- This corrected map is then returned
### Example
- This is the source code for my `JsonConfigFileManager`
- **Notes:**
	- Here I am using the GSON library made by Google
	- You may also notice that I am using `LinkedHashMaps` instead of the default `HashMap`, this is because `LinkedHashMaps` support ordered elements

``` Java
public class JsonConfigFileManager implements ConfigFileManager {  
    private final String configFileName;  
    private final Function<Map<String, Object>, Boolean> configValidator;  
  
    private static final Gson GSON = new GsonBuilder()  
            .setPrettyPrinting().create();  
    private static final TypeToken<Map<String, Map<String, Object>>> TYPE_TOKEN = new TypeToken<>() {};  
  
    public JsonConfigFileManager(String configFileName, Function<Map<String, Object>, Boolean> configValidator) {  
        this.configFileName = configFileName;  
        this.configValidator = configValidator != null ? configValidator : (map) -> false;  
    }  
  
    @Override  
    public Map<String, Object> getConfig() {  
        try {  
            return _getConfig();  
        } catch (IOException e) {  
            return new LinkedHashMap<>();  
        }  
    }  
  
    private Map<String, Object> _getConfig() throws IOException {  
        Path configPath = FabricLoader.getInstance().getConfigDir().resolve(configFileName + ".json");  
        boolean fileExists = Files.exists(configPath);  
  
        Map<String, Object> config = null;  
  
        if (fileExists) {  
            try (FileReader reader = new FileReader(configPath.toFile())) {  
                config = GSON.fromJson(reader, TYPE_TOKEN.getType());  
            }  
        }  
  
        if (config == null) config = new LinkedHashMap<>();  
  
        boolean changed = configValidator.apply(config);  
  
        if (!fileExists || changed) {  
            try (FileWriter writer = new FileWriter(configPath.toFile())) {  
                GSON.toJson(config, writer);  
            }  
        }  
        return config;  
    }  
}
```

# 
Continue with [[Custom Settings]]