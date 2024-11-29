**Class Name:** COP_ObserverVector2

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

# Description
[cop_observer_vector2](https://github.com/deadlykam/CodeOptPro_Godot/blob/2b9efd75b1852d9acf2db82800a48144c66d3092/addons/kamran_wali/code_opt_pro/scripts/resources/observers/cop_observer_vector2.gd) class stores and shares the reference to a [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) type. When the value has been changed then the changed value will also be emitted to its observers through the callables in the [Singal](https://docs.godotengine.org/en/stable/classes/class_signal.html). This class works as the [Observer Pattern](https://en.wikipedia.org/wiki/Observer_pattern). The value can NOT be set during editor mode but it can ONLY be set during run time.

# Tutorial
- [Tutorial Variable Creator](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Variable-Creator)

# Properties
| Type | Name | Default Value |
|:---|:---|:---|
| [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) | [_value](#vector2-_value) |  |

# Methods
| Return Type | Name |
|:---|:---|
| [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) | [get_value](#vector2-get_value-)() |
| [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) | [get_value_emit](#vector2-get_value_emit-)() |
| void | [set_value](#void-set_value--vector2-value-)( [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) value ) |
| void | [set_value_emit](#void-set_value_emit--vector2-value-)( [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) value ) |
| void | [disconnect_all](#void-disconnect_all-)() |

# Signals
### value_changed ( [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) value )
Emitted when the [_value](#vector2-_value) has been changed through the method [set_value_emit()](#void-set_value_emit--vector2-value-).
***

# Property Descriptions
### [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) _value
The stored value that will be sent to obeservers when ever this value changes through the method [set_value_emit()](#void-set_value_emit--vector2-value-). This value is also emitted to observers when the method [get_value_emit()](#vector2-get_value_emit-) is called. You can also get/set the value without the need for emitting by calling the methods [get_value()](#vector2-get_value-) or [set_value()](#void-set_value--vector2-value-)
***

# Method Descriptions
### [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) get_value ()
This method returns the [_value](#vector2-_value) without emitting to the observers.
***
### [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) get_value_emit ()
This method returns the [_value](#vector2-_value) and emits it to the observers.
***
### void set_value ( [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) value )
This method sets the [_value](#vector2-_value) without emitting to the obserers.
***
### void set_value_emit ( [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) value )
This method sets the [_value](#vector2-_value) and emits it to the observers.
***
### void disconnect_all ()
This method removes/disconnects all the connected callable objects from the [Signal](https://docs.godotengine.org/en/stable/classes/class_signal.html) [value_changed](#value_changed--vector2-value-).
***