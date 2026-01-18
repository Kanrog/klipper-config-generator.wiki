<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Multi-MCU Configurations</h1>
<p>This guide covers advanced setups using multiple microcontrollers with Klipper.</p>
<hr>
<h2>When to Use Multiple MCUs</h2>
<h3>Not Enough Stepper Drivers</h3>

Printer Type | Drivers Needed | Typical Board | Solution
-- | -- | -- | --
Basic Cartesian | 4 (X, Y, Z, E) | SKR Mini E3 (4) | Single MCU
Dual Z | 5 (X, Y, Z, Z1, E) | SKR Mini E3 (4) | Add expansion
Quad Z (Voron 2.4) | 7 (X, Y, Z×4, E) | Octopus (8) | Single MCU works
AWD CoreXY | 9 (X×2, Y×2, Z×4, E) | Any 8-driver | Add expansion


<hr>
<h2>Synchronization</h2>
<p>Klipper synchronizes multiple MCUs for coordinated movement:</p>
<pre><code>Host Clock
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
</code></pre>
<p><strong>Important:</strong> All MCUs share the same motion planning. A step on MCU A and a step on MCU B happen at precisely coordinated times.</p>
<hr>
<h2>Example Configurations</h2>
<h3>Voron 2.4 with EBB36</h3>
<pre><code class="language-ini">[mcu]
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
</code></pre>
<h3>Dual SKR Setup for Extra Z Motors</h3>
<pre><code class="language-ini">[mcu]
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
</code></pre>
<hr>
<h2>Troubleshooting</h2>
<h3>MCU Not Found</h3>
<pre><code>mcu 'EBBCan': Unable to connect
</code></pre>
<p><strong>Check:</strong></p>
<ul>
<li>CAN interface is up: <code>ip link show can0</code></li>
<li>UUID is correct: run <code>canbus_query.py</code> again</li>
<li>Wiring: CAN_H to CAN_H, CAN_L to CAN_L</li>
<li>Termination resistors present</li>
</ul>
<h3>Timer Too Close</h3>
<pre><code>Timer too close: next_wake=... now=...
</code></pre>
<p><strong>Causes:</strong></p>
<ul>
<li>Communication latency too high</li>
<li>USB bandwidth saturation</li>
</ul>
<p><strong>Solutions:</strong></p>
<ul>
<li>Use dedicated USB ports</li>
<li>Reduce step rates</li>
<li>Check for USB hub issues</li>
</ul>
<h3>ADC Out of Range</h3>
<pre><code>ADC out of range
</code></pre>
<p><strong>Cause:</strong> Thermistor reading invalid due to wrong pin or wiring.</p>
<p><strong>Solution:</strong> Verify sensor_pin uses correct MCU prefix.</p></body></html><!--EndFragment-->
</body>
</html>