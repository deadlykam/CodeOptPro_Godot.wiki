**Class Name:** COP_ObserverAction

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

# Description
[cop_observer_action](https://github.com/deadlykam/CodeOptPro_Godot/blob/2b9efd75b1852d9acf2db82800a48144c66d3092/addons/kamran_wali/code_opt_pro/scripts/resources/observers/cop_observer_action.gd) class emits the stored [Signal](https://docs.godotengine.org/en/stable/classes/class_signal.html). So any callables connected to this [Signal](https://docs.godotengine.org/en/stable/classes/class_signal.html) will be emitted. The [Signal](https://docs.godotengine.org/en/stable/classes/class_signal.html) is shared by reference.

# Tutorial
- [Tutorial Variable Creator](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Variable-Creator)

# Methods
| Return Type | Name |
|:---|:---|
| void | [action](#void-action-)() |
| void | [disconnect_all](#void-disconnect_all-)() |

# Signals
### action_changed ()
Emitted when the method [action()](#void-action-) is called. You can directly connect a callable to this [Signal](https://docs.godotengine.org/en/stable/classes/class_signal.html) through script.
***

# Method Descriptions
### void action ()
This method emits the [Signal](https://docs.godotengine.org/en/stable/classes/class_signal.html) [action_changed](#action_changed-).
***
### void disconnect_all ()
This method removes/disconnects all the connected callable objects from the [Signal](https://docs.godotengine.org/en/stable/classes/class_signal.html) [action_changed](#action_changed-).
***