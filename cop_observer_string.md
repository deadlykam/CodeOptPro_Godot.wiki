**Class Name:** COP_ObserverString

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

# Description
[cop_observer_string](https://github.com/deadlykam/CodeOptPro_Godot/blob/2b9efd75b1852d9acf2db82800a48144c66d3092/addons/kamran_wali/code_opt_pro/scripts/resources/observers/cop_observer_string.gd) class stores and shares the reference to a [String](https://docs.godotengine.org/en/stable/classes/class_string.html) type. When the value has been changed then the changed value will also be emitted to its observers through the callables in the [Singal](https://docs.godotengine.org/en/stable/classes/class_signal.html). This class works as the [Observer Pattern](https://en.wikipedia.org/wiki/Observer_pattern). The value can NOT be set during editor mode but it can ONLY be set during run time.

# Tutorial
- [Tutorial Variable Creator](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Variable-Creator)

# Properties
| Type | Name | Default Value |
|:---|:---|:---|
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [_value](#string-_value) |  |

# Methods
| Return Type | Name |
|:---|:---|
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_value](#string-get_value-)() |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [get_value_emit](#string-get_value_emit-)() |
| void | [set_value](#void-set_value--string-value-)( [String](https://docs.godotengine.org/en/stable/classes/class_string.html) value ) |
| void | [set_value_emit](#void-set_value_emit--string-value-)( [String](https://docs.godotengine.org/en/stable/classes/class_string.html) value ) |
| void | [disconnect_all](#void-disconnect_all-)() |

# Signals
### value_changed ( [String](https://docs.godotengine.org/en/stable/classes/class_string.html) value )
Emitted when the [_value](#string-_value) has been changed through the method [set_value_emit()](#void-set_value_emit--string-value-).
***

# Property Descriptions
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) _value
The stored value that will be sent to obeservers when ever this value changes through the method [set_value_emit()](#void-set_value_emit--string-value-). This value is also emitted to observers when the method [get_value_emit()](#string-get_value_emit-) is called. You can also get/set the value without the need for emitting by calling the methods [get_value()](#string-get_value-) or [set_value()](#void-set_value--string-value-)
***

# Method Descriptions
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_value ()
This method returns the [_value](#string-_value) without emitting to the observers.
***
### [String](https://docs.godotengine.org/en/stable/classes/class_string.html) get_value_emit ()
This method returns the [_value](#string-_value) and emits it to the observers.
***
### void set_value ( [String](https://docs.godotengine.org/en/stable/classes/class_string.html) value )
This method sets the [_value](#string-_value) without emitting to the obserers.
***
### void set_value_emit ( [String](https://docs.godotengine.org/en/stable/classes/class_string.html) value )
This method sets the [_value](#string-_value) and emits it to the observers.
***
### void disconnect_all ()
This method removes/disconnects all the connected callable objects from the [Signal](https://docs.godotengine.org/en/stable/classes/class_signal.html) [value_changed](#value_changed--string-value-).
***