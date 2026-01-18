The Include Files panel manages `[include]` directives that load additional configuration files.

---

## What Are Include Files?

Klipper's `[include]` directive loads configuration from separate files:

```ini
[include mainsail.cfg]
[include macros.cfg]
#[include adxl.cfg]  # Commented = not loaded
```

This keeps your main `printer.cfg` organized by splitting configuration into logical files.

---

## Managing Includes

### Adding Includes

**From Presets:**
1. Select from the dropdown menu
2. The include is added and enabled

**Custom Filename:**
1. Type the filename in the text box
2. Click **Add** or press Enter

### Enabling/Disabling

- ✅ **Checked**: Include will be active
- ⬜ **Unchecked**: Include will be commented out

Disabled includes remain in the list for easy re-enabling:
```ini
[include mainsail.cfg]    # Enabled
#[include adxl.cfg]       # Disabled
```

### Removing

Click the **×** button to remove an include entirely.

### Bulk Operations

- **All**: Enable all includes
- **None**: Disable all includes

---

## Common Include Presets

### Web Interface

| File | Purpose |
|------|---------|
| `mainsail.cfg` | Macros for Mainsail web interface (PAUSE, RESUME, CANCEL_PRINT) |
| `fluidd.cfg` | Macros for Fluidd web interface |

> **Note:** Use one or the other, not both.

These typically include:
- `PAUSE` / `RESUME` / `CANCEL_PRINT` macros
- `M600` filament change
- Virtual SD card configuration

### Custom Macros

| File | Purpose |
|------|---------|
| `macros.cfg` | Your custom G-code macros |

Put your `[gcode_macro]` definitions here:
```ini
# macros.cfg
[gcode_macro START_PRINT]
gcode:
    G28
    BED_MESH_CALIBRATE
    # ...
```

### Plugins & Add-ons

| File | Purpose |
|------|---------|
| `timelapse.cfg` | Moonraker timelapse plugin settings |
| `KAMP_Settings.cfg` | Klipper Adaptive Meshing & Purging |
| `klipperscreen.cfg` | KlipperScreen display configuration |
| `crowsnest.conf` | Webcam streaming (note: different extension) |

### Hardware

| File | Purpose |
|------|---------|
| `adxl.cfg` | ADXL345 accelerometer configuration |
| `ebb36.cfg` / `ebb42.cfg` | EBB CAN toolhead board config |
| `sht36.cfg` | Mellow SHT toolhead board config |
| `stealthburner_leds.cfg` | Voron Stealthburner LED macros |

---

## Include File Location

Include files must be in Klipper's config directory (same folder as `printer.cfg`) or a subdirectory:

```
~/printer_data/config/
├── printer.cfg
├── mainsail.cfg
├── macros.cfg
└── includes/
    ├── steppers.cfg
    └── leds.cfg
```

For subdirectories:
```ini
[include includes/steppers.cfg]
```

---

## Includes from Uploaded Configs

When you upload a config file, any existing `[include]` directives are automatically extracted and shown in the Include Files panel.

This preserves your include structure when modifying an existing config.

---

## Generated Output

Includes are placed at the top of the generated config:

```ini
##########################################################
#  Made with Fairline Klipper Config Generator           #
#  ...                                                   #
##########################################################

#=====================================#
#         INCLUDE FILES               #
#=====================================#

[include mainsail.cfg]
[include macros.cfg]
#[include adxl.cfg]

[mcu]
serial: /dev/serial/by-id/...

# ... rest of config
```

---

## Best Practices

### Organize by Function

```
macros/
├── start_end.cfg      # Print start/end macros
├── filament.cfg       # Filament change, load/unload
├── calibration.cfg    # PID tune, input shaper, etc.
└── lights.cfg         # LED control macros
```

Then in printer.cfg:
```ini
[include macros/start_end.cfg]
[include macros/filament.cfg]
[include macros/calibration.cfg]
[include macros/lights.cfg]
```

### Comment Temporarily Unused

Instead of deleting includes, comment them:
```ini
[include mainsail.cfg]
#[include adxl.cfg]  # Enable when running input shaper
```

### Order Can Matter

Some includes may depend on others. Generally:
1. Hardware configs first (MCU, steppers)
2. Feature configs (bed mesh, probe)
3. Macro libraries last

### Verify Files Exist

Klipper will error on startup if an included file doesn't exist:
```
!! Error: Unable to open include file '/home/pi/printer_data/config/missing.cfg'
```

---

## Troubleshooting

### "Unable to open include file"

The file doesn't exist at the specified path:
- Check spelling
- Verify file is in config directory
- Check file permissions

### Duplicate Section Error

If both `printer.cfg` and an include define the same section:
```
!! Error: Section 'fan' already exists
```

Solution: Remove the section from one file.

### Include Not Loading

- Check if it's commented out: `#[include file.cfg]`
- Verify the file has valid syntax
- Check Klipper logs for parse errors

### Circular Includes

File A includes File B, which includes File A:
```
!! Error: Recursive include
```

Solution: Reorganize to avoid circular references.