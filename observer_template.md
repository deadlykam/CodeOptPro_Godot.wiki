**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

[Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) template script for creating new _observer_ types.

# Description
[observer_template](https://github.com/deadlykam/CodeOptPro_Godot/blob/2b9efd75b1852d9acf2db82800a48144c66d3092/addons/kamran_wali/code_opt_pro/script_templates/Resource/observer_template.gd) is a [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) template script. You can use this template script to create new scripts/objects that will act as an _observer_. These scripts basically stores and shares the reference to a value. Also when the value has been changed then the changed value will also be emitted to its observers through the callables in the [Singal](https://docs.godotengine.org/en/stable/classes/class_signal.html). This class works as the [Observer Pattern](https://en.wikipedia.org/wiki/Observer_pattern). The value can NOT be set during editor mode but it can ONLY be set during run time. Example of _observers_ scripts are [cop_observer_bool](https://github.com/deadlykam/CodeOptPro_Godot/wiki/cop_observer_bool), [cop_observer_float](https://github.com/deadlykam/CodeOptPro_Godot/wiki/cop_observer_float) and [cop_observer_int](https://github.com/deadlykam/CodeOptPro_Godot/wiki/cop_observer_int).

**Note:** Make sure to give a unique class name for the new script so that you can create it in the editor.

# Tutorial
- [Tutorial Variable Creator - Observers](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Variable-Creator#observers)

# Properties
| Type | Name | Default Value |
|:---|:---|:---|
| untype | [_value](#untype-_value) |  |

# Methods
| Return Type | Name |
|:---|:---|
| untype | [get_value](#untype-get_value-)() |
| untype | [get_value_emit](#untype-get_value_emit-)() |
| void | [set_value](#void-set_value--untype-value-)( untype value ) |
| void | [set_value_emit](#void-set_value_emit--untype-value-)( untype value ) |
| void | [disconnect_all](#void-disconnect_all-)() |

# Signals
### value_changed ( untype value )
Emitted when the [_value](#untype-_value) has been changed through the method [set_value_emit()](#void-set_value_emit--untype-value-). The parameter for the signal is untype. So make sure to give the type of the _value_ parameter same as the property [_value](#untype-_value) type. If NOT then every time this signal is emitted it will then throw an error.
***

# Property Descriptions
### untype _value
The stored value that will be sent to observers when ever this value changes through the method [set_value_emit()](#void-set_value_emit--untype-value-). This value is also emitted to observers when the method [get_value_emit()](#untype-get_value_emit-) is called. You can also get/set the value without the need for emitting by calling the methods [get_value()](#untype-get_value-) or [set_value()](#void-set_value--untype-value-) respectively.
**Note:** This property is untype so make sure to set the type for the property.
***

# Method Descriptions
### untype get_value ()
This method returns the [_value](#value_changed--untype-value-) without emitting to the observers. The return type is untype. So make sure to give the return type same as the [_value's](#value_changed--untype-value-) type. If NOT done so then this script will throw errors whenever this method is called.
***
### untype get_value_emit ()
This method returns the [_value](#value_changed--untype-value-) and emits it to the observers. The return type is untype. So make sure to give the return type same as the [_value's](#value_changed--untype-value-) type. If NOT done so then this script will throw errors whenever this method is called.
***
### void set_value ( untype value )
This method sets the [_value](#value_changed--untype-value-) without emitting to the observers. The parameter _value_ is untype. So make sure the type of this parameter is same as the [_value's](#value_changed--untype-value-) type. If NOT then this method will throw errors whenever it is called.
***
### void set_value_emit ( untype value )
This method sets the [_value](#value_changed--untype-value-) and emits it to the observers. The parameter _value_ is untype. So make sure the type of this parameter is same as the [_value's](#value_changed--untype-value-) type. If NOT then this method will throw errors whenever it is called.
***
### void disconnect_all ()
This method removes/disconnects all the connected callable objects from the [Signal](https://docs.godotengine.org/en/stable/classes/class_signal.html) [value_changed](#value_changed--untype-value-).
***