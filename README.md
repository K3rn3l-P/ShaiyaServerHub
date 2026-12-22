# ShaiyaServerHub

A Windows desktop console by K3rn3l to automate and control a Shaiya game server, meant for the administrator who runs it on the server itself.

Archived: no longer maintained.

It replaces running the server's SQL, PowerShell and batch scripts by hand and creating their Task Scheduler tasks one by one.
For security, use it locally, directly on the server. It is a WPF application written in C# for .NET Framework 4.8.

## Features

- Server overview: services, scheduled tasks, web server, maintenance mode and security status in one dashboard (`ShaiyaServerHub/MainWindow.xaml.cs`).
- Scripts: run, edit and create `.sql`, `.ps1` and `.bat` files without recompiling (`ShaiyaServerHub/Core/ScriptRunner.cs`).
- Scheduling: create and edit Windows tasks with several triggers, including event triggers (`ShaiyaServerHub/Core/TaskSchedulerService.cs`).
- Command channel: install, verify and administer the `PSM_Cmd` database that sends commands to the game server (`ShaiyaServerHub/Core/PsmCmdRepository.cs`).
- Security: a test suite for SQL Server, Windows and the website, plus Windows Firewall management (`ShaiyaServerHub/Core/FirewallManager.cs`).
- Web server: control XAMPP/Apache (IIS is only a stub) and edit the website settings (`ShaiyaServerHub/Core/WebServer/IWebServer.cs`).
- Key rotation: replace the security keys and re-encrypt `update.sah` in the patches (`ShaiyaServerHub/Core/SahCrypt.cs`).
- AI assistant (off by default): ask about the server in a chat or on Telegram, with approval rules for actions (`ShaiyaServerHub/Core/Ai/AgentBrain.cs`).

## Requirements

- Windows with a Shaiya server and Microsoft SQL Server (the command channel scripts mention Express 2022 as suitable).
- `sqlcmd`, `powershell` and `schtasks`.
- .NET Framework 4.8, and administrator rights to run the application.
- The .NET SDK to build it. The only NuGet package is `System.Text.Json`.

## Installation

1. Create a `.env` file in the repository root with the keys `PSMCmdOwner_PASSWORD` and `ShaiyaTaskAgent_PASSWORD`.
2. Build and copy the default scripts:

   ```bat
   build-and-copy.bat
   ```

3. Copy the whole folder `ShaiyaServerHub\bin\Release\ShaiyaServerHub\` to the server.
4. Start `ShaiyaServerHub.exe` and accept the administrator prompt.
5. Set up the database and services as described in the [installation guide](docs/INSTALL.md).

> **Note:** read [the command channel steps](docs/INSTALL.md#install-the-command-channel) before pressing **Install / Repair PSM_Cmd**.
> The old command procedure in `PS_GameDefs` is removed only when you run `06_remove_old.sql` by hand.

## Before you use it

The repository contains values from the author's own test setup. Replace them with yours:

| File | What to replace |
|---|---|
| `ShaiyaServerHub/Core/HubSettings.cs` | Default address of the AI web search server (`DefaultAiWebSearchUrl`) and the local network range of the firewall rules (`FirewallLanCidr`) |
| `ShaiyaServerHub/DefaultScripts/functions/psm_cmd-scc/sql/04_principals_grants.sql` | Names of the website and gameplay SQL logins |
| `ShaiyaServerHub/DefaultScripts/functions/windows-firewall/ps1/Apply-ShaiyaFirewall.ps1` | Default local network range (`$LanCidr`) |
| `ShaiyaServerHub/DefaultScripts/scripts/ps1/genera_chiavi_ssl-IIS.ps1` | Host name of the certificate |
| `ShaiyaServerHub/DefaultScripts/scripts/ps1/genera_chiavi_ssl-XAMPP.ps1` | Host name of the certificate |
| `ShaiyaServerHub/DefaultScripts/testsuite/ps1/websecurity/security-web-audit.ps1` | Default host name in `$TargetUrl` |

## Usage

To run a script, open **Scripts** and press **▶ Run**. To schedule it, press **🕑 Schedule** on the same row.
The **IT/EN** switch changes the interface language; Italian is the default.

Tasks created by the Hub call it without a window:

```bat
ShaiyaServerHub.exe --run "<script>"
```

Every view, the scheduled tasks, the SQL accounts and common problems are described in the [usage guide](docs/USAGE.md).

## Documentation

- [Installation guide](docs/INSTALL.md): build, SQL script order, services, configuration files and first check.
- [Usage guide](docs/USAGE.md): views, scheduled tasks, command channel, AI assistant and troubleshooting.
- [Changelog](CHANGELOG.md): changes by date.

## Credits

- K3rn3l: author of ShaiyaServerHub.
- PatchMaker: source of the dark and gold theme.
- `shaiya-legacy-updater`: origin of the ESAH encryption code in `SahCrypt.cs`.
- Sysinternals Autoruns: used, after a download from within the application, to detect new autostart entries.
