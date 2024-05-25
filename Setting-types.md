
# IntConfigSetting
- Constructor:
	- `String`: Name of the setting
	- `ArgumentType<Integer>`: the argument type that is used in the configuration command
	- `Integer`: default Value
	- `IntPredicate` (optional): a validator for the value, used when setting the value or reading it from the config file
- `get()` method to retrieve the value
- other public method shouldn't be used, they are for the library only

# LongConfigSetting
- Constructor:
	- `String`: Name of the setting
	- `ArgumentType<Long>`: the argument type that is used in the configuration command
	- `Long`: default Value
	- `LongPredicate` (optional): a validator for the value, used when setting the value or reading it from the config file
- `get()` method to retrieve the value
- other public method shouldn't be used, they are for the library only

# DoubleConfigSetting
- Constructor:
	- `String`: Name of the setting
	- `ArgumentType<Double>`: the argument type that is used in the configuration command
	- `Double`: default Value
	- `DoublePredicate` (optional): a validator for the value, used when setting the value or reading it from the config file
- `get()` method to retrieve the value
- other public method shouldn't be used, they are for the library only

# FloatConfigSetting
- Constructor:
	- `String`: Name of the setting
	- `ArgumentType<Float>`: the argument type that is used in the configuration command
	- `Float`: default Value
	- `FloatPredicate` (optional): a validator for the value, used when setting the value or reading it from the config file
- `get()` method to retrieve the value
- other public method shouldn't be used, they are for the library only
# BoolConfigSetting
- Constructor:
	- `String`: Name of the setting
	- `ArgumentType<Boolean>`: the argument type that is used in the configuration command
	- `Boolean`: default Value
- `get()` method to retrieve the value
- other public method shouldn't be used, they are for the library only
# EnumConfigSetting