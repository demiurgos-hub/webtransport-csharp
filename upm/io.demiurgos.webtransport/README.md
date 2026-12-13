# WebTransport for Unity

Use reliable streams and independent datagrams over one HTTP/3 connection. The package targets .NET Standard 2.1 and supports the Unity Editor and standalone players on **Windows x64**.

## Install

In Unity Package Manager, choose **Add package from git URL** and paste the URL for the assembled release.

```text
https://github.com/demiurgos-hub/webtransport-csharp.git#upm/v0.3.1
```

You can also download the Unity tarball from [GitHub Releases](https://github.com/demiurgos-hub/webtransport-csharp/releases) and choose **Add package from tarball**.

## Use the client

Import `WebTransport` in your C# script. Keep the client and session alive for as long as you need the connection. Pass an HTTPS WebTransport endpoint to `ConnectAsync`. The [C# example](https://github.com/demiurgos-hub/webtransport-csharp#send-and-receive) shows how to send a chat message on a stream and a position update in a datagram.

## Package contents

- `Runtime/` contains `WebTransport.Client.dll` and `WebTransport.Native.dll`.
- `Plugins/x86_64/` contains `webtransport_native.dll` and `msquic.dll`. Keep both DLLs together.

Unity WebGL, mobile, Linux and macOS are unsupported in this release. See the [troubleshooting guide](https://github.com/demiurgos-hub/webtransport-csharp/blob/main/docs/sessions.md) for native loading and connection errors.
