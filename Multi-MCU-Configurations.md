This guide covers advanced setups using multiple microcontrollers with Klipper.

---

## When to Use Multiple MCUs

### Not Enough Stepper Drivers

| Printer Type | Drivers Needed | Typical Board | Solution |
|--------------|----------------|---------------|----------|
| Basic Cartesian | 4 (X, Y, Z, E) | SKR Mini E3 (4) | Single MCU |
| Dual Z | 5 (X, Y, Z, Z1, E) | SKR Mini E3 (4) | Add expansion |
| Quad Z (Voron 2.4) | 7 (X, Y, Z×4, E) | Octopus (8) | Single MCU works |
| AWD CoreXY | 9 (X×2, Y×2, Z×4, E) | Any 8-driver | Add expansion |

### CAN Toolhead Benefits

```
Traditional Wiring:          CAN Toolhead:
┌─────────┐                  ┌─────────┐
│         │ 15+ wires        │         │ 4 wires (CAN + power)
│  Board  ├────────────►     │  Board  ├────────────►
│         │                  │         │
└─────────┘                  └─────────┘
                                    ↓
                             ┌─────────┐
                             │ EBB36   │ All toolhead
                             │Toolhead │ components here
                             └─────────┘
```

**Benefits:**
- Fewer wires through cable chains
- Reduced toolhead mass
- Easier debugging
- Hot-swappable toolheads

### Specialized Hardware

| Hardware | Best MCU |
|----------|----------|
| Accelerometer (ADXL345) | Toolhead MCU or RPi |
| Chamber sensors | RPi GPIO |
| Relay control | RPi GPIO |
| Extra endstops | Expansion board |

---

## Architecture Patterns

### Pattern 1: Main Board + CAN Toolhead

```
┌──────────────────────────────────────────────────┐
│                    Printer                        │
│  ┌──────────┐              ┌──────────┐          │
│  │  Main    │    CAN bus   │ Toolhead │          │
│  │  Board   ├──────────────┤  Board   │          │
│  │(Octopus) │              │ (EBB36)  │          │
│  └──────────┘              └──────────┘          │
│       │                         │                │
│       ├─ X, Y steppers          ├─ Extruder      │
│       ├─ Z steppers (1-4)       ├─ Hotend heater │
│       ├─ Heated bed             ├─ Fans          │
│       └─ PSU control            ├─ Probe         │
│                                 └─ Accelerometer │
└──────────────────────────────────────────────────┘
```

### Pattern 2: Main Board + Expansion + Toolhead

```
┌────────────────────────────────────────────────────────────┐
│                         Printer                             │
│  ┌──────────┐  ┌──────────┐  CAN    ┌──────────┐          │
│  │  Main    │  │Expansion │   bus   │ Toolhead │          │
│  │  Board   │  │  Board   ├─────────┤  Board   │          │
│  │(SKR 1.4) │  │(SKR 1.4) │         │ (EBB36)  │          │
│  └────┬─────┘  └────┬─────┘         └────┬─────┘          │
│       │             │                    │                 │
│       ├─ X stepper  ├─ Z1, Z2 steppers   ├─ Extruder      │
│       ├─ Y stepper  └─ Controller fan    ├─ Hotend        │
│       ├─ Z stepper                       └─ Fans, probe   │
│       └─ Bed heater                                       │
└────────────────────────────────────────────────────────────┘
```

### Pattern 3: Main Board + RPi Host MCU

```
┌──────────────────────────────────────────────────┐
│                    Printer                        │
│  ┌──────────┐              ┌──────────┐          │
│  │  Main    │    USB       │Raspberry │          │
│  │  Board   ├──────────────┤   Pi     │          │
│  │          │              │          │          │
│  └──────────┘              └──────────┘          │
│       │                         │                │
│       ├─ All steppers           ├─ ADXL345 (SPI) │
│       ├─ Heaters                ├─ Chamber temp  │
│       └─ Standard fans          └─ GPIO control  │
└──────────────────────────────────────────────────┘
```

---

## Communication Methods

### USB Serial

Standard USB connection between host and MCU.

```ini
[mcu expansion]
serial: /dev/serial/by-id/usb-Klipper_stm32f446xx_123456-if00
```

**Finding your serial:**
```bash
ls /dev/serial/by-id/
```

**Pros:** Simple, reliable, well-supported
**Cons:** Limited cable length, one device per port

### CAN Bus

Controller Area Network - automotive-grade communication.

```ini
[mcu EBBCan]
canbus_uuid: 0e0d81e4210c
canbus_interface: can0
```

**Finding your UUID:**
```bash
~/klippy-env/bin/python ~/klipper/scripts/canbus_query.py can0
```

**Pros:** Long cable runs, multiple devices on one bus, noise resistant
**Cons:** Requires CAN adapter, more complex setup

### Linux MCU

Raspberry Pi runs Klipper MCU code directly.

```ini
[mcu host]
serial: /tmp/klipper_host_mcu
```

**Setup:**
```bash
cd ~/klipper/
make menuconfig
# Select: Micro-controller Architecture > Linux process
make
sudo service klipper stop
make flash
sudo service klipper start
```

**Pros:** Direct GPIO access, SPI for accelerometer
**Cons:** Not real-time, limited to RPi GPIO

---

## CAN Bus Setup

### Hardware Requirements

1. **CAN Adapter** (one of):
   - BTT U2C (USB to CAN)
   - Waveshare CAN HAT
   - MCP2515 board
   - Built-in CAN on some boards (Octopus)

2. **CAN Toolhead Board**:
   - BTT EBB36/EBB42
   - Mellow SHT36/42
   - Other CAN-enabled boards

### Wiring

```
CAN Adapter ──┬── CAN_H ──┬── Toolhead CAN_H
              │           │
              └── CAN_L ──┴── Toolhead CAN_L
              
              ┌── 120Ω ──┐
              │          │  (Termination resistors
Adapter ──────┼──────────┼────── Toolhead
              │          │   at each end)
              └── 120Ω ──┘
```

### Software Setup

**1. Configure CAN interface:**

```bash
# /etc/network/interfaces.d/can0
auto can0
iface can0 can static
    bitrate 1000000
    up ifconfig $IFACE txqueuelen 1024
```

Or with systemd:
```bash
# /etc/systemd/network/60-can.network
[Match]
Name=can0

[CAN]
BitRate=1M
```

**2. Flash CAN adapter (if needed):**

See your adapter's documentation.

**3. Flash toolhead board:**

Build Klipper for CAN:
```bash
cd ~/klipper
make menuconfig
# Select your board
# Enable CAN bus support
# Set CAN bus speed to 1000000
make
```

Flash via DFU or other method.

**4. Find the UUID:**
```bash
~/klippy-env/bin/python ~/klipper/scripts/canbus_query.py can0
# Output: Found canbus_uuid=0e0d81e4210c
```

---

## Pin Naming Conventions

### Main MCU (unnamed)

```ini
[mcu]
serial: /dev/serial/by-id/usb-Klipper_...

[stepper_x]
step_pin: PF13  # No prefix needed
```

### Secondary MCUs

```ini
[mcu EBBCan]
canbus_uuid: 0e0d81e4210c

[extruder]
step_pin: EBBCan:PD0  # Prefixed with MCU name
```

### Common Pin Patterns

| Board | Step | Dir | Enable | UART |
|-------|------|-----|--------|------|
| EBB36 | PD0 | PD1 | !PD2 | PA15 |
| Octopus Motor 0 | PF13 | PF12 | !PF14 | PC4 |
| SKR 1.4 X | P2.2 | P2.6 | !P2.1 | P1.10 |

---

## Synchronization

Klipper synchronizes multiple MCUs for coordinated movement:

```
Host Clock
    │
    ▼
┌─────────────────────────────────┐
│       Clock Sync Protocol       │
│   (timestamps all commands)     │
└───────┬───────────┬─────────────┘
        │           │
        ▼           ▼
┌───────────┐ ┌───────────┐
│  Main MCU │ │ Secondary │
│           │ │    MCU    │
└───────────┘ └───────────┘
```

**Important:** All MCUs share the same motion planning. A step on MCU A and a step on MCU B happen at precisely coordinated times.

---

## Example Configurations

### Voron 2.4 with EBB36

```ini
[mcu]
serial: /dev/serial/by-id/usb-Klipper_stm32f446xx_main

[mcu EBBCan]
canbus_uuid: 0e0d81e4210c

# X/Y on main board
[stepper_x]
step_pin: PF13
# ...

# Z motors on main board
[stepper_z]
step_pin: PF11
# ...

# Extruder on toolhead
[extruder]
step_pin: EBBCan:PD0
dir_pin: EBBCan:PD1
enable_pin: !EBBCan:PD2
heater_pin: EBBCan:PB13
sensor_pin: EBBCan:PA3
# ...

[tmc2209 extruder]
uart_pin: EBBCan:PA15
# ...

# Fans on toolhead
[fan]
pin: EBBCan:PA1

[heater_fan hotend_fan]
pin: EBBCan:PA0
# ...

# Probe on toolhead
[probe]
pin: EBBCan:PB9
# ...

# Accelerometer on toolhead
[adxl345]
cs_pin: EBBCan:PB12
spi_software_sclk_pin: EBBCan:PB10
spi_software_mosi_pin: EBBCan:PB11
spi_software_miso_pin: EBBCan:PB2
```

### Dual SKR Setup for Extra Z Motors

```ini
[mcu]
serial: /dev/serial/by-id/usb-Klipper_lpc1769_main

[mcu z_mcu]
serial: /dev/serial/by-id/usb-Klipper_lpc1769_expansion

# Main board: X, Y, Z, Extruder
[stepper_x]
step_pin: P2.2
# ...

# Expansion board: Z1, Z2
[stepper_z1]
step_pin: z_mcu:P2.2
dir_pin: z_mcu:P2.6
enable_pin: !z_mcu:P2.1
# ...

[stepper_z2]
step_pin: z_mcu:P0.19
dir_pin: z_mcu:P0.20
enable_pin: !z_mcu:P2.8
# ...
```

---

## Troubleshooting

### MCU Not Found

```
mcu 'EBBCan': Unable to connect
```

**Check:**
- CAN interface is up: `ip link show can0`
- UUID is correct: run `canbus_query.py` again
- Wiring: CAN_H to CAN_H, CAN_L to CAN_L
- Termination resistors present

### Timer Too Close

```
Timer too close: next_wake=... now=...
```

**Causes:**
- Communication latency too high
- USB bandwidth saturation

**Solutions:**
- Use dedicated USB ports
- Reduce step rates
- Check for USB hub issues

### ADC Out of Range

```
ADC out of range
```

**Cause:** Thermistor reading invalid due to wrong pin or wiring.

**Solution:** Verify sensor_pin uses correct MCU prefix.