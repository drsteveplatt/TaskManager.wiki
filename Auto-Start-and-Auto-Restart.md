The simplest method of adding/scheduling a new task is by using `TaskMgr.add(...)`.  This schedules a task, and the task is responsible for deciding how it will be rescheduled (as soon as possible, wait for a time, wait for a message, etc.).
There are additional methods of adding/scheduling tasks, useful when a task needs to start in a particular state (you want it to be waiting for a signal from the start) or when a task will _always_ need to schedule itself to be delayed, wait for a signal, etc.
This page describes the variants to `TaskMgr.add(...)` and how to use them.
## Routines Covered
* `TaskMgr.add(byte taskId, void (*fn)())`
* `TaskMgr.addWaitDelay(byte taskId, void (*fn)(), unsigned long ms)`
* `TaskMgr.addWaitMessage(byte taskId, void (*fn)())`
* `TaskMgr.addWaitMessage(byte taskId, void (*fn)(), unsigned long timeout)`
* `TaskMgr.addWaitSignal(byte taskId, void (*fn)())`
* `TaskMgr.addWaitSignal(byte taskId, void (*fn)(), unsigned long ms)`
* `TaskMgr.addAutoWaitDelay(byte taskId, void (*fn)(), unsigned long ms)`
* `TaskMgr.addAutoWaitDelay(byte taskId, void (*fn)(), unsigned long ms, bool startWaiting)`
* `TaskMgr.addAutoWaitMessage(byte taskId, void (*fn)())`
* `TaskMgr.addAutoWaitMessage(byte taskId, void (*fn)(), unsigned long timeout)`
* `TaskMgr.addAutoWaitMessage(byte taskId, void (*fn)(), unsigned long timeout, bool startWaiting)`
* `TaskMgr.addAutoWaitSignal(byte taskId, void (*fn)(), byte sigNum)`
* `TaskMgr.addAutoWaitSignal(byte taskId, void (*fn)(), byte sigNum, unsigned long timeout)`
* `TaskMgr.addAutoWaitSignal(byte taskId, void (*fn)(), byte sigNum, unsigned long timeout, bool startWaiting)`
## All of Those Options!
The `TaskMgr.add*(...)` methods describe a lot of options to the same basic premise:  adding a new task to the run-list.
* `TaskMgr.add(...)` is the basic method.  The task will be scheduled to run as soon as possible.
* `..WaitDelay(...)`, `...WaitMessage(...)`, and `...WaitSignal(...)` suspend the initial execution until the designated event.  `...WaitMessage(...)` and '...WaitSignal(...)` have an optional parameter to allow for a designated timeout (in milliseconds).  After the initial execution, it will be rescheduled to start as soon as possible.
* `...Auto...` methods change the automatic rescheduling to repeat the initially described conditions.  When a task exits, it will be rescheduled to wait for the appropriate time, message, or signal.
Note that a timeout of 0 is interpreted as 'never time out'.
### Adding a Task
The simplest form will add a task that is ready to run, and will (by default) run again as soon as possible.
* `TaskMgr.add(byte taskId, void (*fn)())` -- add a new task that will be scheduled to run as soon as possible.
### Adding a Suspended Task
These forms of `TaskMgr.add*(...)` add a task that starts in a suspended form.  However, after the first execution, they will (normally) run again at the first available opportunity.
* `TaskMgr.addWaitDelay(byte taskId, void (*fn)(), unsigned long ms)` -- add a task whose initial execution will be delayed by ms milliseconds; after that, it will be rescheduled to run as soon as possible.
* `TaskMgr.addWaitMessage(byte taskId, void (*fn)())` -- add a task whose initial execution will be suspended until receipt of a message; after that, it will be rescheduled to run as soon as possible.
* `TaskMgr.addWaitMessage(byte taskId, void (*fn)(), unsigned long timeout)` -- add a task whose initial execution will be suspended until receipt of a message or the timeout period (in ms) has passed; after that, it will be rescheduled to run as soon as possible.
* `TaskMgr.addWaitSignal(byte taskId, void (*fn)())` -- add a task whose initial execution will be suspended until receipt of the designated signal; after that, it will be rescheduled to run as soon as possible.
* `TaskMgr.addWaitSignal(byte taskId, void (*fn)(), unsigned long ms)` -- add a task whose initial execution will be suspended until receipt of the designated signal or the timeout period (in ms) has passed; after that, it will be rescheduled to run as soon as possible.
### Adding a Task with AutoRestart
These forms of `TaskMgr.add*(...)` add a task that will normally restart in a suspended form, waiting for a given criteria (delay, signal, or message).  They are used when the task is expected to be focusing on given external events.  Note that by default, `TaskMgr.addAutoWaitDelay(...)` will run immediately (delaying after the first and subsequent runs), while by default, `TaskMgr.addAutoWaitMessage(...)` and `TaskMgr.addAutoWaitSignal(...)` will start in a suspended state.
* `TaskMgr.addAutoWaitDelay(byte taskId, void (*fn)(), unsigned long ms)` -- add a task whose initial execution will be delayed by ms milliseconds; after that, it will be normally rescheduled to delay for ms milliseconds before the next execution.
* `TaskMgr.addAutoWaitDelay(byte taskId, void (*fn)(), unsigned long ms, bool startWaiting)` -- add a task whose initial execution may be delayed by ms milliseconds depending on the value of `startWaiting` (if true, the initial execution is delayed; if false, it will execute as soon as possible). After that, it will be rescheduled to wait for the designated delay (`ms`) before restarting.
* `TaskMgr.addAutoWaitMessage(byte taskId, void (*fn)())` -- add a task whose initial execution will be suspended until receipt of a message; after that, it will be it will be normally rescheduled to wait until the receipt of another message.
* `TaskMgr.addAutoWaitMessage(byte taskId, void (*fn)(), unsigned long timeout)` -- add a task whose initial execution will be suspended until either the receipt of a message or until the designated timeout has occurred. After that, it will be it will be normally rescheduled to wait until the receipt of another message.
* `TaskMgr.addAutoWaitMessage(byte taskId, void (*fn)(), unsigned long timeout, bool startWaiting)` -- add a task whose initial execution may be suspended until receipt of a message depending on the value of `startWaiting` (if true, the initial execution is delayed; if false, it will execute as soon as possible (not waiting for the message)). After that, it will be it will be normally rescheduled to wait until the receipt of another message.
* `TaskMgr.addAutoWaitSignal(byte taskId, void (*fn)(), byte sigNum)` -- add a task whose initial execution will be suspended until receipt of the designated signal; after that, it will be it will be normally rescheduled to wait until the receipt of another signal.
* `TaskMgr.addAutoWaitSignal(byte taskId, void (*fn)(), byte sigNum, unsigned long timeout)` -- add a task whose initial execution will be suspended until either the receipt of the designated signal or until the designated timeout has occurred. After that, it will be it will be normally rescheduled to wait until the receipt of another signal.
* `TaskMgr.addAutoWaitSignal(byte taskId, void (*fn)(), byte sigNum, unsigned long timeout, bool startWaiting)` -- add a task whose initial execution may be suspended until receipt of the designated signal or the timeout has passed, depending on the value of `startWaiting` (if true, the initial execution is delayed; if false, it will execute as soon as possible (not waiting for the signal)). After that, it will be it will be normally rescheduled to wait until the receipt of another signal.
## How Does Auto-Restart Work
This section applies only to tasks that were created using one of the `...Auto...` task addition methods.
TaskManger stores the task restart conditions with each task.  This includes the restart conditions for the next restart as well as the default restart conditions to use each time.
When a task exits (either by a normal `return` or using one of the `TaskMgr.yield*(...)` methods), the type of exit is reviewed by the TaskManager core.
* If it has exited by `return` or "falling through" the bottom of the code, the task will be rescheduled using the `...Auto...`-specified parameters.
* If it has exited with a `TaskMgr.yield*(...)` method, the rescheduling will be done by whatever was specified in the `TaskMgr.yield*(...)` call.
* Using a `TaskMgr.yield*(...)` call will only impact the one particular return.  For example, if a task was declared using `TaskMgr.addAutoWaitSignal(...)` and exited on one occurance by using `TaskMgr.yieldDelay(...)`, it will delay for the specified time and then be rescheduled.  On the next time through, if it just used `return` (or fell through the bottom of the routine), it would reschedule itself to wait for the designated signal.

## The Difference Between `addAutoWaitDelay(...)` and `yieldDelay(...)`
Both `TaskMgr.addAutoWaitDelay(...)` and `TaskMgr.yieldDelay(...)` will reschedule a task to restart after a particular period.  The difference is in how they interpret the use of the specified delay.
* `TaskMgr.addAutoWaitDelay(1000)` assumes the user wants the task to run at a regular schedule.  As such, it saves the start time of the task, and will reschedule itself to run 1000ms after that start time.
* `TaskMgr.yieldDelay(1000)` assumes the user wants to wait 1000ms from _now_.  As such, it reschedules the task to run 1000ms after the current time.
Consider the following two tasks:
```
void taskOne() {
  // added with TaskMgr.addAutoWaitDelay(1, taskOne, 1000)
  // ... do stuff that takes 500ms
  // ... and exit normally
  return;   // not really needed...
}
void taskTwo() {
  // added with TaskMgr.add(2, taskTwo)
  // ... do stuff that takes 500ms
  // ...exit with a specified delay
  TaskMgr.yieldDelay(1000);
}
```
If the first task ran at time=21050, it would spend 500ms processing (to 21550) and then reschedule itself.  The rescheduling would be 1000ms after the start time: 21050+1000, or at 22050.
If the second task ran at time=31050, it would spend 500ms processing (to 31550) and then be rescheduled with the `TaskMgr.yieldDelay(1000)`.  The rescheduling would be 1000ms after the current time: 31550+1000, or at 32550.

Style guideline: 
* If the task needs a definite amount of time to interact with a device (a servo, for example), use `TaskMgr.yieldDelay(...)`.
* If the task needs to perform activities at a regular schedule, use `TaskMgr.addAutoWaitDelay(...)` and exit the task using a `return` statement.

## Summary
* There are many methods of defining a task.  All relate to how the task is scheduled and rescheduled.
* The simplest method (`TaskMgr.add(...)`) adds a simple task that will automatically reschedule itself "as soon as possible".
* There are a number of `add*(...)` methods that specify methods of having a task start automatically suspended, waiting for an event to occur.
* There are a number of `addAuto*(...)` methods that specify how a task will both start and be rescheduled.  These are useful when writing tasks that are often/always bound to a particular event.
* When auto-scheduling a task, `return` (or falling through the bottom of the routine) will automatically reschedule the task.  Using a `TaskMgr.yield*(...)` method will overrride the automatic rescheduling.
* There are subtle timing differences between using `TaskMgr.addAutoWaitDelay(...)` and 'TaskMgr.yieldDelay(...)`.
