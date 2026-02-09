Tasks may communicate with each other by sending _messages_.  A message is a packet of information: up to 29 bytes of data or a 28 character string on a Nano/Uno or Mega, up to 246 bytes of data or a 245 character string.  The receiving task will wait for a message by using variants of `TaskMgr.yield()`:  or `TaskMgr.yieldForMessage(...)`.  The `yield*` operations will suspend a task the same way a simple `TaskMgr.yield()` does, except the task will _not_ be re-activated until it receives an appropriate signal or message.
Likewise, a task may send a message (`TaskMgr.sendMessage(...)`).  Sending a message does not cause the current task to yield control; it merely serves to indicate that the "partner" task may be started.  The task sending the message continue to the next statement after the `TaskMgr.send*(...)` call.
## Routines Discussed
* `TaskMgr.yieldForMessage()`
* `TaskMgr.yieldForMessage(unsigned long timeout)`
* `TaskMgr.sendMessage(byte taskId, void* buf, int len)`
* `TaskMgr.sendMessage(byte taskId, char* message)`
* `TaskMgr.getSource(byte& taskId)`
* `void* TaskMgr.getMessage()`
* `bool timedOut()`

## Messages
A message is a method for one task to send information to a different task.  Unlike signals, the sender specifies exactly which task (by taskID) is going to receive the message.
The message can either be a string or a binary structure of up to 29 bytes (Nano/Uno/Mega) or 246 bytes (ESP-32).  When the message is sent, it is copied to an internal buffer that is available to the receiving task.  The sender may then re-use the storage in the sender's task.
A sender sends a message by calling either `TaskMgr.sendMessage(taskID, char* str)` or `TaskMgr.sendMessage(taskId, void* buf, int len)`.  Buffers or strings larger than 29 bytes are ignored (not sent).
A receiving task will wait for a message by calling `TaskMgr.yieldMessage()` or `TaskMgr.yieldMessage(long timeout)`.  
After resuming from a `yield` (for a message), a task can call `bool TaskMgr.timedOut()` to see if it has a message (return is `false`) or if it resumed because it timed out (return is `true`).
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

## Sending a Message
The following methods are used to send signals and messages:
* `TaskMgr.sendMessage(tm_task_id_t taskId, void* buf, int len)` -- one task that is waiting for a message will be re-enabled and will run at its next chance.  The given binary data will be saved for the task.
* `TaskMgr.sendMessage(tm_task_id_t taskId, char* message)` -- one task that is waiting for a message will be re-enabled and will run at its next chance.  The given string will be saved for the task.
## Additional Routines
To check to see why a task (that has yielded with a timeout) has been reactivated,
* `bool TaskMgr.timedOut()` -- return `true` if a timeout period has expired before receiving a message or signal.  Return `false` if a legitimate message or signal has been received.
* `(void *) TaskMgr.getMessage()` -- return a pointer to the internal buffer containing the message.  The receiving routine is responible for interpreting the message.  The message buffer is unique for each task, but each task only gets one message buffer.
* 'TaskMgr.getSource(tm_task_id_t & taskID)` -- return the ID of the task that sent the signal or message.  This is useful if the receiving message needs to generate a reply.
## Message Summary
* Many tasks may be waiting for messages.
* The sender will know exactly which task is to receive the message.
* The sender may send many messages to different tasks.  Each task can store one message.
* If a task receives more than one message, only the last one will be kept.
* Messages larger than 29 bytes (strings longer than 28 characters) will be ignored.
* A task can wait for a signal by using `TaskMgr.yieldForMessage()` or `TaskMgr.yieldForMessage(timeout)`.
* Once a task that is waiting for a message has received and processed a message, it will not be suspended in wait for more messages unless it again calls one of the `TaskMgr.yieldForMessage(...)` variants.
## General
* If a task receives several messages or signals, all but the last is discarded.
* A message in a tasks's message buffer (returned by `TaskMgr.getMessage()`) will remain valid until the receiving task yields.  If the task needs to retain information, it should copy this information out of the message before yielding.

