# The Wire

The wire is the main crate that connects the Eve online client to the server, and vice versa. Eve Online uses a proprietary binary serialization protocol codenamed Marshal (or `blue.Marshal`). Marshal is a method the client uses to encode and decode Python object graphs for local configuration files and network packets. The wire helps us realize this by handling decoding, encoding, compression, decompression, and more. It's essentially the method by which the client and server can communicate effectively.

## Messages

A message is one complete marshalled value. It is usually in this format:

```
0x7e header | shared-object count | one value (PyValue in our case)
```

The wire's encoder takes rust data and creates a set of bytes in Eve's Marshal format. While the decoder takes an Eve Marshal Message and decodes it into our rust data via a custom *PyValue* layer.

There are many opcodes and PyValue types. You can find them in the following files.
- [opcode.rs](https://github.com/Reyder95/eve-rs/blob/main/crates/wire/src/opcode.rs)
- [value.rs](https://github.com/Reyder95/eve-rs/blob/main/crates/wire/src/value.rs)
