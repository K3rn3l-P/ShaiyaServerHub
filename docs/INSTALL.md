# Installation guide

Back to the [README](../README.md).

## Before you start

The command channel needs things that are **not in this repository**:

| Needed | Used by |
|---|---|
| `PSMagent.signed.dll`, strong-name signed, in `C:\ShaiyaServer\PSM_Client\` | `02_cert_and_assembly.sql` |
| The notes on building and signing that DLL (`clr\BUILD-AND-SIGN.md`) | referenced by `02_cert_and_assembly.sql` |
| The caller patches in `app\` (gameplay procedure, website PHP, worker notes) | referenced by `05_repoint_callers.sql` |

You can find them in [K3rn3l-P/PSM_Cmd-SecureCommandChannel](https://github.com/K3rn3l-P/PSM_Cmd-SecureCommandChannel), which has the source and build script of the DLL, the build notes and the notes for the callers.

`04_principals_grants.sql` also expects two SQL logins to exist already: the website login `Ernoweb@` and the gameplay login.
Both names are the author's and are written in the script: replace them with yours before running it.

## Build the application

1. Create a `.env` file in the repository root (it is for your machine only, do not commit it):

   ```ini
   PSMCmdOwner_PASSWORD=your-password
   ShaiyaTaskAgent_PASSWORD=your-password
   ```

2. Run the build from the repository root:

   ```bat
   build-and-copy.bat
   ```

   For a Debug build use `build-and-copy.bat Debug`. The same from PowerShell:

   ```powershell
   powershell -File ShaiyaServerHub\Build-And-Copy.ps1 -Config Release
   ```

3. Copy the whole folder `ShaiyaServerHub\bin\Release\ShaiyaServerHub\` to the server.

`Build-And-Copy.ps1` runs `dotnet build`, copies `ShaiyaServerHub\DefaultScripts\` into the output folder, writes the passwords
into the command channel scripts there and copies `.env` next to them. A plain `dotnet build` does not copy the scripts.

- The output folder then contains real passwords. Protect it.
- Without `.env`, the placeholders (`<<CAMBIA_PASSWORD_...>>`) stay: fill them in by hand before running the SQL.
- A new build overwrites the default scripts in the output folder. Keep your changes in `DefaultScripts\`, with placeholders for passwords.

## Configure the connection

Start `ShaiyaServerHub.exe` and open the settings. The defaults are server `localhost`, Windows authentication and database `PS_GameDefs`.
Check the server `Bin` folder (`C:\ShaiyaServer\PSM_Client\Bin` by default) and use **Test connection**.

## SQL scripts

There are 35 SQL files in four groups, all under `DefaultScripts\`. Only the first group is an installation sequence.

### Install the command channel

Folder `functions\psm_cmd-scc\sql`. Run the files as `sysadmin`, in this order, from **Functions** → **PSM_Cmd-SCC**:

| Order | File | What it does |
|---|---|---|
| 1 | `00_prereqs.sql` | Enables `clr enabled` and prints related server options |
| 2 | `01_create_db_PSM_Cmd.sql` | Creates the `PSM_Cmd` database and its disabled owner login |
| 3 | `02_cert_and_assembly.sql` | Registers the signed `PSMagent` assembly and the private `dbo.Command` |
| 4 | `03_wrappers_allowlist.sql` | Creates the wrapper procedures, command allowlist, caller profiles and audit log |
| 5 | `04_principals_grants.sql` | Creates `ShaiyaTaskAgent` and grants the minimum permissions |
| 6 | `05_repoint_callers.sql` | Only prints a reminder: patch the callers by hand |
| 7 | `06_remove_old.sql` | Drops the old `Command` procedure and assembly from `PS_GameDefs`, sets `TRUSTWORTHY OFF` |
| 8 | `07_verify.sql` | Checks the installation and sends one test notice |

**⬇ Install / Repair PSM_Cmd** runs these files in order and stops at the first error. It never runs `06_remove_old.sql`: run that one by hand,
because it removes the procedure your callers may still be using. The script itself refuses to run if `PSM_Cmd` is not installed.

On a server that already uses the old `Command` procedure:

1. Run `00` to `04` one at a time with **▶ Run** on each row, and check the log after each.
2. Change the callers as described in `05_repoint_callers.sql`, then test them.
3. Run `06`, then `07`.

### Test suite scripts

Folder `testsuite\sql`: `01` to `09`, `13` to `19`, `23_sql_audit_install.sql` and `security_audit_all_dbs_nosqlcmd.sql`.
**▶ Run all** in **Test Suite** runs the SQL files by name, then the PowerShell and batch checks.

`23_sql_audit_install.sql` changes the server: it creates or re-enables SQL Server Audit objects.
It can also be run alone with **⚙ Install/Verify SQL Audit**.

### Scheduled and maintenance scripts

- `scripts\sql` holds jobs such as backup, log cleanup, notices, automatic EXP and boss spawns. Read them, then run or schedule the ones you need.
- `manutenzione\sql` holds `notice-enter.sql` and `notice-exit.sql`, sent by the maintenance mode on the dashboard.

Maintenance mode also needs the table `PS_UserData.dbo.MaintenanceMode` and a check in the login procedure `usp_Try_GameLogin_Taiwan`.
The scripts for them are not in this repository.

## Services

The Hub watches these Windows services:

- `MSSQLSERVER`
- `PSM_AgentServer` and `PSM_AgentClient`
- `ps_session`, `ps_userLog`, `ps_login`, `ps_gameLog`, `ps_dbAgent` and `ps_game`
- `Apache2.4` for the website (with XAMPP)

The script `scripts\ps1\AutoAvvioServiziShaiya.ps1` starts the game services one minute after finding both `PSM_Agent` services running.
It starts `ps_session` before `ps_userLog`. A note in `ServiceMonitor.cs` says `ps_session` shuts down if `ps_userLog` is not yet listening,
so **▶ Start services** in the Hub uses the opposite order for those two.

## Configuration files

All are next to `ShaiyaServerHub.exe`.

| File or folder | Content |
|---|---|
| `hub.settings.xml` | Settings; passwords, API key and bot token are encrypted with DPAPI for this machine |
| `.env` | Passwords copied by the build |
| `ai\config\` | `models.json` and `policy.json` of the AI assistant |
| `hub.log` | Program start, errors and AI assistant decisions |
| `hub-tasks.log` | Output of scheduled tasks |

## Optional components

| Component | Needed for |
|---|---|
| XAMPP with Apache | Web server view and website checks |
| Environment variables `DB_USER` and `DB_PASSWORD` | Default connection of the site settings editor |
| `tailscale` | The certificate scripts `genera_chiavi_ssl-*.ps1` |
| OWASP ZAP | The `security-zap-audit` scripts in `scripts\ps1\websecurity` |
| `autorunsc.exe` (**⬇ Download/Update Autoruns**) | The `22_autoruns_baseline.ps1` check |
| OpenRouter API key | AI assistant |
| Telegram bot | AI notifications and approvals |
| SQL logins `ShaiyaAiReader` and `ShaiyaAiBanExecutor` | AI SQL queries and bans; their scripts are not in this repository |

Bans call `PS_UserData.dbo.sp_BanUser`, and key rotation clears `PS_UserData.dbo.GameSecuritySessions`. The scripts that create them,
`03_blocked_hwid.sql` and `02_game_security_sessions.sql`, are in the `ServerSide_SQL` folder of
[K3rn3l-P/shaiya-legacy-updater](https://github.com/K3rn3l-P/shaiya-legacy-updater).

For the other projects that work with the Hub, see the [system map](SYSTEM-MAP.md).

## First check

1. Open **Dashboard** and check that the services show the expected state.
2. In **Functions** → **PSM_Cmd-SCC**, press **✓ Verify PSM_Cmd**.
3. If you use Windows authentication, register the login in the command channel: see [the usage guide](USAGE.md#command-channel).
4. In **Test Suite**, press **▶ Run all** and read the summary at the end of the log. Note that this includes the audit installation above.
