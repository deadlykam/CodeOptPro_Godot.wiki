**Inherits:** [base_bar](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_bar#void-set_max-int-value)

**Inherited By:** [normal_bar_values](https://github.com/deadlykam/CodeOptPro_Godot/wiki/normal_bar_values)

# Description
_normal_bar_ acts like a normal bar which means that adding a value will just add the value and subtracting a value will just subtract it. To use this bar make sure to set the [maximum value](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_bar#void-set_max-int-value) at the scene start otherwise the default value will be used as maximum which is 1. Optionally you can set the [current value](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_bar#void-set_current-int-value) as well if you want to at the scene start otherwise its value will be 0.

# Methods
| Return Type | Name |
|:---|:---|
| void | [subtract](#void-subtract--int-value-)( [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) value ) |

# Method Descriptions
### void subtract ( [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) value )
This method subtracts the [_value_cur](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_bar#int-_value_cur--0) with the given _value_. While subtracting the [_value_cur](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_bar#int-_value_cur--0) property will never go below 0. It will stop at 0.
***

TODO: Give the example here