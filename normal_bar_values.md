**Inherits:** [normal_bar](https://github.com/deadlykam/CodeOptPro_Godot/wiki/normal_bar)

# Description
[normal_bar_values](https://github.com/deadlykam/CodeOptPro_Godot/blob/2b9efd75b1852d9acf2db82800a48144c66d3092/addons/kamran_wali/code_opt_pro/scripts/bars/normal_bar_values.gd) is similar to [normal_bar](https://github.com/deadlykam/CodeOptPro_Godot/wiki/normal_bar) in functionalities. The only difference is that you must provide the max and current value in the script itself. It will set the max and current values in the _ready() method.

# Tutorials
- [Tutorial Bar](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Bar)

# Properties
| Type | Name | Default Value |
|:---|:---|:---|
| [COP_FixedFloatVar](https://github.com/deadlykam/CodeOptPro_Godot/wiki/cop_fixed_float_var) | [_max](#cop_fixedfloatvar-_max) |  |
| [COP_FixedBoolVar](https://github.com/deadlykam/CodeOptPro_Godot/wiki/cop_fixed_bool_var) | [_is_set_cur_value](#cop_fixedboolvar-_is_set_cur_value) |  |

# Property Descriptions
### [COP_FixedFloatVar](https://github.com/deadlykam/CodeOptPro_Godot/wiki/cop_fixed_float_var) _max
The maximum value for the bar. This value will be set in the _ready() method.
***
### [COP_FixedBoolVar](https://github.com/deadlykam/CodeOptPro_Godot/wiki/cop_fixed_bool_var) _is_set_cur_value
Flag to check if to set the current value to max in the _ready() method or NOT. True means to set the current value to max. False means to NOT set the current value to max.
***