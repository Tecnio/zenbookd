# zenbookd
> Daemon and CLI tool for my Zenbook's battery charge limit

Because Linux is a dysfunctional desktop experience I cannot have a charge limit applied in a matter that isn't a JavaScript vibe slop shell extension or a non-persistent setting in a shitty settings page so here we are. 

## Install

```sh
./scripts/install.sh
```

The installer adds you to the `zenbookd` group, which is what grants access to the
daemon's socket. Log back in (or run `newgrp zenbookd`) before the CLI will work.

## Usage

```sh
zenbookd status                       # current charge, health and config
zenbookd set-limit 80                 # hold the battery at 80%
zenbookd boost                        # charge to 100% and hold it, restore the limit after
zenbookd boost --stop                 # cancel an active boost early
zenbookd set-periodic-charge on       # enable/disable periodic full charge
zenbookd set-charge-period 30         # days between periodic full charges
zenbookd set-charge-hold 60           # minutes to sit at 100% for a full charge
zenbookd set-wifi-power-save on       # disable Wi-Fi power saving while on AC
zenbookd reload                       # re-read config.toml without restarting
zenbookd pixel-refresh                # fullscreen noise to clear OLED image retention
zenbookd pixel-refresh cycle          # black, red, green, blue, white screens in turn
zenbookd pixel-refresh --minutes 10   # stop on its own instead of on q or Esc
zenbookd --version                    # print the version
```

`pixel-refresh` runs `ffplay` (from ffmpeg) fullscreen in your own session, so it
needs a graphical session and does not go through the daemon. `--hold` sets how many
seconds each colour stays up in the `cycle` pattern (default 5). The pattern is drawn
at the native mode of the internal panel (or the first connected display), read from
`/sys/class/drm`; `--size 1920x1080` overrides it.

`status` prints a panel:

```
╭─ zenbookd ─────────────────────────────────╮
│                                            │
│   Charge  ██████████████░░░░░░   72%       │
│   Health  ███████████████████░   94%       │
│                                            │
├────────────────────────────────────────────┤
│                                            │
│   Charge limit          80%                │
│   Applied threshold     100%  boost        │
│   Periodic full charge  every 30 days      │
│   Full charge hold      60 min             │
│   Last full charge      12 days ago        │
│   Boost                 23h 9m left        │
│   Wi-Fi on AC           power saving off   │
│                                            │
╰────────────────────────────────────────────╯
```

Colour follows `NO_COLOR` and is dropped when the output is not a terminal. The box
falls back to ASCII when the locale is not UTF-8, and to a plain list when the
terminal is too narrow to hold it.

## Desktop app

`zenbookd-gui` (also in the app launcher as zenbookd) covers the same ground as the
CLI in one window: charge and health with the limit marked on the charge meter,
the charge limit, boost, periodic full charge, the full charge hold, the Wi-Fi
setting and pixel refresh. It polls the daemon every two seconds, so changes made
from the CLI or by hand show up on their own, and changes made in the window are
sent once you stop clicking. Hold Shift to step a value by one. If the daemon
cannot be reached the window says why and keeps trying.

It talks to the same socket as the CLI, so it needs the same `zenbookd` group
membership. It is built on [gpui](https://github.com/zed-industries/gpui) and
runs on Wayland only.

## Config

`/etc/zenbookd/config.toml`:

```toml
# Percentage (1-100) the battery is held at.
charge_limit = 80

# Periodically charge to 100% to let the BMS recalibrate.
enable_periodic_full_charge = true

# How often that full charge happens, in days.
full_charge_period = 30

# How long the battery has to sit at 100%, in minutes, before a boost ends or a
# periodic full charge counts, so the BMS gets time to calibrate.
full_charge_hold = 60

# Disable Wi-Fi power saving while on AC power, restoring it once unplugged.
disable_wifi_power_save_on_ac = true
```

Only time the daemon actually watches the battery at 100% counts towards the hold.
Time spent powered off or suspended does not, and neither does anything before a
restart, so after booting at 100% the battery still has to sit there for the whole
hold. Dropping below 100% starts it over.

Changes made through the CLI are written back here, preserving comments and any
other keys already in the file, so edits and commands stay in sync. Hand edits
take effect after `zenbookd reload` (or a service restart). The daemon keeps
its own state (last full charge, any active boost) in
`/var/lib/zenbookd/state.toml`.

## License

MIT, see [LICENSE.md](LICENSE.md).
