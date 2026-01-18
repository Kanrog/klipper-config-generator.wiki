# Quick Start Guide

Get up and running with the Fairline Klipper Config Generator in just a few steps.

---

## Prerequisites

Before using this tool, you should have:
- Basic understanding of Klipper firmware
- Knowledge of your printer's motherboard model
- Understanding of your printer's mechanical setup (kinematics, bed size, etc.)

---

## Step-by-Step Guide

### 1. Select Your Board

1. Open the [[Klipper Config Generator](https://kanrog.github.io/klipper-config-generator/)](https://kanrog.github.io/klipper-config-generator/)
2. In the **Board Selection** panel (left sidebar):
   - Use the search box to filter boards
   - Select your motherboard from the dropdown
   - Alternatively, click "Upload custom .cfg" to use your own base config

![Board Selection Panel](images/board-selection.png)

### 2. Configure Printer Setup

In the **Printer Setup** panel:

| Setting | Description |
|---------|-------------|
| **Kinematics** | Select your printer's motion system (Cartesian, CoreXY, Delta, etc.) |
| **Bed Size** | Enter your print area dimensions in mm |
| **Z Motors** | Select number of Z motors (Single, Dual, Triple, Quad) |

### 3. Set Up Endstops & Homing

Configure how your printer homes:

- **X/Y Endstop Position**: Min (0) or Max
- **Z Endstop Type**: Physical switch or probe
- **Sensorless Homing**: Enable if using TMC driver stallguard

### 4. Select Config Sections

In the center panel, you'll see all available config sections organized by category:

- ✅ **Checked** = Section will be enabled in output
- ⬜ **Unchecked** = Section will be commented out
- *Italicized* sections were originally commented in the base config

Use the **All/None** buttons to quickly select or deselect sections.

### 5. Add Include Files (Optional)

Add common include files like:
- `mainsail.cfg` or `fluidd.cfg` for web interface macros
- `macros.cfg` for custom macros
- `KAMP_Settings.cfg` for adaptive meshing

### 6. Add Secondary MCUs (Optional)

If you have additional boards:
- CAN toolhead boards (EBB36, EBB42, SHT36)
- Expansion boards for more stepper drivers
- Raspberry Pi as host MCU for GPIO/accelerometer

### 7. Generate & Download

1. Click the **⚡ Generate** button
2. Accept the disclaimer (first time only per session)
3. Review the generated config in the right panel
4. Click **💾 Download** to save as `printer.cfg`

---

## After Downloading

1. **Review the config** - Look for any `CHANGE_ME` placeholders
2. **Verify pin assignments** - Cross-reference with your board's pinout
3. **Upload to your printer** - Place in Klipper's config directory
4. **Test carefully**:
   - Check endstop triggers with `QUERY_ENDSTOPS`
   - Test motor directions one axis at a time
   - Verify heater function with low temperatures first

---

## Common Issues

### "Insufficient Stepper Drivers" Warning

Your configuration requires more drivers than the board has. Solutions:
- Add a secondary MCU (expansion board)
- Reduce Z motor count
- Use a board with more drivers

### Sensorless Homing Warning

The base config uses sensorless homing but you disabled it. You'll need to:
- Add physical endstop pin definitions, OR
- Re-enable sensorless homing

### Missing Sections

If expected sections are missing:
- Check that you selected them in the Config Sections panel
- The base config may not include that feature

---

## Next Steps

- [[Understanding the Interface]] - Deep dive into all UI elements
- [[Board Selection]] - Learn about supported boards
- [[Multi-MCU Configurations]] - Set up toolhead boards and expansion MCUs