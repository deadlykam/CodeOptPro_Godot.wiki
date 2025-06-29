**Class Name:** COP_ObserverColor

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

# Description
[cop_observer_color](https://github.com/deadlykam/CodeOptPro_Godot/blob/47239591279de66089140ba3ee93fafaa638134a/addons/kamran_wali/code_opt_pro/scripts/resources/observers/cop_observer_color.gd) class stores and shares the reference to a [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) type. When the value has been changed then the changed value will also be emitted to its observers through the callables in the [Singal](https://docs.godotengine.org/en/stable/classes/class_signal.html). This class works as the [Observer Pattern](https://en.wikipedia.org/wiki/Observer_pattern). The value can NOT be set during editor mode but it can ONLY be set during run time.

# Tutorial
- [Tutorial Variable Creator](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Variable-Creator)

# Properties
| Type | Name | Default Value |
|:---|:---|:---|
| [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) | [_value](#color-_value) |  |

# Methods
| Return Type | Name |
|:---|:---|
| [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) | [get_value](#color-get_value-)() |
| [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) | [get_value_emit](#color-get_value_emit-)() |
| void | [set_value](#void-set_value--color-value-)( [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) value ) |
| void | [set_value_emit](#void-set_value_emit--color-value-)( [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) value ) |
| void | [disconnect_all](#void-disconnect_all-)() |

# Signals
### value_changed ( [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) value )
Emitted when the [_value](#color-_value) has been changed through the method [set_value_emit()](#void-set_value_emit--color-value-).
***

# Property Descriptions
### [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) _value
The stored value that will be sent to obeservers when ever this value changes through the method [set_value_emit()](#void-set_value_emit--color-value-). This value is also emitted to observers when the method [get_value_emit()](#color-get_value_emit-) is called. You can also get/set the value without the need for emitting by calling the methods [get_value()](#color-get_value-) or [set_value()](#void-set_value--color-value-)
***

# Method Descriptions
### [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) get_value ()
This method returns the [_value](#color-_value) without emitting to the observers.
***
### [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) get_value_emit ()
This method returns the [_value](#color-_value) and emits it to the observers.
***
### void set_value ( [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) value )
This method sets the [_value](#color-_value) without emitting to the obserers.
***
### void set_value_emit ( [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) value )
This method sets the [_value](#color-_value) and emits it to the observers.
***
### void disconnect_all ()
This method removes/disconnects all the connected callable objects from the [Signal](https://docs.godotengine.org/en/stable/classes/class_signal.html) [value_changed](#value_changed--color-value-).
***