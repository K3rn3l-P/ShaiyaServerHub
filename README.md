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

## Branches

`main` and `build-check` contain exactly the same files: use `main`.

## Works with

An arrow shows what one project gives to another. A dashed line means that both contain the same code.

```mermaid
flowchart TD
    r_PSM_Cmd_SecureCommandChannel["<b>PSM_Cmd-SecureCommandChannel</b><br/>SQL command channel"]
    r_Shaiya_Core["<b>Shaiya-Core</b><br/>game and client DLLs"]
    r_shaiya_legacy_updater["<b>shaiya-legacy-updater</b><br/>game launcher and API"]
    r_ShaiyaServerHub["<b>ShaiyaServerHub</b><br/>server control console"]
    r_PSM_Cmd_SecureCommandChannel -.-|"same code"| r_ShaiyaServerHub
    r_Shaiya_Core -->|"sessions table<br/>login module"| r_ShaiyaServerHub
    r_shaiya_legacy_updater -->|"encryption format<br/>ban procedure"| r_ShaiyaServerHub
    style r_ShaiyaServerHub stroke-width:4px
```

- [PSM_Cmd-SecureCommandChannel](https://github.com/K3rn3l-P/PSM_Cmd-SecureCommandChannel): the same command channel SQL as here, plus the source and build script of the `PSMagent` DLL that the Hub needs.
- [shaiya-legacy-updater](https://github.com/K3rn3l-P/shaiya-legacy-updater): the game launcher. The Hub re-encrypts its patches during key rotation, and the AI assistant bans through its `sp_BanUser` procedure.
- [Shaiya-Core](https://github.com/K3rn3l-P/Shaiya-Core): the server and client DLLs. The AI assistant reads the security events and sessions they use, and key rotation restarts the services so `sdev-login.dll` loads the new keys.
- [ShaiyaWebsite](https://github.com/K3rn3l-P/ShaiyaWebsite): the server website. It reads the maintenance flag that the Hub sets, and can send commands through the same command channel.

The [system map](docs/SYSTEM-MAP.md) shows how all the projects fit together.

## Documentation

- [System map](docs/SYSTEM-MAP.md): the related projects, two flows between them and the order to try them.
- [Installation guide](docs/INSTALL.md): build, SQL script order, services, configuration files and first check.
- [Usage guide](docs/USAGE.md): views, scheduled tasks, command channel, AI assistant and troubleshooting.
- [Changelog](CHANGELOG.md): changes by date.

## Credits

- K3rn3l: author of ShaiyaServerHub.
- [K3rn3l-P/shaiya-legacy-updater](https://github.com/K3rn3l-P/shaiya-legacy-updater): origin of the ESAH encryption code in `SahCrypt.cs`.
- [K3rn3l-P/ShaiyaWebsite](https://github.com/K3rn3l-P/ShaiyaWebsite): where the gold colour `#E8C881` of the dark and gold theme first appears, written by Vasil in the original project `ashershaiya/ShaiyaWebsite`; the theme was taken from the `PatchMaker` of shaiya-legacy-updater.
- Sysinternals Autoruns: used, after a download from within the application, to detect new autostart entries.
