# MINE CLOUD VPS Manager v2

**MINE CLOUD • MADE BY RGN GAMING**

Discord bot for managing LXC/LXD-based VPS instances. This package contains the bot, installer, and setup guide.

## Included
- `bot.py` — Discord VPS management bot
- `install.sh` — Ubuntu/Debian installer
- `README.md` — installation and operation guide

## VPS Manager panel
The `!manage` panel includes:
- Start, Stop, Restart and live VPS State
- Change Password, SSH, SSHX Terminal and Reconnect Tunnel
- AI Health check
- Backup VPS, Restore Backup and Backup List
- Reinstall, Refresh and Delete VPS

The panel shows VPS status, name, ID, OS, IP/tunnel endpoint, expiry, uptime, and live CPU/RAM/Disk usage bars. The `!manage` command and panel message are scheduled for deletion after two minutes (Discord permissions must allow message deletion).

## Backup notes
- Backup creation and restore currently require a **local LXD/LXC node**; KVM and remote-node backups are not supported by these panel actions.
- VPS owners and admins can create a backup. Backup restore is admin-only and restores the newest matching backup after a confirmation step.
- Keep independent copies of important backups. A VPS restore is a destructive operation.

## Requirements
- Ubuntu or Debian VPS with root access
- Discord bot token
- Main admin Discord user ID
- Network access to install Python dependencies and LXD/LXC

## Install
Put `bot.py` and `install.sh` in the same directory on your server, then run:

```bash
chmod +x install.sh
sudo ./install.sh
```

Follow the installer prompts for the Discord bot token and main admin ID.

## Service commands

```bash
systemctl status bot
journalctl -u bot -f
sudo systemctl restart bot
sudo systemctl stop bot
```

## Configuration
The installer configures the bot service. After changing its environment settings, run:

```bash
sudo systemctl daemon-reload
sudo systemctl restart bot
```

## Important
- The bot requires elevated host permissions to manage LXC/LXD containers. Protect the server and Discord bot token.
- Test VPS creation, power controls, backup, and restore on a non-production VPS before using this build on customer instances.
- The supplied source is a customized derivative. Preserve the original upstream author's attribution and any applicable license terms when redistributing. The uploaded files did not include a separate license file.
