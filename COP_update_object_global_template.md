**Inherits:** [Node](https://docs.godotengine.org/en/stable/classes/class_node.html)

[Node](https://docs.godotengine.org/en/stable/classes/class_node.html) template script for creating new scripts containing all the global update object's methods and properties.

# Description
[COP_update_object_global_template](https://github.com/deadlykam/CodeOptPro_Godot/blob/2b9efd75b1852d9acf2db82800a48144c66d3092/addons/kamran_wali/code_opt_pro/script_templates/Node/COP_update_object_global_template.gd) is a [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) template script. You can use this template script to create new scripts/objects that will act as global update objects. You can also add these methods and properties to your script to make your script into an update object. It is the methods and properties that makes a script to an update object. Global update object means that the update manager property is referenced by selecting the resource [cop_update_manager_global_helper](https://github.com/deadlykam/CodeOptPro_Godot/wiki/cop_update_manager_global_helper).

# Tutorial
- [Tutorial Update Manager - Creating And Adding Update Object](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Update-Manager#creating-and-adding-update-object)

# Properties
| Type | Name | Default Value |
|:---|:---|:---|
| [COP_UpdateManagerGlobalHelper](https://github.com/deadlykam/CodeOptPro_Godot/wiki/cop_update_manager_global_helper) | [update_manager](#cop_updatemanagerglobalhelper-update_manager) |  |

# Methods
| Return Type | Name |
|:---|:---|
| void | [update](#void-update--float-delta-)( [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) delta ) |
| void | [set_active](#void-set_active--bool-is_enable-)( [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) is_enable ) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [is_active](#bool-is_active-)() |
| void | [on_enable](#void-on_enable-)() |
| void | [on_disable](#void-on_disable-)() |
| void | [_add_self_to_manager](#void-_add_self_to_manager-)() |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [_is_update_object](#bool-_is_update_object-)() |

# Property Descriptions
### [COP_UpdateManagerGlobalHelper](https://github.com/deadlykam/CodeOptPro_Godot/wiki/cop_update_manager_global_helper) update_manager
Resource reference to the update manager that will update this object per frame.
***

# Method Descriptions
### void update ( [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) delta )
This is the method that will be called per frame by the update manager which also depends on the update manager settings. This basically means that the logic you would usually put in [_physics_process(delta)](https://docs.godotengine.org/en/stable/classes/class_node.html#class-node-private-method-physics-process) or [_process(delta)](https://docs.godotengine.org/en/stable/classes/class_node.html#class-node-private-method-process) must be put in here. The *delta* parameter provided here is the calculated [delta](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_update_manager#float-_time_delta--00) from the update manager.
***
### void set_active ( [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) is_enable )
This method activates/deactivates this update object. Your logic for how the update object will be activated and deactivated MUST go here.

**Note:** Deactivating an update object will make the update manager NOT call the update object's [update(delta)](#void-update--float-delta-). This will make the update manager skip the deactivated update object which in turn will save performance because the update object's logic will NOT be called. The update manager also uses the method [is_active()](#bool-is_active-) to check if the update object is active or NOT.
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) is_active ()
This method is checked by the update manager to see if this update object is active or NOT. Give the logic here that will tell the update manager if the update object is active or NOT. True means active update object. False means deactive update object.

**NOTE:** A deactivated update object will be skipped by the update manager. This means that the [update(delta)](#void-update--float-delta-) method for the update object will NOT be called and thus will save performance because the update object's logic will NOT be called. The method [set_active()](#void-set_active--bool-is_enable-) activates/deactivates the update object.
***
### void on_enable ()
This method is called when the update manager is [enabled](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_update_manager#void-set_enabled--bool-is_enable-) through script. If you want to give any logic that will be called when the update manager is enabled then put those logic here.

**Note:** This method is optional and can be removed from your script if NOT needed. This method is ONLY called by the update manager and should NOT be called from other scripts.
***
### void on_disable ()
This method is called when the update manager is [disabled](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_update_manager#void-set_enabled--bool-is_enable-) through script. If you want to give any logic that will be called when the update manager is disabled then put those logic here.

**Note:** This method is optional and can be removed from your script if NOT needed. This method is ONLY called by the update manager and should NOT be called from other scripts.
***
### void _add_self_to_manager ()
This method adds this update object to the referenced [update_manager](#cop_updatemanagerglobalhelper-update_manager) by the Automation logic.

**Note:** This method should NOT be called or overridden because it is ONLY used by the Automation logic in the editor mode.
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) _is_update_object ()
This method checks if the object is an update object, which it is, and always returns true. This is needed by the Automation logic to use duck typing to check if the object is an update object.

**Note:** This method should NOT be overridden or changed because it is used by the Automation logic to check if the object is an update object.
***