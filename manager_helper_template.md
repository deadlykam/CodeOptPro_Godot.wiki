**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

[Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) template script for creating new _manager helpers_.

# Description
[manager_helper_template](https://github.com/deadlykam/CodeOptPro_Godot/blob/2b9efd75b1852d9acf2db82800a48144c66d3092/addons/kamran_wali/code_opt_pro/script_templates/Resource/manager_helper_template.gd) is a [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) template script. You can use this template script to create new scripts/objects that will act as a _manager helper_. These scripts basically stores reference to another script and then shares the stored script through reference. Example of manager scripts are [cop_pool_manager_helper](https://github.com/deadlykam/CodeOptPro_Godot/wiki/cop_pool_manager_helper) and [cop_update_manager_global_helper](https://github.com/deadlykam/CodeOptPro_Godot/wiki/cop_update_manager_global_helper).

**Note:** Make sure to give a unique class name for the new script so that you can create it in the editor.

# Tutorial
- [Tutorial Variable Creator - Managers](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Variable-Creator#managers)

# Properties
| Type | Name | Default Value |
|:---|:---|:---|
| untype | [_manager](#untype-_manager) |  |

# Methods
| Return Type | Name |
|:---|:---|
| void | [set_manager](#void-set_manager--untype-manager-)( untype manager ) |
| untype | [get_manager](#untype-get_manager-)() |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [has_manager](#bool-has_manager-)() |

# Properties
### untype _manager
This property stores the reference to the script that will can be shared. The property is untype and MUST be a script type. If NOT a type is given then this script will give error.

**Note:** Do NOT set/get this property directly. Use the [set_manager()](#void-set_manager--untype-manager-) method to set the property and use the [get_manager()](#untype-get_manager-) method to get the stored value.
***

# Methods
### void set_manager ( untype manager )
This method sets the [_manager](#untype-_manager) property. Basically this means that this method stores the reference to a script. The parameter *manager* is untype. So make sure the type of this parameter is same as the [_manager's](#untype-_manager) type. If NOT then this method will throw errors whenever it is called.
***
### untype get_manager ()
This method gets the [_manager](#untype-_manager) property. Basically this means that this method returns the stored reference of a script. The return type of this method is untype. So make sure the type of this parameter is same as the [_manager's](#untype-_manager) type. If NOT then this method will throw errors whenever it is called.
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) has_manager ()
This method checks if the [_manager](#untype-_manager) property has been set or NOT. True means the [_manager](#untype-_manager) property has been set. False means the [_manager](#untype-_manager) property has NOT been set.
***