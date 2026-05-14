# Getting Started

## Purpose

This guide explains how to install and run the FaunaReborn plugin in a server environment.

---

## Scope

This documentation is focused on:

- Server-side plugin installation
- Required permissions
- Main commands
- Runtime configuration
- Validation and troubleshooting

It is **not** focused on plugin development or build replication.

---

## Requirements

Before installing, ensure the target server has:

- A compatible Minecraft server distribution (Paper/Spigot/Bukkit, as required)
- A compatible Java runtime version
- Access to the server `plugins/` directory
- Permission to restart the server process
- Operator/admin access in-game or console access

> Recommended: perform installation first in a staging server before production rollout.

---

## Installation

## 1. Stop the server

Stop the Minecraft server gracefully before installing or upgrading the plugin.

## 2. Copy plugin file

Place the plugin JAR in the server plugins folder:

`plugins/FaunaReborn-<version>.jar`

## 3. Start the server

Start the server and wait for plugin load logs.

## 4. Confirm plugin load

Check console output for successful enable message and no startup exceptions.

---

## First-Time Configuration

On first startup, the plugin generates its config files (typically under `plugins/FaunaReborn/`).

Recommended first steps:

1. Stop server after first boot
2. Review generated config files
3. Adjust values for your environment
4. Start server again and validate logs

---

## Permissions

Define and document permission nodes used by the plugin.

Example structure:

- `faunareborn.admin` -> Full administrative access
- `faunareborn.reload` -> Reload configuration
- `faunareborn.command.<name>` -> Access to specific command

> Grant only required permissions (principle of least privilege).

---

## Commands

Document the command contract clearly.

Example structure:

- `/fauna help` -> Shows command help
- `/fauna reload` -> Reloads plugin configuration
- `/fauna status` -> Shows plugin/runtime status

For each command, include:

- Required permission
- Expected output
- Typical admin use case

---

## Verification Checklist

After installation/config changes, verify:

- Plugin appears in plugin list
- No errors in startup logs
- Commands respond correctly
- Permission restrictions behave as expected
- Core plugin features operate in-game

---

## Upgrade Procedure

When upgrading plugin versions:

1. Backup current plugin directory (`plugins/FaunaReborn/`)
2. Stop server
3. Replace old JAR with new JAR
4. Start server and review migration/startup logs
5. Validate commands and key features

---

## Rollback Procedure

If upgrade fails:

1. Stop server
2. Restore previous JAR
3. Restore previous config backup (if needed)
4. Start server and verify stable state

---

## Troubleshooting

## Plugin does not load

- Confirm server version compatibility
- Confirm Java version compatibility
- Verify JAR is in correct `plugins/` folder
- Inspect full stack trace from server logs

## Commands not working

- Confirm permission assignment
- Confirm command syntax
- Test from console to isolate permission issues

## Config changes not applied

- Use reload command (if supported) or full restart
- Validate YAML/JSON syntax in config files
- Check logs for parse or validation errors

---

## Related Documentation

- [Configuration](Configuration)
- [Permissions](Permissions)
- [Commands](Commands)
- [Operations Runbook](Operations-Runbook)
- [FAQ](FAQ)

---

Last updated: 2026-05-14
Owner: @your-github-user
