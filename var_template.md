**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

[Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) template script for creating new _var_ variables.

# Description
[var_template](https://github.com/deadlykam/CodeOptPro_Godot/blob/2b9efd75b1852d9acf2db82800a48144c66d3092/addons/kamran_wali/code_opt_pro/script_templates/Resource/var_template.gd) is a [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) template script. You can use this template script to create new scripts/objects that will act as a _var_. These scripts basically stores and shares the value through reference. The stored value can also be changed during run time. The value can NOT be set during the editor mode. Example of _var_ scripts are [cop_bool_var](https://github.com/deadlykam/CodeOptPro_Godot/wiki/cop_bool_var), [cop_float_var](https://github.com/deadlykam/CodeOptPro_Godot/wiki/cop_float_var) and [cop_int_var](https://github.com/deadlykam/CodeOptPro_Godot/wiki/cop_int_var).

**Note:** Make sure to give a unique class name for the new script so that you can create it in the editor.

# Tutorial
- [Tutorial Variable Creator - Vars](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Variable-Creator#vars)

# Properties
| Type | Name | Default Value |
|:---|:---|:---|
|  | []()() |  |

# Methods
| Return Type | Name |
|:---|:---|
|  | []()() |
|  | []()() |

# Property Descriptions
### untype value
The stored value that will be shared through the method [TODO get_value()](). This value can also be changed during runtime through the method [TODO set_value()](). Tye property MUST be given a type. If NOT then this script will throw errors.

**Note:** This value can NOT have a pre-defined value when the application starts. It can only be set through script.
***
TODO: Continue