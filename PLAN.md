# ShaiyaServerHub — Project plan / development resume

> Local automation and control console for the Shaiya server. **by K3rn3l**.
> Document for resuming the project and planning new implementations.
> Last updated: 2026-07-04 (MONTHLY trigger via COM RegisterTask/XML + anti-zombie cmd-redirect guard).

---

## 1. Purpose

Replace the **manual** execution of the scripts in
`\\10.10.19.2\...\A-Best-Installation-GUIDE\5.Script-Server AUTO` (SQL/PS1/BAT) and the manual creation of Task Scheduler tasks, with a single desktop app. **Local use only, directly on the server**
(never exposed on the network — the project's "untrusted client" rule applies, but here it is a local admin tool).

Final goal: be able to install/manage a server from scratch and automate all recurring jobs
(EXP notice, boss auto, DB backup, log cleanup, watchdog, service startup) with toggles and one click.

---

## 2. Stack & architectural choices (why)

| Choice | Value | Why |
|---|---|---|
| Language/UI | **C# + WPF, .NET Framework 4.8** | Consistent with PatchMaker (same reusable theme), runs on Windows Server without extra runtime |
| csproj | **SDK-style** (`<UseWPF>`+`<UseWindowsForms>`) | Auto-includes files, no manual `<Compile>` list |
| Dependencies | **Zero external** | Shells out to `sqlcmd`, `powershell`, `schtasks`, `net`, `ServiceController`. No NuGet to manage |
| Config | `hub.settings.xml` (XmlSerializer) | **GOTCHA:** `System.Web.Extensions`/`JavaScriptSerializer` pulls in `System.Web`, which the WPF markup compiler (MC1000) does NOT resolve → broken build. XmlSerializer is built-in and does not have the problem |
| SQL password | **DPAPI scope LocalMachine** | Encrypted at rest; LocalMachine so that even a task running as SYSTEM can decrypt it |
| Elevazione | `app.manifest` **requireAdministrator** | Start/Stop servizi Windows e `schtasks` richiedono admin → UAC all'avvio |
| Theme | dark/gold `#E8C881`, custom chrome (`WindowStyle=None`) | Copied/extended from `shaiya-legacy-updater\PatchMaker\Styles\AppStyles.xaml` |
| Lingua | IT/EN via `Lang/it.xaml`+`en.xaml` + `L.cs` | Toggle in header, come PatchMaker |

---

## 3. File structure

```
ShaiyaServerHub\
  ShaiyaServerHub.sln
  README.md · PLAN.md
  ShaiyaServerHub\
    ShaiyaServerHub.csproj      (net48, WinExe, icon.ico, app.manifest)
    app.manifest                (requireAdministrator)
    icon.ico                    (copiata da PatchMaker)
    App.xaml / App.xaml.cs      (avvio UI + modalità headless --run + log globale + crash handler)
    MainWindow.xaml / .cs       (nav laterale + viste + template riga script condiviso + editor/nuovo file)
    EditorWindow.xaml / .cs     (editor file modale sql/ps1/bat: apri/modifica/salva, preserva codifica, Ctrl+S)
    GuideWindow.xaml / .cs      (guida SOLO spiegazione: riavvio server + trigger evento + come usare il generatore)
    EventGenWindow.xaml / .cs   (generatore trigger evento: cerca/scegli servizio da lista → filtro XPath live)
    NewTaskWindow.xaml / .cs    (modale che ospita NewTaskControl — Nuovo task / Edit)
    TriggerDialog.xaml / .cs    (modale "aggiungi/modifica trigger": ospita un CadencePicker → ScheduleSpec)
    Controls\
      NewTaskControl.xaml/.cs   (form task riusabile: trigger principale + lista trigger extra, azione, ☑ log, ❓ guida)
      CadencePicker.xaml/.cs    (selettore cadenza/trigger riusabile: combo+orario/giorni/MONTHLY(giorni-del-mese+mesi)/EVENT+🧩 genera evento)
      ScriptAreaControl.xaml/.cs(area script riusabile Funzioni/Test Suite + editor/nuovo file per riga; badge PASS/WARN/FAIL per riga idratati da log via AreaLogParser in Reload)
      FirewallControl.xaml/.cs  (scheda Windows Firewall dentro Funzioni)
      KeyRotationControl.xaml/.cs (vista Key Rotation: stato task 04:00, "Ruota ora" via ps1, fingerprint chiavi, install/enable/disable task)
    Core\AreaLogParser.cs         (parse per-script del log d'area → esito+blocco ultimo run; usato da badge finestra E card Dashboard/TestSuiteReport)
    SettingsWindow.xaml / .cs   (⚙ config SQL/percorsi/canale comandi)
    L.cs                        (localizzazione: switch dizionari + stringhe di codice)
    Styles\AppStyles.xaml       (tema: GroupBox/Button/TextBox/ComboBox/RadioButton/NavItem/ScrollBar globale)
    Lang\it.xaml · en.xaml      (etichette UI via DynamicResource)
    Core\
      HubSettings.cs            (config + DPAPI, hub.settings.xml)
      ScriptItem.cs             (modello script + badge colore per tipo)
      ScriptRepository.cs       (scopre sql\ e ps1\ accanto all'exe; le crea all'avvio)
      ProcessRunner.cs          (Process con stdout/stderr live → callback)
      ScriptRunner.cs           (sqlcmd / powershell / cmd)
      ScheduledTaskInfo.cs      (modello task + ScheduleSpec: cadenza + EventChannel/EventXPath + MonthDays/Months)
      TaskSchedulerService.cs   (wrapper schtasks: Create/List/Enable/Disable/Delete/RunNow + EVENT + wrapper log;
                                 MONTHLY via CreateViaXml → COM Schedule.Service.RegisterTask da XML completo)
      TaskLogging.cs            (log opzionale task: sqlcmd -o / wrapper cmd redirect; path log\<nome>.log; IsHubExe guard)
      TaskXml.cs                (parse XML task per Edit: cadenza, EVENT via Subscription/QueryList, MONTHLY/ScheduleByMonth)
      EventTriggerBuilder.cs    (XPath/QueryList per trigger evento + scan servizi da eventi 7036 SCM)
      ProcessRunner.cs          (Process live; RunPowerShellEncoded per quoting robusto via -EncodedCommand)
      ServiceMonitor.cs         (ServiceController: Query/Start/Stop/StartAll)
      CommandChannel.cs         (registra login in PSM_Cmd.GmCallerProfile tier ECONOMY)
      SahCrypt.cs               (crypto ESAH AES-256-GCM via bcrypt.dll; byte-compat sahcrypt.exe; chiave sempre esplicita; CLI --sah-encrypt/-decrypt in App)
      KeyRotationReport.cs      (stato rotazione per card Dashboard: task 04:00 + mtime GMSecurity.ini)
      Ai\                       (modulo AI — Hub Brain, P1: IAiTool/ToolRegistry/AgentBrain/OpenRouterClient/
                                 ModelRouter/KnowledgeStore/AiSqlReader/AiReport/AiPaths + Ai\Tools\*.cs)
    Controls\
      AiControl.xaml/.cs        (vista AI: chat + feed tool, ⚙ apre Impostazioni)
  (a runtime, accanto all'exe:)
    scripts\ functions\ testsuite\ keyrotation\ ai\ ...   hub.settings.xml   hub.log
```

---

## 4. How it works (runtime)

- **On startup** `App.Application_Startup` → `ScriptRepository.EnsureFolders()` creates `sql\` and `ps1\`
  next to the exe. The user puts the scripts there (old and new) → reloaded on every opening.
- **Discovery**: `sql\` → `*.sql`; `ps1\` → `*.ps1/*.bat/*.cmd` (recursive).
- **Side nav** (RadioButton `NavItem`) switches the views (Visibility toggle in `ShowView`):
  **Dashboard** (default) · Script · Nuovo task [New task] · Pianificati [Scheduled] · Servizi [Services] · Web · Funzioni [Functions] · Test Suite · Log.
  Auto-switch: Esegui [Run]/Start→Log, Crea task→Pianificati. From the Dashboard, the tiles/actions call
  `SelectView(tag)` which checks the corresponding RadioButton.
- **Dashboard** (`PanelDashboard`, **vista di default** all'avvio): panoramica a colpo d'occhio.
  4 **tessere KPI** cliccabili (Servizi `X/Y` · Task tot + pallini ●OK/●errore · Script tot+`SQL·PS1` · Web ONLINE/OFFLINE)
  + body: Game services card [Servizi di gioco] (mini-list, left) and **2×2 grid** on the right = Web health/cert · Security-Firewall 🟢🟠🔴 ·
  PSM_Cmd 🟢🔴 · **Test Suite** (last run results ●PASS/●WARN/●FAIL) + **Quick actions** bar [Azioni rapide].
  The Test Suite card reads `testsuite\testsuite.log` via `TestSuiteReport.Load()` (**per-script** result: marker
  `[sqlcmd]/[powershell]/[cmd] <name>` + `RESULT:`/`Status :` + `exit N`, last run wins — it does NOT depend on the
  `TOTALE:` summary, so it also works after single runs; red FAIL = FAIL+ERRORE); the Task tile uses `LastRunState`.
  **Performance/anti-lag** (§10): fast data (`ServiceMonitor`, 3s timer) is synchronous; heavy items
  (`schtasks` List + `LastRunState`, `Discover`, web/firewall PowerShell probes, `TestSuiteReport.Load`) run **off-thread**
  (`RefreshDashboardHeavyAsync`/`…WebAsync`/`…FirewallAsync` + `ApplyTestSuiteCard`) with **20s TTL throttle** (`_dashHeavyAt`):
  re-entering the view does NOT redo the probes (the TextBlocks keep the last value → instant opening);
  `↻ Aggiorna` forces (`RefreshDashboard(true)`).
  > **Convention:** every new window/tab/function of the Hub must evaluate a Dashboard card (KPI / card /
  > grid slot) and agree on its form — Dashboard = the server's summary point.
- **Script view**: two separate sections **DATABASE—SQL** (blue) and **SYSTEM—PS1/BAT** (green),
  colored badge per type (`ScriptItem.KindBrush`/`KindBadgeBg`: SQL blue, PS1 green, BAT orange).
- **Run** → `ScriptRunner`: SQL via `sqlcmd`, PS1 via `powershell -File`, BAT via `cmd /c`. Live log.
- **New task** → `NewTaskControl` form (reusable): used both in the New task view and in the **modal** opened by "▶ Pianifica [Schedule]" (script row → `NewTaskWindow` with the script preselected).
  Shared creation logic (`TaskSchedulerService.Create`) → zero duplication.
  Tasks live in a **dedicated folder** of the Task Scheduler: `Task Scheduler Library\ShaiyaServerHub`
  (top-level folder, sibling of `Microsoft`; via `/TN "\ShaiyaServerHub\<nome>"`). Action =
  `ShaiyaServerHub.exe --run "<scriptFullPath>"` (**headless**, App intercepts `--run` → `RunHeadless` →
  ScriptRunner, no window, exit code propagated). They run as **SYSTEM** `/RU SYSTEM /RL HIGHEST`
  (maximum privilege, no permission problems; but for scripts using the command channel, SYSTEM must go into GmCallerProfile).
- **File editor** (`EditorWindow`): from each script row (**✎ Modifica [Edit]**) or the toolbar (**＋ Nuovo file [New file]**, with a `SaveFileDialog`) you open/create a file and edit it. Save with `💾`/**Ctrl+S**, **preserves the original encoding**
  (detects UTF-8/UTF-16 BOM, default UTF-8 without BOM), normalizes EOL to CRLF, asks for confirmation if there are unsaved changes. On save the host reloads the list. Available in Script, Functions, Test Suite.
- **Task — extra options** (`NewTaskControl`):
  - **EVENT cadence**: trigger on a Windows log event via `schtasks /SC ONEVENT /EC <canale> /MO "<XPath>"`.
    The EVENT panel has a channel (default `System`) + XPath filter (typed manually or from the Guida [Guide]).
  - **☑ Genera log [Generate log]** (`TaskLogging`): creates `log\<nomeTask>.log` next to the task. **sqlcmd** → adds
    `-o "log"` (simple args, editable). **Other programs** → action **rewritten after creation** into
    `cmd.exe /c ""prog" args > "log" 2>&1"` via PowerShell `Set-ScheduledTask` (**quoting GOTCHA**, §10).
  - **❓ Guida** (`GuideWindow`, ONLY modal explanation): copyable snippets (restart `shutdown /r /f /t 0`,
    stop `/s /f /t 0`, event 7036 example) + step-by-step explanation of how to use the generator.
  - **🧩 Genera evento [Generate event]** (`EventGenWindow`): simple generator. Step 1 = **search/choose the service from a
    list** (`Get-Service`, e.g. `ps_game`); Step 2 = **when** (any change / start / stop). The XPath filter (event 7036 implicit, `param1`=DisplayName) updates live; "✓ Usa nel task [Use in task]" sets the EVENT cadence. The start/stop state uses the server's REAL `param2` (detected via `ScanStateTexts`: on the server
    it is "running"/"stopped"; the per-keyword classifier also handles IT "in esecuzione" [running] / "arrestato" [stopped]).
    NB: the **editable ComboBoxes of the theme are broken** (template without `PART_EditableTextBox`) → picker with
    a search TextBox + `ListBox`, not editable combos.
- **Scheduled**: `schtasks /Query /FO CSV /V` (ALL tasks) then **filter** on prefix `\ShaiyaServerHub\`.
  GOTCHA: do NOT use `/TN "\ShaiyaServerHub\"` (querying a folder gives `ERROR: syntax incorrect` →
  empty list even if the tasks exist). Do not exit on rc≠0 (schtasks may return it for broken system tasks).
  Enable/Disable/Remove via `/Change /ENABLE|/DISABLE` and `/Delete`.
- **Services**: `ServiceController` (REAL Windows services, not processes). Start=`Start-Service`,
  Stop=`Stop-Service`, **Avvia servizi [Start services]**=`StartAll` (order below). Auto-refresh timer 3s while the
  view is open + manual Refresh. Status: green ONLINE / red offline / grey not installed.
- **⚙ Impostazioni [Settings]**: SQL server, auth (Windows -E / SQL login+password DPAPI), database, Bin folder,
  command channel button. Test Connessione [Test Connection] shows a colored result (green/red) + log.

---

## 5. Managed Windows services (from AutoAvvioServiziShaiya.ps1)

Actual service names. Order of `StartAll`:
```
MSSQLSERVER → PSM_AgentServer → PSM_AgentClient →
ps_session → ps_userLog → ps_login → ps_gameLog → ps_dbAgent → ps_game
```
`PSM_AgentServer`/`PSM_AgentClient` are the prerequisites (they launch the children). SQL = `MSSQLSERVER`.
Edit the list in `Core\ServiceMonitor.cs` (`Watched` + `StartOrder`) if the names change.

---

## 6. PSM_Cmd command channel — critical note

The scripts that use `usp_RunCommand` (**4.AUTO-Boss** `/mmake`, **3.Auto-EXP-Notice** `/exp2xenable`)
are **denied (-3)** if the SQL login is not in `PSM_Cmd.dbo.GmCallerProfile`.
With **Windows auth (-E)** the login is sysadmin → it is NOT in the profile → DENIED.

In-app fix: ⚙ Impostazioni → **"Abilita questo login nel canale comandi (ECONOMY)" [Enable this login in the command channel (ECONOMY)]**
(`CommandChannel.RegisterCurrentLoginAsEconomy` = MERGE `SUSER_SNAME()` into `GmCallerProfile` rank 3).
Alternative: **SQL login = ShaiyaTaskAgent** auth (ECONOMY tier already in profile).
Full context of the channel: see memory `project_psmagent_command_channel` and the guide
`4.Installare prima questo\1.0.PSM_Cmd-SecureCommandChannel`.

`/nt` → `usp_SendNotice` (150 char cap, sanitized). `/exp2xenable`,`/mmake` → `usp_RunCommand`
(allowlist+tier+audit `GmCommandLog`). `/mmake` is a CUSTOM command of sdev.dll (allowlist Enabled=1).

---

## 7. Build & deploy + Default scripts

```
dotnet build ShaiyaServerHub.sln -c Release
# → ShaiyaServerHub\bin\Release\ShaiyaServerHub\  (exe + scripts\ functions\ testsuite\ già popolati)
```

**Default scripts (versioned):** `ShaiyaServerHub\DefaultScripts\` with structure
`scripts\/functions\/testsuite\` (sql\+ps1\). They are the source-of-truth for the defaults.
- In the repo, secrets are **placeholders** (`<<CAMBIA_PASSWORD_...>>`) → no passwords on GitHub.
- Password reali in `ShaiyaServerHub\.env` (in `.gitignore`).
- **Two scripts** (paths relative to $PSScriptRoot → repo can be moved):
  - `ShaiyaServerHub\Build-And-Copy.ps1` = does EVERYTHING: `dotnet build` (Release/Debug) → copy
    DefaultScripts into `bin\<Config>\ShaiyaServerHub\` → **inject** passwords from the `.env` → copy the `.env`.
    (Output folder renamed from `net48` to `ShaiyaServerHub` via csproj AppendTargetFrameworkToOutputPath=false + OutputPath.)
  - `build-and-copy.bat` (repo root) = runs the ps1 (double-click; optional arg Debug).
- **No more MSBuild target** (removed CopyDefaultScripts): the copy is done only by the ps1.
  A plain `dotnet build` NO LONGER copies the defaults → use Build-And-Copy.ps1 / the .bat.

**Deploy to the server:** copy the ENTIRE `bin\Release\ShaiyaServerHub\` folder (exe + working script folders).
The script folders are in `bin\` (regenerated at every build from DefaultScripts). On first start
the app asks for UAC (admin); `hub.settings.xml`/`hub.log` are created next to the exe.

**Security:** never commit `.env`, `hub.settings.xml`, or scripts with real passwords. The defaults in
`DefaultScripts\` MUST remain with placeholders. See [[feedback_security_production]].

---

## 8. Current status (done)

- [x] Scaffold WPF net48 + tema + IT/EN + icona + manifest admin.
- [x] Discovery of `sql\`/`ps1\` scripts + live Run (sqlcmd/powershell/cmd).
- [x] Script view in 2 sections + color badge per type.
- [x] Create/Enable/Disable/Remove task (schtasks) + headless `--run` action.
- [x] Services via ServiceController: Query + single Start/Stop + StartAll + 3s auto-refresh + status colors.
- [x] ⚙ Settings: SQL auth (Windows/SQL login DPAPI), database, Bin, Test with colored result,
      button to register the login in the command channel.
- [x] Side nav with separate views.
- [x] **Integrated file editor** (`EditorWindow`): ✎ Modifica [Edit] per row + ＋ Nuovo file [New file], save/Ctrl+S,
      preserves encoding. In Script, Functions, Test Suite.
- [x] **Task: optional log** (`TaskLogging`): sqlcmd `-o` / cmd redirect wrapper → `log\<nome>.log`.
- [x] **Task: EVENT cadence** + **Guide** (`GuideWindow`): XPath 7036 generator + scan of real services
      (verified on the server: 500 SCM 7036 events, `param1`="Shaiya Game Server").
- [x] **Multiple triggers per task** (optional): main trigger + extra list (`CadencePicker` + `TriggerDialog`).
      1st trigger via schtasks, extras appended via PowerShell (time = New-ScheduledTaskTrigger, event = CIM
      MSFT_TaskEventTrigger). Verified: DAILY+WEEKLY+EVENT coexist in the XML. Also applies in Edit
      (TaskXml parses ALL triggers).
- [x] **MONTHLY trigger** (`ScheduleByMonth`: days-of-month + selected months, like the `.xml` exported from the Task Scheduler). UI: days CSV + 12 month checkboxes in `CadencePicker`. Creation: if any
      trigger is monthly, the WHOLE task (action + all triggers) is created via **COM Schedule.Service.RegisterTask from full XML** (`CreateViaXml`), NOT schtasks+CIM — the CIM layer cannot re-serialize a monthly. Edit ok (`TaskXml` parses `ScheduleByMonth`). Verified on the server: day 21 · Jan/Apr/Jul/Oct, run OK.
- [x] **Anti-zombie guard**: the Hub exe without `--run` is rejected on creation/edit and never wrapped in
      `cmd > log` (see §10 "cmd-redirect wrapper appends the UI and locks the log").
- [x] **Web server module** (`Core/WebServer/`, nav "🌐 Web server"): `IWebServer` abstraction
      (`XamppApache` active + `Iis` stub), `ServiceMonitor.Query(services[])` for web services separate
      from the `ps_*` ones (only `Apache2.4`), `WebProbe` (health `status.php`, `mod_status ?auto`, TLS cert expiry).
      Start/Stop/Restart, regenerate SSL, web backup, open webroot/log.
- [x] **Site Settings editor** (`WebSettingsWindow`, button "⚙ Settaggi sito [Site settings]" in the Web server module):
      reads/writes `PS_WebSite.dbo.Web_Settings` via `Ernoweb@` (`Core/WebServer/WebSettingsRepo.cs`).
      Grouped by category, JSON validation of `*_Permissions`, read-only heartbeat/secret rows.
- [x] **Dashboard** (`PanelDashboard`, nav "🏠 Dashboard", **default view**): overview with 4 clickable KPI tiles
      (Services/Tasks/Scripts/Web) + body with the game Services card (left) and a **2×2 grid** on the right
      (Web health+cert · Firewall · PSM_Cmd · Test Suite) + Quick actions, all navigable (`SelectView`).
      The Task tile shows ●OK/●error dots; the **Test Suite** card reads `testsuite\testsuite.log`
      (`Core/TestSuiteReport.cs`) and shows ●PASS/●WARN/●FAIL of the last run. Fast data on the 3s timer;
      heavy probes off-thread with TTL throttle 20s → instant opening, no re-probe at every view switch. Localized IT/EN (keys `Dash*`/`NavDashboard` in it.xaml **and** en.xaml + dynamic texts in `L.cs`).
- [x] **Key Rotation** (`KeyRotationControl`, nav "🔑 Key Rotation", **dedicated view** + full-width Dashboard card):
      rotation of the security keys (`ClientSecret`/`TokenSecret`/`PatchKeyHex` in
      `GMSecurity.ini`, re-encryption of `update.sah` in the `.patch` files, invalidation of `GameSecuritySessions`).
      **Self-sufficient Hub**: ESAH crypto ported to C# (`Core/SahCrypt.cs`, AES-256-GCM via bcrypt.dll,
      byte-compatible with `sahcrypt.exe`) and exposed as CLI `--sah-encrypt/--sah-decrypt <in> <out> <64hex>`
      (`App.RunSahCrypt`, exit 0/1/2). The `Rotate-ShaiyaKeys.ps1` (bundled in `keyrotation\ps1\`, editable
      via "Modifica") orchestrates and calls that CLI (no more external `sahcrypt.exe`). **No server reboot**: the ps1, at the end of rotation, restarts ONLY `ps_game`+`ps_login` (stop→verify `Stopped`→5s→start),
      which re-read `GMSecurity.ini`. Same logic for "Ruota ora" [Rotate now] and for the 04:00 task (`--run` of the ps1;
      no `shutdown /r` action). Key fingerprint in the view = SHA-256[:8] (never in clear). Dashboard card
      via `Core/KeyRotationReport.cs` (task state + `GMSecurity.ini` mtime), off-thread like the others.

- [x] **AI (Hub Brain) — P1 + P2 + P3, tutti i blocchi pianificati chiusi** (`Core/Ai/`, nav "🧠 AI",
      `AiControl`): assistente LLM via **OpenRouter** (tool-calling) in chat. **P1**: SOLO tool T0
      (osservazione — `services_status`, `firewall_status`, `web_health`, `testsuite_status`,
      `scheduled_tasks_status`, `sql_read_query` via login dedicato read-only `ShaiyaAiReader`,
      `list_game_commands`, `web_search` via SearXNG). **P2**: `PolicyGate`+`Invariants` (guardrail nel
      codice, mai nel prompt) governano ogni tool che muta stato — T1 auto-heal (`restart_crashed_service`,
      `heal_game_services`, binario via `Authorize`), T2 difesa (`kick_player`, reversibile) e **T3
      rischioso** (`ban_player`, `Reversible=false` → sempre approvazione Telegram per costruzione via
      `EscalationEngine`) passano da `Evaluate` (coda/immediato/grace dinamico). `WatchLoop` (sweep
      proattivo ogni 3 min, agisce anche senza chat), `ApprovalWatchdog` (bottoni Telegram ✅/❌/🙋),
      circuit breaker sticky + `OutcomeTracker` persistito. **P3** (5 blocchi, tutti verificati dal vivo):
      sensori attacco (`connection_census`/`security_telemetry`, query fisse verificate — mai SQL libero
      generato dal modello su tabelle non note); playbook di risposta incidenti (`ai\instructions\
      playbooks\*.md`, onesti sui limiti — mai un'azione inventata dove non esiste un tool); contenimento
      IP (`temp_block_ip` T2/`unblock_ip` T1, UNA regola firewall dinamica `Shaiya-AI-TempBlock` — mai una
      per IP, non scala); task-autofix (`run_scheduled_task` T3 sempre approvazione + `read_hub_file` T0
      per leggere script/log del Hub, MAI scrittura su ciò che gira senza supervisione); testsuite
      proattiva (`write_ai_test_script` T1/`run_ai_test_script` T0, script AI ristretti a UNA query
      SELECT/WITH eseguita col login read-only, MAI con l'auth elevata della Test Suite reale); auto-
      apprendimento (`write_learned_note` T1, scrive/aggiunge prosa in `ai\knowledge\learned\*.md`,
      riletta automaticamente dal `KnowledgeStore` nei turni futuri — chiude il loop "impara dai propri
      esiti" previsto dal piano). Tool scoperti via **reflection** (`ToolRegistry`) — nuova capability = nuova classe `IAiTool`, nessun'altra
      modifica. Istruzioni/knowledge/config in `ai\` accanto all'exe (file esterni editabili). Card
      Dashboard dedicata (`AiReport`). Piano completo (dettaglio blocchi, roadmap futura) in
      `~\.claude\plans\ok-valutiamo-di-inserire-fluttering-rossum.md`.

> **NB — pivot 2026-07-05:** the "Web jobs" view (DB queue `Web_TaskJobs`) has been **REMOVED** because
> redundant with Script + Scheduled. The site's jobs are normal scheduled scripts (put them in `scripts\`,
> use ▶ Pianifica). The worker.ps1/`ShaiyaSchedulerWorker` has been removed from the server (it was a test).

---

## 8b. Web server + Site Settings — details

**Two SQL connections** (memory `sql-accounts-split`):
- **game** = current SQL settings (`ShaiyaTaskAgent`, PSM_Cmd only) → `usp_RunCommand` (ECONOMY).
- **web** = `Ernoweb@` via environment variables `DB_USER`/`DB_PASSWORD` (like the site) → ONLY the Site Settings editor
  (`Web_Settings`). Configurable in ⚙ Impostazioni → "CONNESSIONE SITO" [SITE CONNECTION] (Env default / Windows / SQL login).

**Resolved gotchas (Web):**
- `Invoke-WebRequest` HTTPS self-signed: do NOT use a scriptblock as `ServerCertificateValidationCallback`
  (threadpool thread without runspace → "There is no Runspace available"). Use a **compiled** type
  `ICertificatePolicy` via `Add-Type`. The SslStream cert probe is synchronous → scriptblock ok there.
- Parsing sqlcmd output (`-W -s "|"`): a SELECT with a **single unnamed column** → empty header → do NOT count
  the rows. `WebSettingsRepo.Rows()` finds the `---` separator line and takes the rest. Settings values
  read in HEX (UTF-16LE) to handle `|`/newlines.

---

## 9. TODO / next implementations

0. **"Task" page of the site** — unchanged; in the future maybe read-only view of scheduled tasks (to be decided).
1. **"New server" wizard** — guided procedure that runs in order the steps of
   `A-Best-Installation-GUIDE` (SQL setup, PSM_Cmd install 00→07, services, tasks). The largest module.
2. **Import scripts from the NAS folder** — button in Settings to copy the updated scripts from
   `5.Script-Server AUTO` into `sql\`/`ps1\` with one click (avoids manual copy after rebuild).
   Even better: master folder `dist-scripts\` outside `bin\` + copy to output at build.
2b. **Script persistence outside bin** — move `sql\`/`ps1\` to a stable path (e.g. `%ProgramData%\ShaiyaServerHub`)
   so they survive rebuilds; or a configurable path in Settings.
3. **Advanced cadence editor** — "run even if missed" (`/Z`, conditions), preview of the generated schtasks command. (WEEKLY multi-day, **MONTHLY** days+months, LOGON/BOOT/SHUTDOWN/**EVENT** already done.)
4. **ON/OFF preset toggles** — default set of known jobs (Auto-EXP, Auto-Boss, DB Backup 04:00,
   log cleanup, ps_game watchdog) with a switch that creates/enables the right, already configured task.
5. **Persistent log + viewer** — filter by level, opening `hub.log`, export.
6. **Status dashboard** — summary panel (services up/down, last task runs, backup disk space).
7. **Command channel audit** — view that reads `PSM_Cmd.dbo.GmCommandLog` (who ran what).
8. **Editor: syntax highlighting** — SQL/PS highlighting in the editor (now it is plain text). ✅ base done.
9. **Notifications** — alert if a service goes down or a task fails (exit ≠ 0).

---

## 10. Gotchas / lessons (do not repeat the mistakes)

- **MC1000 WPF build**: do not reference `System.Web.Extensions` (pulls in `System.Web`). Use XmlSerializer.
- **DragMove steals the click**: put `MouseLeftButtonDown="DragWindow"` ONLY on the title, not on the whole
  header Grid, otherwise the buttons (X, etc.) inside the header do not receive the click. Icon glyph → `IsHitTestVisible=False`.
- **Theme ScrollBar**: needs a **global implicit** style `TargetType="ScrollBar"` with vertical +
  horizontal template (triggers on `Orientation`), otherwise the white Windows ones remain.
- **Services = Windows services, not processes**: use `ServiceController` (Start-Service/Stop-Service),
  do NOT launch/kill the exes. The service names come from `AutoAvvioServiziShaiya.ps1`.
- **Nav Checked during InitializeComponent**: the panels do not exist yet → `ShowView` does a null-guard,
  then the ctor calls `ShowView("dashboard")` explicitly (default view).
- **RadioButton nav**: `GroupName="nav"` for mutual exclusion; active state via `IsChecked` trigger.
- **IT/EN dictionaries aligned (MANDATORY)**: every new key goes into `Lang/it.xaml` **AND** `Lang/en.xaml`
  (never just one). Dynamic texts with numbers → `L.cs` with `S(it,en)`. **Always verify with a diff** of the
  `x:Key`s before considering it done: `grep -oP 'x:Key="\K[^"]+' it.xaml|sort -u` vs the same on en.xaml →
  `comm` must give zero differences (expected: N == N keys). See memory `always-localize-it-en`.
- **Dashboard lag**: do NOT run synchronous `schtasks`/`Discover`/PowerShell probes on the UI thread at every
  `ShowView` → freeze. Heavy work in `Task.Run` + TTL throttle (the TextBlocks keep the last value, instant reopening). Only `ServiceMonitor` (in-process API, cheap) stays synchronous/in the 3s timer.
- **Quoting schtasks / PowerShell (CRITICAL)**: `ProcessStartInfo.Arguments` is ONE string re-parsed by
  `CreateProcess` → **nested quotes get stripped**. TESTED: `schtasks /TR "…"` with wrapper
  `cmd /c ""prog" args > "log" 2>&1"` breaks (schtasks sees `>` as an argument). Same for `powershell -Command "…"`
  with inner double quotes. **Solution**: pass the PowerShell script via **`-EncodedCommand`** (Base64
  UTF-16LE) → `ProcessRunner.RunPowerShellEncoded`. For the log wrapper, first create the task (simple action),
  then **rewrite the action** with `New-ScheduledTaskAction`+`Set-ScheduledTask` via EncodedCommand (verified:
  Arguments stored with all quotes intact).
- **Event 7036**: used by **several providers** (including drivers, e.g. WiFi `Netwtw08`) with a different `EventData` schema.
  ONLY the **`Service Control Manager`** provider has `<Data Name='param1'>` (service name) and `param2` (state,
  **LOCALIZED**: IT "in esecuzione"/"arrestato"). The scan filters `ProviderName='Service Control Manager'`.
  The default EVENT filter matches only `param1` (service name) to avoid the localized-text trap.
- **Verification on the server vs dev PC**: the app runs ON the server (RDP), not on the development PC. Tests of *quoting*
  (schtasks/PS) are machine-independent; tests that depend on the *content* of events (7036 scan) must be verified
  on the real server via SSH (`administrator@10.10.5.91`) — the dev PC may not have SCM 7036 events.
- **Editable ComboBox BROKEN in the theme**: the custom template in `AppStyles.xaml` does NOT have `PART_EditableTextBox`
  → `IsEditable="True"` does not show/update text and `TextChanged` does not fire ("dead" preview). For input
  with search use **TextBox + ListBox** (see EventGenWindow), not editable combos. Non-editable combos
  (SelectionChanged/SelectedItem) work.
- **`Path.GetFileName*` explodes on quotes**: `Illegal characters in path` if the Program of an existing task
  contains `"` (old tasks in Edit). Do NOT use `Path.*` on untrusted strings: `TaskLogging.IsSqlcmd` does manual parsing
  (LastIndexOfAny `\`/`/`) + `StripQuotes`.
- **`$ProgressPreference`**: PowerShell with stderr redirect emits the *progress* stream as `#< CLIXML` on
  stderr → captured as output. `RunPowerShellEncoded` prepends `$ProgressPreference='SilentlyContinue'`.
- **Event trigger delay**: the old `.xml` had `<Delay>PT1M</Delay>` (waits after the event — gives time for
  server/SQL to start). Our support: `ScheduleSpec.EventDelayMinutes`; primary via schtasks `/DELAY mmmm:ss`
  (0001:00 = 1 min), extras via CIM `$e.Delay='PT1M'`. TaskXml parses `<Delay>` (PT_H/_M/_S → minutes). Verified.
- **Multiple triggers per task**: `schtasks /Create` creates ONLY ONE trigger. The extras are appended via PowerShell
  `Set-ScheduledTask` (`$t.Triggers += ...`): time-based with `New-ScheduledTaskTrigger`, event-based with CIM
  `New-CimInstance MSFT_TaskEventTrigger` (namespace `Root/Microsoft/Windows/TaskScheduler`, set
  `.Enabled` + `.Subscription=<QueryList>`). Pass everything via `-EncodedCommand`. WEEKLY `-DaysOfWeek`
  requires the full English day names (Monday…). In Edit the task is RECREATED (`/F`) with all triggers (TaskXml parses all of them).
- **param2 of event 7036 = status text**: on the real server it is **"running"/"stopped"** (OS EN), but it is still LOCALIZED in general. The generator detects it from the events and classifies by keyword (`run`/`esec`, `stop`/`arrest`);
  the default "any change" (no `param2`) avoids the trap entirely.
- **MONTHLY trigger: CIM CANNOT re-serialize it (CRITICAL)**: `schtasks /SC MONTHLY` creates the
  `CalendarTrigger/ScheduleByMonth`, BUT `New-ScheduledTaskTrigger` **has no `-Monthly`** and, above all,
  `Get-ScheduledTask | Set-ScheduledTask` (CIM) on a task that ALREADY has a monthly trigger **fails**
  (`Parametro non corretto` [Incorrect parameter]: the monthly trigger comes back as a generic `MSFT_TaskTrigger` that cannot round-trip).
  Subtle consequence: `SetAction`/`AddExtraTriggers` (which go through CIM) fail silently → the action
  keeps only `Command`, **Arguments/WorkingDirectory/--log disappear**. Solution: if any
  trigger is monthly, build the **entire task via COM** `Schedule.Service.RegisterTask` from **full XML**
  (`TaskSchedulerService.CreateViaXml` + `BuildTaskXml`/`BuildTriggerXml`, format identical to the Task Scheduler `.xml`). `RegisterTask(path, xml, 6=CREATE_OR_UPDATE, 'SYSTEM', $null, 5=SERVICE_ACCOUNT)`.
  Verified: round-trips DaysOfMonth/Months, Arguments and WorkingDirectory intact.
- **cmd-redirect wrapper appende la UI e LOCKA il log (CRITICO)**: un'azione `cmd /c ""ShaiyaServerHub.exe" >
  "log" 2>&1"` **senza `--run`** è doppiamente rotta: (1) l'exe del Hub senza `--run` parte in **modalità UI**
  (WinExe headless) e **non termina mai** → il `cmd` genitore resta vivo per sempre; (2) il redirect `> log`
  tiene il file **lockato in scrittura esclusiva** → ogni run successivo fa `AppendAllText` → *sharing violation*
  → catch silenzioso → **log a 0 byte** (sintomo: "Genera log" sembra non funzionare). Diagnosi sul server:
  `Get-Process ShaiyaServerHub | ? SessionId -eq 0` (zombie in session 0, parent = svchost `netsvcs` = Task
  Scheduler) e `Win32_Process.CommandLine`; il file lockato non è nemmeno cancellabile. **Guardia** (3 livelli):
  `TaskLogging.IsHubExe(program)`; in `NewTaskControl` create/edit si RIFIUTA l'exe del Hub senza `--run`
  (`L.HubExeNeedsRun`); in `Create` (schtasks) e `BuildTaskXml` (COM) l'exe del Hub non è **mai** avvolto in
  `cmd > log` (i task hub loggano via `--log`, non col redirect). Se ricapita: killa lo zombie in session 0.
- **Key Rotation — ESAH crypto on the Hub side (no secrets in the client)**: the `.sah` crypto is AES-256-GCM with
  a 64-byte **ESAH** header (magic `ESAH`, ver 1, flag 1, nonce 12, tag 16). Ported to `Core/SahCrypt.cs`
  (P/Invoke `bcrypt.dll`, byte-compatible with `SahCryptTool/sahcrypt.exe`), key **always explicit** (never
  hardcoded — the Hub is server-side, key from `GMSecurity.ini`). The C++ tool `SahCryptTool` deliberately removed
  `kFixedKey` (commit `1a30a7c`, hardening): **do NOT restore it** (it was a hardcoded key = a
  permanent bypass). The Hub exe has a `requireAdministrator` manifest → the CLI crypt
  (`--sah-encrypt/--sah-decrypt`) must be invoked from an **already elevated** process (the Hub) or from the SYSTEM task, otherwise
  "operazione richiede privilegi elevati" [operation requires elevated privileges]. **No reboot** needed to apply the keys: just restart
  `ps_game`+`ps_login` (they re-read `GMSecurity.ini`) — logic in `Rotate-ShaiyaKeys.ps1`, used by both
  "Ruota ora" [Rotate now] and the 04:00 task. Test on real `.patch`/DB ONLY on the server, on a **copy** in temp (production).

---

## 11. GitHub Repository

- Repo: **https://github.com/K3rn3l-P/ShaiyaServerHub** — branch `main`.
- Git user: `K3rn3l-P`. Push via HTTPS (credential manager). `gh` CLI not on the bash PATH → use plain `git`.

### What to NEVER commit (already in `.gitignore`)
| Excluded | Why |
|---|---|
| `bin/` `obj/` `[Bb]in/` `[Oo]bj/` | Build output |
| **`sql/` `ps1/`** | User scripts (old/new) — they live only on the server, added at runtime. **Do not push** |
| **`hub.settings.xml`** | Contains the SQL password encrypted with DPAPI → never in the repo |
| `hub.log` | Runtime log |
| `.vs/` `*.user` `*.suo` | Local Visual Studio files |

> **Rule:** the `.sql`/`.ps1` scripts must NOT go in the repo. They are ignored twice over (pattern `sql/`+`ps1/`
> and they sit inside `bin/`). Check before every push: `git ls-files | grep -E '\.sql$|\.ps1$'` must be empty.

### Push workflow
```
git add -A
git commit -m "..."
git push               # main tracciato su origin/main
```
Check staged cleanup: `git status --short` must not show files under `sql/`, `ps1/`, `bin/`, nor `hub.settings.xml`.

---

## 12. References

- Source UI theme/pattern: `C:\Users\lol\source\repo\shaiya-legacy-updater\PatchMaker`.
- AUTO scripts + command channel: `\\10.10.19.2\...\A-Best-Installation-GUIDE\5.Script-Server AUTO`
  and `4.Installare prima questo\1.0.PSM_Cmd-SecureCommandChannel`.
- Linked Claude memories: `project_shaiya_server_hub`, `project_psmagent_command_channel`,
  `project_command_manager_port` (custom /mmake command).
