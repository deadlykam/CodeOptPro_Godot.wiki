**Class Name:** COP_PoolHelper

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

# Description
[cop_pool_manager_helper](https://github.com/deadlykam/CodeOptPro_Godot/blob/2b9efd75b1852d9acf2db82800a48144c66d3092/addons/kamran_wali/code_opt_pro/scripts/resources/managers/cop_pool_manager_helper.gd) class stores and shares the reference to a [base_pool](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_pool).

# Tutorial
- [Tutorial Pool](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Pool)

# Properties
| Type | Name | Default Value |
|:---|:---|:---|
| [COP_Pool](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_pool) | [_manager](#cop_pool-_manager) |  |

# Methods
| Return Type | Name |
|:---|:---|
| void | [set_manager](#void-set_manager--cop_pool-manager-)( [COP_Pool](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_pool) manager ) |
| [COP_Pool](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_pool) | [get_manager](#cop_pool-get_manager-)() |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [has_manager](#bool-has_manager-)() |

# Property Descriptions
### [COP_Pool](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_pool) _manager
This property stores the reference to the [base_pool](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_pool).

**Note:** Do NOT set/get this property directly. Use the [set_manager()](#void-set_manager--cop_pool-manager-) method to set the reference of the pool object manager and use the [get_manager()](#cop_pool-get_manager-) method for getting the reference of the pool object manager.
***

# Method Descriptions
### void set_manager ( [COP_Pool](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_pool) manager )
This method sets the [_manager](#cop_pool-_manager) property. Basically this means that this method stores the reference of a [base_pool](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_pool).
***
### [COP_Pool](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_pool) get_manager ()
This method gets the [_manager](#cop_pool-_manager) property. Basically this means that this method returns the stored reference of the [base_pool](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_pool).
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) has_manager ()
This method checks if the [_manager](#cop_pool-_manager) property has been set or NOT. True means the [_manager](#cop_pool-_manager) property has been set. False means the [_manager](#cop_pool-_manager) property has NOT been set.
***