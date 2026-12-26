# The Wiretap

A middleman between the client and server. The wiretap lives [here](https://github.com/Reyder95/eve-rs/tree/main/tools/wiretap/src).

It catches messages that are made from the client to the server and lets us debug and test. It's not used in the main thing, as it's primarily a debugging tool.

## Relay
For every connection it detects, it opens three threads. One main worker thread per connection, then two worker threads within; One is a thread from client to server, and the other is a thread from server to client. They read information in either direction to know what's happening and what to report.
