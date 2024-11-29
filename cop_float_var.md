**Class Name:** COP_FloatVar

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

# Description
[cop_float_var](https://github.com/deadlykam/CodeOptPro_Godot/blob/2b9efd75b1852d9acf2db82800a48144c66d3092/addons/kamran_wali/code_opt_pro/scripts/resources/vars/cop_float_var.gd) class stores and shares the reference for a [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) type. The stored value can be changed during run time through scripts. It can NOT be set during editor mode.

# Tutorial
- [Tutorial Variable Creator](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Variable-Creator)

# Properties
| Type | Name | Default Value |
|:---|:---|:---|
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) | [_value](#float-_value) |  |

# Methods
| Return Type | Name |
|:---|:---|
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) | [get_value](#float-get_value-)() |
| void | [set_value](#void-set_value--float-value-)( [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) value ) |

# Property Descriptions
### [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) _value
The stored value that will be shared through the method [get_value()](#float-get_value-). This value can also be changed during runtime through the method [set_value()](#void-set_value--float-value-).

**Note:** This value can NOT have a pre-defined value when the application starts. It can only be set through script.
***

# Method Descriptions
### [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) get_value ()
This method returns the stored [_value](#float-_value).

**Note:** To get the stored value you MUST call this method. Do NOT call the [_value](#float-_value) directly as that may give unwanted results.
***
### void set_value ( [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) value )
This method sets the stored [_value](#float-_value).

**Note:** To set the stored value you MUST call this method. Do NOT call [_value](#float-_value). directly as that may give unwanted results.
***