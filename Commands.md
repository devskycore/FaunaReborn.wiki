# Commands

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
| `/fauna lang <language>` | Changes runtime language (`en`, `es`, `pt`, `it`, `fr`). | `fauna.command.lang` | Yes |

---

## Notes

- Help output only shows commands the sender can execute.
- Unknown subcommands return a command error message.
- Permission failures return a no-permission message.

---

## Related Pages

- [Permissions](Permissions)
- [Configuration](Configuration)
- [Getting Started](Getting-Started)

---

Last updated: 2026-05-21
Project: https://github.com/devskycore/FaunaReborn
