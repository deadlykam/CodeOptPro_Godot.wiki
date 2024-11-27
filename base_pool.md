**Class Name:** COP_Pool

**Inherits:** [Node](https://docs.godotengine.org/en/stable/classes/class_node.html)

**Inherited By:** [pool_global](https://github.com/deadlykam/CodeOptPro_Godot/wiki/pool_global), [pool_local](https://github.com/deadlykam/CodeOptPro_Godot/wiki/pool_local)

Base class for all the pool object manager.

# Description
*base_pool* is the parent/base class for all the pool object manager. This script uses the [pool](https://en.wikipedia.org/wiki/Pool_(computer_science)) system to pre-load objects in the memory and later share those pool objects. This saves performance by sharing the same object over and over rather than creating new objects during run time.

The script is designed in a way that every new pooling object manager type will need to extend from *base_pool*. That way it will be easier to keep the pooling object managers organized and having common parent. This will also help in making sure that new/current pooling object managers can be just dragged and dropped into other scripts and it will work no matter what type of a pooling object manager is used, [SOLID principles](https://en.wikipedia.org/wiki/SOLID).

# Tutorial
- [Tutorial Pool](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Pool)

# Properties
| Type | Name | Default Value |
|:---|:---|:---|
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |

# Methods
| Return Type | Name |
|:---|:---|
|  | []()() |
|  | []()() |
|  | []()() |

# Property Descriptions
### [COP_PoolHelper](https://github.com/deadlykam/CodeOptPro_Godot/wiki/cop_pool_manager_helper) _helper
This is the property that stores the reference to this pool object manager so that other scripts can use this pool object manager by using the resource reference only. This is helpful in a way that the user do NOT need to go around search for which node object in the scene contains the pool object manager. They can just set the [cop_pool_manager_helper](https://github.com/deadlykam/CodeOptPro_Godot/wiki/cop_pool_manager_helper) resource reference.

**Note:** Any class that contains the word *_helper* means it is the script that stores a reference of itself into the *_helper* properties. Other scripts wanting to use this reference resource should name the property *_manager* or *_manager_somethingelse*. This is just my convention.
***
### [COP_FixedBoolVar](https://github.com/deadlykam/CodeOptPro_Godot/wiki/cop_fixed_bool_var) _is_enable_at_start
This flag enables/disables the pool object manager when the scene starts. If true then the pool manager object will start working when the scene starts. If false then the pool manager object will NOT work when the scene starts.

**Note:** You can also enable/disable the pool object manager during run time by calling the method [set_active() TODO]().
***
### [Array](https://docs.godotengine.org/en/stable/classes/class_array.html)[[Node](https://docs.godotengine.org/en/stable/classes/class_node.html)] _p_objects
These are the pool objects that will be shared and with other scripts. For an object to be considered as a pool object it MUST be child of [Node](https://docs.godotengine.org/en/stable/classes/class_node.html). This means [Node2D](https://docs.godotengine.org/en/stable/classes/class_node2d.html), [Node3D](https://docs.godotengine.org/en/stable/classes/class_node3d.html#class-node3d), Area3D(https://docs.godotengine.org/en/stable/classes/class_area3d.html) etc. can all be considered as pool object because they all are children of [Node](https://docs.godotengine.org/en/stable/classes/class_node.html).
***
### [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) _pool_object_holder
This is the [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) from which all the pool objects will be loaded into the [_p_objects](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_pool/_edit#arraynode-_p_objects) array. Basically this means that this [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) contains all the pool objects for this pool object manager.
***
### Untype _p_index_object
This index is used for populating the [_p_objects](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_pool/_edit#arraynode-_p_objects) array with pool objects.

**Note:** The type for this property is NOT given. This is a mistake and will be fixed in future updates.
***
### [Array](https://docs.godotengine.org/en/stable/classes/class_array.html)[[Node](https://docs.godotengine.org/en/stable/classes/class_node.html)] _requests
This property stores all the pooling requests from other scripts. The request is for sending other scripts a pool object. The pool object manager goes through all the requests till this array is empty. See the method [add_request() TODO]() for more details.
***
### [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) _object_cur
This property stores a request from the [_requests](#arraynode-_requests) array which is later used for processing. By processing it means other logic will use this property to send back the requested pool object to the correct script object. See the method [_process_request() TODO]() for more details.
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) _pointer_pool_object = -1
This is the index which points to the next available pool object. See the method [_get_pool_object() TODO]() for more details.
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) _is_active = false
This flag is used to enable/disable the pool object manager. When the flag is true means the pool object manager is enabled. When the flag is false means the pool object manager is disabled. See the method [set_active() TODO]() for more details.
***

# Method Descriptions
###
***
TODO: Give all the methods