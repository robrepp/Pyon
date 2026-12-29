<p align="center">
  <a href="https://pyon.madewithaida.com/"><img src="Resources/Icon.png" width="104" alt="Pyon bunny"></a>
</p>

<h1 align="center">Pyon</h1>

<p align="center">
  <strong>You watch. Pyon skips.</strong><br>
  Pyon clicks YouTube’s Skip button when it becomes available in your active browser.<br>
  It runs in the Mac menu bar or Windows system tray and leaves your pointer where it is.
</p>

<p align="center">
  <a href="https://pyon.madewithaida.com/#get"><img src="Resources/Get-Pyon.png" width="204" alt="Get Pyon for US$1.99"></a><br>
  One purchase covers Mac and Windows, including all future upgrades.
</p>

<p align="center">
  <a href="https://pyon.madewithaida.com/#try">Try the demo</a> ·
  <a href="#build-from-source">Build for free</a> ·
  <a href="https://downloads.madewithaida.com/">Download again</a>
</p>

<p align="center">
  <a href="https://pyon.madewithaida.com/#try">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="Resources/Preview-dark.png">
      <img src="Resources/Preview-light.png" width="100%" alt="A sunset scene marked Skipped by Pyon beside the Mac panel with skip counts, estimated time saved, and mute and login options">
    </picture>
  </a><br>
  <em>Website demo and Mac panel with sample statistics</em>
</p>

## What Pyon does

- **Skips eligible ads.** Keep the YouTube tab in front. Pyon looks for a usable Skip button before and during videos. Ads without one play through.
- **Mutes ads if you choose.** Turn on **Mute during ads** to quiet the player. Pyon tries to restore the sound afterward and leaves a video you already muted alone.
- **Estimates time saved.** If you skip 5 seconds into a 30-second ad and playback resumes, Pyon credits 25 seconds. An unreadable timer adds no time.
- **Puts you in control.** Pause auto-skip or enable launch at login from the bunny menu. No browser extension is required.

## Get started

| Platform | Official build | Browsers | Verification |
| --- | --- | --- | --- |
| macOS 13+ · Apple silicon and Intel | 0.3.4 Beta | Safari, Chrome and Firefox |
| Windows x64 | 0.3.1 Alpha | Chrome and Edge | Microsoft Artifact Signing with a trusted timestamp |

**Mac** · Unzip Pyon, move it to Applications, then open it. Click the menu bar bunny and choose **Open System Settings**. Allow Pyon under **Privacy & Security → Accessibility**. If Pyon is missing, click **+** and select the app. Accessibility grants broad control of your Mac, so only authorize builds you trust.

**Windows** · Extract the ZIP to a permanent folder and run `Pyon.exe` as a regular user. Right-click the bunny in the system tray. Quit the previous copy before installing an update. See the [Windows guide](Windows/README.md) for startup options and troubleshooting.

Play a YouTube video in the foreground. On Mac, look for **Player connected**. Pyon can miss a skip if the browser hides the page address or player controls. Edge, Brave, Arc and Vivaldi are experimental on Mac.

## Build from source

You can build both apps for free without a paid developer account or activation key. [Download the source ZIP](https://github.com/frankliu2023/Pyon/archive/refs/heads/main.zip) and extract it, or clone the repository.

```sh
git clone https://github.com/frankliu2023/Pyon.git
cd Pyon
```

Run the commands for your platform from the repository root. Quit any running copy of Pyon before opening your build.

### macOS

Install Xcode with the macOS SDK. In Terminal, run the detector tests and build the app.

```sh
scripts/test
scripts/build
open ./Pyon.app
```

The script builds for your Mac’s architecture. A clean checkout uses an ad hoc signature. After rebuilding, you may need to grant Accessibility access again.

### Windows

Install the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0). In PowerShell, run the rules tests and publish a self-contained x64 build.

```powershell
dotnet run --project Tests/Windows/RulesTests.csproj -c Release
dotnet publish Windows/Pyon.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -o dist/windows
.\dist\windows\Pyon.exe
```

The executable includes the .NET desktop runtime. Local builds are unsigned by default.

## Privacy and permissions

The desktop app runs locally without an account or analytics. It checks the active page address and player controls. Preferences and totals stay on your device. Pyon does not log URLs or page titles.

- **Mac** uses Accessibility. Optional **Visual detection** on macOS 14+ needs Screen Recording permission. When Pyon detects signs of an ad, it can read text in unlabeled button regions. Images stay in memory and are never saved or uploaded. The last 12 activity changes also stay in memory.
- **Windows** uses UI Automation and takes no screenshots. Local settings and counters live in `%LOCALAPPDATA%\Pyon`.

## Troubleshooting

**Why do Skip clicks and Resumed differ?** Clicks include retries. Pyon counts a return to playback when ad indicators disappear and playback controls return within six seconds of a click. Natural ad endings can count, so time saved is an estimate.

**Why is the video still muted?** If the player removes its volume control or Pyon closes unexpectedly during an ad, you may need to unmute the video manually.

[Report a bug](https://github.com/frankliu2023/Pyon/issues) with your OS, browser, Pyon version and the Skip button label. For purchase or download help, email [support@madewithaida.com](mailto:support@madewithaida.com). Keep private download links, payment details and browsing history out of public issues.

## License

Copyright © 2026 Pyon contributors. [GNU GPL version 3 only](LICENSE) · [Copyright and warranty notice](NOTICE)

You may modify and redistribute Pyon under the GPL. Buying official builds leaves those rights unchanged.

[Made with Aida](https://madewithaida.com/) · Pyon is an independent project unaffiliated with YouTube or Google.
