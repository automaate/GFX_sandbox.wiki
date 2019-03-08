
This section provides a step-by-step guide on how to enable Demo Mode in a MPLAB Harmony Graphics Application.

Description
Demo Mode is a feature in the MPLAB Harmony Graphics Library that enables an application to automatically replay touch input events after a specified period of idle time. This feature is useful for the application to automatically show simulated user activity, and show various screens and widgets without user input.
Demo Mode is enabled by clicking on the Aria Graphic Library component in MHC's Project Graph. Then under the component's Configuration Options panel, select "Enable Demo Mode?": 

![Microchip Technology](images/QSG%20Enabling%20Demo%20Mode.png)

The following table lists the Demo Mode options and their functions: 

| MHC Option| Function|
| ------------- | ------------- |
|Record Input Events |Enables input recording (touch input events are recorded and replayed).|
|Record Tick Period |Minimum time stamp interval between recorded input events.
|Maximum number of events |Size of the events list (statically allocated).|
|Idle Timeout (seconds) |Period of inactivity before Demo mode starts. The idle time-out counter resets when a touch input event occurs.|
|Replay Delay (seconds) |Delay period in after Demo mode ends and restarts.|

The Demo Mode feature can record input touch events, or load a default (programmed) list of events and replay them after the idle time-out period lapses.
To configure Demo Mode to record touch events, select the Record Input Events option in Demo Mode in MHC. This will start capturing touch input events by recording the event type and the interval between events. Intervals will be a multiple of the Record Tick Period time. The first touch event should occur before the Idle Timeout period lapses; otherwise, it will stop recording and use a default list of events, if available.
To program a default list of touch events, go to LibAria_LoadDefaultEvents(void) in libaria_demo_mode.c and call LibAria_DemoModeAddInputEvents with the desired touch parameters. This list of touch events will be loaded when Demo Mode starts.
The following figure shows the Demo Mode states and the actions in each state. 


![Microchip Technology](images/QSP%20Demo%20Mode%20Diagram.png)

The following table lists and describes each state:

| State| Description |
| ------------- | ------------- |
| Demo Init|Initializes data structures, launches record and idle timeout timers.|
|Demo Recording |If recording is enabled, touch events are captured to a list. Idle timeout timer is reset when a touch event occurs.|
|Demo Idle |Waits for idle timeout timer to trigger. If a touch event occurs, idle timeout timer is reset.|
|Demo Starting |Loads captured or default events list, reset application to first screen.|
|Demo Running |Replays events list. If a touch event occurs, demo is stopped and goes back to idle state. If all events have been replayed, starts replay delay timer.|
|Demo Restarting |Restarts Demo Mode after the delay timer lapses.|