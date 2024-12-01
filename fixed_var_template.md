**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

[Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) template script for creating new _fixed var_ type variables.

# Description
[fixed_var_template](https://github.com/deadlykam/CodeOptPro_Godot/blob/2b9efd75b1852d9acf2db82800a48144c66d3092/addons/kamran_wali/code_opt_pro/script_templates/Resource/fixed_var_template.gd) is a [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) template script. You can use this template script to create new scripts/objects that will act as a _fixed var_. These scripts basically stores values and will share the stored value through reference. Example of _fixed var_ scripts are [cop_fixed_bool_var](https://github.com/deadlykam/CodeOptPro_Godot/wiki/cop_fixed_bool_var), [cop_fixed_float_var](https://github.com/deadlykam/CodeOptPro_Godot/wiki/cop_fixed_float_var) and [cop_fixed_int_var](https://github.com/deadlykam/CodeOptPro_Godot/wiki/cop_fixed_int_var).

**Note:** Make sure to give a unique class name for the new script so that you can create it in the editor.

# Tutorial
- [Tutorial Variable Creator - Fixed Vars](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Variable-Creator#fixed-vars)

# Properties
| Type | Name | Default Value |
|:---|:---|:---|
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [_value](#int-_value) |  |

# Methods
| Return Type | Name |
|:---|:---|
| untype | [get_value](#untype-get_value-)() |

# Property Descriptions
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html) _value
This is the property that will store a value. You can change type of the value to any type you want.

**Note:** The reason for making the default type to [int](https://docs.godotengine.org/en/stable/classes/class_int.html) is because during writing this script [script templates](https://docs.godotengine.org/en/stable/tutorials/scripting/creating_script_templates.html) requires that @export property to have a type otherwise the property will NOT be added when creating a [script template](https://docs.godotengine.org/en/stable/tutorials/scripting/creating_script_templates.html).
***

# Method Descriptions
### untype get_value ()
This method returns the stored [_value](https://github.com/deadlykam/CodeOptPro_Godot/wiki/_new#int-_value). The return type is untype. So make sure to give the return type same as the [_value's](https://github.com/deadlykam/CodeOptPro_Godot/wiki/_new#int-_value) type. If NOT done so then this script will give an error whenever this method is called.
***