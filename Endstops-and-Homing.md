<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Endstops and Homing</h1>
<p>Configure how your printer finds its home position.</p>
<hr>
<h2>X/Y Endstop Position</h2>
<h3>Min (0) Position</h3>
<p>The endstop is at the minimum travel position (typically front-left).</p>
<pre><code>    Endstop Y ←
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
</code></pre>
<p>When homed:</p>
<ul>
<li><code>position_endstop: 0</code></li>
<li>Toolhead moves to position 0 on that axis</li>
</ul>
<h3>Max Position</h3>
<p>The endstop is at the maximum travel position.</p>
<pre><code>    ┌──────────────────┐
    │                  │
    │       BED        │
    │                  │
    │                  │
    └─────────────●────┘
                  ↑
           Endstop X (at X=max)
</code></pre>
<p>When homed:</p>
<ul>
<li><code>position_endstop: [bed_size]</code> (e.g., 235)</li>
<li>Toolhead moves to maximum position</li>
</ul>
<hr>
<h2>Z Endstop Type</h2>
<h3>Switch (Bottom)</h3>
<p>Physical switch at Z=0 (nozzle at bed level).</p>
<p><strong>Use cases:</strong></p>
<ul>
<li>Simple setups</li>
<li>When no probe is available</li>
<li>As a backup to probe</li>
</ul>
<p><strong>Configuration:</strong></p>
<pre><code class="language-ini">[stepper_z]
endstop_pin: ^PG10
position_endstop: 0
position_min: -5  # Allows small negative for adjustment
</code></pre>
<h3>Switch (Top)</h3>
<p>Physical switch at Z=max (top of travel).</p>
<p><strong>Use cases:</strong></p>
<ul>
<li>Delta printers (always home to top)</li>
<li>Some CoreXY designs</li>
<li>Bed-drop printers</li>
</ul>
<p><strong>Configuration:</strong></p>
<pre><code class="language-ini">[stepper_z]
endstop_pin: ^PG10
position_endstop: 300  # Your max Z
homing_positive_dir: true
</code></pre>
<h3>Probe (Z Virtual Endstop)</h3>
<p>Use a bed probe (BLTouch, inductive, capacitive) for Z homing.</p>
<p><strong>Use cases:</strong></p>
<ul>
<li>Most modern printers</li>
<li>When automatic bed leveling is desired</li>
<li>More accurate than physical switches</li>
</ul>
<p><strong>Configuration:</strong></p>
<pre><code class="language-ini">[stepper_z]
endstop_pin: probe:z_virtual_endstop
# position_endstop removed - set by probe

[safe_z_home]
home_xy_position: 117.5, 117.5  # Center of bed
speed: 50
z_hop: 10
</code></pre>
<p>When this option is selected, the <strong>Probe Offset</strong> fields appear.</p>
<hr>
<h2>Probe Offsets</h2>
<p>When using a probe for Z homing, you need to specify where the probe is relative to the nozzle.</p>
<pre><code>       Probe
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
</code></pre>
<h3>X Offset</h3>
<p>Distance from nozzle to probe on the X axis:</p>
<ul>
<li><strong>Negative</strong>: Probe is to the LEFT of the nozzle</li>
<li><strong>Positive</strong>: Probe is to the RIGHT of the nozzle</li>
</ul>
<h3>Y Offset</h3>
<p>Distance from nozzle to probe on the Y axis:</p>
<ul>
<li><strong>Negative</strong>: Probe is BEHIND the nozzle (toward Y=0)</li>
<li><strong>Positive</strong>: Probe is IN FRONT of the nozzle</li>
</ul>
<h3>Examples</h3>

Probe Location | X Offset | Y Offset
-- | -- | --
Left and behind nozzle | -40 | -10
Right of nozzle | +25 | 0
Front-left of nozzle | -30 | +15


<p>These values are used in:</p>
<pre><code class="language-ini">[probe]
x_offset: -40
y_offset: -10
#z_offset: 2.0  # Calibrated via PROBE_CALIBRATE
</code></pre>
<hr>
<h2>Sensorless Homing (X/Y)</h2>
<p>Uses the TMC driver's StallGuard feature to detect when the motor stalls against the frame, eliminating the need for physical endstop switches.</p>
<h3>When to Use</h3>
<p>✅ <strong>Good candidates:</strong></p>
<ul>
<li>CoreXY printers (where endstop wiring is difficult)</li>
<li>Setups where you want to remove switches</li>
<li>TMC2209 or TMC2130/5160 drivers</li>
</ul>
<p>❌ <strong>Not recommended:</strong></p>
<ul>
<li>Bed slingers (bed mass can cause false triggers)</li>
<li>Printers with belts that skip easily</li>
<li>Low-current setups</li>
</ul>
<h3>How It Works</h3>
<ol>
<li>Motor moves toward end of travel</li>
<li>When it hits the frame, motor stalls</li>
<li>TMC driver detects stall via back-EMF</li>
<li>Klipper registers this as endstop trigger</li>
</ol>
<h3>Configuration Changes</h3>
<p>When enabled, the tool modifies:</p>
<p><strong>Stepper section:</strong></p>
<pre><code class="language-ini">[stepper_x]
endstop_pin: tmc2209_stepper_x:virtual_endstop
homing_retract_dist: 0  # Can't retract with virtual endstop
</code></pre>
<p><strong>TMC section:</strong></p>
<pre><code class="language-ini">[tmc2209 stepper_x]
diag_pin: ^PG6  # DIAG pin connection
driver_SGTHRS: 70  # Sensitivity (tune this!)
</code></pre>
<h3>Tuning StallGuard</h3>
<p>The <code>driver_SGTHRS</code> value (0-255) sets sensitivity:</p>
<ul>
<li><strong>Lower values</strong>: Less sensitive (triggers later)</li>
<li><strong>Higher values</strong>: More sensitive (triggers earlier)</li>
</ul>
<p><strong>Tuning process:</strong></p>
<ol>
<li>Start with a middle value (~70)</li>
<li>Home the axis slowly</li>
<li>If it doesn't trigger, increase SGTHRS</li>
<li>If it triggers too early, decrease SGTHRS</li>
<li>Test at different speeds</li>
</ol>
<h3>Warning When Disabling</h3>
<p>If you uncheck "Sensorless Homing" but the base config uses it:</p>
<pre><code>⚠️ Missing Physical Endstops
This config appears to use sensorless homing (no physical endstop 
pins defined for X and Y axis).

If you disable sensorless homing, you'll need to manually add 
`endstop_pin` definitions to the stepper sections.
</code></pre>
<p>You'll need to:</p>
<ol>
<li>Add physical endstop switches</li>
<li>Wire them to your board</li>
<li>Add <code>endstop_pin: ^PG6</code> (or similar) to stepper configs</li>
</ol>
<hr>
<h2>Safe Z Home</h2>
<p>When using a probe, <code>[safe_z_home]</code> ensures Z homing happens at a safe location:</p>
<pre><code class="language-ini">[safe_z_home]
home_xy_position: 117.5, 117.5  # Usually bed center
speed: 50.0
z_hop: 10  # Lift Z before moving
z_hop_speed: 10.0
</code></pre>
<p>The tool selects/enables this section automatically when probe is chosen for Z endstop.</p>
<hr>
<h2>Homing Override</h2>
<p>For advanced homing sequences (like Voron Tap or Klicky probe), you may need <code>[homing_override]</code>:</p>
<pre><code class="language-ini">[homing_override]
axes: xyz
gcode:
    G28 X
    G28 Y
    G0 X150 Y150 F6000
    G28 Z
</code></pre>
<p>This is not automatically generated but can be enabled in the Config Sections panel if present in your base config.</p></body></html><!--EndFragment-->
</body>
</html>