**Inherits:** [Node](https://docs.godotengine.org/en/stable/classes/class_node.html)

[Node](https://docs.godotengine.org/en/stable/classes/class_node.html) template script for creating, or converting existing script, new scripts that will receive pool objects from the [pool object manager.](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_pool).

# Description
[COP_pool_receiver_object_template](https://github.com/deadlykam/CodeOptPro_Godot/blob/2b9efd75b1852d9acf2db82800a48144c66d3092/addons/kamran_wali/code_opt_pro/script_templates/Node/COP_pool_receiver_object_template.gd) is a [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) template sceript. You can use this template script to create new scripts/objects that will receive pool objects from the [pool object manager.](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_pool). You can also add these methods and properties to your existing script to make your script into a pool object receiver. It is the methods and properties that makes a script to a pool object receiver.
**Note:** The pool object receiver MUST be a child of [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) script or any child that is also a child of [Node](https://docs.godotengine.org/en/stable/classes/class_node.html).

# Tutorial
- [Tutorial Pool](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Pool)

# Properties
| Type | Name | Default Value |
|:---|:---|:---|
| [COP_PoolHelper](https://github.com/deadlykam/CodeOptPro_Godot/wiki/cop_pool_manager_helper) | [pool_manager](#cop_poolhelper-pool_manager) |  |

# Methods
| Return Type | Name |
|:---|:---|
| void | [_receive_pool_object](#void-_receive_pool_object--node-object-)( [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) object ) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [_is_pool_receiver](#bool-_is_pool_receiver-)() |

# Property Descriptions
### [COP_PoolHelper](https://github.com/deadlykam/CodeOptPro_Godot/wiki/cop_pool_manager_helper) pool_manager
This is the resource reference to the pool object manager. This property will be used by this script for requesting pool objects. See the method [_receive_pool_object()](#void-_receive_pool_object--node-object-) for more details.
***

# Method Descriptions
### void _receive_pool_object ( [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) object )
This is the method that will receive the pool object from the [pool object manager.](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_pool). When the [pool object manager.](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_pool) sends a pool object then this is the method that will receive it.
**Note:** If the type of the receive object is known then you can change the type of the parameter to that one.
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) _is_pool_receiver ()
This method checks if the object is a pool object receiver, which it is, and always returns true. This method is needed for duck typing check and should NOT be overridden or chagned.
***