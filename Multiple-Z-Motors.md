<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Multiple Z Motors</h1>
<p>Configure dual, triple, or quad Z motor setups for automatic bed/gantry leveling.</p>
<hr>
<h2>Why Multiple Z Motors?</h2>
<h3>Single Z Motor Limitations</h3>
<pre><code>Single Z:
   ┌────────────────────┐
   │                    │
   ├────────────────────┤
   │        Z           │  One motor
   │        │           │  + possibly belted
   │        ●           │  to both leadscrews
   │        │           │
   └────────────────────┘
</code></pre>
<p>With a single motor, the two sides of the bed/gantry are mechanically linked. If one side gets out of alignment, manual tramming is required.</p>
<h3>Independent Z Motors</h3>
<pre><code>Dual Z:
   ┌────────────────────┐
   │                    │
   ├────────────────────┤
   │   Z         Z1     │
   │   │         │      │  Two independent
   │   ●         ●      │  motors
   │   │         │      │
   └────────────────────┘
</code></pre>
<p>Each motor can be controlled independently, allowing automatic leveling.</p>
<hr>
<h2>Motor Count Selection</h2>

Motors | Use Case | Leveling Option
-- | -- | --
Single | Basic printers, belt-synced Z | Manual tramming
Dual | Most cartesian printers | Z Tilt
Triple | Large beds, some CoreXY | Z Tilt
Quad | Voron 2.4, Trident style | Z Tilt or QGL


<h3>Driver Warning</h3>
<p>If you need more drivers than your board has:</p>
<pre><code>⚠️ Insufficient Stepper Drivers
This configuration requires 6 drivers but the selected board 
only has 5 drivers.
Add a Secondary MCU below for additional motor outputs.
</code></pre>
<h3>Solution: Secondary MCU</h3>
<p>Add an expansion board for additional Z motors:</p>
<ol>
<li>In Secondary MCUs panel, select "Add Expansion Board"</li>
<li>Choose your expansion board</li>
<li>Enable Z1, Z2 steppers in the Functions panel</li>
<li>The tool automatically:
<ul>
<li>Generates stepper configs with expansion MCU prefix</li>
<li>Comments out duplicate sections in main config</li>
</ul>
</li>
</ol>
<hr>
<h2>Configuring Z Tilt Points</h2>
<h3>Calculating Z Positions</h3>
<p>Motor positions should be the actual physical location (or projection):</p>
<pre><code class="language-python"># For dual Z with motors at edges:
z_positions = [
    (motor_left_x, bed_y_center),
    (motor_right_x, bed_y_center)
]

# Example for 235x235 bed:
z_positions = [
    (-50, 117),   # Left motor
    (285, 117)    # Right motor
]
</code></pre>
<h3>Calculating Probe Points</h3>
<p>Probe points should be:</p>
<ul>
<li>On the bed surface</li>
<li>Near (but not at) each motor</li>
<li>Reachable by the probe (considering offsets)</li>
</ul>
<pre><code class="language-python"># For 235x235 bed with probe offset (-40, -10):
# Leftmost reachable X: 0 + 40 = 40
# Rightmost reachable X: 235 - 40 = 195

points = [
    (40, 117),    # Left side
    (195, 117)    # Right side
]
</code></pre>
<h3>Tool Calculations</h3>
<p>The tool auto-generates reasonable values based on bed size:</p>
<pre><code>Bed Size: 235 x 235

Dual Z positions:
  Left:  -50, 117.5
  Right: 285, 117.5

Dual Z probe points:
  Left:  30, 117.5
  Right: 205, 117.5
</code></pre>
<hr>
<h2>Tuning Z Tilt / QGL</h2>
<h3>Running Z Tilt</h3>
<pre><code class="language-gcode">G28           ; Home all axes
Z_TILT_ADJUST ; Run leveling
</code></pre>
<h3>Running QGL</h3>
<pre><code class="language-gcode">G28                 ; Home all axes
QUAD_GANTRY_LEVEL   ; Run QGL
</code></pre>
<h3>Parameters to Tune</h3>
<p><strong>retry_tolerance:</strong></p>
<pre><code class="language-ini">retry_tolerance: 0.0075  # 7.5 microns
</code></pre>
<ul>
<li>Lower = more precise but more retries</li>
<li>Higher = faster but less precise</li>
</ul>
<p><strong>retries:</strong></p>
<pre><code class="language-ini">retries: 5
</code></pre>
<ul>
<li>How many attempts before giving up</li>
</ul>
<p><strong>speed:</strong></p>
<pre><code class="language-ini">speed: 150
</code></pre>
<ul>
<li>Travel speed between probe points</li>
</ul>
<p><strong>horizontal_move_z:</strong></p>
<pre><code class="language-ini">horizontal_move_z: 5
</code></pre>
<ul>
<li>Z height during travel (must clear any obstacles)</li>
</ul>
<h3>Checking Results</h3>
<p>After leveling, check the adjustments:</p>
<pre><code class="language-gcode">Z_TILT_ADJUST
; Output shows:
; Retries: 1/5 Probed points mean: 0.001250, 
; temporary: 0.000000, retry: 0.001250
; Making the following Z adjustments:
; stepper_z = -0.012500
; stepper_z1 = 0.012500
</code></pre>
<p>Adjustments should be small (&lt; 0.05mm) after the first run.</p>
<hr>
<h2>Troubleshooting</h2>
<h3>"Probe triggered prior to movement"</h3>
<ul>
<li>Probe is already triggered before starting</li>
<li>Check probe wiring and <code>pin:</code> polarity</li>
</ul>
<h3>"Probe samples exceed samples_tolerance"</h3>
<ul>
<li>Probe readings are inconsistent</li>
<li>Clean probe surface</li>
<li>Check for mechanical issues</li>
<li>Increase <code>samples_tolerance</code></li>
</ul>
<h3>Motors Move Wrong Direction</h3>
<p>One or more Z motors moving the wrong way:</p>
<ul>
<li>Check <code>dir_pin</code> polarity (add or remove <code>!</code>)</li>
<li>Verify motor wiring consistency</li>
</ul>
<h3>"Z difference too large"</h3>
<p>QGL's <code>max_adjust</code> was exceeded:</p>
<ul>
<li>Manually tram the gantry first</li>
<li>Increase <code>max_adjust</code> if appropriate</li>
<li>Check for mechanical binding</li>
</ul>
<h3>Inconsistent Results</h3>
<p>If Z tilt gives different results each time:</p>
<ul>
<li>Check probe reliability</li>
<li>Look for loose mechanical components</li>
<li>Verify all Z motors are functioning</li>
<li>Check belt/leadscrew tension</li>
</ul>
<hr>
<h2>Best Practices</h2>
<h3>Regular Maintenance</h3>
<ol>
<li>Run Z_TILT or QGL at the start of each print (in START_PRINT macro)</li>
<li>Re-verify after any mechanical changes</li>
<li>Check occasionally for consistent small adjustments</li>
</ol>
<h3>In Your START_PRINT Macro</h3>
<pre><code class="language-ini">[gcode_macro START_PRINT]
gcode:
    G28                    ; Home all axes
    {% if printer.z_tilt.applied %}
        Z_TILT_ADJUST      ; Level the bed
    {% endif %}
    BED_MESH_CALIBRATE     ; (Optional) Create bed mesh
    ; ... rest of start routine
</code></pre>
<h3>For Voron with QGL</h3>
<pre><code class="language-ini">[gcode_macro START_PRINT]
gcode:
    G28                     ; Home all axes
    QUAD_GANTRY_LEVEL       ; Level the gantry
    G28 Z                   ; Re-home Z after QGL
    BED_MESH_CALIBRATE      ; Create bed mesh
    ; ... rest of start routine
</code></pre></body></html><!--EndFragment-->
</body>
</html>