**Class Name:** COP_ObserverInt

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

# Description
[cop_observer_int](https://github.com/deadlykam/CodeOptPro_Godot/blob/2b9efd75b1852d9acf2db82800a48144c66d3092/addons/kamran_wali/code_opt_pro/scripts/resources/observers/cop_observer_int.gd) class stores and shares the reference to a [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) type. When the value has been changed then the changed value will also be emitted to its observers through the callables in the [Singal](https://docs.godotengine.org/en/stable/classes/class_signal.html). This class works as the [Observer Pattern](https://en.wikipedia.org/wiki/Observer_pattern). The value can NOT be set during editor mode but it can ONLY be set during run time.

# Tutorial
- [Tutorial Variable Creator](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Variable-Creator)

# Properties
| Type | Name | Default Value |
|:---|:---|:---|
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [_value](#int-_value) |  |

# Methods
| Return Type | Name |
|:---|:---|
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [get_value](#int-get_value-)() |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [get_value_emit](#int-get_value_emit-)() |
| void | [set_value](#void-set_value--int-value-)( [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) value ) |
| void | [set_value_emit](#void-set_value_emit--int-value-)( [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) value ) |
| void | [disconnect_all](#void-disconnect_all-)() |

# Signals
### value_changed ( [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) value )
Emitted when the [_value](#int-_value) has been changed through the method [set_value_emit()](#void-set_value_emit--int-value-).
***

# Property Descriptions
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) _value
The stored value that will be sent to obeservers when ever this value changes through the method [set_value_emit()](#void-set_value_emit--int-value-). This value is also emitted to observers when the method [get_value_emit()](#int-get_value_emit-) is called. You can also get/set the value without the need for emitting by calling the methods [get_value()](#int-get_value-) or [set_value()](#void-set_value--int-value-)
***

# Method Descriptions
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) get_value ()
This method returns the [_value](#int-_value) without emitting to the observers.
***
### [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) get_value_emit ()
This method returns the [_value](#int-_value) and emits it to the observers.
***
### void set_value ( [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) value )
This method sets the [_value](#int-_value) without emitting to the obserers.
***
### void set_value_emit ( [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) value )
This method sets the [_value](#int-_value) and emits it to the observers.
***
### void disconnect_all ()
This method removes/disconnects all the connected callable objects from the [Signal](https://docs.godotengine.org/en/stable/classes/class_signal.html) [value_changed](#value_changed--int-value-).
***