# The Wire

The wire is the main crate that translates between the Eve online client's data format and rust. Eve Online uses a proprietary binary serialization protocol named Marshal (or `blue.Marshal`). It is an extended version of Python's built-in `marshal` format. Marshal is a method the client uses to encode and decode Python object graphs for local configuration files and network messages. The wire helps us realize this by handling decoding, encoding, zero-compression, and more. It's essentially the method by which the client and server can communicate effectively.

## Messages

A message is one complete marshalled value. It is in this format:

```
0x7e header | shared-object count | one value (PyValue in our case)
```

The wire's encoder takes rust data and creates a set of bytes in Eve's Marshal format. While the decoder takes an Eve Marshal Message and decodes it into our rust data via a custom *PyValue* layer.

There are many opcodes and PyValue types. You can find them in the following files.
- [opcode.rs](https://github.com/Reyder95/eve-rs/blob/main/crates/wire/src/opcode.rs)
- [value.rs](https://github.com/Reyder95/eve-rs/blob/main/crates/wire/src/value.rs)

## Marshal Values (and PyValue)
A marshal value is usually in the following format

```
opcode | value
```

But it gets complicated between each individual value. 
- Some values may be in the format `opcode | length | value`
- Some values may be in a simpler format such as `opcode | value`
- Some opcodes are meant to signify there is no data, so it might just be `opcode`
- Some may contain lists or dictionary values. So it could be `opcode | count | value1 | value2` or `opcode | count | value | key | value | key`
  - Some lists or dictionaries do not contain a count, but rather end with a terminator.

The opcode itself explains what the following value is, and thus the encoder and decoder act based on the opcode.

You can see what each value expects by analyzing the encoder and decoder:
- [encode.rs](https://github.com/Reyder95/eve-rs/blob/main/crates/wire/src/encode.rs)
- [decode.rs](https://github.com/Reyder95/eve-rs/blob/main/crates/wire/src/decode.rs)

## Zero Compression
Eve has a proprietary format known as a *packed row*. Since Eve uses Microsoft SQL Server to handle much of its data, sending Python Dicts back and forth would keep repeating every column name in every row, and just be a hassle and waste a lot of data. Packed rows are a byte-focused way of avoiding that.

The problem with packed rows is they send a *ton* of zero bytes (`00`). Zero-compression lets us remove all the zeros but includes a method to add them back and reconstruct the packed row in the result.

You can check out the code for this here:
- [zero_compression.rs](https://github.com/Reyder95/eve-rs/blob/main/crates/wire/src/zero_compression.rs)

## Reader
In order to read bytes effectively, a Reader was built to read messages so the decoder can decode without crashing.
- It keeps its own place, so the decoder never has to keep track of that.
- It makes bad input safe. The reader will return Errors, which other parts of the code can use to handle them safely.
- It utilizes a `peek_u8` method that lets us look at the next byte without moving the position.
- Carries the decoder's state. So it can handle the following across multiple levels of decoding:
  - depth - How deeply nested we are
  - shared - Saved values that references copy from
  - copied_values - How much copying references have done

Check out the code for that here:
- [reader.rs](https://github.com/Reyder95/eve-rs/blob/main/crates/wire/src/reader.rs)

## String Table
A list of common strings sent as `0x11` and a number. This is a shared list that both sides (client and server) already know. It incorporates simple methods to retrieve a string at a particular index, or retrieve the index of a particular string.

**Note: A string table expects the value in 1-based notation. Which means, the array starts at 1, and goes up to length. As opposed to the array starting at 0, and going up to length - 1**


You can check the code here:
- [string_table.rs](https://github.com/Reyder95/eve-rs/blob/main/crates/wire/src/string_table.rs)

## Packed Rows
A compact way to send database rows. Packed Rows are used to send database information between client and server. It is in the following format

```
2a                  packed row opcode
<descriptor>        the full descriptor the first time, or 1b <slot> after that
<size>              how many packed bytes follow (1 byte, or ff and a 4-byte length)
<packed bytes>      the fixed-size columns, zero-compressed
<value> <value> ... one normal marshal value per string or bytes column
```

Allows whoever receives it to read the descriptor and understand where each column is in the raw bytes received, instead of sending an opcode for every single entry in the set of database rows. It saves a lot of data. This is used in conjunction with zero compression to save even more data, before being decoded into something usable.

It is also worth noting the descriptor is sent once, and then shared. So the descriptor isn't needed to be sent multiple times.

Check it out here:
- [packed_row.rs](https://github.com/Reyder95/eve-rs/blob/main/crates/wire/src/packed_row.rs)

## Shared Objects
A method of saving one object and being able to refer back to it at a later time. You can think of these like footnotes. *Give an object a specific number, refer back to that number whenever you want the object.*

This is used a lot with Packed Rows. Where the descriptor is a Shared Object, and every row gets to look at the descriptor. The descriptor is written once and then saved to be viewed again when needed.

**Note: It's important to understand, each message is isolated. Things do not persist between messages.**

Check out the code for that here:
- [shared.rs](https://github.com/Reyder95/eve-rs/blob/main/crates/wire/src/shared.rs)

## zlib
Most of the data the Eve client sends to the server arrives compressed. In order to decode such messages, we need to decompress them first. We use zlib for this.

*zlib* is a general-purpose compression format, not specific to Eve. You can read more about it [here](https://github.com/madler/zlib). We use the [flate2](https://github.com/rust-lang/flate2-rs) crate to decompress via zlib.

zlib compression makes itself known through the header byte. Instead of the normal marshal header `7e`, it sends its own zlib header `78`.

**Note: This is not the same as zero-compression. Zero-compression only focuses on the fixed-size bytes of one packed row. zlib handles compression across the entire message**

You can check our implementation of this here:
- [zlib.rs](https://github.com/Reyder95/eve-rs/blob/main/crates/wire/src/zlib.rs)

## FrameBuffer
The Eve client sends its messages over TCP. TCP can cut messages short, or send multiple messages through one message stream. The Frame Buffer allows us to "connect the dots" from broken messages into a full message that we can work with as normal.

Every message is sent with its length in front, as a 4-byte little-endian number. The Frame Buffer collects bytes as they arrive and only sends back a message once all of it is there.

It covers the following scenarios:
- Receiving half a message. The rest of the message would come at a later read.
- Several messages being stuck together in one read.
- An entire message, plus the start of the next one.

You can check out how it does this here:
- [frame.rs](https://github.com/Reyder95/eve-rs/blob/main/crates/wire/src/frame.rs)

## Display
Lastly, in order for debugging to be easier and human readable, the Display section handles outputting of PyValues in ways that make sense.

For example
- A PyBool of type `true` will output `True`.
- A PyInteger of `43` will output `43`.
- A PyDict prints like a Python dict: `{b"a": 5}`
- A packed row shows its column names: `Row(typeID=587, flag=True)`

This completes a process of

`Client (in Python) sends byte data -> Server (in Rust) receives byte data -> FrameBuffer cuts out one message -> Decompress (if it starts with 78) -> Decode to PyValue -> Display as text`

**Note: Display isn't part of the normal path. It's only added when someone needs to view logs of some kind.**

You can check out the code here:
- [display.rs](https://github.com/Reyder95/eve-rs/blob/main/crates/wire/src/display.rs)


