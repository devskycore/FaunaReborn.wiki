# Getting Started

## Purpose

This guide explains how to install, bootstrap, and validate **FaunaReborn** on a live Minecraft server.

---

## Scope

This page covers:

- Server-side plugin installation
- First startup and generated files
- Minimum operational configuration
- Command and permission smoke tests
- Upgrade and rollback basics

This page does not cover plugin development/build workflows.

---

## Compatibility Requirements

Before installation, verify:

- **Server software**: Paper-compatible server (FaunaReborn targets Paper API `1.21.x`)
- **Folia**: Supported
- **Java runtime**: **Java 21** (project toolchain target)
- Access to:
  - `plugins/` directory
  - Server console/logs
  - Restart procedure

Recommended: deploy to staging first, then production.

---

## Installation

## 1. Stop the server

Shut down the server cleanly before adding or upgrading the plugin.

## 2. Copy the plugin JAR

Place the FaunaReborn JAR into your server `plugins/` directory.

Example:
`plugins/FaunaReborn-<version>.jar`

## 3. Start the server

Boot the server and wait for plugin initialization.

## 4. Confirm plugin load

Validate that FaunaReborn enables without exceptions in console logs.

---

## First Startup Output (Expected Files)

On first boot, FaunaReborn generates its runtime directory under:

`plugins/FaunaReborn/`

Review these files first:

- `config.yml` (global behavior, targeting, LOD, caps, language, world filter)
- `entities/chicken.yml`
- `entities/cow.yml`
- `entities/pig.yml`
- `lang/english.yml`
- `lang/spanish.yml`
- `lang/portuguese.yml`

Recommended first-pass workflow:

1. Start once to generate files
2. Stop server
3. Edit configs
4. Start server again
5. Validate logs and in-game behavior

---

## Minimum First Configuration

In `plugins/FaunaReborn/config.yml`, validate:

- `global-enabled: true`
- `language.file: en` (or `es` / `pt`)
- `world-filter.mode`: `ALL`, `WHITELIST`, or `BLACKLIST`
- `lod.enabled` and distance/interval tiers
- Hard caps:
  - `max-active-hostile-chickens-per-chunk`
  - `max-active-hostile-chickens-per-world`
  - `max-processed-chickens-per-tick`

Then review per-entity modules in:

- `entities/chicken.yml`
- `entities/cow.yml`
- `entities/pig.yml`

---

## Command Smoke Test

Base command: `/fauna`  
Aliases: `/faunareborn`, `/fr`

Run these checks:

- `/fauna help`
- `/fauna version`
- `/fauna entities`
- `/fauna about`
- `/fauna reload`
- `/fauna gui`
- `/fauna lang en` (or `es` / `pt`)

Expected result: commands execute without errors and respect sender permissions.

---

## Permission Baseline

Primary permission nodes:

- `fauna.*` (all commands)
- `fauna.admin` (admin command set)
- `fauna.command.help`
- `fauna.command.help.admin`
- `fauna.command.version`
- `fauna.command.about`
- `fauna.command.entities`
- `fauna.command.reload`
- `fauna.command.gui`
- `fauna.command.lang`

Operational recommendation: grant least privilege by role; reserve `fauna.*` for trusted admins.

---

## Post-Install Validation Checklist

After installation or config changes, verify:

- Plugin enables successfully at startup
- No YAML parse/config validation errors in logs
- `/fauna` command set responds correctly
- Permission restrictions behave as intended
- Entity modules (chicken/cow/pig) operate as configured
- No immediate tick/performance spikes under normal load

---

## Upgrade Procedure

1. Back up `plugins/FaunaReborn/`
2. Stop server
3. Replace old JAR with new JAR
4. Start server and check startup logs
5. Run command smoke test (`/fauna help`, `/fauna version`, `/fauna reload`, `/fauna entities`)
6. Validate gameplay behavior in staging/controlled environment

---

## Rollback Procedure

If issues appear after upgrade:

1. Stop server
2. Restore previous FaunaReborn JAR
3. Restore previous `plugins/FaunaReborn/` backup if needed
4. Start server
5. Re-run validation checklist

---

## Troubleshooting Quick Guide

## Plugin does not enable

- Confirm Paper/Folia compatibility and server version
- Confirm Java 21 runtime
- Confirm JAR path is correct (`plugins/`)
- Inspect full startup stack trace

## Commands do not work

- Check assigned permission nodes
- Test commands from console
- Confirm command spelling/subcommand usage (`/fauna help`)

## Config changes not applied

- Run `/fauna reload` (for runtime reload path)
- If behavior persists, perform full restart
- Validate YAML formatting in edited files

---

## Related Pages

- [Configuration](Configuration)
- [Permissions](Permissions)
- [Commands](Commands)
- [Operations Runbook](Operations-Runbook)
- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)

---

Last updated: 2026-05-14
Project: https://github.com/devskycore/FaunaReborn