**Class Name:** COP_BaseBar

**Inherits:** [Node](https://docs.godotengine.org/en/stable/classes/class_node.html)

**Inherited By:** [normal_bar](https://github.com/deadlykam/CodeOptPro_Godot/wiki/normal_bar)

Base class for all the bar objects.

# Description
[base_bar](https://github.com/deadlykam/CodeOptPro_Godot/blob/2b9efd75b1852d9acf2db82800a48144c66d3092/addons/kamran_wali/code_opt_pro/scripts/bars/base_bar.gd) is the parent/base class for all the bar objects in the tool/plugin [CodeOptPro](https://github.com/deadlykam/CodeOptPro_Godot). The script is designed in a way that every new bar type will need to extend from _base_bar_. That way it will be easier to keep the bars organized and having common parent. This will also help in making sure that new/current bars can be just dragged and dropped into other scripts and it will work no matter what type of a bar is used, [SOLID principles](https://en.wikipedia.org/wiki/SOLID). The bar for example can be used as player health.

# Tutorials
- [Tutorial Bar](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Bar)

# Properties
| Type | Name | Default Value |
|:---|:---|:---|
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [_value_max](#int-_value_max--1) | 1 |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [_value_cur](#int-_value_cur--0) | 0 |

# Methods
| Return Type | Name |
|:---|:---|
| void | [set_max](#void-set_max-int-value)( [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) value ) |
| void | [set_current](#void-set_current-int-value)( [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) value ) |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) | [get_normal](#float-get_normal-)() |
| void | [add](#void-add-int-value)( [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) value ) |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [get_value_max](#int-get_value_max-)() |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [get_value_current](#int-get_value_current)() |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [if_full](#bool-is_full-)() |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [is_depleted](#bool-is_depleted-)() |
| void | [restore](#void-restore-)() |
| void | [subtract](#void-subtract-int-value)( [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) value ) |

# Property Descriptions
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) _value_max = 1
The maximum limit for the bar which is the maximum value. This value can NOT be less than 0.
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) _value_cur = 0
The current value for the bar. This value can NOT be less than 0 or greater than _value_max.
***

# Method Descriptions
### void set_max ([int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) value)
This method sets the [_value_max](#int-_value_max--1) property which is the maximum limit of the bar. The maximum limit can NOT be less than 1. If a _value_ of less than 1 is provided then the maximum limit will be set to 1.

It is recommended to call this method once when the scene is ready. This will make sure to avoid any wrong results.

**Note:** Also make sure that this method is called before [set_current()][#void-set_current-int-value] method. Otherwise setup might give wrong results.
***
### void set_current ([int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) value)
This method sets the [_value_cur](#int-_value_cur--0) property which is the current value of the bar. The current value can NOT be less than 0 or greater than [_value_max](#int-_value_max--1). If a _value_ of less than 0 is provided then the current value will be set to 0. If a _value_ of greater than [_value_max](#int-_value_max--1) is provided then the current value will be set to [_value_max](#int-_value_max--1).

It is recommended to call this method once when the scene is ready. This will make sure to avoid any wrong results.

**Note:** Also make sure that this method called after [set_max](#void-set_max-int-value) method. Otherwise setup might give wrong results.
***
### [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) get_normal ()
This method gets the normal value of the bar which is in the range of 0.0 to 1.0. This method is a powerful feature of the bar as you can use the normal value of the bar to sync with other features.
***
### void add ([int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) value)
This method adds to the [_value_cur](#int-_value_cur--0) or the current value of the bar. The added amount will NOT go over [_value_max](#int-_value_max--1) or the max value. If _value_ given makes the current value greater than max value then the current value will be set to max value.

**Note:** It is recommended to NOT give negative values as that will potentially make the current value go below 0. This is a bug that will be fixed in future updates and most likely negative values will be ignored by this method. Again it is recommended to NOT use subtraction in this method.
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) get_value_max ()
This method returns the [_value_max](#int-_value_max--1) value which is the maximum value.
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) get_value_current()
This method returns the [_value_cur](#int-_value_cur--0) which is the current value.
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) is_full ()
This method checks if the bar is full which is if [_value_cur](#int-_value_cur--0) equals to [_value_max](#int-_value_max--1).
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) is_depleted ()
This method checks if the bar is empty which is if [_value_cur](#int-_value_cur--0) equals to zero.
***
### void restore ()
This method makes the bar full again by making [_value_cur](#int-_value_cur--0) equal to [_value_max](#int-_value_max--1).
***
### void subtract ([int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) value)
This method subtracts the [_value_cur](#int-_value_cur--0) with the given _value_.
***