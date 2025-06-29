**Class Name:** COP_ColorVar

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

# Description
[cop_color_var](https://github.com/deadlykam/CodeOptPro_Godot/blob/47239591279de66089140ba3ee93fafaa638134a/addons/kamran_wali/code_opt_pro/scripts/resources/vars/cop_color_var.gd) class stores and shares the reference for a [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) type. The stored value can be changed during run time through scripts. It can NOT be set during editor mode.

# Tutorial
- [Tutorial Variable Creator](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Variable-Creator)

# Properties
| Type | Name | Default Value |
|:---|:---|:---|
| [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) | [_value](#color-_value) |  |

# Methods
| Return Type | Name |
|:---|:---|
| [Color](https://docs.godotengine.org/en/stable/classes/class_color.html)() | [get_value](#color-get_value-)() |
| void | [set_value](#void-set_value--color-value-)( [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) value ) |

# Property Descriptions
### [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) _value
The stored value that will be shared through the method [get_value()](#color-get_value-). This value can also be changed during runtime through the method [set_value()](#void-set_value--color-value-).

**Note:** This value can NOT have a pre-defined value when the application starts. It can only be set through script.
***

# Method Descriptions
### [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) get_value ()
This method returns the stored [_value](#color-_value).

**Note:** To get the stored value you MUST call this method. Do NOT call the [_value](#color-_value) directly as that may give unwanted results.
***
### void set_value ( [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) value )
This method sets the stored [_value](#color-_value).

**Note:** To set the stored value you MUST call this method. Do NOT call [_value](#color-_value). directly as that may give unwanted results.
***