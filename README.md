<pre align="center" title="nukyro">
          █                &#32;
█▀▄  █ █  █▄▀  █ █  █▀▀  █▀█
█ █  █▄█  █▀▄  ▀▀█  █    █▄█
               ▀▀▀         &#32;
</pre>

<p align="center">
  <samp>C# &nbsp; / &nbsp; WPF &nbsp; / &nbsp; PowerShell</samp>
</p>

<h2 align="center">BF6 Server Picker &nbsp;<sup><a href="https://github.com/nukyro/bf6-server-picker/releases/tag/v1.0.0"><code>v1.0.0</code></a></sup></h2>

<p align="center">
  A portable Windows app for Battlefield 6.<br>
  Choose from <strong>24 locations</strong> across <strong>7 regions</strong>, compare ping and find open Portal servers.
</p>

<p align="center">
  <strong><a href="https://github.com/nukyro/bf6-server-picker/releases/latest/download/BF6-Server-Picker-Windows.zip">↓ Download for Windows</a></strong>
  &nbsp; · &nbsp; <a href="https://github.com/nukyro/bf6-server-picker#quick-start">Quick start</a>
  &nbsp; · &nbsp; <a href="https://github.com/nukyro/bf6-server-picker">Source code</a>
</p>

<details>
<summary><strong>How the picker works</strong></summary>

- [Latency checks](https://github.com/nukyro/bf6-server-picker/blob/main/src/LatencyProbe.cs) measure round-trip time to AWS endpoints. In-game ping can differ.
- [Matchmaking filters](https://github.com/nukyro/bf6-server-picker/blob/main/src/MatchmakingFilter.ps1) use Windows Firewall rules scoped to outbound UDP traffic from `bf6.exe`.
- [In-game readings](https://github.com/nukyro/bf6-server-picker/blob/main/src/ServerBrowserOcr.ps1) use Windows OCR to read ping locally from the visible server list.

[Build and test](https://github.com/nukyro/bf6-server-picker#build-from-source) &nbsp; · &nbsp; [Report a bug](https://github.com/nukyro/bf6-server-picker/issues/new/choose)

</details>
