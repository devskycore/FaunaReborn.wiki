# FaunaReborn Server Operations Wiki

> Official operational documentation for installing, configuring, and maintaining FaunaReborn in Minecraft server environments.

---

## Overview

This wiki is intended for:

- Server administrators
- Technical operators
- Staff responsible for deployment and maintenance

This documentation focuses on **production/staging server operation**, not plugin development workflows.

---

## Documentation Scope

This wiki covers:

- Installation and upgrade procedures
- Configuration and runtime behavior
- Permission model and command usage
- Validation, monitoring, and troubleshooting
- Backup, rollback, and maintenance practices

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

## Recommended Onboarding Path

For first-time setup, follow this order:

1. [Getting Started](Getting-Started)
2. [Configuration](Configuration)
3. [Permissions](Permissions)
4. [Commands](Commands)
5. [Operations Runbook](Operations-Runbook)

---

## Operational Standards

Before applying changes in production:

- Validate changes in staging first
- Keep backups of plugin data/config before upgrades
- Apply least-privilege permissions for staff roles
- Record version changes and operational incidents

---

## Version and Ownership

| Field | Value |
|---|---|
| Documentation Status | Active |
| Intended Environment | Staging / Production |
| Last Updated | 2026-05-14 |
| Documentation Owner | @your-github-user |

---

## Need Help?

If behavior differs from this documentation:

- Open an issue with reproducible steps
- Include server version, plugin version, and logs
- Reference the relevant wiki page section
