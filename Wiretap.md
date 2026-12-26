# The Wiretap

A middleman between the client and server. The wiretap lives [here](https://github.com/Reyder95/eve-rs/tree/main/tools/wiretap/src).

It catches messages that are made from the client to the server and lets us debug and test. It's not used in the main server, as it's primarily a debugging tool.

## Relay
As mentioned before, the wiretap sits between the client and the server. The client connects to the wiretap, and the wiretap connects to the real server and passes every byte through unchanged, keeping a copy of each message.

For every connection it accepts, it opens three threads. The first is the writer: it starts the other two, then saves everything they send it to the recording file. The other two each handle one direction, one from client to server, and one from server to client.

Each direction thread forwards the bytes first, then uses its own FrameBuffer to cut them into whole messages. Each message is sent to the writer as a record: its direction, when it arrived, and the message itself.

You can check it out here:
- [relay.rs](https://github.com/Reyder95/eve-rs/blob/main/tools/wiretap/src/relay.rs)

## Recording
The relay saves everything to a recording file, which is handled very similarly to byte data that we're already working with. Filetype: `.wiretap`

The data is in the following format

```
"WTAP"                        4 bytes, once, at the start of the file
then for each message:
  direction                   1 byte    00 = client → server, 01 = server → client
  milliseconds                8 bytes   time since the connection opened
  length                      4 bytes   how long the message is
  message                     <length> bytes, exactly as it was sent
```

An example:

```
57 54 41 50                 "WTAP"
01                          to the client
02 01 00 00 00 00 00 00     258 ms  (0x0102)
02 00 00 00                 2 bytes long
7e 01                       the message
```

Just for posterity, these are the reasons behind why it is in this format, and not something like `JSON`.

- We are already receiving raw bytes from the message. JSON cannot hold raw bytes, so it'd have to display them as a string, or we'd have to convert them if we want them to be readable. It would add a *lot* of size to the file at the end, and would hardly be more readable.
- Nothing changes the data in the process of recording. Because it's pure bytes, we're just writing exactly what is sent. No parsing is done.
- No extra dependencies

You can run a recording file through the following command:

```
cargo run -p wiretap -- [check | show] <filepath> [--full]
```

To make a new recording

```
cargo run -p wiretap -- record
```

You can check out the recording code here:
- [recording.rs](https://github.com/Reyder95/eve-rs/blob/main/tools/wiretap/src/recording.rs)

## Inspect
The main location where we inspect the recordings. (The check and show from above when running the commands).

### Check
Runs our decoder against every message, grouping all the failures by failure type so we can easily analyze what went wrong.

Example output:

```
708 messages: 705 decoded, 3 failed
  UnknownOpcode(63): 2 messages, first is #41
  UnexpectedEnd: 1 messages, first is #102
```

### Show
Outputs every message, one line per message. 
- Messages that fail don't stop the run, it'll just say that it cannot decode it due to a specific error
- Long values have a hard limit of 1,000 characters. (You can use --full to turn this off)

An example of an output line

```
#3           12 ms  server -> client  5
```

The wiretap passes data to our wire and decodes everything. This is essentially where everything "connects".