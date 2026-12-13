# Build and test on Windows x64

[Install a release](../README.md#install) · [Session lifetime and troubleshooting](sessions.md)

Run these commands from the repository root in PowerShell. The managed tests target .NET 8. Live connections and some native tests are opt-in, so a passing default run alone does not verify a live session.

```powershell
dotnet test WebTransport.sln
```

## Build the native library

Use Visual Studio 2022 with the C++ desktop tools, CMake 3.25 or newer for the version 6 presets, and vcpkg. If you have vcpkg, set `$env:VCPKG_ROOT` to its root. For a first installation, run the following in the same shell you will use for the build.

```powershell
$env:VCPKG_ROOT = Join-Path $env:USERPROFILE "dev\vcpkg"
git clone https://github.com/microsoft/vcpkg.git $env:VCPKG_ROOT
& "$env:VCPKG_ROOT\bootstrap-vcpkg.bat"
```

The `windows-msquic` preset enables native test hooks and restores MsQuic from [vcpkg.json](../vcpkg.json) into the CMake build tree. Build the test assembly before copying both DLLs into its output directory.

```powershell
.\scripts\build-native.ps1 -Preset windows-msquic
dotnet build WebTransport.sln
$native = "artifacts/native-build-msquic/native/webtransport_native/Release"
$tests = "tests/WebTransport.Interop.Tests/bin/Debug/net8.0"
Copy-Item "$native/webtransport_native.dll", "$native/msquic.dll" -Destination $tests -Force
$env:WEBTRANSPORT_REQUIRE_NATIVE_HOOKS = "1"
dotnet test WebTransport.sln --no-build
```

## Test a live session

With Go installed, the [local test server](../tests/WebTransport.Interop.Tests/TestServers/GolemWebTransportServer/) can exercise stream framing, peer close information and idle expiry on loopback. It uses Golem Engine, a Go multiplayer server library, as a test peer. Leave `GOLEM_WEBTRANSPORT_INTEROP_URL` unset for this run.

```powershell
$env:GOLEM_WEBTRANSPORT_START_TEST_SERVER = "1"
dotnet test WebTransport.sln --no-build --filter FullyQualifiedName~LiveWebTransportTests
```

For your own server, set `WEBTRANSPORT_INTEROP_URL` to its HTTPS WebTransport endpoint before running the live tests. The configured endpoint tests open a session, write stream data, send a datagram and exercise disposal. Use `WEBTRANSPORT_ALLOW_UNTRUSTED_CERTS=1` only for isolated development endpoints with test certificates.

The separate `WEBTRANSPORT_MSQUIC_TEST_URL` setting enables a lower-level event check. Connection, close and error events all satisfy that check.

## Assemble packages

Use a fresh shell with `VCPKG_ROOT` set. The release preset disables test hooks and builds under `artifacts/native-build-msquic-release/`.

```powershell
.\scripts\Build-Packages.ps1 -Configuration Release -NativePreset windows-msquic-release -Rid win-x64
```

The script stages native assets, writes NuGet packages to `artifacts/nuget/` and assembles the Unity package in `artifacts/upm/io.demiurgos.webtransport/`. The source directory [upm/io.demiurgos.webtransport](../upm/io.demiurgos.webtransport/) is a template. The `upm` branch contains the assembled package at its root, tagged `upm/vX.Y.Z` for Unity Package Manager.

To check the packaging scripts locally without building native code or running tests, use the following command. Its output can lack required DLLs and is unsuitable for release.

```powershell
.\scripts\Build-Packages.ps1 -Configuration Release -SkipNativeBuild -SkipTests -AllowMissingNativeAssets
```
