**Class Name:** COP_Node3DVar

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

# Description
[cop_node3D_var](https://github.com/deadlykam/CodeOptPro_Godot/blob/2b9efd75b1852d9acf2db82800a48144c66d3092/addons/kamran_wali/code_opt_pro/scripts/resources/vars/cop_node3D_var.gd) class stores and shares the reference for a [Node3D](https://docs.godotengine.org/en/stable/classes/class_node3d.html) type. The stored value can be changed during run time through scripts. It can NOT be set during editor mode.

# Tutorial
- [Tutorial Variable Creator](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Variable-Creator)

# Properties
| Type | Name | Default Value |
|:---|:---|:---|
| [Node3D](https://docs.godotengine.org/en/stable/classes/class_node3d.html) | [_value](#node3d-_value) |  |

# Methods
| Return Type | Name |
|:---|:---|
| [Node3D](https://docs.godotengine.org/en/stable/classes/class_node3d.html) | [get_value](#node3d-get_value-)() |
| void | [set_value](#void-set_value--node3d-value-)( [Node3D](https://docs.godotengine.org/en/stable/classes/class_node3d.html) value ) |

# Property Descriptions
### [Node3D](https://docs.godotengine.org/en/stable/classes/class_node3d.html) _value
The stored value that will be shared through the method [get_value()](#node3d-get_value-). This value can also be changed during runtime through the method [set_value()](#void-set_value--node3d-value-).

**Note:** This value can NOT have a pre-defined value when the application starts. It can only be set through script.
***

# Method Descriptions
### [Node3D](https://docs.godotengine.org/en/stable/classes/class_node3d.html) get_value ()
This method returns the stored [_value](#node3d-_value).

**Note:** To get the stored value you MUST call this method. Do NOT call the [_value](#node3d-_value) directly as that may give unwanted results.
***
### void set_value ( [Node3D](https://docs.godotengine.org/en/stable/classes/class_node3d.html) value )
This method sets the stored [_value](#node3d-_value).

**Note:** To set the stored value you MUST call this method. Do NOT call [_value](#node3d-_value). directly as that may give unwanted results.
***