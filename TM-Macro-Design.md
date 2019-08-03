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
    case n:                              //   TM_YIELDDELAY(2, 1000)
    default:	break;                   // TM_END()
  }                                      //   TM_END()
  __tmNext__ = 0;                        //   TM_END()
}
```