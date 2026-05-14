# Permissions

## Purpose

This page documents the real permission model currently defined by **FaunaReborn** (`paper-plugin.yml`), including inheritance and operational usage.

---

## Permission Nodes

| Node | Description | Default |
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

## Player / default role

- `fauna.command.help`
- `fauna.command.version`
- `fauna.command.about`
- `fauna.command.entities`

## Moderator / support role (optional)

- Player baseline
- Add admin visibility only if needed: `fauna.command.help.admin`

## Administrator role

- `fauna.admin`  
or  
- Granular admin nodes (`reload`, `gui`, `lang`)

## Owner / full control

- `fauna.*`

---

## Least-Privilege Guidance

- Prefer granular node assignment over `fauna.*` unless full access is required.
- Keep `reload` restricted to trusted staff.
- Validate permission changes using both player and console contexts.
- Document which groups have admin-capable nodes before production changes.

---

## Quick Permission Test Matrix

1. Non-admin user runs `/fauna help`, `/fauna version`, `/fauna entities` -> allowed.
2. Non-admin user runs `/fauna reload` -> denied.
3. Admin user runs `/fauna reload` -> allowed.
4. Admin user runs `/fauna gui` and `/fauna lang es` -> allowed.
5. Help output for non-admin should hide admin commands.

---

## Related Pages

- [Commands](Commands)
- [Getting Started](Getting-Started)
- [Configuration](Configuration)
- [Operations Runbook](Operations-Runbook)

---

Last updated: 2026-05-14
Project: https://github.com/devskycore/FaunaReborn
