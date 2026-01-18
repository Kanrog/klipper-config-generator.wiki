# Adding Board Configs

Help expand the library of supported boards by contributing configuration files.

---

## What We Need

Configuration files for boards not yet in the `config-examples/` folder, especially:

- Popular boards (BTT, Fysetc, MKS, Creality)
- Newer board revisions
- Lesser-known but widely-used boards
- Toolhead boards
- Expansion boards

---

## Config File Requirements

### Naming Convention

```
generic-[manufacturer]-[model]-[version].cfg

Examples:
- generic-bigtreetech-skr-mini-e3-v3.0.cfg
- generic-bigtreetech-octopus-v1.1.cfg
- generic-fysetc-spider-v2.2.cfg
- sample-bigtreetech-ebb-canbus-v1.2.cfg  (for toolhead/sample configs)
```

### File Structure

A good config file should include:

**1. Header with board info:**
```ini
# This file contains common pin mappings for the BigTreeTech SKR Mini E3 v3.0.
# To use this config, the firmware should be compiled for the STM32G0B1
# with a "8KiB bootloader" and USB communication.

# See docs/Config_Reference.md for a description of parameters.
```

**2. MCU section:**
```ini
[mcu]
serial: /dev/serial/by-id/usb-Klipper_stm32g0b1xx_CHANGE_ME
```

**3. Printer section (generic values):**
```ini
[printer]
kinematics: cartesian
max_velocity: 300
max_accel: 3000
max_z_velocity: 5
max_z_accel: 100
```

**4. All stepper sections:**
```ini
[stepper_x]
step_pin: PB13
dir_pin: !PB12
enable_pin: !PB14
microsteps: 16
rotation_distance: 40
endstop_pin: ^PC0
position_endstop: 0
position_max: 235
homing_speed: 50

# Include TMC sections
[tmc2209 stepper_x]
uart_pin: PC11
tx_pin: PC10
uart_address: 0
run_current: 0.580
stealthchop_threshold: 999999
```

**5. Extruder (with reasonable defaults):**
```ini
[extruder]
step_pin: PB3
dir_pin: !PB4
enable_pin: !PD1
microsteps: 16
rotation_distance: 33.500  # Calibrate this!
nozzle_diameter: 0.400
filament_diameter: 1.750
heater_pin: PC8
sensor_type: EPCOS 100K B57560G104F
sensor_pin: PA0
control: pid
pid_Kp: 21.527
pid_Ki: 1.063
pid_Kd: 108.982
min_temp: 0
max_temp: 250
```

**6. Heated bed:**
```ini
[heater_bed]
heater_pin: PC9
sensor_type: ATC Semitec 104GT-2
sensor_pin: PC4
control: pid
pid_Kp: 54.027
pid_Ki: 0.770
pid_Kd: 948.182
min_temp: 0
max_temp: 130
```

**7. Common optional sections (commented):**
```ini
#[bltouch]
#sensor_pin: ^PC14
#control_pin: PA1
#x_offset: -40
#y_offset: -10
##z_offset: 0  # Set via PROBE_CALIBRATE

#[safe_z_home]
#home_xy_position: 117.5, 117.5
#speed: 50
#z_hop: 10
#z_hop_speed: 5

#[bed_mesh]
#speed: 120
#horizontal_move_z: 5
#mesh_min: 35, 6
#mesh_max: 240, 198
#probe_count: 5, 3
```

**8. Fans:**
```ini
[fan]
pin: PC6

[heater_fan hotend_fan]
pin: PC7
heater: extruder
heater_temp: 50.0
```

**9. Board-specific features:**
```ini
# Any special features this board has
[board_pins]
aliases:
    EXP1_1=PB5,  EXP1_3=PA9,   EXP1_5=PA10, ...
```

---

## Config Quality Checklist

Before submitting, verify:

### Pin Accuracy
- [ ] All pins match the official pinout diagram
- [ ] Enable pins have correct polarity (usually inverted with `!`)
- [ ] Direction pins are correct for typical wiring
- [ ] TMC UART/SPI pins are correct
- [ ] DIAG pins for sensorless homing are included

### Section Completeness
- [ ] All stepper drivers the board supports are included
- [ ] TMC sections match stepper sections
- [ ] All fan outputs are documented
- [ ] Temperature sensor inputs are included
- [ ] Optional features are commented but present

### Values
- [ ] Use reasonable defaults (not printer-specific)
- [ ] Include comments for values that need calibration
- [ ] PID values are placeholder (will be tuned)

### Comments
- [ ] Header explains the board
- [ ] Firmware compile instructions included
- [ ] Important notes about the board

---

## Sources for Pin Information

### Official Sources (Best)
- Board manufacturer's GitHub
- Official documentation/pinout diagrams
- Klipper's own config repository

### Secondary Sources
- Community-verified configs
- Discord/Reddit posts (verify independently)

### Do Not Use
- Unverified forum posts
- AI-generated pinouts
- Guesses

---

## Testing Your Config

Before submitting:

**1. Syntax check:**
```bash
# Use Klipper's config checker if you have Klipper installed
~/klipper/scripts/syntax_checker.py your_config.cfg
```

**2. Load in the tool:**
- Upload your config to the generator
- Check that all sections parse correctly
- Verify section categories are sensible

**3. Compare with official:**
- Cross-reference with Klipper's sample configs
- Check against manufacturer documentation

---

## Submitting Your Config

### Via Pull Request (Preferred)

1. Fork the repository
2. Add your config to `config-examples/`
3. Submit a PR with:
   - Board name and version
   - Source of pin information
   - Any testing done

### Via Issue

If you can't create a PR:

1. Open an issue
2. Attach your config file
3. Include:
   - Board name and version
   - Where you got the pin information
   - Whether you've tested it

---

## Example: Complete Board Config

Here's a complete example for reference:

```ini
# This file contains common pin mappings for the BigTreeTech SKR Mini E3 v3.0.
# To use this config, the firmware should be compiled for the STM32G0B1
# with a "8KiB bootloader" and USB communication.
# 
# The "make flash" command does not work on the SKR Mini E3 v3.0. Instead,
# after running "make", copy the generated "klipper.bin" file to a file named
# "firmware.bin" on an SD card and then restart the SKR Mini E3 with that SD
# card inserted.
#
# See docs/Config_Reference.md for a description of parameters.

[mcu]
serial: /dev/serial/by-id/usb-Klipper_stm32g0b1xx_CHANGE_ME

[printer]
kinematics: cartesian
max_velocity: 300
max_accel: 3000
max_z_velocity: 5
max_z_accel: 100

[stepper_x]
step_pin: PB13
dir_pin: !PB12
enable_pin: !PB14
microsteps: 16
rotation_distance: 40
endstop_pin: ^PC0
position_endstop: 0
position_max: 235
homing_speed: 50

[tmc2209 stepper_x]
uart_pin: PC11
tx_pin: PC10
uart_address: 0
run_current: 0.580
stealthchop_threshold: 999999

[stepper_y]
step_pin: PB10
dir_pin: !PB2
enable_pin: !PB11
microsteps: 16
rotation_distance: 40
endstop_pin: ^PC1
position_endstop: 0
position_max: 235
homing_speed: 50

[tmc2209 stepper_y]
uart_pin: PC11
tx_pin: PC10
uart_address: 2
run_current: 0.580
stealthchop_threshold: 999999

[stepper_z]
step_pin: PB0
dir_pin: PC5
enable_pin: !PB1
microsteps: 16
rotation_distance: 8
endstop_pin: ^PC2
position_endstop: 0.0
position_max: 250

[tmc2209 stepper_z]
uart_pin: PC11
tx_pin: PC10
uart_address: 1
run_current: 0.580
stealthchop_threshold: 999999

[extruder]
step_pin: PB3
dir_pin: !PB4
enable_pin: !PD1
microsteps: 16
rotation_distance: 33.500
nozzle_diameter: 0.400
filament_diameter: 1.750
heater_pin: PC8
sensor_type: EPCOS 100K B57560G104F
sensor_pin: PA0
control: pid
pid_Kp: 21.527
pid_Ki: 1.063
pid_Kd: 108.982
min_temp: 0
max_temp: 250

[tmc2209 extruder]
uart_pin: PC11
tx_pin: PC10
uart_address: 3
run_current: 0.650
stealthchop_threshold: 999999

[heater_bed]
heater_pin: PC9
sensor_type: ATC Semitec 104GT-2
sensor_pin: PC4
control: pid
pid_Kp: 54.027
pid_Ki: 0.770
pid_Kd: 948.182
min_temp: 0
max_temp: 130

[fan]
pin: PC6

[heater_fan hotend_fan]
pin: PC7
heater: extruder
heater_temp: 50.0

[controller_fan mcu_fan]
pin: PB15
heater: heater_bed

#[bltouch]
#sensor_pin: ^PC14
#control_pin: PA1
#x_offset: -40
#y_offset: -10
##z_offset: 0

#[safe_z_home]
#home_xy_position: 117.5, 117.5
#speed: 50
#z_hop: 10

#[bed_mesh]
#speed: 120
#horizontal_move_z: 5
#mesh_min: 35, 6
#mesh_max: 240, 198
#probe_count: 5, 5

[board_pins]
aliases:
    EXP1_1=PB5,  EXP1_3=PA9,   EXP1_5=PA10, EXP1_7=PB8, EXP1_9=<GND>,
    EXP1_2=PA15, EXP1_4=<RST>, EXP1_6=PB9,  EXP1_8=PD6, EXP1_10=<5V>

[neopixel led]
pin: PA8
chain_count: 3
color_order: GRB
initial_RED: 0.3
initial_GREEN: 0.3
initial_BLUE: 0.3
```

---

## Thank You!

Your contribution helps other Klipper users get started faster. Every config added saves someone hours of research and troubleshooting.