# Custom Settings
To demonstrate how you can create your own settings we will create a `BiIntConfigSetting`.
This `Setting` will have two int values instead of one.
This is just an example on how to easily create a custom setting and for the sake of ease I won't try to make this code aesthetically pleasing.

Every `ConfigSetting` needs to implement the `ConfigSetting` interface

1. Create the class
``` Java
public class BiIntConfigSetting implements ConfigSetting {}
```

2. Now we create the attributes to store information
``` Java
public class BiIntConfigSetting implements ConfigSetting {
	private int value1; // The first value of our setting
	private int value2; // The second value of our setting
	
	//These values are saved in case there is something wrong with the config file or if there is none
	private final int defaultValue1; //The default value for our first value
	private final int defaultValue2; //The default value for our second value
	
	private final String name; //The name of the config as it will appear in commands or in the config file

	//We use ArgumentType<Integer> here instead of IntArgumentType here for more flexibility. 
	//It allows us to use other ArgumentTypes like the TimeArgumentType which implements the ArgumentType<Integer> interface
	private final ArgumentType<Integer> argumentType1; //The argument type for the first value used in the command
	private final ArgumentType<Integer> argumentType2; //The argument type for the second value

	//The following attributes are just for internal use
	
	//Used to check if a value is within bounds. Most useful when getting the value from the config file, because the file itself cannot check for out-of-bounds-values 
	private final IntPredicate validator1; //The validator for the first value
	private final IntPredicate validator2; //The validator for the second value
	
	private Runnable markDirty = () -> {}; //A runnable that is run to mark the ServerStateManager as dirty when a value has been changed, so will be saved
	
	//A supplier that returns the default value from the config file, if one is present. This is passed up from the ConfigManager through categories to this setting.
	private Supplier<Map<String, Object>> defaultSupplier = Map::of; 
}
```

3. Adding a constructor
``` Java
public class BiIntConfigSetting implements ConfigSetting {
	[...]
	public BiIntConfigSetting (String name, 
		ArgumentType<Integer> argumentType1, ArgumentType<Integer> argumentType2, 
		int defaultValue1, int defaultValue2
		IntPredicate validator1, IntPredicate validator2) {
		
		//We are simply assigning the values of the parameters to there respective attribute counterparts
		this.name = name;
		
		this.argumentType1 = argumentType1;
		this.argumentType2 = argumentType2;
		
		this.value1 = defaultValue1;
		this.value2 = defaultValue2;
		
		this.defaultValue1 = defaultValue1;
		this.defaultValue2 = defaultValue2;
		
		this.validator1 = validator1;
		this.validator2 = validator2;
	}
}
```

4. Implementing the methods from `ConfigSetting`
- getName: Returns the name of the setting
``` Java
@Override  
public String getName() {  
    return name;  
}
```

- initialize: Initializes the commands
``` Java
//The literalArgumentBuilder represents the first part of the command containing the baseCommand and any categories that came before it
@Override
public void initialize(LiteralArgumentBuilder<ServerCommandSource> command) {
	//The then method adds a literal to a command for example: /baseCommand literalName ...
	//Here we are adding the get, set and default command
    command.then(literal(name)
            .executes(this::get) //The get method will be implemented later 
  
            .then(argument(name + "1", argumentType1)
		            .then(argument(name + "2", argumentType2)
		                    .requires(serverCommandSource -> serverCommandSource.hasPermissionLevel(2))  
		                    .executes(this::set)) //The set method will also be implemented later 
  
            .then(literal("default")  
                    .requires(serverCommandSource -> serverCommandSource.hasPermissionLevel(2))  
                    .executes(this::reset) //Same with the reset method
            )  
    );  
}
```

- putNbt & fromNbt: provide access to nbt data
``` Java 
@Override  
public void toNbt(NbtCompound nbt) {  
    nbt.putIntArray(name, new int[] { value1, value2 }); //We are saving the values of our setting to nbt for the serverStateManager
}
  
@Override  
public void fromNbt(NbtCompound nbt) {  
    int[] values = nbt.getIntArray(name); //Here we are reading an int array from nbt

	if (values.length != 2) { //If the value doesn't exist in the nbt then an empty array is returned
		this.value1 = defaultValue1;
		this.value2 = defaultValue2;
		return;
	}

    this.value1 = validator1.test(values[0]) ? values[0] : defaultValue1;
    this.value2 = validator2.test(values[1]) ? values[1] : defaultValue2;
}
```

- validateOrSetDefault: validates a provided config map or replaces the values if anything is incorrect
``` Java
@Override  
public boolean validateOrSetDefault(Map<String, Object> map) {  
    Object obj = map.get(name); //We get the value in the map for the key (name of the setting)
	boolean incorrect = !(obj instanceof Number[]) //If the value returned is not an int array or one of the values does not fit its validator
		|| !validator1.test(((Number[]) obj)[0].intValue()) 
		|| !validator2.test(((Number[]) obj)[1].intValue());
	if (incorrect) map.put(name, new int[]{ defaultValue1, defaultValue2 }); //If something is incorrect the default values will be used
	return incorrect;
}
```

- fromMap: uses the map to set the value(s)
``` Java
@Override  
public void fromMap(Map<String, Object> map) { //Similar to the validateOrSetDefault method with the difference that we are now saving the value to the setting
    Object obj = map.get(name);
    boolean correct = obj instanceof Number[] && ((Number[]) obj).length == 2;  
    int value1 = correct ? ((Number[]) obj)[0].intValue() : defaultValue1;
    int value2 = correct ? ((Number[]) obj)[1].intValue() : defaultValue2; 
    this.value1 = correct && validator1.test(value1) ? value1 : defaultValue1;
    this.value2 = correct && validator2.test(value2) ? value2 : defaultValue2;
}
```

- setMarkDirtyRunnable: Sets the runnable for this setting to mark the serverStateManager for the current world dirty
``` Java
@Override  
public void setMarkDirtyRunnable(Runnable runnable) {  
    this.markDirty = runnable;  
}
```

- setDefaultSupplier: Sets the default supplier. This allows the setting to access the config file indirectly
``` Java
@Override  
public void setDefaultSupplier(Supplier<Map<String, Object>> supplier) {  
    defaultSupplier = supplier;  
}
```

5. Adding our own methods:
- get: Without a get method, how are we supposed to retrieve the current value of the setting ;)
``` Java
public int get1() {  
    return value1;  
}

public int get2() {  
    return value2;  
}
```
- get, set and reset: methods to increase the readability of our code
``` Java
private int get(CommandContext<ServerCommandSource> context) {  
    context.getSource().sendFeedback(  
            () -> Text.literal("Setting: " + name + " is currently set to: " + value1 + ", " + value2).formatted(WHITE),  
            false); //We are sending a feedback message to the source of the command. The false says that operators won't see if the command was used
  
    return value > 0 ? 15 : 0; //Just a return value that can be used as the redstone output for command blocks
}  
  
private int set(CommandContext<ServerCommandSource> context) {  

	//We get the Argument from the command. The ArgumentType must match the ArgumentType that we use in the Setting
    int value1 = IntegerArgumentType.getInteger(context, name + "1"); //The name must match the name we specifed in the initialize method
	int value2 = IntegerArgumentType.getInteger(context, name + "2");
	
    boolean valueChanged = validator1.test(value) && validator2.test(value);  
  
    if (valueChanged) { //Only if the values are within bounds should they be used as the new values
        this.value1 = value1;
        this.value2 = value2;
        markDirty.run(); //We are using the runnable to tell the ServerStateManager that there is something to save
    }  
  
    context.getSource().sendFeedback(  
            () -> Text.literal("Setting: " + name + " is currently set to: " + value1 + ", " + value2).formatted(WHITE),  
            valueChanged); //If operators can see that someone ran the command depends on whether the values changed or not
  
    return value > 0 ? 15 : 0;  
}  
  
private int reset(CommandContext<ServerCommandSource> context) {  
    fromMap(defaultSupplier.get()); //We are using the defaultSupplier to get the default map from our config file and using it to set the values to their default
    //If there is no config file or if the value in the config file is faulty, it automatically uses the default
    
	markDirty.run();
	
    context.getSource().sendFeedback(  
            () -> Text.literal("Setting: " + name + " is currently set to: " + value1 + ", " + value2).formatted(WHITE),  
            true); 
  
    return 15;  
}
```

You’ve just learned how to create your own custom setting. In the example above, I’ve illustrated the process. 
Keep in mind that there are various ways to implement new settings, but ultimately, it depends on your preferences and the specific goals you have in mind.

If you have further questions, feel free to explore the source code or ask in the discussion channel of this repository. Happy coding!