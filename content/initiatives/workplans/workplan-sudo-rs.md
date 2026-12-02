+++
title = "Sudo-rs"
slug = "sudo-rs"
template = "initiatives/workplans/workplan.html"

[extra]
backLink = "projects/sudo-rs"
backTitle = "Back to project: sudo-rs"
+++

## Roadmap

[Future work](#future-work) (*pending funding*) includes Improved Compatibility, Usability Enhancements, and Enterprise features.

In 2023 and 2024 we [completed milestones 0-3](#completed-work-items) and released the first versions of sudo-rs.

In 2025 we [completed milestones 4 and 5](#completed-work-items) improving both portability and support to enable mainstream adoption by Linux distributions.

### Current work

**Milestone 6**

* Internationalization (i18n) support
* Askpass

This work is supported by [Sovereign Tech Agency](https://sovereign.tech).

--- 

### Future work

**Improved Cross-platform Compatibility**

* Port sudo-rs to other platforms (MacOS, NetBSD, OpenBSD)
* Course-grained shell escape prevention (NOEXEC) on all supported platforms

**Usability and Security Enhancements**

* Be able to use sudo-rs without SUID-bit
* Support reading the doas configuration file

**Enterprise features**

* Retrieving a centralized `/etc/sudoers` configuration over a trusted network
* Fine-grained shell escape prevention (NOINTERCEPT) on Linux
* SELinux support
* A migration guide

--- 

### Completed work items

**Milestone 0: Preparation**

* System architecture and requirements
* Project setup
* Sudoers file parsing

**Milestone 1: Drop-in replacement with a default config**

* Core sudo pipeline from policy verification to minimal command execution without
security features
* Sudoers based policy, with limited feature support
* Authentication based on PAM
* Command execution using exec with basic signal and fd passing
* Test for Ubuntu 22.04 with a default sudoers config
* Setup testing framework

**Milestone 2: Security parity**

* Core sudo pipeline with full sanitation of signals, file descriptors, limits, ptrace, pty management, etc. and
more efficient command execution
* Add su implementation
* Testing for full security compliance
* Wider configuration feature flag support
* User facing documentation
* Credential caching

**Milestone 3: Deployability**

* Improve usability by implementing commonly used feature flags and configuration options (such as sudo -l, and various reasonable configuration options)
* Implement visudo
* More complete user facing documentation
* First public release of sudo and su aimed at single-user systems
* Support for other Linux distributions than Debian/Ubuntu (i.e. Fedora-based ones)

**Milestone 4: Maintenance and Portability**

* Port sudo and su to FreeBSD
* Improve compatibility with the original sudo utility
* Support for often-used configuration options in /etc/sudoers
* Ability to configure /etc/sudoers options on a per-user, per-command, per-host basis
* Improved environment handling (SETENV)
* Customizable password prompt that can display more of the authentication context

This milestone was funded by [NLnet Foundation](https://nlnet.nl/project/sudo-rs/) and the [Ministry of the Interior of the Netherlands](https://www.government.nl/ministries/ministry-of-the-interior-and-kingdom-relations).

**Milestone 5: Features for Mainstream Adoption by Linux Distributions**

* Course-grained shell escape prevention (NOEXEC) on Linux
* AppArmor support
* sudoedit
* Support for Linux Kernels prior to version 5.9

This milestone was supported by [Canonical](https://discourse.ubuntu.com/t/carefully-but-purposefully-oxidising-ubuntu/56995).

**Increment: Internationalization and Adaptability**

* Support for localization, using the users' locale to determine the language of user-facing messages
* Askpass helper support

This increment was funded by the [Sovereign Tech Agency](https://sovereign.tech/)
