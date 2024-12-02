**Inherits:** [physics_process_manager_local](https://github.com/deadlykam/CodeOptPro_Godot/wiki/physics_process_manager_local)

# Description
[physics_process_manager_global](https://github.com/deadlykam/CodeOptPro_Godot/blob/2b9efd75b1852d9acf2db82800a48144c66d3092/addons/kamran_wali/code_opt_pro/scripts/managers/updates/physics_process_manager_global.gd) is the update manager that uses the *_physics_process(delta)* method to update the update manager and all of the update objects. The prefix *global* means that this update manager can only be shared globally which is by creating a [cop_update_manager_global_helper](https://github.com/deadlykam/CodeOptPro_Godot/wiki/cop_update_manager_global_helper) resource file and then dragging and dropping, or by selecting it from the drop down list, the resource reference into the other object's [cop_update_manager_global_helper](https://github.com/deadlykam/CodeOptPro_Godot/wiki/cop_update_manager_global_helper) properties.

# Tutorials
- [Tutorial Update Manager](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Update-Manager)

# Properties
| Type | Name | Default Value |
|:---|:---|:---|
| [COP_UpdateManagerGlobalHelper](https://github.com/deadlykam/CodeOptPro_Godot/wiki/cop_update_manager_global_helper) | [_helper](#cop_updatemanagerglobalhelper-_helper) |  |

# Methods
| Return Type | Name |
|:---|:---|
| void | [_ready](#void-_ready-)() |
| void | [_setup](#void-_setup-)() |

# Property Descriptions
### [COP_UpdateManagerGlobalHelper](https://github.com/deadlykam/CodeOptPro_Godot/wiki/cop_update_manager_global_helper) _helper
This is the property that stores the reference to this update manager so that other scripts can use this update manager by using the resource reference only. This is helpful in a way that the user do NOT need to go around search for which node object in the scene contains the update manager. They can just set the [cop_update_manager_global_helper](https://github.com/deadlykam/CodeOptPro_Godot/wiki/cop_update_manager_global_helper) resource reference.

**Note:** Any class that contains the word *_helper* means it is the script that stores a reference of itself into the *_helper* properties. Other scripts wanting to use this reference resource should name the property *_manager* or *_manager_somethingelse*. This is just my convention.
***

# Method Descriptions
### void _ready ()
This is the method where the [_helper](#cop_updatemanagerglobalhelper-_helper) property is set to this update manager, which is self.

**Note:** If your child script need the *_ready()* then make sure that the child script also calls the *super._ready()*. This will make sure to avoid weird results.
***
### void _setup ()
This method sets up the [_helper](#cop_updatemanagerglobalhelper-_helper) property automatically which is handled by the Automation logic.

**Note:** This method should NEVER be called by any other script. It can only be overridden by child scripts. If it is overridden by child scripts then make sure to call the *super._setup()* method as well to avoid any weird results. Also make sure that the [_helper](#cop_updatemanagerglobalhelper-_helper) property is NOT null otherwise the Automation logic will stop working.
***