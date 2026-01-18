How to use your own configuration files as a starting point in the generator.

---

## When to Use Custom Configs

### Your board isn't in the list

The built-in list doesn't include every board. You can upload:
- Official Klipper sample configs
- Manufacturer-provided configs
- Community configs
- Your existing working config

### You have a working config to modify

Already have a `printer.cfg` that works? Upload it to:
- Add new features (probe, second Z motor, etc.)
- Reorganize sections
- Generate a cleaner version

### You want to start from a specific template

Maybe you found a config online for a similar printer - use it as your base.

---

## Uploading a Custom Config

### Step 1: Prepare Your File

Ensure your config file:
- Has `.cfg` extension
- Is a valid Klipper configuration
- Uses UTF-8 encoding (standard text file)

### Step 2: Upload

1. In the **Board Selection** panel, click **📁 Upload custom .cfg**
2. Select your file
3. The filename appears below the button: `Loaded: my_printer.cfg`

### Step 3: Verify Parsing

After upload, check that:
- Sections appear in the center panel
- Default values are detected (bed size, kinematics)
- Section categories look correct

---

## What Gets Parsed

The tool extracts:

### All Sections
Both active and commented sections:
```ini
[stepper_x]        # Active - checkbox checked
#[bltouch]         # Commented - checkbox unchecked, shown in italics
```

### Default Values
Automatically detected from your config:

| Value | Source |
|-------|--------|
| Kinematics | `[printer]` → `kinematics:` |
| Bed X | `[stepper_x]` → `position_max:` |
| Bed Y | `[stepper_y]` → `position_max:` |
| Bed Z | `[stepper_z]` → `position_max:` |
| Probe offsets | `[probe]` or `[bltouch]` |

### Include Files
Existing `[include]` lines become entries in the Include Files panel.

### SAVE_CONFIG Section
If your config has calibration data:
```ini
#*# 
#*# [bltouch]
#*# z_offset = 2.350
#*# [bed_mesh default]
#*# ...
```
This is preserved in the output!

---

## Sources for Config Files

### Official Klipper Repository

The best source for base configs:

[github.com/Klipper3d/klipper/tree/master/config](https://github.com/Klipper3d/klipper/tree/master/config)

Files are named:
- `generic-*.cfg` - Generic board configs
- `printer-*.cfg` - Specific printer configs
- `sample-*.cfg` - Sample/example configs

### Board Manufacturer GitHub

Many manufacturers provide Klipper configs:
- [BTT GitHub](https://github.com/bigtreetech)
- [Fysetc GitHub](https://github.com/FYSETC)
- [MKS GitHub](https://github.com/makerbase-mks)

### Community Sources

- Reddit r/klippers
- Voron Discord
- Klipper Discord
- Printer-specific forums

⚠️ **Always verify community configs** - check pin mappings against official documentation.

---

## Working with Existing Configs

### Preserving Your Settings

When you upload a working config:

1. **SAVE_CONFIG is preserved** - Your calibrated values stay
2. **Section content is kept** - Pin mappings, currents, etc.
3. **Custom sections remain** - Macros, custom sensors, etc.

### Making Modifications

After uploading, you can:

| Action | How |
|--------|-----|
| Enable a commented section | Check its box |
| Disable an active section | Uncheck its box |
| Change bed size | Edit in Printer Setup panel |
| Add probe offsets | Set in Endstops panel |
| Add includes | Use Include Files panel |
| Add secondary MCU | Use Secondary MCUs panel |

### What Gets Modified

When you generate, the tool modifies:
- Bed dimensions (`position_max`)
- Endstop positions (`position_endstop`)
- Probe offsets (`x_offset`, `y_offset`)
- Sensorless homing pins (if toggled)
- Kinematics type

Everything else stays as-is from your uploaded config.

---

## Handling Different Config Formats

### Standard Format (Works Best)

```ini
[section_name]
setting: value
another_setting: value

[next_section]
...
```

### With Inline Comments

```ini
[stepper_x]
step_pin: PB13  # X step pin
dir_pin: !PB12  # Inverted direction
```
✅ Comments are preserved

### Commented Sections

```ini
#[bltouch]
#sensor_pin: ^PC14
#control_pin: PA1
```
✅ Detected and shown as disabled (italic)

### Include Directives

```ini
[include mainsail.cfg]
[include macros/*.cfg]
#[include test.cfg]
```
✅ Extracted to Include Files panel

---

## Troubleshooting Upload Issues

### "Please upload a .cfg file"

The file doesn't have a `.cfg` extension. Rename it or check you selected the right file.

### Sections Don't Appear

- File might be empty or corrupted
- Encoding issue - ensure UTF-8
- No valid `[section]` headers found

### Wrong Values Detected

Default detection is best-effort. If values are wrong:
- Manually correct in the settings panels
- The panels override detected values anyway

### Missing Sections

Some things that might not parse:
- Sections with unusual characters in names
- Malformed section headers
- Content before the first section (treated as header comments)

### SAVE_CONFIG Not Preserved

Make sure your config has the exact marker:
```ini
#*# 
```

---

## Example Workflow: Upgrading a Config

### Scenario
You have a working Ender 3 config and want to add:
- BLTouch probe
- Dual Z motors
- CAN toolhead board

### Steps

1. **Upload your existing config**
   - All your working settings are loaded
   - SAVE_CONFIG with PID values preserved

2. **Enable BLTouch section**
   - Find `[bltouch]` in Probing category
   - Check the box to enable it
   - Set probe offsets in Endstops panel

3. **Enable related sections**
   - ✅ `[safe_z_home]`
   - ✅ `[bed_mesh]`
   - Change Z endstop to "Probe"

4. **Add second Z motor**
   - Set Z Motors to "Dual"
   - Enable Z Tilt if desired
   - Tool generates `[stepper_z1]` section

5. **Add CAN toolhead**
   - In Secondary MCUs, add EBB36
   - Configure functions (extruder, fans, probe)
   - Tool moves those sections to secondary MCU

6. **Generate and review**
   - Click Generate
   - Verify all changes look correct
   - Download new config

7. **Test incrementally**
   - Don't change everything at once
   - Test each new feature before adding more