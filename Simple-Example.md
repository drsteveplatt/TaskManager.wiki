# A Simple TaskManager Example
The first task people normally program on an Arduino is blink, Arduino's equivalent of _hello world_.  Here is a slightly modified version of blink:

```
#define LED_RED 3

void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_RED, OUTPUT);
  digitalWrite(LED_RED, LOW);
}

// the loop function runs over and over again forever
// LEDTIME is how long the LED stays on (or off).
#define LEDTIME 1000
void loop() {
  static bool isLow = true;
  digitalWrite(LED_RED, isLow ? HIGH : LOW);   // turn the LED on or off, depending on previous state
  isLow = !isLow;                    // set the new state
  delay(LEDTIME);                    // wait for a bit
}
```
The second example is to blink two LEDs at different rates.  Beginning users find this tricky as, well, it is tricky.  You need to track two timers (when each last blink-change occurred) and call millis() a lot.
```

#define LED_1   3
#define LED_2   9

void setup() {
  pinMode(LED_1, OUTPUT);
  pinMode(LED_2, OUTPUT);
  digitalWrite(LED_1, LOW);
  digitalWrite(LED_2, LOW);
}

// LEDxTIME is how long the LED stays on (or off)
#define LED1TIME 1000
#define LED2TIME 700
void loop() { 
  static bool led1Low = true;
  static bool led2Low = true;
  static long led1LastTime = millis();
  static long led2LastTime = millis();
  // See if LED1 needs to be flipped, and if so, do it
  if(millis()>led1LastTime+LED1TIME) {
    digitalWrite(LED_1, led1Low ? HIGH : LOW);   // turn the LED on or off, depending on previous state
    led1Low = !led1Low;                    // set the new state
    led1LastTime = millis();
  }
  // see if LED2 needs to be flipped, and if so, do it
  if(millis()>led2LastTime+LED2TIME) {
    digitalWrite(LED_2, led2Low ? HIGH : LOW);   // turn the LED on or off, depending on previous state
    led2Low = !led2Low;                    // set the new state
    led2LastTime = millis();
  }
}
```
Quite a bit messier, as you're trading a simple test-flip-delay for intermixed code with a lot of repeated calls to loop(), maintaining your own end-conditions, and so on.  The principle gets worse if your program includes more lights, switches to control lights, and so on.

Here is the TaskManager version:
```
#include <TaskManager.h>

#define LED_1  3
#define LED_2  9

void setup() {
  pinMode(LED_1, OUTPUT);
  pinMode(LED_2, OUTPUT);
  digitalWrite(LED_1, LOW);
  digitalWrite(LED_2, LOW);
  TaskMgr.add(1, led1Loop);   // Tell TaskManager about the two loop-like procedure tasks
  TaskMgr.add(2, led2Loop);
}
//
// note what is missing:  void loop() {}
//

// Task for the first LED
#define LED1TIME 1000
void led1Loop() {
  static bool isLow = true;
  digitalWrite(LED_1, isLow ? HIGH : LOW);
  isLow = !isLow;
  TaskMgr.yieldDelay(LED1TIME);
}

// Task for the second LED
#define LED2TIME 700
void led2Loop() {
  static bool isLow = true;
  digitalWrite(LED_2, isLow ? HIGH : LOW);
  isLow = !isLow;
  TaskMgr.yieldDelay(LED2TIME);
}
```
Notice how much simpler the tasks led1Loop() and led2Loop() are?  And how much they look like the loop() in the one-LED example (blink)?

A breakdown of the program:
1. We include the header file `TaskManager.h`
2. We do not have a `loop()` procedure.
3. We write a simple procedure for each separate activity.
    1. It doesn't have to worry about other procedures and their variables (unless they share globals).
    2. It should never call `delay()` or any other blocking procedures.
    3. If it exits at the bottom, it will be called again "as soon as everyone else has a turn".
    4.  If it calls `TaskMgr.yieldDelay(long ms)`, it will not be re-run until the stated time period has passed.  Note that others will get a chance to run.
4. We tell TaskManager about the task by calling `TaskMgr.add(...)` in `setup()`.