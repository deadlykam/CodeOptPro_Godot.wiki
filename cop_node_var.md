**Class Name:** COP_NodeVar

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

# Description
[cop_node_var](https://github.com/deadlykam/CodeOptPro_Godot/blob/2b9efd75b1852d9acf2db82800a48144c66d3092/addons/kamran_wali/code_opt_pro/scripts/resources/vars/cop_node_var.gd) class stores and shares the reference for a [Node](https://docs.godotengine.org/en/stable/classes/class_node.html#class-node) type. The stored value can be changed during run time through scripts. It can NOT be set during editor mode.

# Tutorial
- [Tutorial Variable Creator](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Variable-Creator)

# Properties
| Type | Name | Default Value |
|:---|:---|:---|
| [Node](https://docs.godotengine.org/en/stable/classes/class_node.html#class-node) | [_value](#node-_value) |  |

# Methods
| Return Type | Name |
|:---|:---|
| [Node](https://docs.godotengine.org/en/stable/classes/class_node.html#class-node) | [get_value](#node-get_value-)() |
| void | [set_value](#void-set_value--node-value-)( [Node](https://docs.godotengine.org/en/stable/classes/class_node.html#class-node) value ) |

# Property Descriptions
### [Node](https://docs.godotengine.org/en/stable/classes/class_node.html#class-node) _value
The stored value that will be shared through the method [get_value()](#node-get_value-). This value can also be changed during runtime through the method [set_value()](#void-set_value--node-value-).

**Note:** This value can NOT have a pre-defined value when the application starts. It can only be set through script.
***

# Method Descriptions
### [Node](https://docs.godotengine.org/en/stable/classes/class_node.html#class-node) get_value ()
This method returns the stored [_value](#node-_value).

**Note:** To get the stored value you MUST call this method. Do NOT call the [_value](#node-_value) directly as that may give unwanted results.
***
### void set_value ( [Node](https://docs.godotengine.org/en/stable/classes/class_node.html#class-node) value )
This method sets the stored [_value](#node-_value).

**Note:** To set the stored value you MUST call this method. Do NOT call [_value](#node-_value). directly as that may give unwanted results.
***