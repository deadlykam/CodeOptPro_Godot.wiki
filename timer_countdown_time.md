**Inherits:** [timer_countdown](https://github.com/deadlykam/CodeOptPro_Godot/wiki/timer_countdown)

# Description
[timer_countdown_time](https://github.com/deadlykam/CodeOptPro_Godot/blob/2b9efd75b1852d9acf2db82800a48144c66d3092/addons/kamran_wali/code_opt_pro/scripts/timers/timer_countdown_time.gd) is the script that counts down from a given second to 0. The time second can be pre-defined before the scene/application starts.

# Tutorial
- [Tutorial Timer](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Timer)

# Properties
| Type | Name | Default Value |
|:---|:---|:---|
| [COP_FixedFloatVar](https://github.com/deadlykam/CodeOptPro_Godot/wiki/cop_fixed_float_var) | [_time_seconds](#cop_fixedfloatvar-_time_seconds) |  |

# Methods
| Return Type | Name |
|:---|:---|
| void | [_ready](#void-_ready-)() |

# Property Descriptions
### [COP_FixedFloatVar](https://github.com/deadlykam/CodeOptPro_Godot/wiki/cop_fixed_float_var) _time_seconds
The time to set for this timer. The time given is in seconds. *_time_seconds* time will be used to set the timer by calling the method [set_time](https://github.com/deadlykam/CodeOptPro_Godot/wiki/timer_countdown#void-set_time--float-time_seconds-).
***

# Method Descriptions
### void _ready ()
This method sets the timer at application start. It calls the [set_time](https://github.com/deadlykam/CodeOptPro_Godot/wiki/timer_countdown#void-set_time--float-time_seconds-) method by sending the [_time_seconds](https://github.com/deadlykam/CodeOptPro_Godot/wiki/timer_countdown_time/_edit#cop_fixedfloatvar-_time_seconds) value.
***