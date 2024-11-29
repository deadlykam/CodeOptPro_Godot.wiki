**Class Name:** COP_FixedBoolVar

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

# Description
[cop_fixed_bool_var](https://github.com/deadlykam/CodeOptPro_Godot/blob/da4d25dd14220cd0122b97186e3f492fc41c8253/addons/kamran_wali/code_opt_pro/scripts/resources/fixed_vars/cop_fixed_bool_var.gd) class stores and shares the reference to a [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool). The stored value can NOT and should NOT be changed during run time. It can ONLY be changed during editor mode.

The purpose of *_Fixed* post-fix scripts are that they will only share values and NOT update them during run time.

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

# Property Descriptions
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) _value
The stored value that will be shared through the method [get_value()](#bool-get_value-).

**Note:** Do NOT change this value from script. The purpose of this script is to ONLY share the value that has been set during the editor mode. ONLY get this value through the method [get_value()](#bool-get_value-) otherwise it may give unwanted results.
***

# Method Descriptions
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) get_value ()
This method returns the stored [_value](#bool-_value).

**Note:** To get the stored value you MUST call this method. Do NOT call the [_value](#bool-_value) directly as that may give unwanted results.
***