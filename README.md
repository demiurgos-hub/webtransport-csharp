# WebTransport for C# and Unity

We created this client for [Golem Engine](https://golemengine.dev/) so Unity games could connect to multiplayer servers over WebTransport. You can use it with any compatible WebTransport server.

Send reliable commands and time-sensitive updates over one WebTransport connection. A .NET app or Unity game can use an ordered stream for chat and datagrams for player positions, where a fresh update matters more than a missed one.

[NuGet](https://www.nuget.org/packages/Demiurgos.WebTransport.Client) · [Unity](#unity) · [C# example](#send-and-receive) · [Release notes](CHANGELOG.md) · [Build from source](docs/build.md)

**Windows x64 only.** Version 0.3.1 targets .NET Standard 2.1 and bundles the Windows native libraries. Unity WebGL, mobile, Linux and macOS are unsupported.

![A C# client sends chat on a reliable stream. One position datagram is lost and the next still arrives.](docs/session.svg)

## Install

### .NET

Run this in your project directory. NuGet pulls in the matching native package automatically.

```powershell
dotnet add package Demiurgos.WebTransport.Client --version 0.3.1
```

### Unity

In Unity 2021.3 or later, open **Window → Package Manager → + → Add package from git URL** and paste the tagged package URL.

```text
https://github.com/demiurgos-hub/webtransport-csharp.git#upm/v0.3.1
```

For a local install, download [io.demiurgos.webtransport-0.3.1.tgz](https://github.com/demiurgos-hub/webtransport-csharp/releases/download/v0.3.1/io.demiurgos.webtransport-0.3.1.tgz) and choose **Add package from tarball**. Both options include the managed assemblies and native plugins.

## Send and receive

Use a WebTransport server that accepts HTTP/3 connections with a trusted TLS certificate. This .NET console example expects the server to echo stream data and accept datagrams. Replace the URL in `Program.cs` with your endpoint.

```csharp
using System;
using System.Text;
using System.Threading;
using WebTransport;

await using var client = new WebTransportClient();
await using var session = await client.ConnectAsync(new Uri("https://example.com/transport"));
await using var chat = await session.OpenBidirectionalStreamAsync();

await chat.WriteAsync(Encoding.UTF8.GetBytes("Hello, team!\n"));
await session.SendDatagramAsync(Encoding.UTF8.GetBytes("position 42 17"));

using var timeout = new CancellationTokenSource(TimeSpan.FromSeconds(5));
var buffer = new byte[256];
int count = await chat.ReadAsync(buffer, timeout.Token);
Console.WriteLine($"Received {count} bytes on the chat stream.");
```

`ConnectAsync` completes when the server accepts the session. Each stream preserves byte order, so a single read may contain part of a message or several messages. Datagrams can arrive out of order or go missing. Use `ReceiveDatagramAsync` to read one at a time.

In Unity, place the connection code in an async method and keep the session alive while the game needs it. See [session lifetime and troubleshooting](docs/sessions.md) for timeouts, peer disconnects and native loading errors.

## Credits

Developed by [Demiurgos](https://github.com/demiurgos-hub) under the [MIT license](LICENSE). The Windows packages include [Microsoft MsQuic](https://github.com/microsoft/msquic) for QUIC and TLS.
