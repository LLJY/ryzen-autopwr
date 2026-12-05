# ryzen-autopwr

Power limits and Curve Optimizer for AMD Ryzen APUs that follow the power profile
(tlp-pd or power-profiles-daemon), or the AC/battery state when no profile daemon runs.

## Features

- Follows power profile changes, including TLP's automatic AC/battery switches
- Applied at boot and after resume
- All-core Curve Optimizer offset, re-applied with every profile
- Concurrent execution protection (flock)
- JSON configuration
- Logging

## Installation

```bash
makepkg -si
```

## Dependencies

- `ryzenadj` - Ryzen power management tool
- `ryzen_smu-dkms-git` - Kernel module (required)
- `jq` - JSON parser
- `glib2` - `gdbus`, to listen for power profile changes

## Configuration

Edit `/etc/ryzen-pwr.conf`:

```json
{
    "ac": {
        "power_limit": 55000
    },
    "battery": {
        "power_limit": 20000,
        "max_freq": 4300000
    },
    "sav": {
        "power_limit": 10000,
        "max_freq": 3300000
    },
    "common": {
        "co_all": -25
    }
}
```

`co_all` is the all-core Curve Optimizer offset as a plain number (-50..30,
negative = undervolt); ryzen-pwr converts it for the SMU. It is not in the shipped
config: find a stable value for your chip first, then add it. The SMU forgets it on
reboot, which is why it is re-applied with every profile.

## Usage

```bash
sudo ryzen-pwr ac        # Apply AC profile
sudo ryzen-pwr battery   # Apply battery profile
sudo ryzen-pwr sav       # Apply explicit SAV profile
sudo ryzen-pwr auto      # Apply the profile matching the power profile
ryzen-pwr status         # Show status
```

## How It Works

| Power profile | ryzen-pwr profile |
|---------------|-------------------|
| performance | AC |
| balanced | Battery |
| power-saver | SAV |

| Trigger | Service |
|---------|---------|
| Boot, profile change (incl. TLP's AC/battery switch) | `ryzen-pwr-watch.service` |
| Resume | `ryzen-pwr-resume.service` |

Without a profile daemon, `auto` and boot pick AC or Battery from the AC state, but
plugging or unplugging does not trigger anything.

## Logs

`/var/log/ryzen-pwr/`

## License

GPLv2
