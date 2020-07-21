# Why
CAF has built-in message priority support. But in our test, in the particular version of CAF in CDCF, we find that the priority in messages received on remotely spawned actors seems lost in the process of message transmission. That is why we create the actor type MessagePriorityActor.
Note: Other version of CAF may not have the aforementioned problem, in that case, MessagePriorityActor is not necessary.

# What

# How