<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Sensorless Homing Setup</h1>
<p>Sensorless homing uses TMC driver stallguard to detect when the motor stalls against the frame, eliminating physical endstop switches.</p>
<hr>
<h2>How It Works</h2>
<pre><code>Motor Running Freely:          Motor Stalled:
    ──────►                       ╳
    Low back-EMF                  High back-EMF
    StallGuard LOW                StallGuard HIGH
                                  = Endstop triggered!
</code></pre>
<p>The TMC driver monitors the motor's electrical signature. When the motor stalls (hits something), the signature changes and triggers a "virtual endstop."</p>
<hr>
<h2>Supported Drivers</h2>

Driver | StallGuard Version | Notes
-- | -- | --
TMC2209 | StallGuard4 | Most common, recommended
TMC2130 | StallGuard2 | SPI required
TMC5160 | StallGuard2 | SPI required
TMC2208 | ❌ None | Does not support sensorless
TMC2225 | ❌ None | Does not support sensorless


<p><strong>4. Test at different speeds:</strong></p>
<p>Stallguard behaves differently at various speeds:</p>
<pre><code class="language-ini"># Test at normal homing speed
homing_speed: 40

# Also test at higher speeds if you plan to use them
second_homing_speed: 20
</code></pre>
<p><strong>5. Fine-tune for reliability:</strong></p>
<p>Once working, do 10-20 consecutive homes to verify consistency.</p>
<h3>Per-Axis Tuning</h3>
<p>Each axis may need different values:</p>
<pre><code class="language-ini">[tmc2209 stepper_x]
driver_SGTHRS: 65  # X might need lower

[tmc2209 stepper_y]
driver_SGTHRS: 75  # Y might need higher
</code></pre>
<hr>
<h2>Advanced Configuration</h2>
<h3>Homing Speed</h3>
<p>Sensorless homing is more reliable at specific speeds:</p>
<pre><code class="language-ini">[stepper_x]
homing_speed: 40        # Initial approach speed
second_homing_speed: 20 # After retract (if using retract)
homing_retract_dist: 0  # Usually 0 for sensorless
</code></pre>
<p><strong>Note:</strong> Some setups work better with a small retract:</p>
<pre><code class="language-ini">homing_retract_dist: 5
homing_retract_speed: 20
</code></pre>
<h3>Homing Current</h3>
<p>Reducing motor current during homing can improve sensitivity:</p>
<pre><code class="language-ini">[gcode_macro _HOME_X]
gcode:
    # Set lower current for homing
    SET_TMC_CURRENT STEPPER=stepper_x CURRENT=0.5
    G28 X
    # Restore normal current
    SET_TMC_CURRENT STEPPER=stepper_x CURRENT=0.8
</code></pre>
<h3>CoolStep Interaction</h3>
<p>If using CoolStep (dynamic current), disable it during homing:</p>
<pre><code class="language-ini">[tmc2209 stepper_x]
driver_SGTHRS: 70
driver_TPWMTHRS: 0  # Disable CoolStep during homing
</code></pre>
<hr>
<h2>Homing Macros</h2>
<p>For complex setups, create a homing override:</p>
<pre><code class="language-ini">[homing_override]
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
</code></pre>
<hr>
<h2>Troubleshooting</h2>
<h3>Motor Stalls But Doesn't Trigger</h3>
<p><strong>Possible causes:</strong></p>
<ul>
<li>DIAG jumper not installed</li>
<li>DIAG pin not connected</li>
<li>SGTHRS value too low</li>
<li>Wrong pin configuration</li>
</ul>
<p><strong>Debug:</strong></p>
<pre><code class="language-gcode"># Check TMC status
DUMP_TMC STEPPER=stepper_x
# Look for "drv_status: StallGuard" field
</code></pre>
<h3>Triggers Before Reaching Frame</h3>
<p><strong>Possible causes:</strong></p>
<ul>
<li>SGTHRS value too high</li>
<li>Homing speed too low</li>
<li>Loose/worn belts</li>
<li>Mechanical binding</li>
</ul>
<p><strong>Solutions:</strong></p>
<ul>
<li>Decrease SGTHRS</li>
<li>Increase homing speed</li>
<li>Check belt tension</li>
<li>Lubricate linear rails</li>
</ul>
<h3>Inconsistent Homing Position</h3>
<p><strong>Possible causes:</strong></p>
<ul>
<li>SGTHRS at threshold of triggering</li>
<li>Variable motor loads</li>
<li>Temperature affecting motor characteristics</li>
</ul>
<p><strong>Solutions:</strong></p>
<ul>
<li>Fine-tune SGTHRS</li>
<li>Use homing current macro</li>
<li>Add homing retract</li>
</ul>
<h3>"Timer too close" During Homing</h3>
<p><strong>Cause:</strong> Stallguard is very communication-intensive.</p>
<p><strong>Solutions:</strong></p>
<ul>
<li>Ensure UART is properly configured</li>
<li>Check for other communication issues</li>
<li>Verify TMC UART address (usually 0)</li>
</ul>
<hr>
<h2>Reverting to Physical Endstops</h2>
<p>If sensorless homing isn't working for you:</p>
<ol>
<li>Uncheck "Sensorless Homing (X/Y)" in the tool</li>
<li>Regenerate config</li>
<li>The tool will:
<ul>
<li>Comment out virtual endstop lines</li>
<li>Uncomment physical endstop pins (if present)</li>
<li>Restore homing_retract_dist</li>
</ul>
</li>
</ol>
<p><strong>Note:</strong> If the base config only had sensorless homing, you'll see a warning and need to manually add physical endstop pin definitions.</p>
<pre><code class="language-ini">[stepper_x]
endstop_pin: ^PG6  # Add your physical endstop pin
homing_retract_dist: 5
</code></pre></body></html><!--EndFragment-->
</body>
</html>