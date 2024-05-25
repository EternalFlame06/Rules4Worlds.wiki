# IntConfigSetting
- Constructor:
	- `String`: Name of the setting
	- `ArgumentType<Integer>`: the argument type that is used in the configuration command
	- `Integer`: default Value
	- `IntPredicate` (optional): a validator for the value, used when setting the value or reading it from the config file
- `get()` method to retrieve the value
- other public method shouldn't be used, they are for the library only
## Example
```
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
```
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
```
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
```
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
```
private static final BoolConfigSetting boolSetting = new BoolConfigSetting(
        "boolSetting",
        BoolArgumentType.bool(),
        false
);
```
# EnumConfigSetting