# Physical-Steam-Disks-Project-Linux-
This project is designed to make it so that when you insert a custom steam disk into your Linux machine , it will launch the game and have your game backup data on it.


# Steam Game Disc Auto Launcher

Simple Linux Mint XFCE setup that detects a game DVD and launches the matching Steam game.

## 1. Create the Launcher Folder

```bash
mkdir -p ~/GameDiscLaunchers
```

## 2. Create the Disc Checker

```bash
nano ~/GameDiscLaunchers/check-disc.sh
```

Paste:

```bash
#!/bin/bash

LABEL=$(blkid -o value -s LABEL /dev/sr0 2>/dev/null)

STATE="$HOME/.cache/game-disc-state"
mkdir -p "$HOME/.cache"

case "$LABEL" in
# These are just examples of some games you could have, just as reference.

    "HOLLOW_KNIGHT")
        APPID="367520"
        ;;

    "CELESTE")
        APPID="504230"
        ;;

    "SONIC_LOST_WORLD")
        APPID="329440"
        ;;

    *)
        rm -f "$STATE"
        exit 0
        ;;

esac

if [ ! -f "$STATE" ]; then
    steam "steam://rungameid/$APPID"
    echo "$LABEL" > "$STATE"
fi
```

Save with:

```text
Ctrl+O
Enter
Ctrl+X
```

## 3. Make It Executable

```bash
chmod +x ~/GameDiscLaunchers/check-disc.sh
```

## 4. Test It

Insert a game disc and check its label:

```bash
blkid -o value -s LABEL /dev/sr0
```

For example:

```text
HOLLOW_KNIGHT
```

Then test the checker:

```bash
~/GameDiscLaunchers/check-disc.sh
```

Steam should launch the matching game.

## 5. Make It Check Automatically

Create the systemd user folder:

```bash
mkdir -p ~/.config/systemd/user
```

Create the service:

```bash
nano ~/.config/systemd/user/game-disc.service
```

Paste:

```ini
[Unit]
Description=Steam Game Disc Launcher

[Service]
Type=oneshot
ExecStart=%h/GameDiscLaunchers/check-disc.sh
```

Save and exit.

## 6. Create the Automatic Checker

```bash
nano ~/.config/systemd/user/game-disc.timer
```

Paste:

```ini
[Unit]
Description=Check for Steam Game Disc

[Timer]
OnBootSec=10
OnUnitActiveSec=5

[Install]
WantedBy=timers.target
```

Save and exit.

## 7. Enable It

Run:

```bash
systemctl --user daemon-reload
systemctl --user enable --now game-disc.timer
```

That's it.

The checker now runs automatically every few seconds.

## 8. Link a Disc to a Game

The **DVD's volume label** is what links it to the game.

For example:

```text
DVD label:
HOLLOW_KNIGHT
```

Matches:

```bash
"HOLLOW_KNIGHT")
    APPID="367520"
    ;;
```

So:

```text
Insert HOLLOW_KNIGHT DVD
        ↓
Checker sees HOLLOW_KNIGHT
        ↓
Finds App ID 367520
        ↓
Steam launches Hollow Knight
```

## 9. Add Another Game

Add another entry inside the `case` section:

```bash
"GAME_NAME")
    APPID="STEAM_APP_ID"
    ;;
```

Example:

```bash
"CELESTE")
    APPID="504230"
    ;;
```

The DVD must be given the exact same volume label:

```text
CELESTE
```

That's the entire connection between the physical disc and the Steam game.
