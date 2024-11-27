**Inherits:** [base_pool](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_pool)

**Inherited by:** [COP_pool_manager_local_template](https://github.com/deadlykam/CodeOptPro_Godot/wiki/COP_pool_manager_local_template)

# Description
This pool object manager uses [physics_process_manager_local](https://github.com/deadlykam/CodeOptPro_Godot/wiki/physics_process_manager_local) or [process_manager_local](https://github.com/deadlykam/CodeOptPro_Godot/wiki/process_manager_local) update manager for updating per frame.

# Tutorial
- [Tutorial Pool](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Pool)

# Properties
| Type | Name | Default Value |
|:---|:---|:---|
| [COP_UpdateManager](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_update_manager) | [update_manager](#cop_updatemanager-update_manager) |  |

# Methods
| Return Type | Name |
|:---|:---|
| void | [_add_self_to_manager](#void-_add_self_to_manager-) |

# Property Descriptions
### [COP_UpdateManager](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_update_manager) update_manager
This is the reference to the update manager.
***

# Method Descriptions
### void _add_self_to_manager ()
This method adds the pool object manager to the update manager.
***