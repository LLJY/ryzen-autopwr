# ryzen-autopwr

Automatic power profile switching for AMD Ryzen APUs based on AC/battery state.

## Features

- Instant profile switching via udev + systemd
- Resume-aware (applies correct profile after suspend)
- Explicit SAV profile for low-power manual use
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
    }
}
```

## Usage

```bash
sudo ryzen-pwr ac        # Apply AC profile
sudo ryzen-pwr battery   # Apply battery profile
sudo ryzen-pwr sav       # Apply explicit SAV profile
sudo ryzen-pwr auto      # Auto-detect and apply
ryzen-pwr status         # Show status
```

## How It Works

| Trigger | Service | Action |
|---------|---------|--------|
| AC plug | `ryzen-pwr-ac.service` | AC profile |
| AC unplug | `ryzen-pwr-battery.service` | Battery profile |
| Resume | `ryzen-pwr-resume.service` | Auto-detect |

The SAV profile is never selected automatically; it must be applied explicitly.

## Logs

`/var/log/ryzen-pwr/`

## License

GPLv2
