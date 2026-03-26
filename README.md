# waybar-power

A [Waybar](https://github.com/Alexays/Waybar) custom module that shows real-time battery power draw in watts. Designed for Linux laptops.

## Features

- Real-time wattage from `/sys/class/power_supply/`
- Emoji icons that change with power draw level
- Charging and full battery states
- CSS classes for styling per power level
- Standalone `power-draw` script for use in other tools

### Power levels

| Watts | Icon | CSS class |
|-------|------|-----------|
| < 10  | 💤   | `idle`    |
| 10–19 | 🐌   | `low`     |
| 20–34 | 🚶   | `medium`  |
| 35–49 | 🐎   | `high`    |
| 50+   | 🏎️   | `extreme` |
| Charging | ⚡ | `charging` |
| Full  | 🔌   | `full`    |

## Dependencies

- `bash`, `python3`
- A battery in `/sys/class/power_supply/` that exposes `voltage_now`, `current_now`, and `status`

## Install

```bash
cp power-draw waybar-power ~/.local/bin/
chmod +x ~/.local/bin/power-draw ~/.local/bin/waybar-power
```

## Waybar config

Add a custom module to your Waybar config:

```json
"custom/power": {
    "exec": "~/.local/bin/waybar-power",
    "return-type": "json",
    "interval": 5
}
```

### Styling

Use the CSS classes to style per power level:

```css
#custom-power.idle { color: #888; }
#custom-power.low { color: #aaa; }
#custom-power.medium { color: #fff; }
#custom-power.high { color: #f90; }
#custom-power.extreme { color: #f33; }
#custom-power.charging { color: #0f0; }
#custom-power.full { color: #0f0; }
```

## Configuration

Set `POWER_DRAW_BAT` to override the battery path (default: `/sys/class/power_supply/BAT1`):

```bash
POWER_DRAW_BAT=/sys/class/power_supply/BAT0 waybar-power
```

Or in your Waybar config:

```json
"custom/power": {
    "exec": "POWER_DRAW_BAT=/sys/class/power_supply/BAT0 ~/.local/bin/waybar-power",
    "return-type": "json",
    "interval": 5
}
```

## Standalone usage

`power-draw` outputs just the wattage number, useful in scripts:

```bash
$ power-draw
14.2
```

## License

[MIT](LICENSE)
