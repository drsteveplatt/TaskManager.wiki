This page describes how to add a task, and how a task can exit/yield to other tasks.

## Routines Discussed
* `TaskMgr.add(byte id, void (*task)())` -- add the specifed task to the set of scheduled tasks
* `TaskMgr.yield()` -- exit this task.  The task will be rescheduled as soon as other tasks have been given a chance to run.
* `TaskMgr.yieldDelay(long ms)` -- exit this task, do not return for ms milliseconds.  Other tasks will run.
## Adding a Task
The simplest way to define and use a task is to define the procedure
```
void myTask() {
   // do some simple activity
}
```
and, within `void setup()`, add the task:
```
void setup() {
    // other initializations
    ...
    // set up tasks
    TaskMgr.add(1,myTask);
    // anything else you want to do
}
```
The parameters to `TaskMgr.add(byte id, void (*task)())` are
* `byte id` -- a unique value identifying the task. It should be in the range 1-223.  Incorrect or duplicate values are not caught.
* `void (*task)()` -- the name of the task.  A procedure with no parameters that does not return a value.

TaskManager will keep track of all registered tasks.  Each active task will execute in turn.  The task function will run until it exits normally or until some form of `Yield*` is called.
There is no internal limit to how many tasks you may have.  You are limited solely by the memory of the hardware.

Stylistic guidelines:
*  Keep the procedure short.  If it runs a long time, other tasks may miss opportunities to catch external events they should be monitoring.
*  Use `static` local variables to store any data that needs to be retained between run-cycles.  An example is the state of the LED in the LED sample program.
## Exiting and Yielding
When the task exits "at the bottom" or through the use of `return`, control is returned to the TaskManager core.  The TaskManager core will then invoke the next active task in sequence.
If you need to exit in the middle of the task's code, you can either `return` or call `TaskMgr.yield();`.  They are effectively equivalent.  Note that the next time the task is invoked, it will restart at the _top_ of the task's code, not at the next statement after the `TaskMgr.yield();` statement.  See the Macros page for information on how to resume on the next line.

## Yield and Yielding with Delay
As just discussed, `TaskMgr.yield()` will immediately exit the current task, and operations will continue with the next available task.  `TaskMgr.yield()` is not necessary if it is the last statement in the routine; exiting normally from any task added with `TaskMgr.add(...)` will cause it to be automatically rescheduled.
The simplest alternative form of yielding is `TaskMgr.yieldDelay(long ms)`.  This is similar to `TaskMgr.yield()` except that the task will be suspended for `ms` milliseconds.  The last LED example on the Simple Example page shows examples of this. `TaskMgr.yiedlDelay(ms)` is the proper way to cause a delay in an operation, for example, to time an LED's blinking.
There are additional forms of `yield...`'ing.  These will be discussed in the sections on signalling and messaging.
One caveat:  If you are using auto-rescheduling (described on the [Auto Start and Auto Restart](Auto-Start-and-Auto-Restart) page), there is a difference between simply returning and using a `TaskMgr.yield*(...)` routine.  See the page for more details.


