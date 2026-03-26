# waybar-power

Battery power draw Waybar widget for Linux laptops.

## Project structure

- `waybar-power` — Waybar custom module (outputs JSON with text, tooltip, class)
- `power-draw` — Standalone script that outputs wattage as a number

## How it works

1. Reads `voltage_now` and `current_now` from `/sys/class/power_supply/BAT1`
2. Calculates watts: `(voltage / 1e6) * (current / 1e6)`
3. Maps wattage to an emoji icon and CSS class
4. Outputs JSON for Waybar's custom module format

## Key details

- Battery path configurable via `POWER_DRAW_BAT` env var
- Uses python3 only for floating point math
- Thresholds: <10W idle, 10-19 low, 20-34 medium, 35-49 high, 50+ extreme
- Charging/Full states detected via `status` file

## Guidelines

- Keep it simple — these are tiny scripts
- Don't add dependencies beyond bash and python3
