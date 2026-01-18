A step-by-step walkthrough of creating a complete Klipper configuration file.

---

## Scenario

Let's create a config for a typical setup:
- **Printer**: Ender 3 style bed slinger
- **Board**: BTT SKR Mini E3 V3.0
- **Bed**: 235 x 235 x 250 mm
- **Probe**: BLTouch
- **No sensorless homing** (using physical endstops)

---

## Step 1: Open the Tool

Go to [https://kanrog.github.io/klipper-config-generator/](https://kanrog.github.io/klipper-config-generator/)

You'll see the three-column interface:
- Left: Settings panels
- Center: Config sections and options
- Right: Generated output

---

## Step 2: Select Your Board

In the **Board Selection** panel:

1. Type "skr mini" in the search box
2. Select **SKR MINI E3 V3.0** from the dropdown

The tool will:
- Load the board's base configuration
- Detect default values (bed size, kinematics)
- Display all available sections in the center panel

---

## Step 3: Configure Printer Setup

In the **Printer Setup** panel:

| Setting | Value | Why |
|---------|-------|-----|
| **Kinematics** | Cartesian (Bed Slinger) | Ender 3 moves bed on Y axis |
| **Bed X** | 235 | Print area width |
| **Bed Y** | 235 | Print area depth |
| **Bed Z** | 250 | Maximum Z height |
| **Z Motors** | Single | One Z motor (or belted dual) |

---

## Step 4: Configure Endstops & Homing

In the **Endstops & Homing** panel:

| Setting | Value | Why |
|---------|-------|-----|
| **X Endstop** | Min (0) | Switch at left side |
| **Y Endstop** | Min (0) | Switch at front |
| **Z Endstop Type** | Probe | Using BLTouch for Z |
| **Probe X Offset** | -40 | BLTouch is 40mm left of nozzle |
| **Probe Y Offset** | -10 | BLTouch is 10mm behind nozzle |
| **Sensorless Homing** | ☐ Unchecked | Using physical switches |

---

## Step 5: Select Config Sections

In the **Config Sections** panel, ensure these are checked:

### Essential (should already be enabled)
- ✅ `[mcu]`
- ✅ `[printer]`
- ✅ `[stepper_x]`
- ✅ `[stepper_y]`
- ✅ `[stepper_z]`
- ✅ `[extruder]`
- ✅ `[heater_bed]`

### TMC Drivers
- ✅ `[tmc2209 stepper_x]`
- ✅ `[tmc2209 stepper_y]`
- ✅ `[tmc2209 stepper_z]`
- ✅ `[tmc2209 extruder]`

### Fans
- ✅ `[fan]` - Part cooling
- ✅ `[heater_fan hotend_fan]` - Hotend cooling

### Probing (enable these for BLTouch)
- ✅ `[bltouch]`
- ✅ `[safe_z_home]`
- ✅ `[bed_mesh]`

### Optional but recommended
- ✅ `[virtual_sdcard]`
- ✅ `[display]` (if you have an LCD)

---

## Step 6: Add Include Files

In the **Include Files** panel:

1. Select **mainsail.cfg** from the dropdown (or fluidd.cfg)
2. Optionally add **macros.cfg** for custom macros later

Your includes should show:
- ✅ mainsail.cfg

---

## Step 7: Generate the Config

1. Click the **⚡ Generate** button in the header
2. Read the disclaimer and check "I understand and accept the risks"
3. Click **Generate Config**

The right panel now shows your complete `printer.cfg`!

---

## Step 8: Review the Output

Scroll through the generated config and check:

### MCU Section
```ini
[mcu]
serial: /dev/serial/by-id/usb-Klipper_stm32g0b1xx_CHANGE_ME
```
⚠️ You'll need to replace `CHANGE_ME` with your actual serial path.

### Bed Size
```ini
[stepper_x]
position_max: 235  ✓ Correct

[stepper_y]
position_max: 235  ✓ Correct

[stepper_z]
position_max: 250  ✓ Correct
```

### BLTouch
```ini
[bltouch]
sensor_pin: ^PC14
control_pin: PA1
x_offset: -40  ✓ Your offset
y_offset: -10  ✓ Your offset
```

### Safe Z Home
```ini
[safe_z_home]
home_xy_position: 117.5, 117.5  ✓ Center of bed
```

---

## Step 9: Make Manual Edits (Optional)

You can edit directly in the output textarea:

1. Find the `[mcu]` section
2. Replace the serial path (find yours with `ls /dev/serial/by-id/`)
3. Adjust any other values as needed

---

## Step 10: Download

1. Click **💾 Download** button
2. Save the file as `printer.cfg`
3. Upload to your Klipper host (usually `~/printer_data/config/`)

---

## After Downloading

### Find Your MCU Serial

On your Raspberry Pi / Klipper host:
```bash
ls /dev/serial/by-id/
```

Copy the path that looks like:
```
usb-Klipper_stm32g0b1xx_ABC123-if00
```

Update your config:
```ini
[mcu]
serial: /dev/serial/by-id/usb-Klipper_stm32g0b1xx_ABC123-if00
```

### Create Include Files

Create `mainsail.cfg` in your config directory (or download from Mainsail's repo).

### First Boot Checklist

1. **Restart Klipper** and check for errors
2. **Check endstops**: `QUERY_ENDSTOPS`
3. **Test motors one at a time**:
   ```gcode
   STEPPER_BUZZ STEPPER=stepper_x
   STEPPER_BUZZ STEPPER=stepper_y
   STEPPER_BUZZ STEPPER=stepper_z
   ```
4. **Home X and Y**: `G28 X Y`
5. **Test probe**: `BLTOUCH_DEBUG COMMAND=pin_down`
6. **Home Z**: `G28 Z`
7. **Calibrate probe Z offset**: `PROBE_CALIBRATE`
8. **PID tune hotend**: `PID_CALIBRATE HEATER=extruder TARGET=200`
9. **PID tune bed**: `PID_CALIBRATE HEATER=heater_bed TARGET=60`
10. **Create bed mesh**: `BED_MESH_CALIBRATE`

---

## Common First-Time Issues

### "MCU not found"
- Check USB connection
- Verify serial path is correct
- Make sure Klipper firmware is flashed to the board

### "Unknown pin"
- Board config doesn't match your hardware
- Check board version/revision

### Motor moves wrong direction
- Add or remove `!` from `dir_pin`

### Endstop always triggered
- Check wiring (NO vs NC)
- Add or remove `^` or `!` from `endstop_pin`

### BLTouch doesn't deploy
- Check wiring (5V, GND, signal pins)
- Verify `control_pin` and `sensor_pin` are correct

---

## Next Steps

- [[Sensorless Homing Setup]] - If you want to remove physical endstops
- [[Multiple Z Motors]] - For dual Z setups
- [[Secondary MCUs]] - Adding toolhead boards
- [[Include Files]] - Organizing your config