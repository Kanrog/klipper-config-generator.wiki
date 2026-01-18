Configure how your printer finds its home position.

---

## X/Y Endstop Position

### Min (0) Position

The endstop is at the minimum travel position (typically front-left).

```
    Endstop Y ←
         │
         ↓
    ┌────●─────────────┐
    │                  │
    │       BED        │
    │                  │
    │                  │
    └──────────────────┘
    ↑
    Endstop X (at X=0, Y=0)
```

When homed:
- `position_endstop: 0`
- Toolhead moves to position 0 on that axis

### Max Position

The endstop is at the maximum travel position.

```
    ┌──────────────────┐
    │                  │
    │       BED        │
    │                  │
    │                  │
    └─────────────●────┘
                  ↑
           Endstop X (at X=max)
```

When homed:
- `position_endstop: [bed_size]` (e.g., 235)
- Toolhead moves to maximum position

---

## Z Endstop Type

### Switch (Bottom)

Physical switch at Z=0 (nozzle at bed level).

**Use cases:**
- Simple setups
- When no probe is available
- As a backup to probe

**Configuration:**
```ini
[stepper_z]
endstop_pin: ^PG10
position_endstop: 0
position_min: -5  # Allows small negative for adjustment
```

### Switch (Top)

Physical switch at Z=max (top of travel).

**Use cases:**
- Delta printers (always home to top)
- Some CoreXY designs
- Bed-drop printers

**Configuration:**
```ini
[stepper_z]
endstop_pin: ^PG10
position_endstop: 300  # Your max Z
homing_positive_dir: true
```

### Probe (Z Virtual Endstop)

Use a bed probe (BLTouch, inductive, capacitive) for Z homing.

**Use cases:**
- Most modern printers
- When automatic bed leveling is desired
- More accurate than physical switches

**Configuration:**
```ini
[stepper_z]
endstop_pin: probe:z_virtual_endstop
# position_endstop removed - set by probe

[safe_z_home]
home_xy_position: 117.5, 117.5  # Center of bed
speed: 50
z_hop: 10
```

When this option is selected, the **Probe Offset** fields appear.

---

## Probe Offsets

When using a probe for Z homing, you need to specify where the probe is relative to the nozzle.

```
       Probe
         │
         ▼
    ┌────●────┐
    │         │
    │    ●────┼─→ X offset (negative = probe left of nozzle)
    │    ↑    │
    │    │    │
    │ Y offset│
    │(negative│
    │= probe  │
    │ behind) │
    └─────────┘
      Toolhead
```

### X Offset

Distance from nozzle to probe on the X axis:
- **Negative**: Probe is to the LEFT of the nozzle
- **Positive**: Probe is to the RIGHT of the nozzle

### Y Offset

Distance from nozzle to probe on the Y axis:
- **Negative**: Probe is BEHIND the nozzle (toward Y=0)
- **Positive**: Probe is IN FRONT of the nozzle

### Examples

| Probe Location | X Offset | Y Offset |
|----------------|----------|----------|
| Left and behind nozzle | -40 | -10 |
| Right of nozzle | +25 | 0 |
| Front-left of nozzle | -30 | +15 |

These values are used in:
```ini
[probe]
x_offset: -40
y_offset: -10
#z_offset: 2.0  # Calibrated via PROBE_CALIBRATE
```

---

## Sensorless Homing (X/Y)

Uses the TMC driver's StallGuard feature to detect when the motor stalls against the frame, eliminating the need for physical endstop switches.

### When to Use

✅ **Good candidates:**
- CoreXY printers (where endstop wiring is difficult)
- Setups where you want to remove switches
- TMC2209 or TMC2130/5160 drivers

❌ **Not recommended:**
- Bed slingers (bed mass can cause false triggers)
- Printers with belts that skip easily
- Low-current setups

### How It Works

1. Motor moves toward end of travel
2. When it hits the frame, motor stalls
3. TMC driver detects stall via back-EMF
4. Klipper registers this as endstop trigger

### Configuration Changes

When enabled, the tool modifies:

**Stepper section:**
```ini
[stepper_x]
endstop_pin: tmc2209_stepper_x:virtual_endstop
homing_retract_dist: 0  # Can't retract with virtual endstop
```

**TMC section:**
```ini
[tmc2209 stepper_x]
diag_pin: ^PG6  # DIAG pin connection
driver_SGTHRS: 70  # Sensitivity (tune this!)
```

### Tuning StallGuard

The `driver_SGTHRS` value (0-255) sets sensitivity:
- **Lower values**: Less sensitive (triggers later)
- **Higher values**: More sensitive (triggers earlier)

**Tuning process:**
1. Start with a middle value (~70)
2. Home the axis slowly
3. If it doesn't trigger, increase SGTHRS
4. If it triggers too early, decrease SGTHRS
5. Test at different speeds

### Warning When Disabling

If you uncheck "Sensorless Homing" but the base config uses it:

```
⚠️ Missing Physical Endstops
This config appears to use sensorless homing (no physical endstop 
pins defined for X and Y axis).

If you disable sensorless homing, you'll need to manually add 
`endstop_pin` definitions to the stepper sections.
```

You'll need to:
1. Add physical endstop switches
2. Wire them to your board
3. Add `endstop_pin: ^PG6` (or similar) to stepper configs

---

## Safe Z Home

When using a probe, `[safe_z_home]` ensures Z homing happens at a safe location:

```ini
[safe_z_home]
home_xy_position: 117.5, 117.5  # Usually bed center
speed: 50.0
z_hop: 10  # Lift Z before moving
z_hop_speed: 10.0
```

The tool selects/enables this section automatically when probe is chosen for Z endstop.

---

## Homing Override

For advanced homing sequences (like Voron Tap or Klicky probe), you may need `[homing_override]`:

```ini
[homing_override]
axes: xyz
gcode:
    G28 X
    G28 Y
    G0 X150 Y150 F6000
    G28 Z
```

This is not automatically generated but can be enabled in the Config Sections panel if present in your base config.