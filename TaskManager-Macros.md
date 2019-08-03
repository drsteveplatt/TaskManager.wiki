Fairly frequently, a `TaskManager` task will want to execute several operations in sequence, with delays occurring between operations.  In these complex tasks, with pausing for potential delays and received messages, create a coding nightmare.  This is because every time a `yield*` operation is performed, the next iteration would restart at the top of the task.

To solve this problem, the TaskManager Macros were added to the TaskManager library.  These routines allow any form of `yield*` to be used anywhere within a task.  
## Macros Discussed
* TM_BEGIN()
* TM_END()
* TM_YIELD(int id)
* TM_YIELDDELAY(int id, unsigned long int ms)
* TM_YIELDSIGNAL(int id, byte signum)
* TM_YIELDSIGNALTIMEOUT(int id, byte signum, unsigned long int ms)
* TM_YIELDMESSAGE(int id)
* TM_YIELDMESSAGETIMEOUT(int id, unsigned long int ms)
## Blink Rewritten
The simplest example is the original `blink` task: 
```
void loop() {
  digitalWrite(LED, HIGH);
  delay(1000);
  digitalWrite(LED, LOW);
  delay(1000);
}
```
Earlier examples coded around this to avoid having two `delay()` operations in a single task cycle:
```
#define LED1TIME 1000
void led1Loop() {
  static bool isLow = true;
  digitalWrite(LED_1, isLow ? HIGH : LOW);
  isLow = !isLow;
  TaskMgr.yieldDelay(LED1TIME);
}
```
For example, the blink sample becomes
```
#define LED1TIME 1000
void led1Loop() {
  TM_BEGIN();
  digitalWrite(LED, HIGH);
  TM_YIELDFORDELAY(1,1000);
  digitalWrite(LED, LOW);
  TM_YIELDFORDELAY(2,1000);
  TM_END();
}
```
## Using The Macros
At the start of the task, call `TM_BEGIN()`.  This routine sets up the task to be able to return to particular locations.
At the end of the task, call `TM_END()`.  This routine cleans up the processing.
Inside of the task, all variables must be declared as static variables.  As a reminder, do not use forms like `for(int i=0;...) {...}`.  Instead, use `static int i; for(i=0;...) {...}`.
Use each macro as you would use the corresponding `TaskMgr` method.  Note that 
* Each call to a `TM_YIELD*(...)` macro requires a unique identifier.  This identifier is an integer value.  It may not be reused within a single task, but can be reused in different tasks.
* `TaskMgr.YieldForSignal(...)` and `TaskMgr.YieldForMessage(...)` have two forms -- one with a timeout, and one that will suspend indefinitely.  The `TM_YIELD*(...)` macros have two macros for each of `TaskMgr.YieldForSignal(...)` and `TaskMgr.YieldForMessage(...)`.
## Summary
* All local variables to the task must be declared as `static` variables.
* Place `TM_BEGIN()` at the start of the task and `TM_END()` at the end of the task.
* Use one if the `TM_YIELD*(...)` macros whenever the task needs to yield but wants to resume execution at the next statement.
* Each `TM_YIELD*(...)` will have a unique ID.  The ID is unique to the task, but may be re-used in different tasks.
* Calls to `TM_YIELD*()` can occur within `if`, `for`, `while`, and `do` statements, even inside of the nested blocks.  Execution will resume within the block and loops will continue normally.
* Do **NOT** call `TM_YIELD*(...)` from the inside of a `switch` statement.
## How The Macros Work
The macros represent some of the ugliest C/C++ code imaginable -- not quite to the level of obfuscated code, but it is the kind of code that, mildly said, is frowned upon in polite circles.  If you are interested in the design, it is discussed [here](TM-Macro-Design).
