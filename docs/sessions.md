# Session lifetime and troubleshooting

[Back to the C# example](../README.md#send-and-receive) · [Build and test](build.md)

## Connecting

Use the HTTPS path your server exposes for WebTransport over HTTP/3. An ordinary HTTP route or WebSocket server cannot accept a WebTransport session. `ConnectAsync` waits for the server to accept the HTTP/3 extended CONNECT request. If the handshake times out, check the endpoint, certificate trust and UDP connectivity.

Set `WebTransportClientOptions` before constructing the client. The defaults allow 10 seconds for connection setup and 30 seconds of transport inactivity. Datagram negotiation is enabled by default.

## Keeping a session open

Keep the client alive for the lifetime of the session. With `await using`, leaving the scope disposes resources in reverse declaration order. A Unity component that connects during startup and exchanges data across frames should retain the client and session until shutdown. Pass a cancellation token to pending reads and receives, then dispose streams, the session and the client asynchronously.

`IdleTimeout` does not send keepalive packets. A server can keep a quiet session open by sending QUIC keepalives. If the native idle timer expires, the client reports a `WebTransportException` with `ErrorCode` set to `WebTransportErrorCode.IdleTimeout`. The message and `NativeErrorCode` retain the platform status.

## Identifying a peer disconnect

An application stream can end or reset before the session receives the peer's close information. Await `session.CloseCompletion` for the session outcome. Ending one stream can leave the session open.

- A peer close message returns `WebTransportCloseInfo` with the peer's application code and UTF-8 reason. Code zero and an empty reason are valid.
- Transport loss, a CONNECT stream ending without a close message, local close or disposal faults the task.
- The first outcome remains available after disposal. Custom implementations of `IWebTransportSessionBackend` must provide this task.

## Native library errors

1. Confirm that the process runs on Windows x64, including the Unity Editor or player.
2. Check that `webtransport_native.dll` and its dependency `msquic.dll` are together. The `Demiurgos.WebTransport.Native` NuGet package stores them in `runtimes/win-x64/native/`. The Unity package stores them in `Plugins/x86_64/`.
3. If the loader reports an incompatible native interface, restore both managed and native packages from the same release. The 0.3.1 loader requires native ABI version 2.

Unity WebGL runs in the browser sandbox and cannot load these Windows DLLs. It would require a separate backend using the browser's WebTransport API.
