Welcome to the eve-rs wiki!

This is going to be a general overview of the various functions as I build them. So I can understand them better, and others who want to modify the code can understand them better.

As I write crates and go through the phases of connectivity and development, I'll be documenting those things as I learn about them here.

### Table of Contents
**Methods Between Client and Server**
- [wire](https://github.com/Reyder95/eve-rs/wiki/Wire) - The translation layer between our rust server, and the Eve Online client.

**Tools**
- [wiretap](https://github.com/Reyder95/eve-rs/wiki/Wiretap) - A tool to test how the client sends and receives messages. It is put in between the client and server and intercepts messages to determine if what we've built will work.
- [scale](https://github.com/Reyder95/eve-rs/wiki/Scale) - A tool to test a large scale of bots across a multi-threaded architecture. Provides a lot of data which can be seen in [this summary](https://github.com/Reyder95/eve-rs/blob/main/notes/scale-prototype.md)
