# System map

Back to the [README](../README.md).

Together these projects run, protect and administer a private Shaiya server: game DLLs, launcher, website, command channel and control console.
An arrow shows what one project gives to another. A dashed line means that both contain the same code.

```mermaid
flowchart TD
    r_PSM_Cmd_SecureCommandChannel["<b>PSM_Cmd-SecureCommandChannel</b><br/>SQL command channel"]
    r_Shaiya_Core["<b>Shaiya-Core</b><br/>game and client DLLs"]
    r_shaiya_legacy_updater["<b>shaiya-legacy-updater</b><br/>game launcher and API"]
    r_shaiyaserver_ep6["<b>shaiyaserver-ep6</b><br/>archived server DLLs"]
    r_ShaiyaServerHub["<b>ShaiyaServerHub</b><br/>server control console"]
    r_ShaiyaWebsite["<b>ShaiyaWebsite</b><br/>website and admin panel"]
    r_PSM_Cmd_SecureCommandChannel -.-|"same code"| r_ShaiyaServerHub
    r_PSM_Cmd_SecureCommandChannel -->|"game commands"| r_ShaiyaWebsite
    r_PSM_Cmd_SecureCommandChannel -->|"game commands"| r_shaiya_legacy_updater
    r_Shaiya_Core -->|"sessions table<br/>login module"| r_ShaiyaServerHub
    r_Shaiya_Core <-->|"client DLL<br/>login nonces"| r_ShaiyaWebsite
    r_Shaiya_Core <-->|"client DLL<br/>launcher"| r_shaiya_legacy_updater
    r_Shaiya_Core -.-|"same code"| r_shaiyaserver_ep6
    r_shaiya_legacy_updater -->|"encryption format<br/>ban procedure"| r_ShaiyaServerHub
    r_shaiya_legacy_updater -.-|"same code"| r_ShaiyaWebsite
```

## Who does what

| Project | What it does | Where it runs | Cannot do alone |
|---|---|---|---|
| [ShaiyaServerHub](https://github.com/K3rn3l-P/ShaiyaServerHub) | Runs scripts and tasks, maintenance, key rotation, AI assistant | Server | Needs a Shaiya server; game commands need the `PSMagent` DLL |
| [PSM_Cmd-SecureCommandChannel](https://github.com/K3rn3l-P/PSM_Cmd-SecureCommandChannel) | Sends allowed commands to the game server from SQL, with an audit log | SQL Server | Needs the game server |
| [Shaiya-Core](https://github.com/K3rn3l-P/Shaiya-Core) | Login, anti-cheat and gameplay changes | Server and player's computer | The client DLL needs a launcher and a web address for reports |
| [shaiya-legacy-updater](https://github.com/K3rn3l-P/shaiya-legacy-updater) | Logs players in, patches and starts the game | Player's computer and server | Needs the game database and the game client |
| [ShaiyaWebsite](https://github.com/K3rn3l-P/ShaiyaWebsite) | Player pages, staff panel and an updater API | Server | Needs the game database |
| [shaiyaserver-ep6](https://github.com/K3rn3l-P/shaiyaserver-ep6) | Archived DLL framework; not needed to try the others | Server and player's computer | Needs the game programs |

## What happens when maintenance starts

```mermaid
sequenceDiagram
    participant H as ShaiyaServerHub
    participant D as SQL Server
    participant W as Website
    participant L as Launcher
    H->>D: turn maintenance on
    H->>D: send an in-game notice
    H->>D: kick normal players
    W->>D: read the flag on a page load
    W->>W: cache the flag in a file
    L->>W: ask for the status
    W-->>L: maintenance is on
```

1. The Hub sets `Enabled` in `PS_UserData.dbo.MaintenanceMode` (`ShaiyaServerHub/MainWindow.xaml.cs`).
2. It runs `notice-enter.sql`, which calls `usp_SendNotice` in `PSM_Cmd` (`ShaiyaServerHub/DefaultScripts/manutenzione/sql/notice-enter.sql`).
3. It sends `/kickuid` for each normal player through `usp_RunCommand`, and repeats every 15 seconds while the Hub is open (`ShaiyaServerHub/MainWindow.xaml.cs`).
4. When a page is loaded and the cached status is at least 10 seconds old, the website reads the flag (`modules/stats_logic.php` in `ShaiyaWebsite`).
5. It writes the flag to a temporary file (same file).
6. The launcher asks for the status every 20 seconds (`Updater/MainWindow.xaml.cs` in `shaiya-legacy-updater`).
7. `api/status.php` reads that file and answers; the launcher shows "Maintenance" (`Updater/api/status.php` in `ShaiyaWebsite`, `ServerSide/Updater/api/status.php` in the updater).

The launcher only learns of a change after a website page load has read the flag. `status.php` renews the same cache with the old flag, so one page load may not be enough.
The website and `status.php` must run on the same machine.

## What happens when keys rotate

```mermaid
sequenceDiagram
    participant H as ShaiyaServerHub
    participant F as Server files
    participant D as SQL Server
    participant G as Game services
    participant L as Launcher
    participant A as Updater API
    H->>F: write new keys
    H->>F: re-encrypt the patches
    H->>D: delete game sessions
    H->>G: restart login and game
    G->>F: load the new keys
    L->>A: log in
    A->>D: save a new session token
    A-->>L: token and keys
```

The first four steps are in `ShaiyaServerHub/DefaultScripts/keyrotation/ps1/Rotate-ShaiyaKeys.ps1`.

1. It writes a new `ClientSecret`, `TokenSecret` and `PatchKeyHex` to `GMSecurity.ini`.
2. It re-encrypts `update.sah` inside each `.patch` file, using the Hub's own command line.
3. It deletes the rows of `GameSecuritySessions`.
4. It restarts `ps_game` and `ps_login`. If one does not stop, it starts neither and asks for a manual restart.
5. `sdev-login.dll` from `Shaiya-Core` reads each key again the first time it needs it after the restart.
6. The player logs in through the launcher.
7. The API saves a new token (`ServerSide/Updater/api/common.php` in `shaiya-legacy-updater`).
8. The answer carries the token and, if they are set in the API's `config.php`, the archive key and the patch key (same file).

## Order to try them

1. Prepare SQL Server and a Shaiya game server.
2. Build the DLL and install [the command channel](https://github.com/K3rn3l-P/PSM_Cmd-SecureCommandChannel#install-order-new-server-or-migration).
3. Set up [the website](https://github.com/K3rn3l-P/ShaiyaWebsite#installation--setup).
4. Deploy [the launcher and its API](https://github.com/K3rn3l-P/shaiya-legacy-updater#server-deployment), and run its `ServerSide_SQL` scripts.
5. Build [the Shaiya-Core modules](https://github.com/K3rn3l-P/Shaiya-Core#build).
6. Install [ShaiyaServerHub](INSTALL.md).

## What is not here

- The game server, the game client and the game databases.
- The script that creates `MaintenanceMode`, and the check in `usp_Try_GameLogin_Taiwan` that blocks logins during maintenance.
- The server's own `GMSecurity.ini` and the updater's `config.php`. The sample `config.sample.php` does not read the rotated keys from `GMSecurity.ini`:
  your `config.php` has to.
