**Class Name:** COP_UpdateManagerGlobalHelper

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

# Description
[cop_update_manager_global_helper](https://github.com/deadlykam/CodeOptPro_Godot/blob/2b9efd75b1852d9acf2db82800a48144c66d3092/addons/kamran_wali/code_opt_pro/scripts/resources/managers/cop_update_manager_global_helper.gd) class stores and shares the reference to a [base_update_manager](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_update_manager).

# Tutorials
- [Tutorial Variable Creator](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Variable-Creator)
- [Tutorial Update Manager](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Update-Manager)

# Properties
| Type | Name | Default Value |
|:---|:---|:---|
| [COP_UpdateManager](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_update_manager) | [_manager](#cop_updatemanager-_manager) |  |

# Methods
| Return Type | Name |
|:---|:---|
| void | [set_manager](#void-set_manager--cop_updatemanager-manager-)( [COP_UpdateManager](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_update_manager) manager ) |
| [COP_UpdateManager](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_update_manager) | [get_manager](#cop_updatemanager-get_manager-)() |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [has_manager](#bool-has_manager-)() |

# Property Descriptions
### [COP_UpdateManager](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_update_manager) _manager
This property stores the reference to the [base_update_manager](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_update_manager).

**Note:** Do NOT set/get this property directly. Use the [set_manager()](#void-set_manager--cop_updatemanager-manager-) method to set the reference of the update manager and use the [get_manager()](#cop_updatemanager-get_manager-) method for getting the reference of the update manager.
***

# Method Descriptions
### void set_manager ( [COP_UpdateManager](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_update_manager) manager )
This method sets the [_manager](#cop_updatemanager-_manager) property. Basically this means that this method stores the reference of a [base_update_manager](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_update_manager).
***
### [COP_UpdateManager](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_update_manager) get_manager ()
This method gets the [_manager](#cop_updatemanager-_manager) property. Basically this means that this method returns the stored reference of the [base_update_manager](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_update_manager).
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) has_manager ()
This method checks if the [_manager](#cop_updatemanager-_manager) property has been set or NOT. True means the [_manager](#cop_updatemanager-_manager) property has been set. False means the [_manager](#cop_updatemanager-_manager) property has NOT been set.
***