The Printer Setup panel configures your printer's mechanical characteristics.

---

## Kinematics

Kinematics defines how your printer's motors translate to toolhead movement.

### Cartesian (Bed Slinger)

```
    ←─X─→
    ┌───┐ Toolhead
    │   │
════╪═══╪════  Bed (moves Y)
    ↑   ↑
    Y motion
```

**Characteristics:**
- Y axis moves the heated bed back and forth
- X axis moves the toolhead left and right
- Z axis moves bed or gantry up and down
- Most common for entry-level printers (Ender 3, Prusa MK3)

**Klipper config:** `kinematics: cartesian`

---

### Cartesian (Flying Gantry)

```
    ←─X─→
    ┌───┐ Toolhead (moves X and Y)
    │   │
    ↓   ↓
════════════  Bed (stationary or Z only)
```

**Characteristics:**
- Bed is stationary (or only moves on Z)
- Toolhead moves on both X and Y axes
- Gantry structure carries the toolhead
- Examples: Some industrial printers, custom builds

**Klipper config:** `kinematics: cartesian`

---

### CoreXY

```
       Motor A ═══╗    ╔═══ Motor B
                  ║    ║
         ←────────╬════╬────────→
                  ║    ║
              Toolhead (moves X/Y)
                  
════════════════════════════════
              Bed (Z only)
```

**Characteristics:**
- Two motors work together for X/Y movement
- Bed only moves on Z axis
- Higher speeds possible (less moving mass)
- Examples: Voron, RatRig, HevORT

**Klipper config:** `kinematics: corexy`

**Note:** CoreXY requires careful motor direction setup. If movement is wrong:
- Diagonal movement = one motor reversed
- Wrong axis = both motors need adjustment

---

### CoreXZ

```
    Motor A ═══╗    ╔═══ Motor B
               ║    ║
           ←───╬════╬───→  X/Z motion
               ║    ║
         ══════════════════
               Bed (Y motion)
```

**Characteristics:**
- X and Z axes are belt-driven together
- Y axis moves the bed
- Less common configuration

**Klipper config:** `kinematics: corexz`

---

### Delta

```
        Tower A
           │
           │    ┌──┐ Toolhead
           │   ╱    ╲
    Tower B├──╱      ╲──┤Tower C
           │  Effector   │
           │             │
     ══════════════════════════
            Circular Bed
```

**Characteristics:**
- Three vertical towers with carriages
- Arms connect carriages to central effector
- All three motors move for any XY motion
- Very fast acceleration possible
- Uses **print radius** instead of X/Y dimensions

**Klipper config:** `kinematics: delta`

**Special settings for Delta:**
- Print radius (not X/Y bed size)
- Build height
- Arm length (detected from config)

---

### Deltesian

Hybrid between delta and cartesian:
- Two towers control X and Z (delta-style)
- Linear Y axis (cartesian-style)

**Klipper config:** `kinematics: deltesian`

---

### Polar

```
         Arm
    ●────────→ Toolhead
    │
    ↺ Rotating Bed
```

**Characteristics:**
- Bed rotates (theta axis)
- Arm moves radially (R axis)
- Z moves vertically
- Very uncommon

**Klipper config:** `kinematics: polar`

---

### Cable Winch

Experimental setup with cable-suspended toolhead. Not recommended for general use.

**Klipper config:** `kinematics: winch`

---

## Bed Dimensions

### For Cartesian/CoreXY/CoreXZ

| Field | Description | Example |
|-------|-------------|---------|
| **X** | Maximum X travel in mm | 235 |
| **Y** | Maximum Y travel in mm | 235 |
| **Z** | Maximum Z travel in mm | 250 |

These values set `position_max` for each stepper.

### For Delta

| Field | Description | Example |
|-------|-------------|---------|
| **Radius** | Print radius from center in mm | 140 |
| **Height** | Maximum Z height in mm | 300 |

The arm length is preserved from the loaded config.

---

## Z Motors Configuration

### Single Z Motor

Standard configuration with one Z motor (possibly with belted connection to multiple leadscrews).

### Dual Z Motors

Two independent Z motors, one on each side of the bed/gantry.

**Options:**
- **Z Tilt**: Enables `[z_tilt]` section for automatic leveling
- **None**: No automatic leveling (manual tramming)

**Generated z_tilt for Dual Z:**
```ini
[z_tilt]
z_positions:
    -50, 117   # Left motor
    285, 117   # Right motor
points:
    30, 117
    205, 117
speed: 150
horizontal_move_z: 5
retries: 5
retry_tolerance: 0.0075
```

### Triple Z Motors

Three Z motors, typically in a triangular pattern.

**Generated z_tilt for Triple Z:**
```ini
[z_tilt]
z_positions:
    117, -50      # Front center
    -50, 285      # Back left
    285, 285      # Back right
points:
    30, 117
    205, 117
# ... etc
```

### Quad Z Motors

Four Z motors, one at each corner. Common in Voron 2.4.

**Options:**
- **Z Tilt**: Standard z_tilt (can correct for tilt)
- **Quad Gantry Level (QGL)**: Full 4-point gantry leveling

**Generated quad_gantry_level:**
```ini
[quad_gantry_level]
gantry_corners:
    -60, -10
    295, 295
points:
    30, 30
    30, 205
    205, 205
    205, 30
speed: 150
horizontal_move_z: 5
retries: 5
retry_tolerance: 0.0075
max_adjust: 10
```

---

## Driver Count Warning

When your configuration requires more stepper drivers than detected on the board:

```
⚠️ Insufficient Stepper Drivers
This configuration requires 6 drivers but the selected board only has 5 drivers.
Add a Secondary MCU below for additional motor outputs.
```

**Driver calculation:**
- X stepper: 1
- Y stepper: 1
- Z steppers: 1-4 (based on selection)
- Extruder: 1 (minimum)

**Solutions:**
1. Use a board with more drivers
2. Add a [[Secondary MCUs|secondary MCU]] for extra motors
3. Reduce Z motor count