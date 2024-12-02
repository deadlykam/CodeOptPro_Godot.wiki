**Class Name:** COP_Pool

**Inherits:** [Node](https://docs.godotengine.org/en/stable/classes/class_node.html)

**Inherited By:** [pool_global](https://github.com/deadlykam/CodeOptPro_Godot/wiki/pool_global), [pool_local](https://github.com/deadlykam/CodeOptPro_Godot/wiki/pool_local)

Base class for all the pool object manager.

# Description
[base_pool](https://github.com/deadlykam/CodeOptPro_Godot/blob/2b9efd75b1852d9acf2db82800a48144c66d3092/addons/kamran_wali/code_opt_pro/scripts/pools/base_pool.gd) is the parent/base class for all the pool object manager. This script uses the [pool](https://en.wikipedia.org/wiki/Pool_(computer_science)) system to pre-load objects in the memory and later share those pool objects. This saves performance by sharing the same object over and over rather than creating new objects during run time.

The pool object manager is also an [update object](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Update-Manager#creating-and-adding-update-object). This means the pool object manager is updated by the [base_update_manager](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_update_manager). It is also an [auto setup object](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Update-Manager#auto-setup-objects) as well which means certain setup will be done in the editor mode.

The script is designed in a way that every new pooling object manager type will need to extend from *base_pool*. That way it will be easier to keep the pooling object managers organized and having common parent. This will also help in making sure that new/current pooling object managers can be just dragged and dropped into other scripts and it will work no matter what type of a pooling object manager is used, [SOLID principles](https://en.wikipedia.org/wiki/SOLID).

# Tutorial
- [Tutorial Pool](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Pool)

# Properties
| Type | Name | Default Value |
|:---|:---|:---|
| [COP_PoolHelper](https://github.com/deadlykam/CodeOptPro_Godot/wiki/cop_pool_manager_helper) | [_helper](#cop_poolhelper-_helper) |  |
| [COP_FixedBoolVar](https://github.com/deadlykam/CodeOptPro_Godot/wiki/cop_fixed_bool_var) | [_is_enable_at_start](#cop_fixedboolvar-_is_enable_at_start) |  |
| [Array](https://docs.godotengine.org/en/stable/classes/class_array.html)[[Node](https://docs.godotengine.org/en/stable/classes/class_node.html)] | [_p_objects](#arraynode-_p_objects) |  |
| [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) | [_pool_object_holder](#node-_pool_object_holder) |  |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [_p_index_object](#int-_p_index_object--0) |  |
| [Array](https://docs.godotengine.org/en/stable/classes/class_array.html)[[Node](https://docs.godotengine.org/en/stable/classes/class_node.html)] | [_requests](#arraynode-_requests) |  |
| [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) | [_object_cur](#node-_object_cur) |  |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [_pointer_pool_object](#int-_pointer_pool_object---1) | -1 |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [_is_active](#bool-_is_active--false) | false |

# Methods
| Return Type | Name |
|:---|:---|
| void | [_ready](#void-_ready-)() |
| void | [update](#void-update--float-delta-)( [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) delta ) |
| void | [set_active](#void-set_active--bool-is_enable-)( [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) is_enable ) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [is_active](#bool-is_active-)() |
| void | [auto_setup](#void-auto_setup-)() |
| void | [add_requests](#void-add_requests--node-object-)( [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) object ) |
| void | [_p_setup_object_pool](#void-_p_setup_object_pool-)() |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [_p_is_pool_object](#bool-_p_is_pool_object--node-object-)( [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) object ) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [_p_is_pool_object_available](#bool-_p_is_pool_object_available--node-object-)( [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) object ) |
| [Object](https://docs.godotengine.org/en/stable/classes/class_object.html#class-object) | [_get_pool_object](#object-_get_pool_object-)() |
| void | [_process_request](#void-_process_request--node-object-)( [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) object ) |
| void | [_add_self_to_manager](#void-_add_self_to_manager-)() |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [_is_update_object](#bool-_is_update_object-)() |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [_is_auto_setup_object](#bool-_is_auto_setup_object-)() |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [_is_pool_manager](#bool-_is_pool_manager-)() |

# Property Descriptions
### [COP_PoolHelper](https://github.com/deadlykam/CodeOptPro_Godot/wiki/cop_pool_manager_helper) _helper
This is the property that stores the reference to this pool object manager so that other scripts can use this pool object manager by using the resource reference only. This is helpful in a way that the user do NOT need to go around search for which node object in the scene contains the pool object manager. They can just set the [cop_pool_manager_helper](https://github.com/deadlykam/CodeOptPro_Godot/wiki/cop_pool_manager_helper) resource reference.

**Note:** Any class that contains the word *_helper* means it is the script that stores a reference of itself into the *_helper* properties. Other scripts wanting to use this reference resource should name the property *_manager* or *_manager_somethingelse*. This is just my convention.
***
### [COP_FixedBoolVar](https://github.com/deadlykam/CodeOptPro_Godot/wiki/cop_fixed_bool_var) _is_enable_at_start
This flag enables/disables the pool object manager when the scene starts. If true then the pool manager object will start working when the scene starts. If false then the pool manager object will NOT work when the scene starts.

**Note:** You can also enable/disable the pool object manager during run time by calling the method [set_active()](#void-set_active--bool-is_enable-).
***
### [Array](https://docs.godotengine.org/en/stable/classes/class_array.html)[[Node](https://docs.godotengine.org/en/stable/classes/class_node.html)] _p_objects
These are the pool objects that will be shared and with other scripts. For an object to be considered as a pool object it MUST be child of [Node](https://docs.godotengine.org/en/stable/classes/class_node.html). This means [Node2D](https://docs.godotengine.org/en/stable/classes/class_node2d.html), [Node3D](https://docs.godotengine.org/en/stable/classes/class_node3d.html#class-node3d), [Area3D](https://docs.godotengine.org/en/stable/classes/class_area3d.html) etc. can all be considered as pool object because they all are children of [Node](https://docs.godotengine.org/en/stable/classes/class_node.html).
***
### [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) _pool_object_holder
This is the [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) from which all the pool objects will be loaded into the [_p_objects](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_pool/_edit#arraynode-_p_objects) array. Basically this means that this [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) contains all the pool objects for this pool object manager.
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) _p_index_object = 0
This index is used for populating the [_p_objects](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_pool/_edit#arraynode-_p_objects) array with pool objects.

**Note:** The type for this property is NOT given. This is a mistake and will be fixed in future updates.
***
### [Array](https://docs.godotengine.org/en/stable/classes/class_array.html)[[Node](https://docs.godotengine.org/en/stable/classes/class_node.html)] _requests
This property stores all the pooling requests from other scripts. The request is for sending other scripts a pool object. The pool object manager goes through all the requests till this array is empty. See the method [add_request()](#void-add_requests--node-object-) for more details.
***
### [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) _object_cur
This property stores a request from the [_requests](#arraynode-_requests) array which is later used for processing. By processing it means other logic will use this property to send back the requested pool object to the correct script object. See the method [_process_request()](#void-_process_request--node-object-) for more details.
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) _pointer_pool_object = -1
This is the index which points to the next available pool object. See the method [_get_pool_object()](#object-_get_pool_object-) for more details.
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) _is_active = false
This flag is used to enable/disable the pool object manager. When the flag is true means the pool object manager is enabled. When the flag is false means the pool object manager is disabled. See the method [set_active()](#void-set_active--bool-is_enable-) for more details.
***

# Method Descriptions
### void _ready ()
This is the method where all the setup happens for the pool object manager.

**Note:** If the child classes requires to use the *_ready()* method then make sure the child class calls the parent class', *super* class', *_ready()* method as well. This is to avoid any unwanted results.
***
### void update ( [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) delta )
This is the main method where the logic of the pool object manager works. This method is called per frame or depending on the pool object manager setting.
***
### void set_active ( [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) is_enable )
This method enables/disables the pool object manager. When a true flag is sent then the pool object manager will be enabled. Whan a false flag is sent then the pool object manager will be disabled. This method can be called during runtime.
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) is_active ()
This method checks if the pool object manager is active or NOT. It is checked by the [base_update_manager](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_update_manager) to see if to call the [update()](#void-update--float-delta-) method of the pool object manager.
***
### void auto_setup ()
This method does the auto setup which is done by the [Automation logic](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Update-Manager#auto-setup). In the pool object manager the auto setup will make the [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) holding the script *base_pool* into [_pool_object_holder](#node-_pool_object_holder). Then it will try to find all the pool objects in that [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) and then add them to the [_p_objects](#arraynode-_p_objects) array if any pool object exists.
***
### void add_requests ( [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) object )
This method adds a pool object request. Scripts that wants to get a pool object must call this method. The requesting object must be a child of [Node](https://docs.godotengine.org/en/stable/classes/class_node.html). The *obejct* parameter must be the script requesting for the pool object.
***
### void _p_setup_object_pool ()
This method sets up the pool objects which is it populates the array [_p_objects](#arraynode-_p_objects) with pool objects.
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) _p_is_pool_object ( [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) object )
This method checks if the object is pool object. This method can be overridden by child scripts to give different logic to check if the object is pool object.

**Note:** This method always returns true for *base_pool* script.
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) _p_is_pool_object_available ( [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) object )
This method checks if the pool object is available to be shared. True means available to be shared. False means NOT available to be shared. If NOT available to be shared then the pool object manager will skip this pool object and will come back later to check if the object is available or NOT. This method can be overridden by child scripts to give different logic to check if the pool object is available or NOT.

**Note:** This method always returns true for *base_pool* script.
***
### [Object](https://docs.godotengine.org/en/stable/classes/class_object.html#class-object) _get_pool_object ()
This method gets the available pool object. Everytime this method is called the pointer [_pointer_pool_object](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_pool/_edit#int-_pointer_pool_object---1) will point to the next pool object to return.
***
### void _process_request ( [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) object )
This method process' the request. It will send the first available pool object to the script that requested it first. If a pool object is NOT available then the pool object manager will keep waiting for a pool object to be available for the current request. Basically it uses [FIFO](https://en.wikipedia.org/wiki/FIFO_(computing_and_electronics)#:~:text=In%20computing%20and%20in%20systems,the%20queue%2C%20is%20processed%20first.) process.
***
### void _add_self_to_manager ()
This method adds the pool object manager to the update manager.

**Note:** This method is a stub method and needs to be overridden by the child script if this method is needed by the child script.
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) _is_update_object ()
This method checks if the pool object manager is an update object, which it is, and always returns true. This is needed by the [Automation logic](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Update-Manager#auto-setup) to use duck typing to check if the object is an update object.

**Note:** This method should NOT be overridden or changed because it is used by the [Automation logic](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Update-Manager#auto-setup) to check if the object is an update object.
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) _is_auto_setup_object ()
This method checks if the pool object manager is an [auto setup object](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Update-Manager#auto-setup-objects), which it is, and always returns true. This is needed by the [Automation logic](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Update-Manager#auto-setup) to use duck typing to check if the object is an [auto setup object](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Update-Manager#auto-setup-objects).

**Note:** This method should NOT be overridden or changed because it is used by the [Automation logic](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Update-Manager#auto-setup) to check if the object is an [auto setup object](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Update-Manager#auto-setup-objects).
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) _is_pool_manager ()
This method checks if the object is a pool object manager, which it is, and always returns true. This method is needed for duck typing check and should NOT be overridden or changed.
***