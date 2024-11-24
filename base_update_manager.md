Class Name: COP_UpdateManager

**Inherits:** [Node](https://docs.godotengine.org/en/stable/classes/class_node.html)

**Inherited By:** [physics_process_manager_local](https://github.com/deadlykam/CodeOptPro_Godot/wiki/physics_process_manager_local), [process_manager_local](https://github.com/deadlykam/CodeOptPro_Godot/wiki/process_manager_local)

Base class for all custom update manager objects.

# Description
_base_update_manager_ is the parent/base class for all the custom update manager scripts in the tool/plugin [CodeOptPro](https://github.com/deadlykam/CodeOptPro_Godot). The script is designed in a way that every new update manager type will need to extend from _base_update_manager_. That way it will be easier to keep the update managers organized and having common parent. This will also help in making sure that new/current update managers can be just dragged and dropped into other scripts and it will work no matter what type of an update manager is used, [SOLID principles](https://en.wikipedia.org/wiki/SOLID).

This script is one of the most powerful feature in [CodeOptPro](https://github.com/deadlykam/CodeOptPro_Godot). It allows you to use custom update to update your script, which is the *_process(delta)* and *_physics_process(delta)*. This custom update allows you to share one *_process(delta)* or *_physics_process(delta)* method with many scripts. This in turn saves lot of performance issue as one script is handling the call for processes.

This script calls the *_ready()* method. So if you extend this script and need to call the *_ready()* method then make sure to call the super class', this class, *_ready()* method.

# Tutorials
TODO: Give links

# Properties
| Type | Name | Default Value |
|:---|:---|:---|

# Methods
| Return Type | Name |
|:---|:---|

# Property Descriptions
### [Array](https://docs.godotengine.org/en/stable/classes/class_array.html)[[Node](https://docs.godotengine.org/en/stable/classes/class_node.html)] _objects
This array contains all the objects whose update methods will be called in the update loop/frame. You can add them manually or read the tutorial on how to automatically add update objects to the array.
TODO: Link all the objects here especially to the tutorials.
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) _num_update = 1
Number of objects whose update methods will be called per frame. Minimum value is 1.
Example: If the value is set to 10 then 10 objects will be updated per frame.
***
### [COP_FixedBoolVar](https://github.com/deadlykam/CodeOptPro_Godot/wiki/COP_FixedBoolVar) _is_set_num_update
This flag enables/disables auto number of update setup. If true then number of update will be set automatically. If null or false then the user needs to give value to the [_num_update](#int-_num_update--1).
***
### [Array](https://docs.godotengine.org/en/stable/classes/class_array.html)[[Node](https://docs.godotengine.org/en/stable/classes/class_node.html)] _remove_objects
An array containing all the objects to remove from [_objects](#arraynode-_objects).
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) _pointer = 0
A pointer that points to an object in [_objects](#arraynode-_objects) to update. Basically this pointer goes through all the objects to update them.
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) _index_update = 0
The counter that updates the number of objects defined by [_actual_num_update](#int-_actual_num_update--0).
***
### [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) _time_delta = 0.0
The delta value for this update manager. For more information check out the method [_calculate_time_delta()]().
TODO: Give link
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) _actual_num_update = 0
This is the actual number of objects that will be updated. For more information check out the method [_validate_num_update()]().
TODO: Give link
***

# Method Descriptions
### void add_object ( [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) object)
This method adds an object to the [_objects](#arraynode-_objects) array to be updated per frame. This method can also be called during run time.
***

TODO: Continue adding all the methods. Starting with the public ones first.