# IntConfigSetting
- Constructor:
	- `String`: Name of the setting
	- `ArgumentType<Integer>`: the argument type that is used in the configuration command
	- `Integer`: default Value
	- `IntPredicate` (optional): a validator for the value, used when setting the value or reading it from the config file
- `get()` method to retrieve the value
- other public method shouldn't be used, they are for the library only
## Example
``` Java
private static final IntConfigSetting intSetting = new IntConfigSetting(
        "intSetting",
        IntegerArgumentType.integer(-1),
        -1,
        value -> value >= -1
);
```
# LongConfigSetting
- Constructor:
	- `String`: Name of the setting
	- `ArgumentType<Long>`: the argument type that is used in the configuration command
	- `Long`: default Value
	- `LongPredicate` (optional): a validator for the value, used when setting the value or reading it from the config file
- `get()` method to retrieve the value
- other public method shouldn't be used, they are for the library only
## Example
``` Java
private static final LongConfigSetting longSetting = new LongConfigSetting(
        "longSetting",
        LongArgumentType.longArg(10),
        100,
        value -> value >= 10
);
```

# DoubleConfigSetting
- Constructor:
	- `String`: Name of the setting
	- `ArgumentType<Double>`: the argument type that is used in the configuration command
	- `Double`: default Value
	- `DoublePredicate` (optional): a validator for the value, used when setting the value or reading it from the config file
- `get()` method to retrieve the value
- other public method shouldn't be used, they are for the library only
## Example
``` Java
private static final DoubleConfigSetting doubleSetting = new DoubleConfigSetting(
        "doubleSetting",
        DoubleArgumentType.doubleArg(10, 20),
        15,
        value -> value >= 10 && value <= 20
);
```
# FloatConfigSetting
- Constructor:
	- `String`: Name of the setting
	- `ArgumentType<Float>`: the argument type that is used in the configuration command
	- `Float`: default Value
	- `FloatPredicate` (optional): a validator for the value, used when setting the value or reading it from the config file
- `get()` method to retrieve the value
- other public method shouldn't be used, they are for the library only
## Example
``` Java
private static final FloatConfigSetting floatSetting = new FloatConfigSetting(
        "floatSetting",
        FloatArgumentType.floatArg(0, 100),
        50,
        value -> value >= 0 && value <= 100
);
```
# BoolConfigSetting
- Constructor:
	- `String`: Name of the setting
	- `ArgumentType<Boolean>`: the argument type that is used in the configuration command
	- `Boolean`: default Value
- `get()` method to retrieve the value
- other public method shouldn't be used, they are for the library only
## Example
``` Java
private static final BoolConfigSetting boolSetting = new BoolConfigSetting(
        "boolSetting",
        BoolArgumentType.bool(),
        false
);
```
# EnumConfigSetting
`EnumConfigSettings` are a little more complicated than other built-in `ConfigSettings`

1. Create an `enum` class that implements the `EnumSettingType` with the class as the generic parameter
2. Add the enum values
3. Implement the methods from the `EnumSettingType`
	1. toString method: should return the `String` representation of the enum value
	2. fromString method: should return the `Enum` value from a `String`
	- Both methods should be exact opposites from one another

EnumConfigSetting:
- Constructor:
	- `generic paramter`: the `EnumSettingType` to use for the setting
	- `String`: Name of the setting
	- `EnumSettingType`: default value
- `get()` method to retrieve the value
- other public method shouldn't be used, they are for the library only

## Example
**EnumSettingType:**
``` Java
public enum ExampleSettingType implements EnumSettingType<ExampleSettingType> {
	Value1("value1"),
	Value2("value2"),
	Value3("value3")
	
	private final String optionName;
	
	ExampleSettingType(String optionName) {
		this.optionName = optionName;
	}
	
	@Override
	public String toString() {
		return optionName;
	}
	
	@Override
	public ExampleSettingType fromString(String value) {
		if (value == null) return null;
		
                for (ExampleSettingType exampleSettingType : values()) {
                    if (!value.equals(exampleSettingType .optionName)) continue;

                    return exampleSettingType;
                }
        
                return null;
	}
}
```

**EnumConfigSetting:**
``` Java
private static final EnumConfigSetting<ExampleSettingType> enumSetting = new EnumConfigSetting<>(
        "enumSetting",
        ExampleSettingType.Value2
);
```

# 
Continue with [[Config File]]