**Inherits:** [base_timer](https://github.com/deadlykam/CodeOptPro_Godot/wiki/base_timer)

**Inherited By:** [timer_countdown_time](https://github.com/deadlykam/CodeOptPro_Godot/wiki/timer_countdown_time)

# Description
[timer_countdown](https://github.com/deadlykam/CodeOptPro_Godot/blob/2b9efd75b1852d9acf2db82800a48144c66d3092/addons/kamran_wali/code_opt_pro/scripts/timers/timer_countdown.gd) is the script that counts down from a given second to 0.

# Tutorial
- [Tutorial Timer](https://github.com/deadlykam/CodeOptPro_Godot/wiki/Tutorial-Timer)

# Properties
| Type | Name | Default Value |
|:---|:---|:---|
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) | [_time_set](#float-_time_set) |  |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) | [_time_current](#float-_time_current) |  |

# Methods
| Return Type | Name |
|:---|:---|
| void | [set_time](#void-set_time--float-time_seconds-)( [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) time_seconds ) |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [is_timer_done](#bool-is_timer_done-)() |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) | [normalized](#float-normalized-)() |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) | [get_current_time_seconds](#float-get_current_time_seconds-)() |
| void | [reset_timer](#void-reset_timer-)() |
| void | [stop_timer](#void-stop_timer-)() |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) | [get_time_seconds](#float-get_time_seconds-)() |
| void | [update_timer](#void-update_timer--float-delta-)([float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) delta) |

# Property Descriptions
### [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) _time_set
This property stores the main maximum time given to this script.

**Note:** The time is stored in seconds.
***
### [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float ) _time_current
This property is the time that will count down to 0

**Note:** The count down time is done in seconds.
***

# Method Descriptions
### void set_time ( [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) time_seconds )
This method sets/overrides the timer's time. Both [_time_set](#float-_time_set) and [_time_current](#float-_time_current) is set to the given *time_seconds* parameter value.
***
### [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) is_timer_done ()
This method checks if the timer is done counting down. True means the timer is done counting down. False means the timer is NOT done counting down.

**Note:** When counting down is done the property [_time_current](#float-_time_current) then equals to [_time_set](#float-_time_set).
***
### [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) normalized ()
This method gets the normalized value of the time in timer, range 0.0 - 1.0. This value can be used to synchronize with other features. The normalized value is calculated by dividing [_time_current](#float-_time_current) with [_time_set](#float-_time_set).
***
### [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) get_current_time_seconds ()
This method returns the value of [_time_current](#float-_time_current).
***
### void reset_timer ()
This method resets the timer. This means [_time_current](#float-_time_current) will be set to 0.0.
***
### void stop_timer ()
This method stops the timer. The timer is stopped by making [_time_current](#float-_time_current) equal to [_time_set](#float-_time_set).
***
### [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) get_time_seconds ()
This method returns [_time_set](#float-_time_set) value.
***
### void update_timer ( [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) delta )
This method updates the timer by counting down the timer. This method MUST be called from other scripts for the countdown to work.
***