# Overview
This group of pages outlines how to use TaskManager.  TaskManager's methods are divided into groups, and each group is discussed on its own page.  The complete API is summarized in the API section.  Finally, Doxygen-generated documentation is available as part of the general release.
The Doxygen documentation should be considered to be the most recent.
# Basic TaskManager
We have seen basic examples of how a single task looks like `void loop()`, how to write a program that has two tasks by writing two `loop`-like procedures, and how to tell `TaskManager` to run the loops.
This page describes all of the concepts behind the basic `TaskManager` library -- how to create tasks as well as how to control tasks and get tasks to communicate and control each other.
# Basic Declaration
**TaskManager** is the name of the package.  Within TaskManager, there is a single global variable `TaskMgr` that manages all tasks.  `TaskMgr`'s methods (function calls) are used to perform various operations.
# TaskManager, Group by Group
* [Adding Tasks, Task Flow, and Yielding to Other Tasks](Adding-Tasks,-Task-Flow,-and-Yielding-to-Other-Tasks)
* [Messages and Signals](Messages-and-Signals)
* [Auto-Start and Auto-Restart](Auto-Start-and-Auto-Restart)
* [Yielding](Yielding)
* [TaskManager Macros](TaskManager-Macros)
* [RF-24 Communications in TaskManager Meshes](RF-24 Communications in TaskManager Meshes)
* [Miscellaneous Routines](Miscellaneous-Routines)


# Messages and Signals
# Auto-Start and Auto-Restart
