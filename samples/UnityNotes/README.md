# Using WebTransport in Unity

The [Unity installation guide](../../README.md#unity) covers the Git URL and tarball for Windows x64. Both include the managed client and its native dependencies. Unity WebGL, Android, iOS, macOS and Linux are unsupported in v0.3.1.

## Connection lifetime

- Use the `WebTransport` namespace. Call `WebTransportClient.ConnectAsync` once for a session, then open streams or send datagrams as needed.
- Hold the client and session on a component or service while the connection is active. Cancel pending reads when the owner shuts down, then dispose streams, the session and the client in that order.
- Use streams when order matters and datagrams for updates that can be lost. The [C# example](../../README.md#send-and-receive) demonstrates both.

See [session lifetime and troubleshooting](../../docs/sessions.md) for disconnects and native loader errors. To assemble the package locally, follow the [build guide](../../docs/build.md#assemble-packages).
