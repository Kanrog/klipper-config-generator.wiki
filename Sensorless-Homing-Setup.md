Sensorless homing uses TMC driver stallguard to detect when the motor stalls against the frame, eliminating physical endstop switches.

---

## How It Works

```
Motor Running Freely:          Motor Stalled:
    ──────►                       ╳
    Low back-EMF                  High back-EMF
    StallGuard LOW                StallGuard HIGH
                                  = Endstop triggered!
```

The TMC driver monitors the motor's electrical signature. When the motor stalls (hits something), the signature changes and triggers a "virtual endstop."

---

## Supported Drivers

| Driver | StallGuard Version | Notes |
|--------|-------------------|-------|
| TMC2209 | StallGuard4 | Most common, recommended |
| TMC2130 | StallGuard2 | SPI required |
| TMC5160 | StallGuard2 | SPI required |
| TMC2208 | ❌ None | Does not support sensorless |
| TMC2225 | ❌ None | Does not support sensorless |

---

## When to Use Sensorless Homing

### ✅ Good Candidates

- **CoreXY printers**: Difficult endstop wiring
- **Enclosed printers**: Want to remove external switches
- **TMC2209 setups**: Easy UART configuration
- **Clean builds**: Aesthetic preference

### ❌ Not Recommended

- **Bed slingers**: Heavy bed can cause false triggers
- **Loose belts**: May trigger before frame contact
- **High-speed printing**: Reliability concerns
- **Beginners**: Physical switches are more predictable

---

## Configuration in the Tool

### Enabling Sensorless Homing

1. Check **"Sensorless Homing (X/Y)"** in the Endstops & Homing panel
2. The tool will:
   - Change `endstop_pin` to virtual endstop
   - Set `homing_retract_dist: 0`
   - Uncomment `diag_pin` in TMC sections
   - Uncomment `driver_SGTHRS` in TMC sections

### Generated Configuration

**Stepper Section:**
```ini
[stepper_x]
# Physical endstop commented out:
#endstop_pin: ^PG6  # Physical endstop (disabled for sensorless)
# Virtual endstop enabled:
endstop_pin: tmc2209_stepper_x:virtual_endstop
homing_retract_dist: 0  # Required for sensorless
position_endstop: 0
position_max: 235
homing_speed: 40
```

**TMC Section:**
```ini
[tmc2209 stepper_x]
uart_pin: PC4
run_current: 0.800
stealthchop_threshold: 999999
diag_pin: ^PG6          # Connected to DIAG pin
driver_SGTHRS: 70       # Sensitivity threshold
```

---

## Hardware Setup

### DIAG Pin Connection

The DIAG pin from the TMC driver must be connected for sensorless homing to work.

**Option 1: Jumper on board (common)**
```
┌─────────────────┐
│ TMC2209 Socket  │
│  ┌───┐          │
│  │ J │ DIAG     │  ← Install jumper
│  │ U │ Jumper   │
│  │ M │          │
│  └───┘          │
└─────────────────┘
```

Many boards (SKR, Octopus) have a jumper position to connect DIAG.

**Option 2: Direct wiring**
```
TMC2209 DIAG ────────► MCU GPIO Pin
```

### Verify Connection

Check your board's documentation for:
- DIAG jumper location
- Which GPIO the DIAG connects to
- Whether it's active high or low (usually high, use `^` for pullup)

---

## Sensitivity Tuning

The `driver_SGTHRS` value (0-255) controls when stallguard triggers:

| Value | Sensitivity | Behavior |
|-------|-------------|----------|
| 0 | Minimum | Very hard stall needed |
| 70 | Medium | Good starting point |
| 150 | High | Triggers more easily |
| 255 | Maximum | May false trigger |

### Tuning Process

**1. Start with a safe value:**
```ini
driver_SGTHRS: 70
```

**2. Home at reduced speed:**
```gcode
G28 X
```

**3. Observe the result:**

| Result | Action |
|--------|--------|
| Doesn't trigger, hits frame hard | Increase SGTHRS |
| Triggers before reaching frame | Decrease SGTHRS |
| Triggers at frame contact | You're done! |

**4. Test at different speeds:**

Stallguard behaves differently at various speeds:
```ini
# Test at normal homing speed
homing_speed: 40

# Also test at higher speeds if you plan to use them
second_homing_speed: 20
```

**5. Fine-tune for reliability:**

Once working, do 10-20 consecutive homes to verify consistency.

### Per-Axis Tuning

Each axis may need different values:

```ini
[tmc2209 stepper_x]
driver_SGTHRS: 65  # X might need lower

[tmc2209 stepper_y]
driver_SGTHRS: 75  # Y might need higher
```

---

## Advanced Configuration

### Homing Speed

Sensorless homing is more reliable at specific speeds:

```ini
[stepper_x]
homing_speed: 40        # Initial approach speed
second_homing_speed: 20 # After retract (if using retract)
homing_retract_dist: 0  # Usually 0 for sensorless
```

**Note:** Some setups work better with a small retract:
```ini
homing_retract_dist: 5
homing_retract_speed: 20
```

### Homing Current

Reducing motor current during homing can improve sensitivity:

```ini
[gcode_macro _HOME_X]
gcode:
    # Set lower current for homing
    SET_TMC_CURRENT STEPPER=stepper_x CURRENT=0.5
    G28 X
    # Restore normal current
    SET_TMC_CURRENT STEPPER=stepper_x CURRENT=0.8
```

### CoolStep Interaction

If using CoolStep (dynamic current), disable it during homing:

```ini
[tmc2209 stepper_x]
driver_SGTHRS: 70
driver_TPWMTHRS: 0  # Disable CoolStep during homing
```

---

## Homing Macros

For complex setups, create a homing override:

```ini
[homing_override]
axes: xyz
gcode:
    # Lift Z first (if not already homed)
    {% if "z" not in printer.toolhead.homed_axes %}
        G91
        G0 Z10 F600
        G90
    {% endif %}
    
    # Home X with reduced current
    SET_TMC_CURRENT STEPPER=stepper_x CURRENT=0.5
    G28 X
    SET_TMC_CURRENT STEPPER=stepper_x CURRENT=0.8
    
    # Home Y with reduced current
    SET_TMC_CURRENT STEPPER=stepper_y CURRENT=0.5
    G28 Y
    SET_TMC_CURRENT STEPPER=stepper_y CURRENT=0.8
    
    # Move to center for Z homing
    G0 X{printer.toolhead.axis_maximum.x / 2} Y{printer.toolhead.axis_maximum.y / 2} F6000
    
    # Home Z
    G28 Z
```

---

## Troubleshooting

### Motor Stalls But Doesn't Trigger

**Possible causes:**
- DIAG jumper not installed
- DIAG pin not connected
- SGTHRS value too low
- Wrong pin configuration

**Debug:**
```gcode
# Check TMC status
DUMP_TMC STEPPER=stepper_x
# Look for "drv_status: StallGuard" field
```

### Triggers Before Reaching Frame

**Possible causes:**
- SGTHRS value too high
- Homing speed too low
- Loose/worn belts
- Mechanical binding

**Solutions:**
- Decrease SGTHRS
- Increase homing speed
- Check belt tension
- Lubricate linear rails

### Inconsistent Homing Position

**Possible causes:**
- SGTHRS at threshold of triggering
- Variable motor loads
- Temperature affecting motor characteristics

**Solutions:**
- Fine-tune SGTHRS
- Use homing current macro
- Add homing retract

### "Timer too close" During Homing

**Cause:** Stallguard is very communication-intensive.

**Solutions:**
- Ensure UART is properly configured
- Check for other communication issues
- Verify TMC UART address (usually 0)

---

## Reverting to Physical Endstops

If sensorless homing isn't working for you:

1. Uncheck "Sensorless Homing (X/Y)" in the tool
2. Regenerate config
3. The tool will:
   - Comment out virtual endstop lines
   - Uncomment physical endstop pins (if present)
   - Restore homing_retract_dist

**Note:** If the base config only had sensorless homing, you'll see a warning and need to manually add physical endstop pin definitions.

```ini
[stepper_x]
endstop_pin: ^PG6  # Add your physical endstop pin
homing_retract_dist: 5
```