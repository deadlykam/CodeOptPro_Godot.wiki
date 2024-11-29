**Class Name:** COP_ObserverFloat

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

# Description
[cop_observer_float](https://github.com/deadlykam/CodeOptPro_Godot/blob/2b9efd75b1852d9acf2db82800a48144c66d3092/addons/kamran_wali/code_opt_pro/scripts/resources/observers/cop_observer_float.gd) class stores and shares the reference to a [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) type. When the value has been changed then the changed value will also be emitted to its observers through the callables in the [Singal](https://docs.godotengine.org/en/stable/classes/class_signal.html). This class works as the [Observer Pattern](https://en.wikipedia.org/wiki/Observer_pattern). The value can NOT be set during editor mode but it can ONLY be set during run time.

# Tutorial
- [Tutorial Variable Creator](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Variable-Creator)

# Properties
| Type | Name | Default Value |
|:---|:---|:---|
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) | [_value](#float-_value) |  |

# Methods
| Return Type | Name |
|:---|:---|
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) | [get_value](#float-get_value-)() |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) | [get_value_emit](#float-get_value_emit-)() |
| void | [set_value](#void-set_value--float-value-)( [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) value ) |
| void | [set_value_emit](#void-set_value_emit--float-value-)( [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) value ) |
| void | [disconnect_all](#void-disconnect_all-)() |

# Signals
### value_changed ( [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) value )
Emitted when the [_value](#float-_value) has been changed through the method [set_value_emit()](#void-set_value_emit--float-value-).
***

# Property Descriptions
### [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) _value
The stored value that will be sent to obeservers when ever this value changes through the method [set_value_emit()](#void-set_value_emit--float-value-). This value is also emitted to observers when the method [get_value_emit()](#float-get_value_emit-) is called. You can also get/set the value without the need for emitting by calling the methods [get_value()](#float-get_value-) or [set_value()](#void-set_value--float-value-).
***

# Method Descriptions
### [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) get_value ()
This method returns the [_value](#float-_value) without emitting to the observers.
***
### [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) get_value_emit ()
This method returns the [_value](#float-_value) and emits it to the observers.
***
### void set_value ( [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) value )
This method sets the [_value](#float-_value) without emitting to the obserers.
***
### void set_value_emit ( [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) value )
This method sets the [_value](#float-_value) and emits it to the observers.
***
### void disconnect_all ()
This method removes/disconnects all the connected callable objects from the [Signal](https://docs.godotengine.org/en/stable/classes/class_signal.html) [value_changed](#value_changed--float-value-).
***