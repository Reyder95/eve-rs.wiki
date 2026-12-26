# Scale
This is where we built a simulation of many different actors, ships, solar systems, etc. Of different types of tests, to see how well our architecture can handle a multitude of bots. Using multithreaded architecture and design philosophies to build something very efficient. This is also what we're going to be building the server out of, so it's a good step to get a bearing on what we're working with. The location for all of this is [here](https://github.com/Reyder95/eve-rs/tree/main/tools/scale/src)

## Actors and Tokio
### Actors
- A piece of code that owns its own data. No other piece of code or operation can touch it.
- Has a mailbox. Can only be affected through the mailbox, and no other method.
- Works through its mail and its own timer one at a time.

### Mailboxes and Timers
Mailboxes and Timers are meant to simulate how Eve works with ticks and sending requests. 
- Actor requests get sent as mail to receiving Actor mailboxes. 
- Actors work through their own mailboxes on a timer, as fast as can happen. 
- Once a "tick" executes, all mail that was executed will now be sent to the simulation.

For example, five ships request jump. They get sent to the destination system's mailbox. The destination system adds them to its system immediately, but only once the tick is completed, do they physically jump and exist within that solar system in the simulation.

The entire system is very useful when it comes to a multithreaded architecture. It's entirely **thread safe**. No two threads can ever change the same piece of data at the same time. Rust also enforces this as well, by locking a piece of data if a thread is already using it.

### Tokio
Tokio enables multithreaded development through its task and scheduling systems. We can make every solar system their own task, and Tokio will spread those tasks across as many threads as able for the PC that is running it. Tasks that are waiting take very minimal resources, so it's quite efficient!

Compared to NodeJS, Tokio can run its event loop across multiple threads, whereas Node only runs its main event loop on *one* thread. So this architecture can scale MUCH further, and be much more efficient!

It's also very commonly used, and has a lot of support.
