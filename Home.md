Welcome to **TaskManager**, a lightweight, flexible cooperative multi-tasking system for Arduino!

This wiki is primarily for users of TaskManager, that is, Arduino coders who want to (simply) do more than one thing at a time on their system.

This wiki is a shell at this point.  Content will be added over time.  The wiki will replace other forms of documentation that may have existed in various versions of TaskManager
## What is TaskManager?
TaskManager is a monitor that manages individual `loop()`-like procedures on your Arduino.  In a traditional Arudino program, `loop()` is called over and over.  In a TaskManager program that has (for example) two tasks `myLoop1()` and `myLoop2()`, the two will be called one after another, first `myLoop1()`, then `myLoop2()`, then `myLoop1()`... on and on...

TaskManager calls each independent `loop()`-like procedure a _task_.

In a TaskManager program,
* There is no loop().  TaskManager supplies its own loop().
* Your program's task looks almost exactly like a simple Arudino `loop()` procedure.  In the simplest of cases, there is (almost) no change to the program.  The difference is that you can write several independent (or communicating) tasks that look like `loop()` and they will all run together.
* You can have as many individual tasks as you like.  You are limited by only by system memory.
* A task normally will be called again as soon as its turn comes up.  But a task may also suspend itself for a while until
    * A set time has passed
    * A message has been sent to it by another task
    * A signal has been sent to it by another task
* Tasks may (as just stated) communicate with messages (up to 29 bytes of information) or signals (content-free)
* Tasks may communicate with tasks running on different Arduinos when they are connected with RF-24 transcievers.  This can be used to create networks of connected devices.

TaskManager limitations:
* There is no security between tasks.  All data is global, and all data is available to all tasks.
* A task should not use delay().  This stops everything.  TaskManager has a mechanism so that a task can suspend itself for a set period while allowing other tasks to run, though.

TaskManager is pretty simple and lightweight.  But it is very easy to use.
## Roadmap
Where to go from here?

| Simple Example | Basics | The API In-Depth | More Example | Internals |
|--------------|-----------|---------|-------------|-----|
|[Simple Example](Simple-Example)|[Basics](Basics)|[The API](The-API)|[More Examples](More-Examples)|[Internal](Internals)|
|Two blinking lights, with and without TaskManager|How to write basic TaskManager programs, covering most of the API|The whole API, in great depth|Some additional examples, including hardware as needed|How TaskManager works (on the inside)|




