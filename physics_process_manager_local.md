**Inherits:** [base_update_manager](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_update_manager)

**Inherited By:** [physics_process_manager_global](https://github.com/deadlykam/CodeOptPro_Godot/wiki/physics_process_manager_global)

# Description

[physics_process_manager_local](https://github.com/deadlykam/CodeOptPro_Godot/blob/2b9efd75b1852d9acf2db82800a48144c66d3092/addons/kamran_wali/code_opt_pro/scripts/managers/updates/physics_process_manager_local.gd) is the update manager that uses the *_physics_process(delta)* method to update the update manager and all of the update objects. The prefix *local* means that this update manager can only be shared locally which is by dragging and droping the object containing the script *physics_process_manager_local* to other object's [base_update_manager](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_update_manager) properties.

# Tutorials
- [Tutorial Update Manager](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Update-Manager)

# Properties
| Type | Name | Default Value |
|:---|:---|:---|
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [_index_status](#int-_index_status--0) | 0 |

# Methods
| Return Type | Name |
|:---|:---|
| void | [_physics_process](#void-_physics_process--float-delta-)( [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) delta ) |
| void | [set_enabled](#void-set_enabled--bool-is_enable-)( [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) is_enable ) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [is_enabled](#bool-is_enabled-)() |

# Property Descriptions
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) _index_status = 0
This property loops through all the update objects and calls their *on_enable()* or *on_disable()* methods. Read method [set_enabled](#void-set_enabled--bool-is_enable-) for more information.
***

# Method Descriptions
### void _physics_process ( [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) delta )
This method calls the main [_update()](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_update_manager#void-_update--float-delta-) method for updating the update manager and all the update objects. It multiplies the _delta_ value with [get_time_delta()](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_update_manager#float-get_time_delta-) and then sends that value to the [_update()](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_update_manager#void-_update--float-delta-) method. The new delta value will give accurate results for all the update objects.
***
### void set_enabled ( [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) is_enable )
This method enables/disables the update manager. When the update manager is enabled or disabled all the update objects are also enabled or disabled. The methods *on_enable* or *on_disable* are called when the update manager is enabled or disabled respectively
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) is_enabled ()
This method checks if the update manager is enabled or NOT. It uses Godot's method called [is_physics_processing()](https://docs.godotengine.org/en/stable/classes/class_node.html#class-node-method-is-physics-processing) to check if the update manager is processing or NOT.
***