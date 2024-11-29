**Class Name:** COP_Camera2DVar

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

# Description
[cop_camera2D_var](https://github.com/deadlykam/CodeOptPro_Godot/blob/2b9efd75b1852d9acf2db82800a48144c66d3092/addons/kamran_wali/code_opt_pro/scripts/resources/vars/cop_camera2D_var.gd) class stores and shares the reference for a [Camera2D](https://docs.godotengine.org/en/stable/classes/class_camera2d.html) type. The stored value can be changed during run time through scripts. It can NOT be set during editor mode.

# Tutorial
- [Tutorial Variable Creator](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Variable-Creator)

# Properties
| Type | Name | Default Value |
|:---|:---|:---|
| [Camera2D](https://docs.godotengine.org/en/stable/classes/class_camera2d.html) | [_value](#camera2d-_value) |  |

# Methods
| Return Type | Name |
|:---|:---|
| [Camera2D](https://docs.godotengine.org/en/stable/classes/class_camera2d.html) | [get_value](#camera2d-get_value-)() |
| void | [set_value](#void-set_value--camera2d-value-)( [Camera2D](https://docs.godotengine.org/en/stable/classes/class_camera2d.html) value ) |

# Property Descriptions
### [Camera2D](https://docs.godotengine.org/en/stable/classes/class_camera2d.html) _value
The stored value that will be shared through the method [get_value()](#camera2d-get_value-). This value can also be changed during runtime through the method [set_value()](#void-set_value--camera2d-value-).

**Note:** This value can NOT have a pre-defined value when the application starts. It can only be set through script.
***

# Method Descriptions
### [Camera2D](https://docs.godotengine.org/en/stable/classes/class_camera2d.html) get_value ()
This method returns the stored [_value](#camera2d-_value).

**Note:** To get the stored value you MUST call this method. Do NOT call the [_value](#camera2d-_value) directly as that may give unwanted results.
***
### void set_value ( [Camera2D](https://docs.godotengine.org/en/stable/classes/class_camera2d.html) value )
This method sets the stored [_value](#camera2d-_value).

**Note:** To set the stored value you MUST call this method. Do NOT call [_value](#camera2d-_value). directly as that may give unwanted results.
***