**Class Name:** COP_BoolVar

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

# Description
[cop_bool_var](https://github.com/deadlykam/CodeOptPro_Godot/blob/da4d25dd14220cd0122b97186e3f492fc41c8253/addons/kamran_wali/code_opt_pro/scripts/resources/vars/cop_bool_var.gd) class stores and shares the reference for a [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) type. The stored value can be changed during run time through scripts. It can NOT be set during editor mode.

# Tutorial
- [Tutorial Variable Creator](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Variable-Creator)

# Properties
| Type | Name | Default Value |
|:---|:---|:---|
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [_value](#bool-_value) |  |

# Methods
| Return Type | Name |
|:---|:---|
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [get_value](#bool-get_value-)() |
| void | [set_value](#void-set_value--bool-value-)( [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) value ) |

# Property Descriptions
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) _value
The stored value that will be shared through the method [get_value()](#bool-get_value-). This value can also be changed during runtime through the method [set_value()](#void-set_value--bool-value-).

**Note:** This value can NOT have a pre-defined value when the application starts. It can only be set through script.
***

# Method Descriptions
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) get_value ()
This method returns the stored [_value](#bool-_value).

**Note:** To get the stored value you MUST call this method. Do NOT call the [_value](#bool-_value) directly as that may give unwanted results.
***
### void set_value ( [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) value )
This method sets the stored [_value](#bool-_value).

**Note:** To set the stored value you MUST call this method. Do NOT call [_value](#bool-_value). directly as that may give unwanted results.
***