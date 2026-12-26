# The Wiretap

A middleman between the client and server. The wiretap lives [here](https://github.com/Reyder95/eve-rs/tree/main/tools/wiretap/src).

It catches messages that are made from the client to the server and lets us debug and test. It's not used in the main thing, as it's primarily a debugging tool.

## Relay
As mentioned before, the wiretap sits between the client and the server. The client connects to the wiretap, and the wiretap connects to the real server and passes every byte through unchanged, keeping a copy of each message.

For every connection it accepts, it opens three threads. The first is the writer: it starts the other two, then saves everything they send it to the recording file. The other two each handle one direction, one from client to server, and one from server to client.

Each direction thread forwards the bytes first, then uses its own FrameBuffer to cut them into whole messages. Each message is sent to the writer as a record: its direction, when it arrived, and the message itself.

You can check it out here:
- [relay.rs](https://github.com/Reyder95/eve-rs/blob/main/tools/wiretap/src/relay.rs)
