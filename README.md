# ShaiyaServerHub — by K3rn3l

Local **automation and control** console for the Shaiya server. It replaces the manual execution
of the scripts in `5.Script-Server AUTO` (SQL/PS1/BAT) and the manual creation of Task Scheduler
tasks. **Local use only, directly on the server** (for security).

Stack: **WPF, .NET Framework 4.8, C#** (SDK-style csproj). Zero external dependencies — it shells out
to `sqlcmd`, `powershell`, `schtasks`, `explorer`. Dark/gold theme taken from PatchMaker.

## Runtime structure
All'avvio l'app crea due cartelle accanto all'exe:

```
ShaiyaServerHub.exe
  scripts\sql\      ← *.sql della vista "Script"
  scripts\ps1\      ← *.ps1 / *.bat della vista "Script"
  functions\<scheda>\sql\   ← *.sql di una scheda "Funzioni" (es. functions\psm_cmd-scc\sql, PSM_Cmd 00→07)
  functions\<scheda>\ps1\   ← ogni scheda della vista "Funzioni" ha la sua sottocartella
  testsuite\sql\    ← *.sql della "Test Suite" (audit 01→19)
  testsuite\ps1\    ← check *.ps1 (10→22)
  keyrotation\ps1\  ← Rotate-ShaiyaKeys.ps1 (vista "Key Rotation"; chiama la CLI crypt dell'Hub)
  hub.settings.xml   (config; password SQL cifrata DPAPI LocalMachine)
  hub.log            (log persistente)   ·   hub-tasks.log (task headless)
```

Each area has its own folder containing `sql\` and `ps1\`. Every opening reloads the scripts → add new scripts without recompiling.

## Modules
1. **🏠 Dashboard** — **vista di default all'avvio**. Panoramica a colpo d'occhio di tutto il server, con
   **navigazione rapida** (le tessere e i bottoni portano alla vista relativa). Contiene: 4 **tessere KPI**
   cliccabili — *Servizi online* (`X/Y`, verde tutti su / oro parziale / rosso zero), *Task pianificati*
   (totale + esiti ultimo run in pallini **●verde OK / ●rosso errore**), *Script disponibili* (totale + `SQL · PS1/BAT`),
   *Web server* (`ONLINE/OFFLINE`, verde se il game server risponde) — più il corpo con la card *Servizi di gioco*
   (mini-lista dei 9 servizi con pallino stato) a sinistra e una **griglia 2×2** a destra con quattro card: *Web
   server* (tipo, health, scadenza cert TLS), *Sicurezza · Firewall* (🟢/🟠/🔴 profili attivi + nota simplewall),
   *PSM_Cmd* (canale comandi 🟢/🔴) e *Test Suite* (esiti dell'ultimo run letti dal log: pallini **●verde PASS /
   ●oro WARN / ●rosso FAIL** + `N controlli · data`), più una card **Key Rotation** full-width (stato task
   04:00 · ultima rotazione · esito ultimo run). In fondo una barra **Azioni rapide** (Avvia servizi ·
   Nuovo task · Test Suite · Funzioni · Log). **Performance**: i dati veloci (servizi) si aggiornano col timer
   3s; le sonde pesanti (`schtasks`, probe web/firewall PowerShell, lettura log Test Suite) girano **off-thread**
   e con **throttle TTL 20s** — riaprire la Dashboard è istantaneo (nessun re-probe ad ogni switch di vista); ↻ Aggiorna forza il refresh.

   > **Project convention:** every new window/tab/function added to the Hub must **evaluate a card
   > "at a glance" in Dashboard** (KPI tile, body card or slot in the 2×2 grid) — Dashboard is the summary point
   > summary point of the server. When implementing a new module, propose its card and agree on its form.
2. **Script** — lista auto-scoperta di `scripts\sql\` e `scripts\ps1\`. `▶ Esegui` lancia subito con log live.
   **✎ Modifica** apre il file nell'**editor** integrato (modale, salva con `💾`/Ctrl+S, preserva la codifica);
   **＋ Nuovo file** crea un `.sql`/`.ps1`/`.bat` e lo apre subito. (Editor disponibile anche in Funzioni e Test Suite.)
3. **Nuovo task** — form per pianificare uno script. **Più trigger per task** (opzionali): un **trigger
   principale** + una lista di **trigger aggiuntivi** (**＋ Aggiungi trigger**, ✎ modifica, ✕ rimuovi) —
   es. DAILY 10:00 **e anche** su evento. Vale sia per task nuovi che per l'Edit di task esistenti (vecchi
   inclusi: tutti i loro trigger vengono caricati). Trigger supportati per ciascuno:
   DAILY / HOURLY / MINUTE / **WEEKLY (multi-giorno)** / **MONTHLY (giorni-del-mese + mesi)** / ONCE /
   **LOGON** (al login) / **BOOT** (all'avvio) / **SHUTDOWN** (allo spegnimento, evento 1074) / **EVENT**
   (trigger su evento del log di Windows: canale + filtro XPath + **ritardo** opzionale in minuti, es. attendere
   1 min dopo che il server è su prima di eseguire). Per WEEKLY selezioni più giorni con checkbox localizzate
   (Lun…Dom); per **MONTHLY** indichi i giorni del mese (CSV, es. `21` o `1,15`) e spunti i mesi (Gen…Dic —
   vuoto = ogni mese), come la `.xml` esportata dal Task Scheduler. Sezione **Azione** (come Task Scheduler): **Programma/script**, **Argomenti**, **Avvia in**
   (prefillati con `ShaiyaServerHub.exe --run "<script>"` ma modificabili). Opzioni: **☑ Genera log**
   (crea `log\<nome>.log` accanto al task — sqlcmd via `-o`, altri programmi via wrapper `cmd` con redirect),
   **❓ Guida** (modale: spiega riavvio server `shutdown /r /f /t 0` e i trigger su evento, con snippet
   copiabili) e **🧩 Genera evento** (modale generatore: **cerchi il servizio dalla lista** — es. `ps_game` —
   scegli *quando* scattare _qualsiasi cambio / avvio / arresto_, il filtro XPath si genera da solo e "Usa
   nel task" imposta la cadenza **EVENT**). Dalla riga di uno script, **▶ Pianifica** apre lo stesso form in
   un **modale** (`NewTaskControl` condiviso).
4. **Scheduled tasks** [Task pianificati] — list of the tasks in `\ShaiyaServerHub\`: **▶ Ora** [Run now] (starts immediately, for testing),
   **✎ Modifica** [Edit] (modal prefilled with the task's current values, read from `schtasks /Query /XML`),
   Abilita [Enable] / Disabilita [Disable] / Rimuovi [Remove], and **🪟 Task Scheduler** (opens the Windows GUI for advanced changes).
   Each operation shows its outcome (green/red) at the top of the panel.
5. **Service status** [Stato servizi] — presence of processes `ps_game`, `ps_login`, `PSM_Agent`, `sqlservr`, … with
   Stop and Start (via the configured startup script).
6. **🌐 Web server** — control of the site's web server (XAMPP/Apache now, IIS prepared via
   `IWebServer`). Status/Start/Stop/Restart of the service (`Apache2.4`), **health check** (probe
   `Updater/api/status.php` → web/game OK, `mod_status ?auto` metrics, **TLS certificate expiry**
   from the real handshake on 443), regenerate SSL (`genera_chiavi_ssl-*.ps1`), web backup, open webroot/log,
   and **⚙ Settaggi sito** [Site settings] → editor of `PS_WebSite.dbo.Web_Settings` (via account `Ernoweb@`): keys
   grouped by category (Drops · Permissions · Lucky Chest · Scheduler · Other), JSON validation for
   the `*_Permissions`, read-only rows for heartbeat/secret. Saves raw text (the site re-reads with `json_decode`).
7. **⚙ Impostazioni** [Settings] — **game SQL connection** (server, Windows auth `-E` / SQL login, database) +
   the **canale comandi** [command channel] button; **site SQL connection** separate (Env = variables `DB_USER`/`DB_PASSWORD`
   as the site / Windows / SQL login) + site database, used by the Site settings editor; **web
   server** config (type XAMPP/IIS, path, health URL).
8. **🔑 Key Rotation** — rotation of the security keys (`ClientSecret`/`TokenSecret`/`PatchKeyHex` in
   `GMSecurity.ini`), re-encryption of `update.sah` in the `.patch` files, invalidation of game sessions.
   The Hub is **self-sufficient**: the ESAH crypto (AES-256-GCM) is built in (`Core\SahCrypt.cs`) and exposed as a
   CLI (`--sah-encrypt/--sah-decrypt`), so no more external `sahcrypt.exe` — the `Rotate-ShaiyaKeys.ps1`
   (editable with **✎ Modifica** [Edit]) calls it. **▶ Ruota ora** [Rotate now] runs the rotation and **restarts only
   `ps_game`+`ps_login`** (which re-read `GMSecurity.ini`) → **no server reboot**. **🕑 Installa task
   04:00** [Install 04:00 task] schedules the nightly rotation with the same logic. The current keys are shown as
   **SHA-256 fingerprints** (never in plain text). It has a dedicated card in the Dashboard.
9. **🧠 AI (Hub Brain)** — AI assistant (LLM via OpenRouter) that observes the server and answers in chat:
   services, firewall, web health, Test Suite results, scheduled tasks, configured slash commands
   (`GmCommandAllowlist`), read-only SQL queries (dedicated login `ShaiyaAiReader`), web search
   (SearXNG) for mitigations/best practices, connections/security telemetry (`connection_census`/
   `security_telemetry`) and its own files (`read_hub_file`). **Current status (P1+P2+P3)**: beyond
   observing, it acts with guardrails in the code (`PolicyGate`/`Invariants`/`EscalationEngine`) —
   it restarts game services that have gone down by itself (T1, auto-heal + proactive `WatchLoop` sweep), kicks players (T2), temporarily blocks an IP (T2, `temp_block_ip`, removes itself at expiry),
   re-runs a scheduled task (T3, always with approval) and **bans an account** (T3, `ban_player`,
   irreversible action — ALWAYS requires manual approval via Telegram, never automatic). It can also
   write and verify new security checks (`write_ai_test_script`/`run_ai_test_script`,
   always read-only, separate area from the production Test Suite). It learns over time: it notes on its own useful patterns (confirmed false positives, accounts clarified as test) in notes that it re-reads
   automatically in future turns. Settings (API key, Telegram, read-only SQL login + dedicated ban login,
   SearXNG) in the **⚙ Impostazioni** [Settings] dialog.

> The "site jobs" (EXP notice, etc.) are normal scheduled scripts: put them in `scripts\` and use
> **▶ Pianifica** [Schedule] / the **Pianificati** [Scheduled] view like any other task. There is no separate dedicated view.

## Where scheduled tasks end up
The tasks created by the app live in a **dedicated folder** of the Task Scheduler:
`Task Scheduler Library\ShaiyaServerHub`.

- **How to find them**: open *Task Scheduler* (taskschd.msc) → *Task Scheduler Library*
  → folder **ShaiyaServerHub** (it is a top-level folder, sibling of `Microsoft`, **not** inside it).
- **Why a folder**: it groups the app's tasks (easy to find/remove, they don't mix with yours);
  it is also the folder the **Pianificati** [Scheduled] view queries.
- **How they work**: identical to any other Scheduled Task. They run as **NT AUTHORITY\SYSTEM**
  at **highest level** (`/RU SYSTEM /RL HIGHEST`) → no permission issues (quite the opposite, the highest).
  The action calls the exe with `--run "<script>"` (headless). You can also run them by hand from the GUI
  (right-click → *Run* [Esegui]): they do the same thing as the scheduled trigger.
- **Note**: running as SYSTEM, the scripts of the **command channel** (`/mmake`, `/exp2xenable`) require
  that the `NT AUTHORITY\SYSTEM` login be in `GmCallerProfile` (see section below), or use auth
  `ShaiyaTaskAgent`. The other scripts (backup, notice, cleanup) have no such requirement.

## ⚠️ PSM_Cmd command channel (important)
Scripts that use `usp_RunCommand` (Auto-Boss `/mmake`, Auto-EXP `/exp2xenable`) are denied
(-3) if the SQL login is not in `PSM_Cmd.dbo.GmCallerProfile`. In **Windows auth (-E)** the login is
sysadmin → it is NOT in the profile → DENIED.

Fix in the app: ⚙ Impostazioni [Settings] → **"Abilita questo login nel canale comandi (ECONOMY)"** [Enable this login in the command channel (ECONOMY)] registers
the current login with ECONOMY tier. Alternatively use auth **SQL login = ShaiyaTaskAgent**.

## Two SQL accounts (not interchangeable)
- **`ShaiyaTaskAgent`** = only **`PSM_Cmd`** → `usp_RunCommand` (ECONOMY tier: `/exp2xenable`, `/mmake`).
  It is the Hub's **game connection** (used by all SQL scripts / tasks).
- **`Ernoweb@`** = the **website** account, credentials in the **environment variables** `DB_USER`/`DB_PASSWORD`.
  It accesses **`PS_WebSite`**. It is the **site connection**, used ONLY by the **Settaggi sito** [Site settings] editor
  (`Web_Settings`). In Impostazioni [Settings] it is configured separately (default = environment variables).

## Default scripts (DefaultScripts\ + .env)
The default scripts live, under version control, in `ShaiyaServerHub\DefaultScripts\` with the same
structure as the runtime (`scripts\ functions\ testsuite\`, each with `sql\`+`ps1\`).

- **In the repo** the secrets are **placeholders** (`<<CAMBIA_PASSWORD_...>>`): no passwords on GitHub.
- Le **password reali** stanno in `ShaiyaServerHub\.env` (in `.gitignore`, mai committato).

## Build + copy (two scripts, relative paths)
Only two scripts — they work wherever you move the repo:

| File | Where | What it does |
|---|---|---|
| **`ShaiyaServerHub\Build-And-Copy.ps1`** | project dir | Does EVERYTHING: `dotnet build` Release/Debug → copies `DefaultScripts\` into `bin\<Config>\ShaiyaServerHub\` → **injects the passwords from the `.env`** → copies the `.env`. |
| **`build-and-copy.bat`** | repo root | Double click → runs the ps1. `build-and-copy.bat Debug` for Debug. |

```
# equivalente da riga di comando:
powershell -File ShaiyaServerHub\Build-And-Copy.ps1            # Release
powershell -File ShaiyaServerHub\Build-And-Copy.ps1 -Config Debug
```

Result: `bin\Release\ShaiyaServerHub\` (folder renamed by the csproj, not `net48`) = exe +
script folders **working** (real passwords) + `.env`, ready for copy-paste onto the server.
**There is no longer** an MSBuild target: the copy is done only by the ps1.

> ⚠️ Without `.env` (e.g. a clean clone) the PSM_Cmd install scripts keep the placeholders:
> fill them in by hand before running them. To update the defaults edit `DefaultScripts\`
> (placeholders for the secrets) and, if you change a password, update the `.env`.

## TODO (next)
- "Tasks" page of the **website**: currently unchanged; in the future perhaps read-only access to scheduled tasks
  (to be decided). The old worker.ps1 / queue `Web_TaskJobs` is retired (it was for testing).
- "New server" wizard (runs the steps of `A-Best-Installation-GUIDE` in order).
- Automatic import of scripts from the NAS folder.
- Editor: SQL/PS syntax highlighting + preview of the generated schtasks command.
