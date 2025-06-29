**Class Name:** COP_FixedColorVar

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

# Description
[cop_fixed_color_var](https://github.com/deadlykam/CodeOptPro_Godot/blob/47239591279de66089140ba3ee93fafaa638134a/addons/kamran_wali/code_opt_pro/scripts/resources/fixed_vars/cop_fixed_color_var.gd) class stoes and shares the reference to a [Color](https://docs.godotengine.org/en/stable/classes/class_color.html). The stored value can NOT and should NOT be changed during run time. It can ONLY be changed during editor mode.

The purpose of *_Fixed* post-fix scripts are that they will only share values and NOT update them during run time.

# Tutorial
- [Tutorial Variable Creator](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Variable-Creator)

# Properties
| Type | Name | Default Value |
|:---|:---|:---|
| [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) | [_value](#color-_value) |  |

# Methods
| Return Type | Name |
|:---|:---|
| [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) | [get_value](#color-get_value-)() |

# Property Descriptions
### [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) _value
The stored value that will be shared through the method [get_value()](#color-get_value-).

**Note:** Do NOT change this value from script. The purpose of this script is to ONLY share the value that has been set during the editor mode. ONLY get this value through the method [get_value()](#color-get_value-) otherwise it may give unwanted results.
***

# Method Descriptions
### [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) get_value ()
This method returns the stored [_value](#color-_value).

**Note:** To get the stored value you MUST call this method. Do NOT call the [_value](#color-_value) directly as that may give unwanted results.
***