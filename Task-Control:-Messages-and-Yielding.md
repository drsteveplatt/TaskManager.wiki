Tasks may communicate with each other through two methods:  _signals_ and _messages_.  A message is a packet of up to 29 bytes of data or a 28 character string.  A signal is a simple "readiness" indicator.  In both cases, the receiving task will wait for a message by using variants of `TaskMgr.yield()`:  `TaskMgr.yieldForSignal(...)` and `TaskMgr.yieldForMessage(...)`.  The `yield*` operations will suspend a task the same way a simple `TaskMgr.yield()` does, except the task will _not_ be re-activated until it receives an appropriate signal or message.
Likewise, a task may send a signal (`TaskMgr.sendSignal(...)`) or a message (`TaskMgr.sendMessage(...)`).  Sending a message or signal does not cause the current task to yield control; it merely serves to indicate that the "partner" task may be started.  The task sending the message or signal continue to the next statement after the `TaskMgr.send*(...)` call.
## Routines Discussed
* `TaskMgr.yieldForSignal(byte signum)`
* `TaskMgr.yieldForSignal(byte signum, unsigned long timeout)`
* `TaskMgr.yieldForMessage()`
* `TaskMgr.yieldForMessage(unsigned long timeout)`
* `TaskMgr.sendSignal(byte signum)`
* `TaskMgr.sendSignalAll(byte signum)`
* `TaskMgr.sendMessage(byte taskId, void* buf, int len)`
* `TaskMgr.sendMessage(byte taskId, char* message)`
* `TaskMgr.getSource(byte& taskId)`
* `void* TaskMgr.getMessage()`
* `bool timedOut()`

## Messages and Signals
A signal is a simple method of synchronization between processes.  One or more tasks may wait for a named (a byte value in the range [1 239].  (Signals 0 and 240-255 are reserved for internal use.) Any number of tasks may wait for any particular signal.  Two methods are available for yielding for signals, `TaskMgr.yieldForSignal()` and `TaskMgr.yieldForSignal(timeout)`.
When a different task wishes to generate the signal (for example, when an action is to be performed), it sends the named signal by using `TaskMgr.sendSignal(sigNum)`.  The signal will be sent to the first identified process that is waiting for the particular signal.  Instead, if a task wishes to signal ANY AND ALL of the other tasks waiting fo the signal, it uses `TaskMgr.sendSignalAll(sigNum)`.
A message is a method for one task to send information to a different task.  Unlike signals, the sender specifies exactly which task (by taskID) is going to receive the message.
The message can either be a string or a binary structure of up to 29 bytes.  When the message is sent, it is copied to an internal buffer that is available to the receiving task.  The sender may then re-use the storage in the sender's task.
Much like signals, a sender sends a message by calling either `TaskMgr.sendMessage(taskID, char* str)` or `TaskMgr.sendMessage(taskId, void* buf, int len)`.  Buffers or strings larger than 29 bytes are ignored (not sent).
Also much like signals, a receiving task will wait for a message by calling `TaskMgr.yieldMessage()` or `TaskMgr.yieldMessage(long timeout)`.  
After resuming from a`yield` (for either a signal or a message), a task can call `bool TaskMgr.timedOut()` to see if it has a message (return is `false`) or if it resumed because it timed out (return is `true`).
A message can retrieve its information by calling `(void*) TaskMgr.getMessage()`.

## Yielding for a Message or Signal
The following are the `yield` routines for signals and messages:
* `TaskMgr.yieldForSignal(byte signum)` -- the task will exit and will not restart until it receives the designated signal.
* `TaskMgr.yieldForSignal(byte signum, unsigned long timeout)` -- the task will exit and will not restart until either
** it receives the designated signal, or
** `timeout` ms have passed.
* `TaskMgr.yieldForMessage()` -- the task will exit and will not restart until some other task sends it a message.
* `TaskMgr.yieldForMessage(unsigned long timeout)` -- the task will exit and will not restart until either
** it receives a message, or
** `timeout` ms have passed.
Note that a timeout of 0 is interpreted as 'never time out'.

## Sending a Message or Signal
The following methods are used to send signals and messages:
* `TaskMgr.sendSignal(byte signum)` -- one task that is waiting for signal `signum` will be re-enabled and will run at its next chance.
* `TaskMgr.sendSignalAll(byte signum)` -- every task that is waiting for signal `signum` will be re-enabled and will run at each task's next chance.
* `TaskMgr.sendMessage(byte taskId, void* buf, int len)` -- one task that is waiting for a message will be re-enabled and will run at its next chance.  The given binary data will be saved for the task.
* `TaskMgr.sendMessage(byte taskId, char* message)` -- one task that is waiting for a message will be re-enabled and will run at its next chance.  The given string will be saved for the task.
## Additional Routines
To check to see why a task (that has yielded with a timeout) has been reactivated,
* `bool TaskMgr.timedOut()` -- return `true` if a timeout period has expired before receiving a message or signal.  Return `false` if a legitimate message or signal has been received.
* `(void *) TaskMgr.getMessage()` -- return a pointer to the internal buffer containing the message.  The receiving routine is responible for interpreting the message.  The message buffer is unique for each task, but each task only gets one message buffer.
* 'TaskMgr.getSource(byte& taskID)` -- return the ID of the task that sent the signal or message.  This is useful if the receiving message needs to generate a reply.
## Signal and Message Summaries
### Signal
* Many tasks may be waiting for a signal. 
* The sender will not know which task is going to receive the signal.  
* The sender will not know if_any_ task has received a signal.
** `TaskMgr.sendSignal(signum)` will signal only one of them.
** `TaskMgr.sendSignalAll(signum)` will signal all of them.
* A task can wait for a signal by using `TaskMgr.yieldForSignal(signum)` or `TaskMgr.yieldForSignal(signum, timeout)`.
* Once a task that is waiting for a signal has received and processed the signal, it will not respond to that (or any other) signal unless it again calls one of the `TaskMgr.yieldForSignal(...)` variants.
### Message
* Many tasks may be waiting for messages.
* The sender will know exactly which task is to receive the message.
* The sender may send many messages to different tasks.  Each task can store one message.
* If a task receives more than one message, only the last one will be kept.
* Messages larger than 29 bytes (strings longer than 28 characters) will be ignored.
* A task can wait for a signal by using `TaskMgr.yieldForMessage()` or `TaskMgr.yieldForMessage(timeout)`.
* Once a task that is waiting for a message has received and processed a message, it will not be suspended in wait for more messages unless it again calls one of the `TaskMgr.yieldForMessage(...)` variants.
### General
* If a task receives several messages or signals, all but the last is discarded.

