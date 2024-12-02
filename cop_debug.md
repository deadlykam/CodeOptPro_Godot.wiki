**Class Name:** COP_Debug

Debugger to help print debugs.

# Description
[cop_debug](https://github.com/deadlykam/CodeOptPro_Godot/blob/2b9efd75b1852d9acf2db82800a48144c66d3092/addons/kamran_wali/code_opt_pro/scripts/debugs/cop_debug.gd) is a static class that helps with printing different type of debugs. Since this is a static class you can call the methods directly.

# Tutorials
- [Tutorial Debug](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Debug)

# Methods
| Return Type | Name |
|:---|:---|
| void | [print_script](#void-print_script--object-object-string-message-)( [Object](https://docs.godotengine.org/en/stable/classes/class_object.html) object, [String](https://docs.godotengine.org/en/stable/classes/class_string.html) message ) |
| void | [print_node](#void-print_node--node-object-string-message-)( [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) object, [String](https://docs.godotengine.org/en/stable/classes/class_string.html) message ) |
| void | [print_resource](#void-print_resource--resource-object-string-message-)( [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) object, [String](https://docs.godotengine.org/en/stable/classes/class_string.html) message ) |
| void | [print_object](#void-print_object--object-object-string-message-)( [Object](https://docs.godotengine.org/en/stable/classes/class_object.html) object, [String](https://docs.godotengine.org/en/stable/classes/class_string.html) message ) |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_script_log](#string-get_script_log--object-object-string-message-)( [Object](https://docs.godotengine.org/en/stable/classes/class_object.html) object, [String](https://docs.godotengine.org/en/stable/classes/class_string.html) message ) |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_node_log](#string-get_node_log--node-object-string-message-)( [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) object, [String](https://docs.godotengine.org/en/stable/classes/class_string.html) message ) |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_resource_log](#string-get_resource_log--resource-object-string-message-)( [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) object, [String](https://docs.godotengine.org/en/stable/classes/class_string.html) message ) |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_object_log](#string-get_object_log--object-object-string-message-)( [Object](https://docs.godotengine.org/en/stable/classes/class_object.html) object, [String](https://docs.godotengine.org/en/stable/classes/class_string.html) message ) |

# Method Descriptions
### void print_script ( [Object](https://docs.godotengine.org/en/stable/classes/class_object.html) object, [String](https://docs.godotengine.org/en/stable/classes/class_string.html) message )
This method prints the log message and the script name.

**Note:** If the object provided does NOT have a script or is NOT a script then the method will print an error.
***
### void print_node ( [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) object, [String](https://docs.godotengine.org/en/stable/classes/class_string.html) message )
This method prints the log message and the node name.
***
### void print_resource ( [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) object, [String](https://docs.godotengine.org/en/stable/classes/class_string.html) message )
This method prints the log message and the resource name.

**Note:** If the object provided is NOT a [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) then the method will print an error.
***
### void print_object ( [Object](https://docs.godotengine.org/en/stable/classes/class_object.html) object, [String](https://docs.godotengine.org/en/stable/classes/class_string.html) message )
This method prints the log message and the object name and ID
***
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_script_log ( [Object](https://docs.godotengine.org/en/stable/classes/class_object.html) object, [String](https://docs.godotengine.org/en/stable/classes/class_string.html) message )
This method returns the script log.
***
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_node_log ( [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) object, [String](https://docs.godotengine.org/en/stable/classes/class_string.html) message )
This method returns the Node log.
***
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_resource_log ( [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) object, [String](https://docs.godotengine.org/en/stable/classes/class_string.html) message )
This method returns the resource log.
***
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_object_log ( [Object](https://docs.godotengine.org/en/stable/classes/class_object.html) object, [String](https://docs.godotengine.org/en/stable/classes/class_string.html) message )
This method returns the object log.
***