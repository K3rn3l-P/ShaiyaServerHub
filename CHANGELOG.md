# Changelog

Newest first, dated from the commit history. Back to the [README](README.md).

## 2026-12-22

- Security: only allowed Telegram users can press the approval buttons or write to the AI assistant. In a group, set **Allowed IDs** in the AI settings.
- Fixed **Install / Repair PSM_Cmd**: it stops at the first error and no longer runs `06_remove_old.sql`, which now refuses to run without `PSM_Cmd`.

## 2026-07-14

- Added the AI assistant (Hub Brain): chat, server tools, approval rules and Telegram integration, with a view and a dashboard card.

## 2026-07-11

- Added maintenance mode: dashboard card, status bar in every view and automatic re-kick of normal players.
- Changed the database backup script to delete backups older than 7 days, and rewrote the log cleanup script.
- Removed the web server card from the dashboard; the tile remains.

## 2026-07-06

- Added the Key Rotation view and built-in ESAH encryption, replacing the external `sahcrypt.exe`.
- Added the test suite card to the dashboard.
- Changed the test suite to always use Windows authentication.
- Fixed TLS handshake failures in the web audit script.

## 2026-07-05

- Added the dashboard as the start view.
- Added the web server view and the website settings editor, replacing the web jobs view.
- Added windows for the network audit and for the `PSM_Cmd` settings, log and guide.

## 2026-07-04

- Added event triggers with an event generator and optional delay, monthly triggers and multiple triggers per task.
- Added a built-in file editor.
- Added a log per task and the `--auth` option for scheduled runs.
- Added the RAM/CPU boost scripts and separate certificate scripts for IIS and XAMPP.
- Fixed tasks left hanging when the Hub executable was scheduled without `--run`.

## 2026-07-03

- First version: script runner, Task Scheduler management, service control and SQL settings, in Italian and English.
- Added the Functions and Test Suite views with per-script result badges and a final summary.
- Added versioned default scripts and `Build-And-Copy.ps1`, with passwords taken from `.env`.
- Added task editing, run now, and weekly, logon, boot and shutdown triggers.
- Fixed the list of scheduled tasks staying empty.
