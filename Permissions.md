# Permissions

## List

| Permission | Description | Default |
|---|---|---|
| `fauna.*` | Grants access to all FaunaReborn commands. | `op` |
| `fauna.admin` | Grants access to administrative commands. | `op` |
| `fauna.command.help` | Allows viewing help menu. | `true` |
| `fauna.command.help.admin` | Allows seeing admin commands in help output. | `op` |
| `fauna.command.version` | Allows viewing version/runtime information. | `true` |
| `fauna.command.about` | Allows viewing plugin summary. | `true` |
| `fauna.command.entities` | Allows viewing supported entities and states. | `true` |
| `fauna.command.reload` | Allows reloading configuration/modules. | `op` |
| `fauna.command.gui` | Allows opening admin GUI. | `op` |
| `fauna.command.lang` | Allows changing language at runtime. | `op` |

---

## Inheritance Model

## `fauna.*` includes

- `fauna.admin`
- `fauna.command.help`
- `fauna.command.help.admin`
- `fauna.command.version`
- `fauna.command.about`
- `fauna.command.entities`
- `fauna.command.reload`
- `fauna.command.gui`
- `fauna.command.lang`

## `fauna.admin` includes

- `fauna.command.reload`
- `fauna.command.gui`
- `fauna.command.lang`

---

## Role Baseline (Recommended)

## Moderator / support role (optional)

- `fauna.command.help`
- `fauna.command.version`
- `fauna.command.about`
- `fauna.command.entities`

## Administrator role

- `fauna.admin`  
or  
- Granular admin nodes (`reload`, `gui`, `lang`)

## Owner / Dev

- `fauna.*`

---

## Related Pages

- [Commands](Commands)
- [Getting Started](Getting-Started)
- [Configuration](Configuration)

---

Last updated: 2026-05-14
Project: https://github.com/devskycore/FaunaReborn
