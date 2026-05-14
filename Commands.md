# Commands

## Purpose

This page documents the live command surface of **FaunaReborn** and how each command is intended to be used in server operations.

---

## Base Command

- `/fauna`

## Aliases

- `/faunareborn`
- `/fr`

If no subcommand is provided, `/fauna` opens the help output (permission-gated).

---

## Command Reference

| Command | Description | Permission | Admin Command |
|---|---|---|---|
| `/fauna` | Opens help output. | `fauna.command.help` | No |
| `/fauna help [page]` | Shows paginated help filtered by sender permissions. | `fauna.command.help` | No |
| `/fauna version` | Shows plugin and runtime version info. | `fauna.command.version` | No |
| `/fauna about` | Shows a short plugin summary. | `fauna.command.about` | No |
| `/fauna entities` | Lists supported entities and module enable state. | `fauna.command.entities` | No |
| `/fauna reload` | Reloads plugin configuration and modules. | `fauna.command.reload` | Yes |
| `/fauna gui` | Opens FaunaReborn admin GUI. | `fauna.command.gui` | Yes |
| `/fauna lang` | Opens language selection UI (player) or usage guidance (console). | `fauna.command.lang` | Yes |
| `/fauna lang <language>` | Changes runtime language (`en`, `es`, `pt`). | `fauna.command.lang` | Yes |

---

## Operational Notes

- Help output only shows commands the sender can execute.
- Unknown subcommands return a command error message.
- Permission failures return a no-permission message.
- `/fauna reload` should be validated in logs after execution.
- For major config changes, prefer restart over repeated reloads in production windows.

---

## Recommended Validation

After role/permission changes, test:

1. `/fauna help`
2. `/fauna version`
3. `/fauna entities`
4. `/fauna reload` (admin role only)
5. `/fauna gui` (admin role only)
6. `/fauna lang en` (admin role only)

---

## Related Pages

- [Permissions](Permissions)
- [Configuration](Configuration)
- [Getting Started](Getting-Started)
- [Operations Runbook](Operations-Runbook)

---

Last updated: 2026-05-14
Project: https://github.com/devskycore/FaunaReborn
