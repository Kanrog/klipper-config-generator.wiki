The Config Sections panel lets you enable or disable individual parts of your Klipper configuration.

---

## Understanding Sections

A Klipper config is made up of sections, each starting with a `[section_name]`:

```ini
[printer]
kinematics: corexy
max_velocity: 300

[stepper_x]
step_pin: PF13
dir_pin: PF12
# ... more settings

#[bltouch]
#sensor_pin: ^PB7
#control_pin: PB6
```

- **Active sections**: Will be executed by Klipper
- **Commented sections** (starting with `#`): Ignored by Klipper

The tool parses both active and commented sections, giving you control over what to enable.

---

## Section Categories

Sections are automatically organized into these categories:

### Core

Essential printer configuration:

| Section | Purpose |
|---------|---------|
| `[printer]` | Kinematics and motion limits |
| `[board_pins]` | Pin aliases for the board |
| `[virtual_sdcard]` | Enable printing from SD/USB |
| `[display]` | LCD display configuration |

### MCU

Microcontroller definitions:

| Section | Purpose |
|---------|---------|
| `[mcu]` | Main board serial/CAN connection |
| `[mcu name]` | Secondary MCU definitions |

### Steppers

Motor configuration:

| Section | Purpose |
|---------|---------|
| `[stepper_x]` | X axis motor |
| `[stepper_y]` | Y axis motor |
| `[stepper_z]` | Z axis motor(s) |
| `[stepper_z1]`, `[stepper_z2]`, etc. | Additional Z motors |

### TMC Drivers

Trinamic driver settings:

| Section | Purpose |
|---------|---------|
| `[tmc2209 stepper_x]` | TMC2209 settings for X |
| `[tmc2130 stepper_x]` | TMC2130 settings for X |
| `[tmc5160 stepper_x]` | TMC5160 settings for X |

### Extruders

Hotend and filament drive:

| Section | Purpose |
|---------|---------|
| `[extruder]` | Primary extruder |
| `[extruder1]`, `[extruder2]` | Additional extruders |
| `[tmc2209 extruder]` | Extruder driver settings |

### Heaters

Temperature control:

| Section | Purpose |
|---------|---------|
| `[heater_bed]` | Heated bed |
| `[heater_generic name]` | Chamber heater, etc. |

### Fans

Cooling:

| Section | Purpose |
|---------|---------|
| `[fan]` | Part cooling fan |
| `[heater_fan name]` | Hotend/controller fans |
| `[fan_generic name]` | Additional fans |
| `[controller_fan name]` | Electronics cooling |

### Probing

Bed probing and leveling:

| Section | Purpose |
|---------|---------|
| `[probe]` | Inductive/capacitive probe |
| `[bltouch]` | BLTouch/3DTouch servo probe |
| `[safe_z_home]` | Safe homing position |
| `[bed_mesh]` | Bed mesh leveling |
| `[z_tilt]` | Multi-Z motor leveling |
| `[quad_gantry_level]` | 4-motor gantry leveling |
| `[screws_tilt_adjust]` | Manual bed screw adjustment |

### Sensors

Temperature and motion sensors:

| Section | Purpose |
|---------|---------|
| `[temperature_sensor name]` | Additional temp monitoring |
| `[adxl345]` | Accelerometer for input shaper |
| `[resonance_tester]` | Input shaper testing |
| `[filament_switch_sensor]` | Filament runout detection |

### Lighting

LED control:

| Section | Purpose |
|---------|---------|
| `[neopixel name]` | WS2812/SK6812 LEDs |
| `[dotstar name]` | APA102 LEDs |
| `[led name]` | Basic LED control |

### Pins

General I/O:

| Section | Purpose |
|---------|---------|
| `[output_pin name]` | Controllable output pins |

### Macros

Custom G-code commands:

| Section | Purpose |
|---------|---------|
| `[gcode_macro NAME]` | Custom macro definition |
| `[delayed_gcode name]` | Timed macro execution |

### Menu

Display menu customization:

| Section | Purpose |
|---------|---------|
| `[menu name]` | Custom menu items |

### Other

Anything not fitting above categories.

---

## Visual Indicators

### Checkbox States

| State | Meaning |
|-------|---------|
| ✅ Checked | Section will be **enabled** in output |
| ⬜ Unchecked | Section will be **commented out** in output |

### Text Styling

| Style | Meaning |
|-------|---------|
| Normal text | Section was active in original config |
| *Italic text* | Section was commented in original config |

---

## Bulk Operations

### Toggle All in Category

Click the category header (e.g., "Fans (3)") to toggle all sections in that category.

### Global All/None

Use the buttons in the panel header:
- **All**: Enable all sections
- **None**: Disable all sections

---

## Section Interactions

Some sections depend on others:

### TMC Drivers

TMC sections (`[tmc2209 stepper_x]`) should match enabled steppers:
- If you enable `[stepper_x]`, enable `[tmc2209 stepper_x]`
- If you disable a stepper, disable its TMC section

### Probing

Probe sections work together:
- `[probe]` or `[bltouch]` - The probe hardware
- `[safe_z_home]` - Where to home Z (uses probe)
- `[bed_mesh]` - Creates mesh using probe
- `[z_tilt]` - Levels using probe

### Fans

Fan sections may reference other sections:
```ini
[heater_fan hotend_fan]
heater: extruder  # References [extruder] section
heater_temp: 50.0
```

---

## Generated vs. Original Sections

The tool preserves section content from the original config. When enabled:

```ini
# Original:
#[bltouch]
#sensor_pin: ^PB7
#control_pin: PB6
#x_offset: -40

# Generated (enabled):
[bltouch]
sensor_pin: ^PB7
control_pin: PB6
x_offset: -40  # Updated by probe offset setting
```

When disabled:

```ini
# Generated (disabled):
#[bltouch]
#sensor_pin: ^PB7
#control_pin: PB6
#x_offset: -40
```

---

## Secondary MCU Integration

When you add a [[Secondary MCUs|Secondary MCU]] that handles certain functions, related sections in the main config are automatically:

1. Commented out
2. Marked with a note: `# MOVED TO SECONDARY MCU: EBBCan`

Example:
```ini
# [extruder]  # MOVED TO SECONDARY MCU: EBBCan
# step_pin: PE2
# ...

# The actual extruder config is in the Secondary MCU section
```

---

## Tips

### Minimal Config

For troubleshooting, start with just:
- `[mcu]`
- `[printer]`
- `[stepper_x]`, `[stepper_y]`, `[stepper_z]`
- TMC sections for enabled steppers
- `[extruder]`
- `[heater_bed]`

### Incremental Enabling

1. Start minimal
2. Verify printer works
3. Enable more features one at a time
4. Test after each addition

### Commented Sections as Templates

Originally-commented sections (shown in italics) are often templates or optional features. Enable them when you need that functionality.