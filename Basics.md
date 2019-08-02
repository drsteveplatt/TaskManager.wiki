# Overview
This group of pages outlines how to use TaskManager.  TaskManager's methods are divided into groups, and each group is discussed on its own page.  The complete API is summarized in the API section.  Finally, Doxygen-generated documentation is available as part of the general release.
The Doxygen documentation should be considered to be the most recent.
# TaskManager, Group by Group
* Adding tasks, Task flow, and Yielding to other tasks
* Messages and Signals
* Yielding
* TaskManager Macros
* RF-24 communications in TaskManager meshes
* Miscellaneous Routines

# Delay
The simplest alternative form of yielding is `TaskMgr.yieldDelay(long ms)`.  This is similar to `TaskMgr.yield()` except that the task will be suspended for `ms` milliseconds.  The last LED example on the Simple Example page shows examples of this.
# Messages and Signals
# Auto-Start and Auto-Restart
