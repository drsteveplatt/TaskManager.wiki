The `TM_*` macros rely on two rarely-discussed aspects of C/C++ and the C/C++ preprocessor:
1. Complex code, such as `switch(i) { ... case 1: ... case 2: ... }` can be broken up across several macros.  As long as the preprocessor generates all of the C/C++ elements, the compiler will compile the code correctly.
2. The `case 1:` label can appear practically anywhere inside of the `switch`'s block, including inside of loops and conditionals.
** A simple example: Blink
In the simplest example, Blink was written  using the TM Macros as
```
void ledTask() {
  TM_BEGIN();
  digitalWrite(LED, HIGH);
  TM_YIELDDELAY(1, 1000);
  digitalWrite(LED, LOW);
  TM_YIELDDELAY(2, 1000);
  TM_END();
}
```
When the macros are expanded, this becomes (loosely)
```
void ledTask() {

  static unsigned int __tmNext__ = 0;    // TM_BEGIN()
  switch(__tmNext__) {                   //   TM_BEGIN()
    case 0:                              //   TM_BEGIN()

      digitalWrite(LED, HIGH);

      __tmNext__ = 1;                    // TM_YIELDDELAY(1, 1000)
      TaskMgr.yieldDelay(1000);	         //   TM_YIELDDELAY(1, 1000)
    case 1:                              //   TM_YIELDDELAY(1, 1000)

      digitalWrite(LED, LOW);

      __tmNext__ = 2;                    // TM_YIELDDELAY(2, 1000)
      TaskMgr.yieldDelay(1000);	         //   TM_YIELDDELAY(2, 1000)
    case 2:                              //   TM_YIELDDELAY(2, 1000)

    default:	break;                   // TM_END()
  }                                      //   TM_END()
  __tmNext__ = 0;                        //   TM_END()

}
```
When actually run, the following happens:
1. There are stwo static variables, `i` (from the programmer), and `__tmNext__` (from the macro set).  `__tmNext__` is set to zero when the program loads.  Both static variables will only change under program control, and their values is preserved between calls.
2. On initial entry, the `switch` goes to `case 0`, since `__tmNext__` is 0.
3. The LED is set to high.
4. `__tmNext__` is set to 1 (the `id` from the `TM_YIELDDELAY(...)` call) and the task exits, to be re-run after 1000ms (the time from the `TM_YIELDDELAY(...)` call).
5. The next time the task is activated (1000ms later), it goes to `case 1` since `__tmNext__` is 1.
6. The LED is set to low.
7. `__tmNext__` is set to 2 and the task exits, in a similar manner to when `__tmNext__` was set to 1.
8. 1000ms later, the task is activated again, and it goes to `case 2`.
9. The `switch` statement is over, and `__tmNext__` is set back to 0.
10. And the next time the task enters, it starts all over again at `case 0`!
## The Macro Code
The `switch` is split across three macros.  `TM_BEGIN()` sets up the structure of the `switch` statement:
```
#define TM_BEGIN()							\
	static unsigned int __tmNext__ = 0;			\
	switch(__tmNext__) {					\
		case 0:
```
and `TM_END()` finishes the `switch` and resets `__tmNext__`:
```
#define TM_END()						\
		default:	break;					\
	}										\
	__tmNext__ = 0;
```
Finally, each YIELD statement updates `__tmNext__` to the `id` value, creates the appropriate `TaskMgr.Yield*(...)` call, and creates a `case` label to resume:
```
#define TM_YIELD(n)							\
			__tmNext__ = n;					\
			TaskMgr.yield();				\
		case n:
```
All of the other `TM_YIELD*(...)` macros are similar to `TM_YIELD(...)` except they include the appropriate additional parameters and invoke the corresponding `Taskmgr.yield*(...)` routine.
## Use with Conditionals and Loops
