---
title: My Omarchy Using Guide
published: 2026-04-02
description: ''
image: "./thumbnail.png"
tags: [Linux, Arch, Omarchy, Guide]
category: 'Công nghệ'
draft: false
lang: 'vi'
---

# Introduction

Im using Omarchy as my main OS for a while, and I want to share my experience with you. Omarchy is a Arch-based distribution that focuses on simplicity and customization.

![Daily task](./imgs/screenshot-2026-02-01_11-11-29.png)
---

![Entertain](./imgs/screenshot-2026-01-31_23-42-28.png)

# Docs

- Good document, you can find it here: [Omarchy document](https://learn.omacom.io/2/the-omarchy-manual)

# Install Windows VM

# My shortcuts

## Navigation

- `Super + Tab`: Move to the next workspace
- `Super + Shift + Tab`: Move to the previous workspace
- `Super + 1-9`: Move to the workspace number 1-9 (1-5 is visible, 6-9 is hidden)
- `Super + Shift + 1-9`: Move the current window to the workspace number and switch to it
- `Super + S`: Hidden workspaces
- `Super + Alt + S`: Move the current window to the hidden workspaces

## Toggles

- `Super + Shift + Space`: Toggle top bar
- `Super + Ctrl + I`: Toggle idle/sleep prevention
- `Super + Ctrl + L`: Toggle lock screen
- `Super + Ctrl + N`: Toggle night mode

## Style

- `Super + Ctrl + Shift + Space`: Change themes
- `Super + Ctrl + Space`: Change wallpapers of the current theme

## Tools

- `Super + Enter`: Open terminal

## Capture

- `Super + Ctrl + C`: For keyboard with no Print Screen key

## Clipboard

- `Super + Ctrl + V`: Open clipboard history
- `Super + C`: Copy
- `Super + X`: Cut (not in terminalc)
- `Super + V`: Paste

# Disk full with snapshots

- Omarchy uses Btrfs as the default filesystem, which allows it to create snapshots of the system. However, if you have a lot of snapshots, it can fill up your disk space. To check how many snapshots you have, you can run the following command:

```bash
sudo btrfs subvolume list /
```

```bash
[sudo] password for lch:
ID 256 gen 49759 top level 5 path @
ID 257 gen 49759 top level 5 path @home
ID 258 gen 49759 top level 5 path @log
ID 259 gen 48440 top level 5 path @pkg
ID 260 gen 48440 top level 256 path var/lib/portables
ID 261 gen 48440 top level 256 path var/lib/machines
ID 262 gen 49714 top level 256 path .snapshots
ID 263 gen 49713 top level 257 path @home/.snapshots
```

```bash
sudo btrfs subvolume delete ./snapshots/7
```

- Let the system balance the disk to free up space

```bash
sudo btrfs filesystem balance start -dusage=50 /
```

# Extra themes

Look at the [Omarchy themes](https://learn.omacom.io/2/the-omarchy-manual/52/themes) section in the manual for more themes, or you can install themes from GitHub using the following command:

```bash
omarchy-theme-install https://github.com/dfrico/omarchy-solarized-light-theme.git
```

eg:
- https://github.com/peterholko/omarchy-bubblegum-theme
- https://github.com/megabyte0x/omarchy-coffee-latte-theme
- https://github.com/beijingrong/omarchy-dream-of-the-red-chamber-theme
- https://github.com/rafalyovson/omarchy-jade-crane-dark-theme
- https://github.com/kyryl-bogach/omarchy-luna-xp-theme
- https://github.com/ankur311sudo/snow_black

# Omarchy 4 (Quattro) – Key Highlights

## 1. Quickshell – Unified Desktop Shell
- Replaces several standalone desktop components with a unified shell.
- Built on Qt, QML, and JavaScript.
- Provides a consistent experience across the desktop.
- Supports custom widgets, panels, notifications, launchers, and system controls.
- Makes desktop customization more flexible and extensible.

## 2. Plugin Ecosystem
- Introduces a plugin management system.
- Allows users to install plugins directly from Git repositories.
- Supports enabling, disabling, and removing plugins.
- Makes it easier for the community to extend Omarchy.

eg:
- toggle light/dark theme: https://github.com/mwikala/omarchy-auto-theme

## 3. Improved Desktop Experience
- Unified application launcher.
- Improved notifications and system controls.
- More customizable desktop panels and widgets.
- Enhanced theme management and visual consistency.

## 4. Developer-Friendly Environment
- Better integration with development tools.
- Supports terminal-based workflows.
- Provides a customizable environment for developers.
- Offers opportunities to automate and extend desktop functionality.

## 5. Key Architectural Difference

| Omarchy 3 | Omarchy 4 |
|---|---|
| Multiple standalone desktop tools | Unified Quickshell-based interface |
| Separate component configurations | More centralized UI architecture |
| Independent UI applications | Integrated desktop shell |
| Traditional customization | Extensible plugin ecosystem |

## 6. Why Omarchy 4 Matters
- Moves beyond simple desktop customization.
- Introduces a more integrated and extensible desktop architecture.
- Makes it easier to build custom desktop experiences.
- Demonstrates how modern Linux desktop environments can be developed using Qt and QML.

**Key Takeaway:**

Omarchy 4 is not just a visual upgrade. Its biggest change is the introduction of Quickshell, bringing multiple desktop components into a more unified, customizable, and extensible architecture.