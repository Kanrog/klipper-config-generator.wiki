<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Secondary MCUs</h1>
<p>The Secondary MCUs panel lets you add additional microcontrollers to your Klipper setup.</p>
<hr>
<h2>Why Use Secondary MCUs?</h2>
<h3>Additional Stepper Drivers</h3>
<p>When your main board doesn't have enough drivers:</p>
<ul>
<li>Quad Z motors on a 5-driver board</li>
<li>Dual extruders</li>
<li>AWD (all-wheel drive) setups</li>
</ul>
<h3>CAN Toolhead Boards</h3>
<p>Modern toolhead boards connect via CAN bus:</p>
<ul>
<li>Cleaner wiring (single cable to toolhead)</li>
<li>Reduced toolhead mass</li>
<li>Easier maintenance</li>
</ul>
<h3>Host MCU (Raspberry Pi)</h3>
<p>Use your Pi's GPIO for:</p>
<ul>
<li>Accelerometer (ADXL345) via SPI</li>
<li>Additional sensors</li>
<li>Relay control</li>
<li>Power management</li>
</ul>
<hr>
<h2>Adding Secondary MCUs</h2>
<h3>From Presets</h3>
<p>Select a preset from the dropdown:</p>
<p><strong>CAN Toolhead Boards:</strong></p>
<ul>
<li>BTT EBB36 v1.2</li>
<li>BTT EBB42 v1.2</li>
<li>BTT EBB36 v1.1</li>
<li>Mellow SHT36/42</li>
<li>Duet3 1LC</li>
</ul>
<p><strong>Expansion Boards:</strong></p>
<ul>
<li>Opens a dialog to select any board from the list</li>
</ul>
<p><strong>Host / Other:</strong></p>
<ul>
<li>Raspberry Pi (Host MCU)</li>
<li>MMU/ERCF Board</li>
</ul>
<h3>Upload Custom Config</h3>
<p>Click <strong>📁 Upload board config</strong> to use any <code>.cfg</code> file as a secondary MCU.</p>
<hr>
<h2>MCU Configuration</h2>
<p>Each secondary MCU has these settings:</p>
<h3>MCU Name</h3>
<p>The name used in Klipper config (no spaces allowed):</p>
<ul>
<li><code>EBBCan</code> - for toolhead boards</li>
<li><code>z_mcu</code> - for expansion boards</li>
<li><code>host</code> - for Raspberry Pi</li>
</ul>
<p>This name prefixes all pins: <code>EBBCan:PA0</code>, <code>z_mcu:PB3</code></p>
<h3>Connection Type</h3>

Type | Use Case
-- | --
USB Serial | Standard USB connection
CAN Bus | CAN toolhead boards, CAN expansion
Linux MCU | Raspberry Pi as MCU


<hr>
<h2>Generated Configuration</h2>
<p>When you generate the config, secondary MCUs produce:</p>
<h3>MCU Definition</h3>
<pre><code class="language-ini">[mcu EBBCan]
canbus_uuid: 0e0d81e4210c
</code></pre>
<h3>Function Sections</h3>
<p>Based on selected functions:</p>
<pre><code class="language-ini"># ---- Steppers on EBBCan ----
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
</code></pre>
<h3>Pin Mapping</h3>
<p>If you selected a board config (preset or uploaded), the tool attempts to map pins from that config to your selected functions.</p>
<p>For example, if EBB36 has:</p>
<pre><code class="language-ini"># In EBB36 config:
[extruder]
step_pin: PD0
</code></pre>
<p>The tool generates:</p>
<pre><code class="language-ini"># In output:
[extruder]
step_pin: EBBCan:PD0  # Prefixed with MCU name
</code></pre>
<hr>
<h2>Main Config Integration</h2>
<p>When a secondary MCU handles a function, the main config sections are:</p>
<ol>
<li><strong>Commented out</strong> with <code>#</code></li>
<li><strong>Annotated</strong> with the MCU name</li>
</ol>
<pre><code class="language-ini"># [extruder]  # MOVED TO SECONDARY MCU: EBBCan
# step_pin: PE2
# dir_pin: PE3
# ...
</code></pre>
<p>This prevents duplicate section errors while documenting what moved.</p>
<hr>
<h2>Common Setups</h2>
<h3>EBB36 Toolhead</h3>
<p><strong>Functions to enable:</strong></p>
<ul>
<li>⚙️ Extruder</li>
<li>🔥 Hotend Heater</li>
<li>💨 Part Cooling Fan, Hotend Fan</li>
<li>🌡️ Hotend Thermistor</li>
<li>📍 Z Probe (if on toolhead)</li>
<li>📊 ADXL345 (if equipped)</li>
</ul>
<h3>Raspberry Pi Host MCU</h3>
<p><strong>Functions to enable:</strong></p>
<ul>
<li>📊 ADXL345 (via SPI)</li>
<li>🌡️ Chamber Sensor (via GPIO)</li>
<li>🔌 Power Control (GPIO relay)</li>
</ul>
<p><strong>Setup required:</strong></p>
<pre><code class="language-bash">cd ~/klipper/
sudo cp ./scripts/klipper-mcu.service /etc/systemd/system/
sudo systemctl enable klipper-mcu.service
make menuconfig  # Select Linux process
make
sudo service klipper-mcu start
</code></pre>
<h3>Expansion Board for Extra Z Motors</h3>
<p><strong>Functions to enable:</strong></p>
<ul>
<li>⚙️ Z1, Z2 Steppers (or more)</li>
<li>💨 Controller Fan (optional)</li>
</ul>
<hr>
<h2>Troubleshooting</h2>
<h3>"MCU 'xxx' not found"</h3>
<p>The MCU isn't connecting:</p>
<ul>
<li>Verify serial path or CAN UUID</li>
<li>Check physical connections</li>
<li>For CAN: verify <code>can0</code> interface is up</li>
</ul>
<h3>Duplicate Section Error</h3>
<p>A section exists in both main and secondary config:</p>
<ul>
<li>The tool should comment out main config sections</li>
<li>Manually check for duplicates</li>
</ul>
<h3>"Unknown pin chip name"</h3>
<p>Pin prefix doesn't match MCU name:</p>
<ul>
<li>Verify MCU name matches pin prefix</li>
<li>Check for typos</li>
</ul>
<h3>CAN Bus Issues</h3>
<pre><code class="language-bash"># Check CAN interface
ip link show can0

# Bring up CAN interface
sudo ip link set can0 up type can bitrate 1000000

# Query for devices
~/klippy-env/bin/python ~/klipper/scripts/canbus_query.py can0
</code></pre></body></html><!--EndFragment-->
</body>
</html>