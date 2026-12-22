# Usage guide

Back to the [README](../README.md). For setup see the [installation guide](INSTALL.md).

## Contents

- [Folders next to the program](#folders-next-to-the-program)
- [Views](#views)
- [Scheduled tasks](#scheduled-tasks)
- [Command channel](#command-channel)
- [SQL accounts](#sql-accounts)
- [Key rotation](#key-rotation)
- [AI assistant](#ai-assistant)
- [Ideas not implemented](#ideas-not-implemented)

## Folders next to the program

| Folder | Content |
|---|---|
| `scripts\sql\`, `scripts\ps1\` | Scripts of the **Scripts** view |
| `functions\<name>\sql\`, `functions\<name>\ps1\` | One folder per **Functions** tab, for example `functions\psm_cmd-scc\sql` |
| `testsuite\sql\`, `testsuite\ps1\` | Test suite checks |
| `keyrotation\ps1\` | `Rotate-ShaiyaKeys.ps1` |
| `manutenzione\sql\` | Maintenance mode notices |

Scripts are reloaded from these folders, so you can add new ones without recompiling.
The **Functions** and **Test Suite** views always run SQL with Windows authentication.

## Views

### Dashboard

The start view. It has tiles for services, scheduled tasks, scripts and web server, cards for game services, maintenance,
firewall, `PSM_Cmd`, test suite, key rotation and AI, and quick actions. Slow checks run in the background at most every 20 seconds;
**↻ Refresh** forces them.

Maintenance mode disables login for normal players, sends an in-game notice and kicks them. While it is on, the Hub
repeats the kick every 15 seconds, as long as its window is open. It needs the command channel and the
[database objects](INSTALL.md#scheduled-and-maintenance-scripts) created by hand.

When you add a view or a function to the Hub, consider giving it a dashboard card.

### Scripts

**▶ Run** starts a script with a live log. **✎ Edit** opens it in the built-in editor (`Ctrl+S` saves and keeps the encoding),
and **＋ New file** creates a `.sql`, `.ps1` or `.bat` file.

### New task and Scheduled

A task has a main trigger and any number of additional ones:

- `DAILY`, `HOURLY`, `MINUTE`, `ONCE`
- `WEEKLY` with several days, `MONTHLY` with days of the month (such as `1,15`) and months (none selected means every month)
- `LOGON`, `BOOT`, `SHUTDOWN`
- `EVENT`: event log channel, XPath filter and an optional delay in minutes

**🧩 Event generator** builds the filter for a service that changes state, starts or stops. **❓ Guide** shows examples,
including a server restart. The program, arguments and start folder are filled in for you and can be edited.
**Write log** saves the output to `log\<name>.log` in the task's start folder.
**Run as SYSTEM (Windows -E)** makes a SQL script use Windows authentication instead of the SQL login in the settings.

In **Scheduled** you can run a task now, edit it, enable, disable or remove it, read its log and open the Windows Task Scheduler.

Website jobs such as the EXP notice are ordinary scripts: put them in `scripts\` and schedule them like any other.

### Services

Shows each [watched service](INSTALL.md#services) with **▶ Start** or **■ Stop**, and **▶ Start services** for all of them.

### Web server

Shows the state of `Apache2.4`, restarts it, probes `Updater/api/status.php`, reads `mod_status` (enable it in Apache for `127.0.0.1` only) and the expiry of the TLS certificate,
regenerates the certificate, backs up the website and opens the webroot and logs.

**⚙ Site settings** edits `PS_WebSite.dbo.Web_Settings`. Keys are grouped by category, `*_Permissions` values get a basic JSON check
(balanced brackets and quotes only), and heartbeat and secret rows are read-only.

### Functions

- **PSM_Cmd-SCC**: verify and install the command channel, edit the allowlist and caller profiles (**⚙ DB Settings**) and read the audit (**📋 DB Log**).
- **Windows Firewall**: profile state, `Shaiya-*` rules, a recommended configuration and a network test.

> **Warning:** set **LAN network (CIDR)** to your own network before **🛡 Apply recommended posture**. The script allows SSH, RDP and SQL only
> from that network, so a wrong value can lock you out. It also replaces all existing `Shaiya-*` rules and disables other inbound rules.

## Scheduled tasks

The tasks are in the Task Scheduler folder `Task Scheduler Library\ShaiyaServerHub`. Open `taskschd.msc`:
the folder is at the top level, next to `Microsoft`, not inside it.

They run as `NT AUTHORITY\SYSTEM` with the highest privileges, and call `ShaiyaServerHub.exe --run "<script>"`.
Running one by hand from the Task Scheduler does the same as its trigger.

## Command channel

Scripts that call `usp_RunCommand` (automatic boss with `/mmake`, automatic EXP with `/exp2xenable`) are denied with `-3`
when the SQL login is not in `PSM_Cmd.dbo.GmCallerProfile`. This happens with Windows authentication, also for tasks running as `SYSTEM`.
Other scripts, such as backup and cleanup, are not affected.
The kicks of the maintenance mode use the same channel. The Hub does not report a denied kick as an error: check **📋 DB Log** for `DENIED`.

Choose one fix:

- In the settings, press **Enable this login in the command channel (ECONOMY)**. It registers the login currently connected,
  so for scheduled tasks check that `NT AUTHORITY\SYSTEM` is listed under **Caller profiles**, and add it if it is not.
- Use SQL authentication with `ShaiyaTaskAgent`.

## SQL accounts

The two accounts are not interchangeable.

| Account | Used for |
|---|---|
| `ShaiyaTaskAgent` | Game connection with SQL authentication: `usp_RunCommand` and `usp_SendNotice` in `PSM_Cmd`, plus read access to a few `PS_GameDefs` tables |
| `Ernoweb@` | Website account: the site settings editor, on `PS_WebSite` |

The site connection is configured separately. By default it reads `DB_USER` and `DB_PASSWORD` from the environment,
plus `DB_HOST` and `DB_WEBSITE_NAME` if they are set;
Windows authentication and a SQL login are also possible.

## Key rotation

Rotation replaces `ClientSecret`, `TokenSecret` and `PatchKeyHex` in `GMSecurity.ini`, re-encrypts `update.sah` in the `.patch` files
and invalidates game sessions.

- **🔑 Rotate now** runs `Rotate-ShaiyaKeys.ps1`, which restarts only `ps_game` and `ps_login`, without a server reboot.
  If one of them does not stop, the script starts neither again and asks for a manual restart.
- Back up `GMSecurity.ini` and the patches first. The new keys are saved before the patches are re-encrypted, and a patch that fails
  is only logged and keeps the old key.
- **🕑 Install 04:00 task** schedules it every night.
- Current keys are shown only as SHA-256 fingerprints.
- Check the default paths at the top of the script (**✎ Edit script**) before the first run.

The encryption is built into the program and also available from the command line:

```bat
ShaiyaServerHub.exe --sah-encrypt <in> <out> <64hex>
ShaiyaServerHub.exe --sah-decrypt <in> <out> <64hex>
```

## AI assistant

The assistant uses a model through OpenRouter. It is off until you enable it in the AI settings, where you also enter the API key,
the Telegram bot, the SQL logins and the SearXNG address.

It can read services, firewall, web health, test results, scheduled tasks, the command allowlist, logs and files,
run read-only SQL queries and search the web. It can also write and run its own checks, kept apart from the test suite,
and keeps notes that it reads again in later conversations.

While it is enabled and the Hub is open, it also works on its own: it watches for stopped game services and, every 15 minutes (after the
first 30), checks Windows, SQL Server, the website and the game. Findings go to `hub.log`; from medium severity up, by default, the model
investigates them, can act within the rules below and reports on Telegram.

Actions are limited by rules in the code (`PolicyGate`, `Invariants`, `EscalationEngine`):

| Level | Action |
|---|---|
| T1 | Restarts game services that stopped, without asking |
| T2 | Kicks players, blocks an IP address for a limited time: at once, after a waiting time if nobody answers, or only after approval |
| T3 | Runs a scheduled task or bans an account, only after your approval on Telegram |

For T2 the choice depends on the urgency and confidence the model reports; the thresholds are in `ai\config\policy.json`.
At most 10 actions per hour are allowed, and too many attempts in a short time suspend all actions until you reset them in the AI settings.
To stop all actions yourself, create a file named `STOP` in the `ai\` folder.
Telegram messages and approvals are handled only while the Hub is open.

Only allowed Telegram users can press the approval buttons or write to the assistant. In a private chat with the bot, that is you: there is
nothing to set. In a group, enter the numeric user IDs in **Allowed IDs** in the AI settings, separated by commas; while the field is empty,
nobody in the group can approve. To find an ID, press an approval button: the bot replies with it.

## Ideas not implemented

- A tasks page on the website with read-only access to the scheduled tasks.
- A wizard that sets up a new server step by step.
- Automatic import of scripts from a network folder.
- Syntax highlighting in the editor and a preview of the `schtasks` command.
