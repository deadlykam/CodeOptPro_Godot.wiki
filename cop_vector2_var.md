**Class Name:** COP_Vector2Var

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

# Description
[cop_vector2_var](https://github.com/deadlykam/CodeOptPro_Godot/blob/2b9efd75b1852d9acf2db82800a48144c66d3092/addons/kamran_wali/code_opt_pro/scripts/resources/vars/cop_vector2_var.gd) class stores and shares the reference for a [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) type. The stored value can be changed during run time through scripts. It can NOT be set during editor mode.

# Tutorial
- [Tutorial Variable Creator](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Variable-Creator)

# Properties
| Type | Name | Default Value |
|:---|:---|:---|
| [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) | [_value](#vector2-_value) |  |

# Methods
| Return Type | Name |
|:---|:---|
| [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) | [get_value](#vector2-get_value-)() |
| void | [set_value](#void-set_value--vector2-value-)( [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) value ) |

# Property Descriptions
### [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) _value
The stored value that will be shared through the method [get_value()](#vector2-get_value-). This value can also be changed during runtime through the method [set_value()](#void-set_value--vector2-value-).

**Note:** This value can NOT have a pre-defined value when the application starts. It can only be set through script.
***

# Method Descriptions
### [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) get_value ()
This method returns the stored [_value](#vector2-_value).

**Note:** To get the stored value you MUST call this method. Do NOT call the [_value](#XXX-_value) directly as that may give unwanted results.
***
### void set_value ( [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) value )
This method sets the stored [_value](#vector2-_value).

**Note:** To set the stored value you MUST call this method. Do NOT call [_value](#vector2-_value). directly as that may give unwanted results.
***