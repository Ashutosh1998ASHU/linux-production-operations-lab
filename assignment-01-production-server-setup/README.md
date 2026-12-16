# Assignment 01 – Production-Ready Server Setup

## Overview

Provisioned and configured an Ubuntu Linux server on AWS EC2, preparing it for production-style application operations.

The assignment focused on initial server configuration, administrative access, SSH security, application directory organization, system information collection, and configuration persistence.

## Environment

| Component | Configuration |
|---|---|
| Cloud | AWS EC2 |
| Region | ap-south-1 |
| OS | Ubuntu 24.04.5 LTS |
| Hostname | prod-web-01 |
| Timezone | Asia/Kolkata |
| Administrative user | devops |
| Remote access | SSH / MobaXterm |

## Implementation

- Updated the operating system and configured hostname and timezone.
- Created a dedicated `devops` user and configured sudo privileges.
- Enabled SSH key-based authentication using the existing EC2 key pair.
- Configured restrictive permissions on `.ssh` and `authorized_keys`.
- Added a login warning banner through `/etc/motd`.
- Created an application directory structure under `/opt/app`.
- Identified important SSH configuration, system log, and user account locations.
- Generated `server-info.txt` using shell output redirection (`>` and `>>`).
- Performed an EC2 stop/start cycle and verified configuration persistence.

## Application Directory Structure

```text
/opt/app/
├── releases/
├── shared/
└── logs/
```

All application directories are owned by `devops:devops`.

## Verification

Verified the following:

- Hostname and timezone configuration.
- `devops` group membership and sudo privileges.
- SSH key-based login.
- MOTD login banner.
- Application directory ownership.
- Server information report.
- Hostname, timezone, and SSH access after EC2 stop/start.
- Elastic IP association through the AWS Console.

## Key Learnings

- Linux user and group administration.
- SSH key-based authentication and file permissions.
- Sudoers configuration using `visudo`.
- Linux filesystem hierarchy and log locations.
- Shell variables and output redirection.
- EC2 lifecycle operations and persistent storage.

## Evidence

See [`screenshots/`](screenshots/) for the assignment verification screenshot.

## Acknowledgements

Part of the DevOps Shack – Batch 16 learning program.

Thanks to Aditya Jaiswal and the DevOps Shack team for the practical assignment and guidance.

---

**Status:** Completed