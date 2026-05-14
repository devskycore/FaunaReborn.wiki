# FaunaReborn Wiki

> Official documentation for installing, configuring, and operating FaunaReborn on Paper/Folia Minecraft servers.

---

## What Is FaunaReborn?

FaunaReborn turns passive farm mobs into configurable hostile encounters, with focus on:

- **Paper 1.21+** compatibility
- **Folia** support
- Per-species modular architecture: **Chicken, Cow, Pig**
- Performance controls (LOD, chunk/world/tick limits)
- YAML-based configuration with live reload workflow

---

## Wiki Scope

This wiki is intended for:

- Server administrators
- Technical operators
- Staff responsible for staging/production maintenance

It covers:

- Installation and upgrade procedures
- Global and per-entity configuration
- Commands and permission model
- Safe operations (validation, rollback, troubleshooting)

It does not focus on internal plugin development workflows.

---

## Quick Navigation

## Setup
- [Getting Started](Getting-Started)
- [Configuration](Configuration)

## Access Control
- [Permissions](Permissions)
- [Commands](Commands)

## Operations
- [Operations Runbook](Operations-Runbook)
- [Troubleshooting](Troubleshooting)

## Support
- [FAQ](FAQ)

---

## Current Functional Scope (Repository)

Implemented and configurable entities:

- `chicken` (`entities/chicken.yml`)
- `cow` (`entities/cow.yml`)
- `pig` (`entities/pig.yml`)

Core systems currently present:

- Provocation-based hostility
- Item-pickup territoriality
- Social alert propagation
- Environment modifiers (rain, thunderstorm, full moon)
- Targeting ignore filters (invisibility, vanish, god-mode, etc.)

---

## Command Surface

Base command: `/fauna`  
Aliases: `/faunareborn`, `/fr`

Current subcommands:

- `help`
- `version`
- `about`
- `entities`
- `reload`
- `gui`
- `lang`

---

## Recommended Onboarding Path

1. [Getting Started](Getting-Started)
2. [Configuration](Configuration)
3. [Permissions](Permissions)
4. [Commands](Commands)
5. [Operations Runbook](Operations-Runbook)

---

## Operational Baseline

Before applying changes to production:

- Validate all changes in staging first
- Back up `plugins/FaunaReborn/` before upgrades
- Validate LOD and per-tick/per-chunk limits for your server profile
- Apply least-privilege permissions (`fauna.command.*`, `fauna.admin`, `fauna.*`)
- Record deployed version and operational incidents

---

## Version and Ownership

| Field | Value |
|---|---|
| Documentation Status | Active |
| Intended Environment | Staging / Production |
| Target Platform | Paper 1.21+ / Folia |
| Last Updated | 2026-05-14 |
| Project | https://github.com/devskycore/FaunaReborn |

---

## Support

- Bug reports and feature requests: [Issues](https://github.com/devskycore/FaunaReborn/issues/new/choose)
- Operational questions and setup support: [Discussions](https://github.com/devskycore/FaunaReborn/discussions)