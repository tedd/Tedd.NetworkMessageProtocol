# Tedd.NetworkMessageProtocol

An experimental message-oriented TCP library for .NET. It frames messages
with a length prefix, provides reusable message objects, and exposes client
and server events for receiving complete messages rather than raw socket bytes.

## Install

```sh
dotnet add package Tedd.NetworkMessageProtocol --prerelease
```

## Working with a message

```csharp
using Tedd;
using Tedd.NetworkMessageProtocol;

var message = new MessageObject(1024);
string text = "Hello";
message.Stream.SizedWrite(in text);
```

Clients use `NmpTcpClient.Connect` and `SendMessageObject`; servers use
`NmpTcpServer.Listen` and subscribe to `ConnectionRequest` and
`NewConnection`. Attach `MessageObjectReceived` handlers and run
`ProcessIncomingAsync` on connected clients to consume messages.
The [client/server integration test](src/Tedd.NetworkMessageProtocol.Tests/ClientServerTest.cs)
contains a complete localhost example.

For a received message, read the payload before the handler returns unless
you explicitly prevent automatic recycling. Keep message sizes bounded and
dispose connections when finished. This package is a beta; it does not provide
transport encryption or authentication. Do not expose it to untrusted peers
without appropriate review and controls.

This release retains the legacy SpanUtils and ObjectPool dependencies for
compatibility. Those packages retain their own licenses.

[NuGet package](https://www.nuget.org/packages/Tedd.NetworkMessageProtocol) |
[Source](https://github.com/tedd/Tedd.NetworkMessageProtocol)

## License

[Apache License 2.0](LICENSE) for this library's code.
