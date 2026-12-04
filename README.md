# WSL catalog

This catalog adds Deskport, a Docker-based virtual desktop for connecting to a VNC server, to WSL on x64 Windows. It includes the container images and runs locally.

## Add the catalog

In an administrator PowerShell window, run:

```powershell
New-ItemProperty `
  -Path 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Lxss' `
  -Name DistributionListUrlAppend `
  -PropertyType String `
  -Value 'https://raw.githubusercontent.com/kingces95/wsl-catalog/main/manifest.json' `
  -Force
```

For a PC that already has an appended catalog, add the Deskport entry to that catalog instead of replacing its URL.

## Install and run

Run these commands under your own Windows profile. Replace `your-vnc-host.example:0` with the target VNC host and display.

```powershell
wsl --list --online
wsl --install Deskport --name Deskport --no-launch
wsl --distribution Deskport --user root --exec deskport-session run your-vnc-host.example:0
```

Leave that terminal open and visit `http://127.0.0.1:6081/vnc.html?autoconnect=1&resize=scale`. The console starts in view-only mode. To take control, run `wsl --distribution Deskport --user root --exec deskport human` from another terminal. Use `deskport ai` in the same command to return to view-only mode. Press Ctrl+C in the session terminal to stop Deskport.

See the release for the image and its SHA-256 digest. The image contains Ubuntu 24.04 LTS packages with their copyright notices under `/usr/share/doc/` and Deskport's MIT license under `/usr/share/doc/deskport/`.
