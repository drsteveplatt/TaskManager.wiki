Tasks may communicate with each other through two methods:  _signals_ and _messages_.  A message is a packet of up to 29 bytes of data.  A signal is a simple "readiness" indicator.  In both cases, the receiving task will wait for a message by using variants of `TaskMgr.yield()`:  `TaskMgr.yieldForSignal(...)` and `TaskMgr.yieldForMessage(...)`.  The `yield*` operations will suspend a task the same way a simple `TaskMgr.yield()` does, except the task will _not_ be re-activated until it receives an appropriate signal or message.
Likewise, a task may send a signal (`TaskMgr.sendSignal(...)`) or a message (`TaskMgr.sendMessage(...)`).  Sending a message or signal does not block the current task; it merely serves to active the "partner" task.
## Routines Discussed
* `TaskMgr.yieldForSignal(byte signum)`
* `TaskMgr.yieldForSignal(byte signum, unsigned long timeout)`
* `TaskMgr.yieldForMessage()`
* `TaskMgr.yieldForMessage(unsigned long timeout)`
* `TaskMgr.sendSignal(byte signum)`
* `TaskMgr.sendSignalAll(byte signum)`
* `TaskMgr.sendMessage(byte taskId, void* buf, int len)`
* `TaskMgr.sendMessage(byte taskId, char* message)`
* `TaskMgr.getSource(byte taskId)`
* `void* TaskMgr.getMessage()`
* `bool timedOut()`
## Messages and Signals
## Yielding for a Message or Signal
## Sending a Message or Signal
## Processing a Message
