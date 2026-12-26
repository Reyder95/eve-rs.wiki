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

## The Simulation
We build a tiny New Eden, multiple Solar Systems with jump gates between them. Each System has 9 spots, such as the sun, moons, planets, or gates. This is how we can simulate a ship "warping".

Every ship at any time is in one of three states
- AtSpot - On grid. Sees everyone there, counts down how long it stays
- Warping - Between spots (going from point A to point B). Invisible, and sees nobody
- Jumping - Going through a gate. Leaves at the end of the tick.

### How a Tick operates
- Moves every ship forward a second
- Send jumpers
- Send updates (most expensive part)
- Count things (for the report)

**View Changes** are also quite important. When a ship moves on or off grid, for each ship on that grid, there is a view change. So one ship warping into a grid of 50, means there's about 50 view changes. This is the part that can grow fast in crowded spots.

### The Updates
For each spot that contains activity, each tick the spot will build one list of events for that tick.
- A full state for each ship that just landed
- An order for each ship that changed course

The updates are a big reason why crowded spots grow roughly by `ships * ships`. Which can be taxing exponentially. In the case of bots, you can limit this by incorporating solar system limits and trying to move bots out when solar systems grow too large.

### Spawning
Upon simulation start, ships are placed as if it's been going on for hours. Ships get placed mid-warp, or placed as if they've been midway through their stay at a particular spot.

## Results
For the results, please check [this](https://github.com/Reyder95/eve-rs/blob/main/notes/scale-prototype.md) out, as it will give a good idea on what performance you can expect with this architecture. Please keep in mind, this doesn't take into account server load, market load, etc. So the goal is to have a lot of headroom to work with.

