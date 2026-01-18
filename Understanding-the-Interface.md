The Fairline Klipper Config Generator has a three-column layout designed for efficient workflow.

---

## Interface Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│  Header: Logo, Title, Generate & Download buttons                       │
├──────────────┬────────────────────────────┬────────────────────────────┤
│              │                            │                            │
│  Left Column │     Center Column          │    Right Column            │
│              │                            │                            │
│  • Board     │  • Config Sections Grid    │    Generated Config        │
│    Selection │  • Include Files           │    (printer.cfg)           │
│              │  • Secondary MCUs          │                            │
│  • Printer   │                            │                            │
│    Setup     │                            │                            │
│              │                            │                            │
│  • Endstops  │                            │                            │
│    & Homing  │                            │                            │
│              │                            │                            │
└──────────────┴────────────────────────────┴────────────────────────────┘
```

---

## Left Column - Input Settings

### 📋 Board Selection Panel

| Element | Function |
|---------|----------|
| **Search** | Filter the board list by name |
| **Board Config** | Dropdown of all available base configs |
| **Upload custom .cfg** | Load your own config file as starting point |

When you select a board or upload a file:
- The config is parsed and sections are extracted
- Default values (bed size, kinematics) are detected
- Driver count is calculated for warnings

### ⚙️ Printer Setup Panel

#### Kinematics Selection

| Type | Description |
|------|-------------|
| **Cartesian (Bed Slinger)** | Y moves bed, X moves toolhead |
| **Cartesian (Flying Gantry)** | Bed stationary, X/Y move toolhead |
| **CoreXY** | Belt-driven X/Y, bed moves on Z only |
| **CoreXZ** | Y moves bed, X/Z belt-driven together |
| **Delta** | Three towers, uses print radius |
| **Deltesian** | Hybrid delta/cartesian |
| **Polar** | Rotating bed with radial arm |
| **Cable Winch** | Experimental cable-suspended toolhead |

#### Bed Dimensions

- **Cartesian/CoreXY**: Enter X, Y, and Z in mm
- **Delta**: Enter print radius and height

#### Z Motors

| Selection | Additional Options |
|-----------|-------------------|
| **Single** | No additional options |
| **Dual** | Z Tilt option available |
| **Triple** | Z Tilt option available |
| **Quad** | Z Tilt or Quad Gantry Level |

### 🎯 Endstops & Homing Panel

- **X/Y Endstop Position**: Where endstops are located (min=0 or max)
- **Z Endstop Type**:
  - Switch (Bottom/Top)
  - Probe (enables probe offset inputs)
- **Sensorless Homing**: Uses TMC stallguard instead of physical switches

---

## Center Column - Configuration

### 📦 Config Sections Grid

Sections are organized into categories:

| Category | Contents |
|----------|----------|
| **Core** | printer, board_pins, virtual_sdcard, display |
| **MCU** | mcu definitions |
| **Steppers** | stepper_x, stepper_y, stepper_z, etc. |
| **TMC Drivers** | tmc2209, tmc2130, tmc5160 sections |
| **Extruders** | extruder, extruder1, etc. |
| **Heaters** | heater_bed, heater_generic |
| **Fans** | fan, heater_fan, controller_fan |
| **Probing** | probe, bltouch, safe_z_home, bed_mesh |
| **Sensors** | temperature sensors, adxl345, resonance_tester |
| **Lighting** | neopixel, led, dotstar |
| **Pins** | output_pin definitions |
| **Macros** | gcode_macro definitions |
| **Menu** | display menu items |
| **Other** | anything that doesn't fit above |

#### Section States

- ✅ **Checked**: Will be enabled (uncommented) in output
- ⬜ **Unchecked**: Will be commented out in output
- *Italic text*: Was originally commented in the base config

#### Quick Actions

- Click category header to toggle all sections in that category
- Use **All** button to enable all sections
- Use **None** button to disable all sections

### 📎 Include Files Panel

Manage `[include filename.cfg]` directives:

**Quick Add Presets:**
- mainsail.cfg / fluidd.cfg - Web interface macros
- macros.cfg - Custom macros
- timelapse.cfg - Timelapse plugin
- KAMP_Settings.cfg - Adaptive meshing
- klipperscreen.cfg - Display settings
- adxl.cfg - Accelerometer config
- ebb36.cfg / ebb42.cfg - Toolhead board includes

**Custom Include:**
Type any filename and click Add

**Enable/Disable:**
- Check/uncheck to enable/disable individual includes
- Disabled includes are commented out in output

### 🔌 Secondary MCUs Panel

Add additional MCU definitions beyond the main board:

**Toolhead Boards:**
- BTT EBB36/EBB42 (v1.0, v1.1, v1.2)
- Mellow SHT36/42
- Duet3 1LC

**Expansion Boards:**
- Any board config can be added as expansion MCU
- Used for additional stepper drivers

**Host MCU:**
- Raspberry Pi for GPIO/accelerometer access

See [[Secondary MCUs]] for detailed configuration.

---

## Right Column - Output

### 📄 printer.cfg Output

The generated configuration appears here with:

- **Header comment** with attribution and warnings
- **Include files** block (if any)
- **Main config sections** (enabled/disabled based on selections)
- **Additional Z motors** (if configured)
- **Secondary MCU blocks** (if any added)
- **SAVE_CONFIG section** (preserved from uploaded configs)

### Editing

You can edit the output directly in the textarea before downloading. Changes are not saved if you regenerate.

### Download

Click **💾 Download** to save as `printer.cfg`.

---

## Header Bar

| Element | Function |
|---------|----------|
| **Fairline Logo** | Branding |
| **GitHub Link** | Opens repository in new tab |
| **⚡ Generate** | Creates config based on current settings |
| **💾 Download** | Saves generated config to file |

---

## Responsive Behavior

The interface adapts to different screen sizes:

- **Wide (>1400px)**: Full three-column layout
- **Medium (1100-1400px)**: Left + center columns, output below
- **Narrow (<800px)**: Single column, all panels stacked

---

## Keyboard Shortcuts

Currently no keyboard shortcuts are implemented, but you can:
- Use Tab to navigate between form elements
- Press Enter in the custom include input to add it
- Press Escape to close modal dialogs