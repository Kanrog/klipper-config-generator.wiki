<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Config Sections</h1>
<p>The Config Sections panel lets you enable or disable individual parts of your Klipper configuration.</p>
<hr>
<h2>Understanding Sections</h2>
<p>A Klipper config is made up of sections, each starting with a <code>[section_name]</code>:</p>
<pre><code class="language-ini">[printer]
kinematics: corexy
max_velocity: 300

[stepper_x]
step_pin: PF13
dir_pin: PF12
# ... more settings

#[bltouch]
#sensor_pin: ^PB7
#control_pin: PB6
</code></pre>
<ul>
<li><strong>Active sections</strong>: Will be executed by Klipper</li>
<li><strong>Commented sections</strong> (starting with <code>#</code>): Ignored by Klipper</li>
</ul>
<p>The tool parses both active and commented sections, giving you control over what to enable.</p>
<hr>
<h2>Section Categories</h2>
<p>Sections are automatically organized into these categories:</p>
<h3>Core</h3>
<p>Essential printer configuration:</p>

Section | Purpose
-- | --
[printer] | Kinematics and motion limits
[board_pins] | Pin aliases for the board
[virtual_sdcard] | Enable printing from SD/USB
[display] | LCD display configuration


<hr>
<h2>Bulk Operations</h2>
<h3>Toggle All in Category</h3>
<p>Click the category header (e.g., "Fans (3)") to toggle all sections in that category.</p>
<h3>Global All/None</h3>
<p>Use the buttons in the panel header:</p>
<ul>
<li><strong>All</strong>: Enable all sections</li>
<li><strong>None</strong>: Disable all sections</li>
</ul>
<hr>
<h2>Section Interactions</h2>
<p>Some sections depend on others:</p>
<h3>TMC Drivers</h3>
<p>TMC sections (<code>[tmc2209 stepper_x]</code>) should match enabled steppers:</p>
<ul>
<li>If you enable <code>[stepper_x]</code>, enable <code>[tmc2209 stepper_x]</code></li>
<li>If you disable a stepper, disable its TMC section</li>
</ul>
<h3>Probing</h3>
<p>Probe sections work together:</p>
<ul>
<li><code>[probe]</code> or <code>[bltouch]</code> - The probe hardware</li>
<li><code>[safe_z_home]</code> - Where to home Z (uses probe)</li>
<li><code>[bed_mesh]</code> - Creates mesh using probe</li>
<li><code>[z_tilt]</code> - Levels using probe</li>
</ul>
<h3>Fans</h3>
<p>Fan sections may reference other sections:</p>
<pre><code class="language-ini">[heater_fan hotend_fan]
heater: extruder  # References [extruder] section
heater_temp: 50.0
</code></pre>
<hr>
<h2>Generated vs. Original Sections</h2>
<p>The tool preserves section content from the original config. When enabled:</p>
<pre><code class="language-ini"># Original:
#[bltouch]
#sensor_pin: ^PB7
#control_pin: PB6
#x_offset: -40

# Generated (enabled):
[bltouch]
sensor_pin: ^PB7
control_pin: PB6
x_offset: -40  # Updated by probe offset setting
</code></pre>
<p>When disabled:</p>
<pre><code class="language-ini"># Generated (disabled):
#[bltouch]
#sensor_pin: ^PB7
#control_pin: PB6
#x_offset: -40
</code></pre>
<hr>
<h2>Secondary MCU Integration</h2>
<p>When you add a [[Secondary MCUs|Secondary MCU]] that handles certain functions, related sections in the main config are automatically:</p>
<ol>
<li>Commented out</li>
<li>Marked with a note: <code># MOVED TO SECONDARY MCU: EBBCan</code></li>
</ol>
<p>Example:</p>
<pre><code class="language-ini"># [extruder]  # MOVED TO SECONDARY MCU: EBBCan
# step_pin: PE2
# ...

# The actual extruder config is in the Secondary MCU section
</code></pre>
<hr>
<h2>Tips</h2>
<h3>Minimal Config</h3>
<p>For troubleshooting, start with just:</p>
<ul>
<li><code>[mcu]</code></li>
<li><code>[printer]</code></li>
<li><code>[stepper_x]</code>, <code>[stepper_y]</code>, <code>[stepper_z]</code></li>
<li>TMC sections for enabled steppers</li>
<li><code>[extruder]</code></li>
<li><code>[heater_bed]</code></li>
</ul>
<h3>Incremental Enabling</h3>
<ol>
<li>Start minimal</li>
<li>Verify printer works</li>
<li>Enable more features one at a time</li>
<li>Test after each addition</li>
</ol>
<h3>Commented Sections as Templates</h3>
<p>Originally-commented sections (shown in italics) are often templates or optional features. Enable them when you need that functionality.</p></body></html><!--EndFragment-->
</body>
</html>