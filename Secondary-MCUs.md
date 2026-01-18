The Secondary MCUs panel lets you add additional microcontrollers to your Klipper setup.

---

## Why Use Secondary MCUs?

### Additional Stepper Drivers

When your main board doesn't have enough drivers:
- Quad Z motors on a 5-driver board
- Dual extruders
- AWD (all-wheel drive) setups

### CAN Toolhead Boards

Modern toolhead boards connect via CAN bus:
- Cleaner wiring (single cable to toolhead)
- Reduced toolhead mass
- Easier maintenance

### Host MCU (Raspberry Pi)

Use your Pi's GPIO for:
- Accelerometer (ADXL345) via SPI
- Additional sensors
- Relay control
- Power management

---

## Adding Secondary MCUs

### From Presets

Select a preset from the dropdown:

**CAN Toolhead Boards:**
- BTT EBB36 v1.2
- BTT EBB42 v1.2
- BTT EBB36 v1.1
- Mellow SHT36/42
- Duet3 1LC

**Expansion Boards:**
- Opens a dialog to select any board from the list

**Host / Other:**
- Raspberry Pi (Host MCU)
- MMU/ERCF Board

### Upload Custom Config

Click **📁 Upload board config** to use any `.cfg` file as a secondary MCU.

---

## MCU Configuration

Each secondary MCU has these settings:

### MCU Name

The name used in Klipper config (no spaces allowed):
- `EBBCan` - for toolhead boards
- `z_mcu` - for expansion boards
- `host` - for Raspberry Pi

This name prefixes all pins: `EBBCan:PA0`, `z_mcu:PB3`

### Connection Type

| Type | Use Case |
|------|----------|
| **USB Serial** | Standard USB connection |
| **CAN Bus** | CAN toolhead boards, CAN expansion |
| **Linux MCU** | Raspberry Pi as MCU |

### Connection String

**For USB Serial:**
```
/dev/serial/by-id/usb-Klipper_stm32f446xx_12345-if00
```

Find your serial with:
```bash
ls /dev/serial/by-id/
```

**For CAN Bus:**
```
0e0d81e4210c
```

Find your UUID with:
```bash
~/klippy-env/bin/python ~/klipper/scripts/canbus_query.py can0
```

**For Linux MCU:**
```
/tmp/klipper_host_mcu
```
(Automatically set)

---

## MCU Functions

Expand the **🎛️ Functions** section to configure what hardware this MCU controls.

### Function Categories

#### ⚙️ Stepper Motors

| Function | Description |
|----------|-------------|
| X Stepper | Control X axis from this MCU |
| Y Stepper | Control Y axis from this MCU |
| Z Stepper | Control Z axis from this MCU |
| Z1/Z2/Z3 Stepper | Additional Z motors |
| Extruder | Main extruder motor |
| Extruder 2 | Second extruder motor |

#### 🔥 Heaters

| Function | Description |
|----------|-------------|
| Hotend Heater | Nozzle heater |
| Heated Bed | Bed heater (rare on secondary) |
| Chamber Heater | Enclosure heating |

#### 💨 Fans

| Function | Description |
|----------|-------------|
| Part Cooling Fan | Print cooling |
| Hotend Fan | Heatsink cooling |
| Controller Fan | Electronics cooling |
| Exhaust Fan | Enclosure exhaust |
| Nevermore/Filter Fan | Air filtration |

#### 🌡️ Temperature Sensors

| Function | Description |
|----------|-------------|
| Hotend Thermistor | Nozzle temperature |
| Bed Thermistor | Bed temperature |
| Chamber Sensor | Enclosure temperature |
| MCU Temperature | Board temperature monitoring |

#### 📍 Probing

| Function | Description |
|----------|-------------|
| Z Probe (Inductive/Capacitive) | Standard probe |
| BLTouch | Servo probe |
| Voron Tap | Nozzle-contact probe |
| Endstop Switches | Physical endstops |

#### 💡 LEDs

| Function | Description |
|----------|-------------|
| Toolhead LEDs (Stealthburner) | Neopixel LEDs on toolhead |
| Case/Chamber LEDs | Enclosure lighting |
| Status LED | Simple indicator LED |

#### 📊 Accelerometer

| Function | Description |
|----------|-------------|
| ADXL345 | Common accelerometer |
| LIS2DW | Alternative accelerometer |

#### 🧵 Filament Sensor

| Function | Description |
|----------|-------------|
| Switch Sensor | Simple presence detection |
| Motion Sensor (Encoder) | Detects filament movement |

#### 🔌 GPIO Pins

| Function | Description |
|----------|-------------|
| Relay Control | Switch high-power devices |
| Physical Buttons | User input buttons |
| Power Control | PSU on/off control |

---

## Generated Configuration

When you generate the config, secondary MCUs produce:

### MCU Definition

```ini
[mcu EBBCan]
canbus_uuid: 0e0d81e4210c
```

### Function Sections

Based on selected functions:

```ini
# ---- Steppers on EBBCan ----
[extruder]
step_pin: EBBCan:PD0
dir_pin: EBBCan:PD1
enable_pin: !EBBCan:PD2
# ...

[tmc2209 extruder]
uart_pin: EBBCan:PA15
run_current: 0.650
# ...

# ---- Heaters on EBBCan ----
[extruder]
heater_pin: EBBCan:PB13
sensor_pin: EBBCan:PA3
# ...

# ---- Fans on EBBCan ----
[fan]
pin: EBBCan:PA1

[heater_fan hotend_fan]
pin: EBBCan:PA0
heater: extruder
heater_temp: 50.0
```

### Pin Mapping

If you selected a board config (preset or uploaded), the tool attempts to map pins from that config to your selected functions.

For example, if EBB36 has:
```ini
# In EBB36 config:
[extruder]
step_pin: PD0
```

The tool generates:
```ini
# In output:
[extruder]
step_pin: EBBCan:PD0  # Prefixed with MCU name
```

---

## Main Config Integration

When a secondary MCU handles a function, the main config sections are:

1. **Commented out** with `#`
2. **Annotated** with the MCU name

```ini
# [extruder]  # MOVED TO SECONDARY MCU: EBBCan
# step_pin: PE2
# dir_pin: PE3
# ...
```

This prevents duplicate section errors while documenting what moved.

---

## Common Setups

### EBB36 Toolhead

**Functions to enable:**
- ⚙️ Extruder
- 🔥 Hotend Heater
- 💨 Part Cooling Fan, Hotend Fan
- 🌡️ Hotend Thermistor
- 📍 Z Probe (if on toolhead)
- 📊 ADXL345 (if equipped)

### Raspberry Pi Host MCU

**Functions to enable:**
- 📊 ADXL345 (via SPI)
- 🌡️ Chamber Sensor (via GPIO)
- 🔌 Power Control (GPIO relay)

**Setup required:**
```bash
cd ~/klipper/
sudo cp ./scripts/klipper-mcu.service /etc/systemd/system/
sudo systemctl enable klipper-mcu.service
make menuconfig  # Select Linux process
make
sudo service klipper-mcu start
```

### Expansion Board for Extra Z Motors

**Functions to enable:**
- ⚙️ Z1, Z2 Steppers (or more)
- 💨 Controller Fan (optional)

---

## Troubleshooting

### "MCU 'xxx' not found"

The MCU isn't connecting:
- Verify serial path or CAN UUID
- Check physical connections
- For CAN: verify `can0` interface is up

### Duplicate Section Error

A section exists in both main and secondary config:
- The tool should comment out main config sections
- Manually check for duplicates

### "Unknown pin chip name"

Pin prefix doesn't match MCU name:
- Verify MCU name matches pin prefix
- Check for typos

### CAN Bus Issues

```bash
# Check CAN interface
ip link show can0

# Bring up CAN interface
sudo ip link set can0 up type can bitrate 1000000

# Query for devices
~/klippy-env/bin/python ~/klipper/scripts/canbus_query.py can0
```