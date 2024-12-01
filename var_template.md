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
| untype | [value](#untype-value) |  |

# Methods
| Return Type | Name |
|:---|:---|
| untype | [get_value](#untype-get_value-)() |
| void | [set_value](#void-set_value--untype-value-)( untype value ) |

# Property Descriptions
### untype value
The stored value that will be shared through the method [get_value()](#untype-get_value-). This value can also be changed during runtime through the method [set_value()](#void-set_value--untype-value-). The property MUST be given a type. If NOT then this script will throw errors.

**Note:** This value can NOT have a pre-defined value when the application starts. It can only be set through script.
***

# Method Descriptions
### untype get_value ()
This method returns the stored [_value](#untype-value). Do NOT call the [_value](#untype-value) directly as that may give unwanted results. The return type is untype. So make sure to give the return type same as the [_value's](#untype-value) type. If NOT done so then this script will give an error whenever this method is called.

**Note:** To get the stored value you MUST call this method. Do NOT call the [_value](#untype-value) directly as that may give unwanted results.
***
### void set_value ( untype value )
This method sets the [_value](#untype-value). Do NOT call the [_value](#untype-value) directly as that may give unwanted results. The parameter _value_ is untype. So make sure the type of this parameter is same as the [_value's](#untype-value) type. If NOT then this method will throw errors whenever it is called.
***