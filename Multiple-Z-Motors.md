Configure dual, triple, or quad Z motor setups for automatic bed/gantry leveling.

---

## Why Multiple Z Motors?

### Single Z Motor Limitations

```
Single Z:
   ┌────────────────────┐
   │                    │
   ├────────────────────┤
   │        Z           │  One motor
   │        │           │  + possibly belted
   │        ●           │  to both leadscrews
   │        │           │
   └────────────────────┘
```

With a single motor, the two sides of the bed/gantry are mechanically linked. If one side gets out of alignment, manual tramming is required.

### Independent Z Motors

```
Dual Z:
   ┌────────────────────┐
   │                    │
   ├────────────────────┤
   │   Z         Z1     │
   │   │         │      │  Two independent
   │   ●         ●      │  motors
   │   │         │      │
   └────────────────────┘
```

Each motor can be controlled independently, allowing automatic leveling.

---

## Motor Count Selection

| Motors | Use Case | Leveling Option |
|--------|----------|-----------------|
| **Single** | Basic printers, belt-synced Z | Manual tramming |
| **Dual** | Most cartesian printers | Z Tilt |
| **Triple** | Large beds, some CoreXY | Z Tilt |
| **Quad** | Voron 2.4, Trident style | Z Tilt or QGL |

---

## Dual Z Configuration

### Physical Layout

```
     Front
┌─────────────────────┐
│                     │
│                     │
│   Z           Z1    │
│   ●           ●     │
│   │           │     │
└───┴───────────┴─────┘
    Left      Right
```

### Generated Sections

**Additional stepper:**
```ini
[stepper_z1]
step_pin: CHANGE_ME
dir_pin: CHANGE_ME
enable_pin: !CHANGE_ME
microsteps: 16
rotation_distance: 8  # Copied from stepper_z
```

**TMC driver:**
```ini
[tmc2209 stepper_z1]
uart_pin: CHANGE_ME
run_current: 0.580  # Copied from stepper_z
stealthchop_threshold: 999999
```

**Z Tilt (if enabled):**
```ini
[z_tilt]
z_positions:
    -50, 117    # Left motor (beyond bed)
    285, 117    # Right motor (beyond bed)
points:
    30, 117     # Left probe point
    205, 117    # Right probe point
speed: 150
horizontal_move_z: 5
retries: 5
retry_tolerance: 0.0075
```

### Z Positions Explained

`z_positions` are where the motors are located (can be outside the bed):

```
      z_positions:
         -50, 117   ← Motor 1 is at X=-50 (off bed left)
         285, 117   ← Motor 2 is at X=285 (off bed right)
         
         Y coordinate is center of bed (117.5 for 235mm)
```

`points` are where the probe samples the bed:

```
      points:
         30, 117    ← Probe near left motor
         205, 117   ← Probe near right motor
```

---

## Triple Z Configuration

### Physical Layout

```
          Front
     ┌─────────────────────┐
     │         Z           │
     │         ●           │
     │         │           │
     │                     │
     │  Z1           Z2    │
     │  ●             ●    │
     │  │             │    │
     └──┴─────────────┴────┘
       Back Left    Back Right
```

### Generated Sections

```ini
[stepper_z1]
# Second Z motor
step_pin: CHANGE_ME
# ...

[stepper_z2]
# Third Z motor
step_pin: CHANGE_ME
# ...

[z_tilt]
z_positions:
    117, -50     # Front center
    -50, 285     # Back left
    285, 285     # Back right
points:
    117, 30      # Probe front center
    30, 205      # Probe back left
    205, 205     # Probe back right
speed: 150
horizontal_move_z: 5
retries: 5
retry_tolerance: 0.0075
```

---

## Quad Z Configuration

### Physical Layout (Voron 2.4 Style)

```
     ┌─────────────────────┐
     │  Z            Z1    │
     │  ●            ●     │
     │                     │
     │  Z2           Z3    │
     │  ●            ●     │
     └─────────────────────┘
     Front Left    Front Right
     
     (Gantry moves, bed is fixed)
```

### Leveling Options

**Z Tilt:** Adjusts Z heights to level

**Quad Gantry Level (QGL):** Full 4-corner gantry leveling, specifically designed for flying gantry printers.

### Generated QGL Section

```ini
[quad_gantry_level]
gantry_corners:
    -60, -10        # Front left (beyond bed)
    295, 295        # Back right (beyond bed)
points:
    30, 30          # Probe front left
    30, 205         # Probe back left  
    205, 205        # Probe back right
    205, 30         # Probe front right
speed: 150
horizontal_move_z: 5
retries: 5
retry_tolerance: 0.0075
max_adjust: 10      # Maximum adjustment allowed
```

---

## Driver Requirements

### Counting Drivers

| Configuration | Drivers Needed |
|--------------|----------------|
| X + Y + Z + E | 4 |
| X + Y + Z + Z1 + E | 5 |
| X + Y + Z + Z1 + Z2 + E | 6 |
| X + Y + Z + Z1 + Z2 + Z3 + E | 7 |

### Driver Warning

If you need more drivers than your board has:

```
⚠️ Insufficient Stepper Drivers
This configuration requires 6 drivers but the selected board 
only has 5 drivers.
Add a Secondary MCU below for additional motor outputs.
```

### Solution: Secondary MCU

Add an expansion board for additional Z motors:

1. In Secondary MCUs panel, select "Add Expansion Board"
2. Choose your expansion board
3. Enable Z1, Z2 steppers in the Functions panel
4. The tool automatically:
   - Generates stepper configs with expansion MCU prefix
   - Comments out duplicate sections in main config

---

## Configuring Z Tilt Points

### Calculating Z Positions

Motor positions should be the actual physical location (or projection):

```python
# For dual Z with motors at edges:
z_positions = [
    (motor_left_x, bed_y_center),
    (motor_right_x, bed_y_center)
]

# Example for 235x235 bed:
z_positions = [
    (-50, 117),   # Left motor
    (285, 117)    # Right motor
]
```

### Calculating Probe Points

Probe points should be:
- On the bed surface
- Near (but not at) each motor
- Reachable by the probe (considering offsets)

```python
# For 235x235 bed with probe offset (-40, -10):
# Leftmost reachable X: 0 + 40 = 40
# Rightmost reachable X: 235 - 40 = 195

points = [
    (40, 117),    # Left side
    (195, 117)    # Right side
]
```

### Tool Calculations

The tool auto-generates reasonable values based on bed size:

```
Bed Size: 235 x 235

Dual Z positions:
  Left:  -50, 117.5
  Right: 285, 117.5

Dual Z probe points:
  Left:  30, 117.5
  Right: 205, 117.5
```

---

## Tuning Z Tilt / QGL

### Running Z Tilt

```gcode
G28           ; Home all axes
Z_TILT_ADJUST ; Run leveling
```

### Running QGL

```gcode
G28                 ; Home all axes
QUAD_GANTRY_LEVEL   ; Run QGL
```

### Parameters to Tune

**retry_tolerance:**
```ini
retry_tolerance: 0.0075  # 7.5 microns
```
- Lower = more precise but more retries
- Higher = faster but less precise

**retries:**
```ini
retries: 5
```
- How many attempts before giving up

**speed:**
```ini
speed: 150
```
- Travel speed between probe points

**horizontal_move_z:**
```ini
horizontal_move_z: 5
```
- Z height during travel (must clear any obstacles)

### Checking Results

After leveling, check the adjustments:

```gcode
Z_TILT_ADJUST
; Output shows:
; Retries: 1/5 Probed points mean: 0.001250, 
; temporary: 0.000000, retry: 0.001250
; Making the following Z adjustments:
; stepper_z = -0.012500
; stepper_z1 = 0.012500
```

Adjustments should be small (< 0.05mm) after the first run.

---

## Troubleshooting

### "Probe triggered prior to movement"

- Probe is already triggered before starting
- Check probe wiring and `pin:` polarity

### "Probe samples exceed samples_tolerance"

- Probe readings are inconsistent
- Clean probe surface
- Check for mechanical issues
- Increase `samples_tolerance`

### Motors Move Wrong Direction

One or more Z motors moving the wrong way:
- Check `dir_pin` polarity (add or remove `!`)
- Verify motor wiring consistency

### "Z difference too large"

QGL's `max_adjust` was exceeded:
- Manually tram the gantry first
- Increase `max_adjust` if appropriate
- Check for mechanical binding

### Inconsistent Results

If Z tilt gives different results each time:
- Check probe reliability
- Look for loose mechanical components
- Verify all Z motors are functioning
- Check belt/leadscrew tension

---

## Best Practices

### Regular Maintenance

1. Run Z_TILT or QGL at the start of each print (in START_PRINT macro)
2. Re-verify after any mechanical changes
3. Check occasionally for consistent small adjustments

### In Your START_PRINT Macro

```ini
[gcode_macro START_PRINT]
gcode:
    G28                    ; Home all axes
    {% if printer.z_tilt.applied %}
        Z_TILT_ADJUST      ; Level the bed
    {% endif %}
    BED_MESH_CALIBRATE     ; (Optional) Create bed mesh
    ; ... rest of start routine
```

### For Voron with QGL

```ini
[gcode_macro START_PRINT]
gcode:
    G28                     ; Home all axes
    QUAD_GANTRY_LEVEL       ; Level the gantry
    G28 Z                   ; Re-home Z after QGL
    BED_MESH_CALIBRATE      ; Create bed mesh
    ; ... rest of start routine
```