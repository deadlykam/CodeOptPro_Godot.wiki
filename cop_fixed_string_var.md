**Class Name:** COP_FixedStringVar

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

# Description
[cop_fixed_string_var](https://github.com/deadlykam/CodeOptPro_Godot/blob/da4d25dd14220cd0122b97186e3f492fc41c8253/addons/kamran_wali/code_opt_pro/scripts/resources/fixed_vars/cop_fixed_string_var.gd) class stores and shares the reference to a [String](https://docs.godotengine.org/en/stable/classes/class_string.html). The stored value can NOT and should NOT be changed during run time. It can ONLY be changed during editor mode.

The purpose of *_Fixed* post-fix scripts are that they will only share values and NOT update them during run time.

# Tutorial
- [Tutorial Variable Creator](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Variable-Creator)

# Properties
| Type | Name | Default Value |
|:---|:---|:---|
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [_value](#string-_value) |  |

# Methods
| Return Type | Name |
|:---|:---|
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_value](#string-get_value-)() |

# Property Descriptions
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) _value
The stored value that will be shared through the method [get_value()](#string-get_value-).

**Note:** Do NOT change this value from script. The purpose of this script is to ONLY share the value that has been set during the editor mode. ONLY get this value through the method [get_value()](#string-get_value-) otherwise it may give unwanted results.
***

# Method Descriptions
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_value ()
This method returns the stored [_value](#string-_value).

**Note:** To get the stored value you MUST call this method. Do NOT call the [_value](#string-_value) directly as that may give unwanted results.
***