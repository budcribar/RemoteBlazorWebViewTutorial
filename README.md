# RemoteBlazorWebViewTutorial

Microsoft is currently supporting two Blazor WebView Controls in .NET 10. One control (`Microsoft.AspNetCore.Components.WebView.Wpf`) targets Windows Presentation Foundation (WPF) apps and
the other (`Microsoft.AspNetCore.Components.WebView.WindowsForms`) targets Windows Form (WinForms) apps. 
These Microsoft controls enable developers to create user interfaces for desktop apps using Blazor web technology. 
Desktop apps using Blazor have the full feature set and performance of .NET 10 and are not constrained like a Blazor WebAssembly app.

The Remote versions of the Blazor WebView Controls (`PeakSWC.RemoteBlazorWebView.Wpf` and `PeakSWC.RemoteBlazorWebView.WindowsForms`) serve as a drop-in replacements for the Microsoft controls, 
with the added ability to access the user interface over a secure connection to a public server using a web browser. 
This is achieved by setting up a secure server (`RemoteWebViewService`) in the cloud and pointing your browser to it. 
With a few minor changes, you can run your app locally or remotely control your application.

The RemoteBlazorWebView package allows developers to create a Blazor UI on Windows, Mac, and Linux. 
RemoteBlazorWebView is based on Microsoft's WebView control and `Photino.Blazor`. 
It shares the same server with the WinForms and Wpf controls (`RemoteWebViewService`). 
# Use Cases
The primary use case is to share a desktop application with someone who is somewhere else: a service technician, a coworker, a support desk.
Typically, the application is behind a corporate firewall and is not easily reached from outside. 
The Remote Blazor controls let the desktop application be started in "Remote" mode, which generates a unique Url for the remote user. The person at the PC keeps using the app in its own window, 
hands control to the remote user when they want help, and takes it back when they are done.

Another use case is to be able to monitor data that is behind a firewall or on a private network without the cost and complexity to store the data externally. 
For example, if a brewer wanted to monitor fermentation data such as PH, Gravity, and Pressure they could build an app showing real-time graphical data using Blazor components and, with only a couple of changes, be able to view the user interface with a web browser from outside of the firewall. 

# How it works

`RemoteBlazorWebView.Wpf` has two modes of operation. In the first default mode, it works just like the Microsoft BlazorWebView Controls (see [BlazorDesktopWPF](https://github.com/jorgearteiro/BlazorDesktopWPF)). 
In the second mode, a url is specified on the control's properties. 
In this mode the app still runs on the PC, but its user interface goes through a server, where browsers can show it and send their input back. 
Hosting the server (`RemoteWebViewService`) in the cloud allows you to reach an application which is behind a firewall or does not have a static IP address.

What a remote app can do:

- **Sharing control.** The app shows in its own window with the person at the PC in control, and a remote user joins from a browser and is handed control. One owner, one remote user, any number of read-only viewers. This is the recommended arrangement.
- **A session bar** in every browser: who has control, Give control / Take control, Copy link, and Restart app. It is opt-in: the built-in bar where you put its placeholder, your own markup from a template, or no bar at all.
- **Unattended sessions**, where the remote user gets control as soon as they join.
- **A voice call** between the person at the PC and the remote user.
- **Browser only**, the simplest arrangement: the app runs only in the browser and the window shows the link. The sample programs below start this way.

A source generator writes the setup for you: mark the window with `[RemoteBlazor]` and call the generated `InitializeRemoteBlazor()`. 
See [Converting a WPF Blazor Application to a Remote WPF Blazor Application](WpfBlazor/ConvertToRemoteBlazor.md).


# Demo Video
![RemoteBlazorWebView](https://raw.githubusercontent.com/budcribar/RemoteBlazorWebView/net10/doc/RemoteBlazorWebView.gif)

[Watch the narrated .NET 10 / .NET 11 overview video (MP4)](https://github.com/budcribar/RemoteBlazorWebViewTutorial/releases/latest/download/RemoteBlazorWebView_Demo.mp4)

# Download and run the demo (Windows x64)

Download `Release.zip` from the [10.0.15.3 release](https://github.com/budcribar/RemoteBlazorWebViewTutorial/releases/tag/10.0.15.3), extract it, start `.\RemoteWebViewService.exe` in PowerShell, and run `.\RemoteBlazorWebViewTutorial.WpfApp.exe -u=https://localhost:5001`, `.\RemoteBlazorWebViewTutorial.WinFormsApp.exe -u=https://localhost:5001`, or `.\WpfBlazorRemote\WpfBlazorRemote.exe -u=https://localhost:5001`.

# Build and run the demo

On Windows, install the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) and the
[WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/). Build from the repository root in PowerShell.

```powershell
dotnet build
```

The solution uses NuGet packages by default. To build against source, clone the matching
net10 branch of RemoteBlazorWebView in a sibling directory named `RemoteBlazorWebView`,
build its browser bundle as described in that repository, and build with `-p:EnvBuildMode=Developer`.

Run the WPF sample locally.

```powershell
dotnet run --project RemoteBlazorWebViewTutorial.WpfApp --launch-profile Local
```

For remote use on your own machine, trust the HTTPS developer certificate, install the
matching relay tool, and start the relay. Run the installation command once. If you already
have the tool installed, use `dotnet tool update --global` with the same package and version.

```powershell
dotnet dev-certs https --trust
dotnet tool install --global PeakSWC.RemoteWebViewService --version 10.0.15.3
RemoteWebViewService
```

Leave the relay running and use a second PowerShell window for the samples.

```powershell
dotnet run --project RemoteBlazorWebViewTutorial.WinFormsApp --launch-profile Remote
dotnet run --project WpfBlazorRemote --launch-profile "Shared (localhost:5001)"
```

The WinForms sample displays a link to open in a browser. In the shared WPF sample, use **Copy link**
to open a remote view, then **Give control** from the app window. The shared sample also has
**Shared, unattended** and **Shared + voice** launch profiles.

For a custom relay address or a fixed session ID, pass the arguments explicitly.

```powershell
$sessionId = [guid]::NewGuid()
dotnet run --project RemoteBlazorWebViewTutorial.WinFormsApp --no-launch-profile -- -u=https://localhost:5001 "-i=$sessionId"
```

The same launch profiles are available in Visual Studio. The WPF and WinForms samples have a
**Cloud** profile for the public demo relay at `https://server.remoteblazorwebview.com:34544`.
Use sample data on the public relay and follow any sign-in prompt it shows.

# Using your own server

The local relay uses HTTPS on loopback port 5001. To add a second listener, set
`REMOTEWEBVIEW_DEV_LISTEN_ADDRESS` and `REMOTEWEBVIEW_DEV_CERT_PATH`. You can also set
`REMOTEWEBVIEW_DEV_LISTEN_PORT` and `REMOTEWEBVIEW_DEV_CERT_PASSWORD`. The extra listener defaults
to port 5002. Kestrel endpoints configured in JSON are also additive. For a container deployment,
`REMOTEWEBVIEW_TLS_PORT` sets the port when a container TLS certificate is configured. The client
machine must trust the certificate for the relay address it uses.

# Session access

Treat a session link as private. In a shared session, remote viewers normally join at
`/mirror/<id>` and start without control. Use the session bar to see who has control and hand it
over. The host can reclaim control. In browser-only mode, the relay admits one controlling browser
for the application.

The relay selects its sign-in provider at runtime. Configure authentication for public or
production deployment. The relay documentation covers the available providers, including
RemoteTicket and Azure AD B2C for existing tenants.

[Relay sign-in configuration](https://github.com/budcribar/RemoteBlazorWebView/blob/net10/README.md#sign-in-on-the-relay)

# Convert To Remote
[Converting a WPF Blazor Application to a Remote WPF Blazor Application](WpfBlazor/ConvertToRemoteBlazor.md): the conversion itself, then sharing control, the session bar, unattended sessions, voice and restarting.

The samples in this repository:

| Project | What it shows |
|---|---|
| `WpfBlazor` | A plain WPF Blazor app, the starting point of the conversion |
| `WpfBlazorRemote` | The same app converted, running as a shared session |
| `RemoteBlazorWebViewTutorial.WpfApp`, `.WinFormsApp` | The browser-only arrangement with a mirror in the window, set up by `[RemoteBlazor(Mirror = true, RestartOnRefresh = true, ShutdownOnDisconnect = true)]` |
| `RemoteBlazorWebViewTutorial` | The same on Photino (Windows, Mac, Linux), set up by hand: the generator covers the WPF and WinForms controls |


# Move a Component into Its Own Process
[Moving a Blazor Component into Its Own Process](WpfBlazor/ConvertToRemoteComponent.md): when it's worth it, and how to do it with remote components
