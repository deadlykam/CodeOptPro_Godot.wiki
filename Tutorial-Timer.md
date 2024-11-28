# Tutorial Timer
Even though Godot has a [Countdown Timer](https://docs.godotengine.org/en/stable/classes/class_timer.html) there are certain functionality that are missing which would help a lot. So I added a [Timer Countdown](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_timer) feature. The script does as the name suggests which is it count downs to 0. This timer also calculates the [normal](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_timer#float-normalized-) value for the count down which may help later to sync up some other logic or features of yours.

To use the [Timer Countdown](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_timer) feature you must first add a [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) and then add the script called [timer_countdown.gd](https://github.com/deadlykam/CodeOptPro_Godot/wiki/timer_countdown) or [timer_countdown_time.gd](https://github.com/deadlykam/CodeOptPro_Godot/wiki/timer_countdown_time). Both are same but the only difference is that for [timer_countdown.gd](https://github.com/deadlykam/CodeOptPro_Godot/wiki/timer_countdown) you need to provide the time through script where as for [timer_countdown_time.gd](https://github.com/deadlykam/CodeOptPro_Godot/wiki/timer_countdown_time) you can provide the time as [COP_FixedFloatVar](https://github.com/deadlykam/CodeOptPro_Godot/wiki/cop_fixed_float_var) in the inspector. For the example below we will be using [timer_countdown_time.gd](https://github.com/deadlykam/CodeOptPro_Godot/wiki/timer_countdown_time). You can either drag and drop the script from *addons -> kamran_wali -> code_opt_pro -> scripts -> timers -> [timer_countdown_time.gd](https://github.com/deadlykam/CodeOptPro_Godot/wiki/timer_countdown_time)* or click the drop down button under the Script tab and select Quick Load and then just type **timer_countdown_time** to get it. Once you have added the [Timer Countdown](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_timer) then you must provide a [COP_FixedFloatVar](https://github.com/deadlykam/CodeOptPro_Godot/wiki/cop_fixed_float_var) resource to the field [Time Seconds](https://github.com/deadlykam/CodeOptPro_Godot/wiki/timer_countdown_time#cop_fixedfloatvar-_time_seconds) which must have a value greater than 0.0. The value provided here are in seconds. Now in your main script create an export var with type [COP_BaseTimer](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_timer).
```
SomeScript.gd
extends Node
@export var timer: COP_BaseTimer
```
Finally you must call the **void [update_timer](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_timer#void-update_timer--float-delta-) ( [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) delta )** function to start the timer countdown. This function can be called in either [_process(delta)](https://docs.godotengine.org/en/stable/classes/class_node.html#class-node-private-method-process) or [_physics_process(delta)](https://docs.godotengine.org/en/stable/classes/class_node.html#class-node-private-method-physics-process). Also the delta value must be provided. If you multiply the delta value with more than 1 then the countdown will happen faster than 1 second and if you multiply the delta value with less than 1 then the countdown will happen slower than 1 second. Example:

For [_process(delta)](https://docs.godotengine.org/en/stable/classes/class_node.html#class-node-private-method-process)
```
SomeScript.gd
extends Node
@export var timer: COP_BaseTimer

func _ready() -> void:
  timer.reset_timer() # Resetting the timer at start

func _process(delta) -> void:
  if !timer.is_timer_done: # Checking if timer is NOT done only then will update the timer
    timer.update_timer(delta) # If only delta is passed then the countdown will be every 1 second. Any value else will be multiple of it.
```

For [_physics_process(delta)](https://docs.godotengine.org/en/stable/classes/class_node.html#class-node-private-method-physics-process)
```
SomeScript.gd
extends Node
@export var timer: COP_BaseTimer

func _ready() -> void:
  timer.reset_timer() # Resetting the timer at start

func _physics_process(delta) -> void:
  if !timer.is_timer_done: # Checking if timer is NOT done only then will update the timer
    timer.update_timer(delta) # If only delta is passed then the countdown will be every 1 second. Any value else will be multiple of it.
```

I will briefly explain what each of the method does in [base_timer.gd](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_timer) which is the blue-print for all timer scritps:
1. void [set_time](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_timer#void-set_time--float-time_seconds-)( [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) time_seconds ) - This method sets a new time second for the timer and overrides the provided time in the export.
2. void [stop_timer](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_timer#void-stop_timer-)() - This method checks if the timer is done counting down.
3. [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) [normalized](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_timer#float-normalized-)() - This method gets the normalized value of the timer which is within the range of 0.0 to 1.0.
4. [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) [get_current_time_seconds](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_timer#float-get_current_time_seconds-)() - This method gets the current countdown time of the timer.
5. void [reset_timer](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_timer#void-reset_timer-)() - This method resets the timer for countdown.
6. void [stop_timer](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_timer#void-stop_timer-)() - This method stops the timer countdown.
7. [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) [get_time_seconds](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_timer#float-get_time_seconds-)() - This method gets the max time or the set time for the timer.
8. void [update_timer](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_timer#void-update_timer--float-delta-)( [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) delta ) - This method updates the timer countdown.
***