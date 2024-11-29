**Class Name:** COP_StringVar

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

# Description
[cop_string_var](https://github.com/deadlykam/CodeOptPro_Godot/blob/2b9efd75b1852d9acf2db82800a48144c66d3092/addons/kamran_wali/code_opt_pro/scripts/resources/vars/cop_string_var.gd) class stores and shares the reference for a [String](https://docs.godotengine.org/en/stable/classes/class_string.html) type. The stored value can be changed during run time through scripts. It can NOT be set during editor mode.

# Tutorial
- [Tutorial Variable Creator](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Variable-Creator)

# Properties
| Type | Name | Default Value |
|:---|:---|:---|
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [_value](#String-_value) |  |

# Methods
| Return Type | Name |
|:---|:---|
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_value](#String-get_value-)() |
| void | [set_value](#void-set_value--String-value-)( [String](https://docs.godotengine.org/en/stable/classes/class_string.html) value ) |

# Property Descriptions
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) _value
The stored value that will be shared through the method [get_value()](#String-get_value-). This value can also be changed during runtime through the method [set_value()](#void-set_value--String-value-).

**Note:** This value can NOT have a pre-defined value when the application starts. It can only be set through script.
***

# Method Descriptions
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_value ()
This method returns the stored [_value](#String-_value).

**Note:** To get the stored value you MUST call this method. Do NOT call the [_value](#String-_value) directly as that may give unwanted results.
***
### void set_value ( [String](https://docs.godotengine.org/en/stable/classes/class_string.html) value )
This method sets the stored [_value](#String-_value).

**Note:** To set the stored value you MUST call this method. Do NOT call [_value](#String-_value). directly as that may give unwanted results.
***