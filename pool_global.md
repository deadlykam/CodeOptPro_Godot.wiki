**Inherits:** [base_pool](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_pool)

**Inherited By:** [COP_pool_manager_global_template](https://github.com/deadlykam/CodeOptPro_Godot/wiki/COP_pool_manager_global_template)

# Description
[pool_global](https://github.com/deadlykam/CodeOptPro_Godot/blob/2b9efd75b1852d9acf2db82800a48144c66d3092/addons/kamran_wali/code_opt_pro/scripts/pools/pool_global.gd) uses [physics_process_manager_global](https://github.com/deadlykam/CodeOptPro_Godot/wiki/physics_process_manager_global) or [process_manager_global](https://github.com/deadlykam/CodeOptPro_Godot/wiki/process_manager_global) update manager for updating per frame.

# Tutorial
- [Tutorial Pool](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Pool)

# Properties
| Type | Name | Default Value |
|:---|:---|:---|
| [COP_UpdateManagerGlobalHelper](https://github.com/deadlykam/CodeOptPro_Godot/wiki/cop_update_manager_global_helper) | [update_manager](#cop_updatemanagerglobalhelper-update_manager) |  |

# Methods
| Return Type | Name |
|:---|:---|
| void | [_add_self_to_manager](#void-_add_self_to_manager-) |

# Property Descriptions
### [COP_UpdateManagerGlobalHelper](https://github.com/deadlykam/CodeOptPro_Godot/wiki/cop_update_manager_global_helper) update_manager
This is the resource reference to the update manager.
***

# Method Descriptions
### void _add_self_to_manager ()
This method adds the pool object manager to the update manager.
***