<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Printer Setup Options</h1>
<p>The Printer Setup panel configures your printer's mechanical characteristics.</p>
<hr>
<h2>Kinematics</h2>
<p>Kinematics defines how your printer's motors translate to toolhead movement.</p>
<h3>Cartesian (Bed Slinger)</h3>
<pre><code>    ←─X─→
    ┌───┐ Toolhead
    │   │
════╪═══╪════  Bed (moves Y)
    ↑   ↑
    Y motion
</code></pre>
<p><strong>Characteristics:</strong></p>
<ul>
<li>Y axis moves the heated bed back and forth</li>
<li>X axis moves the toolhead left and right</li>
<li>Z axis moves bed or gantry up and down</li>
<li>Most common for entry-level printers (Ender 3, Prusa MK3)</li>
</ul>
<p><strong>Klipper config:</strong> <code>kinematics: cartesian</code></p>
<hr>
<h3>Cartesian (Flying Gantry)</h3>
<pre><code>    ←─X─→
    ┌───┐ Toolhead (moves X and Y)
    │   │
    ↓   ↓
════════════  Bed (stationary or Z only)
</code></pre>
<p><strong>Characteristics:</strong></p>
<ul>
<li>Bed is stationary (or only moves on Z)</li>
<li>Toolhead moves on both X and Y axes</li>
<li>Gantry structure carries the toolhead</li>
<li>Examples: Some industrial printers, custom builds</li>
</ul>
<p><strong>Klipper config:</strong> <code>kinematics: cartesian</code></p>
<hr>
<h3>CoreXY</h3>
<pre><code>       Motor A ═══╗    ╔═══ Motor B
                  ║    ║
         ←────────╬════╬────────→
                  ║    ║
              Toolhead (moves X/Y)
                  
════════════════════════════════
              Bed (Z only)
</code></pre>
<p><strong>Characteristics:</strong></p>
<ul>
<li>Two motors work together for X/Y movement</li>
<li>Bed only moves on Z axis</li>
<li>Higher speeds possible (less moving mass)</li>
<li>Examples: Voron, RatRig, HevORT</li>
</ul>
<p><strong>Klipper config:</strong> <code>kinematics: corexy</code></p>
<p><strong>Note:</strong> CoreXY requires careful motor direction setup. If movement is wrong:</p>
<ul>
<li>Diagonal movement = one motor reversed</li>
<li>Wrong axis = both motors need adjustment</li>
</ul>
<hr>
<h3>CoreXZ</h3>
<pre><code>    Motor A ═══╗    ╔═══ Motor B
               ║    ║
           ←───╬════╬───→  X/Z motion
               ║    ║
         ══════════════════
               Bed (Y motion)
</code></pre>
<p><strong>Characteristics:</strong></p>
<ul>
<li>X and Z axes are belt-driven together</li>
<li>Y axis moves the bed</li>
<li>Less common configuration</li>
</ul>
<p><strong>Klipper config:</strong> <code>kinematics: corexz</code></p>
<hr>
<h3>Delta</h3>
<pre><code>        Tower A
           │
           │    ┌──┐ Toolhead
           │   ╱    ╲
    Tower B├──╱      ╲──┤Tower C
           │  Effector   │
           │             │
     ══════════════════════════
            Circular Bed
</code></pre>
<p><strong>Characteristics:</strong></p>
<ul>
<li>Three vertical towers with carriages</li>
<li>Arms connect carriages to central effector</li>
<li>All three motors move for any XY motion</li>
<li>Very fast acceleration possible</li>
<li>Uses <strong>print radius</strong> instead of X/Y dimensions</li>
</ul>
<p><strong>Klipper config:</strong> <code>kinematics: delta</code></p>
<p><strong>Special settings for Delta:</strong></p>
<ul>
<li>Print radius (not X/Y bed size)</li>
<li>Build height</li>
<li>Arm length (detected from config)</li>
</ul>
<hr>
<h3>Deltesian</h3>
<p>Hybrid between delta and cartesian:</p>
<ul>
<li>Two towers control X and Z (delta-style)</li>
<li>Linear Y axis (cartesian-style)</li>
</ul>
<p><strong>Klipper config:</strong> <code>kinematics: deltesian</code></p>
<hr>
<h3>Polar</h3>
<pre><code>         Arm
    ●────────→ Toolhead
    │
    ↺ Rotating Bed
</code></pre>
<p><strong>Characteristics:</strong></p>
<ul>
<li>Bed rotates (theta axis)</li>
<li>Arm moves radially (R axis)</li>
<li>Z moves vertically</li>
<li>Very uncommon</li>
</ul>
<p><strong>Klipper config:</strong> <code>kinematics: polar</code></p>
<hr>
<h3>Cable Winch</h3>
<p>Experimental setup with cable-suspended toolhead. Not recommended for general use.</p>
<p><strong>Klipper config:</strong> <code>kinematics: winch</code></p>
<hr>
<h2>Bed Dimensions</h2>
<h3>For Cartesian/CoreXY/CoreXZ</h3>

Field | Description | Example
-- | -- | --
X | Maximum X travel in mm | 235
Y | Maximum Y travel in mm | 235
Z | Maximum Z travel in mm | 250


<p>The arm length is preserved from the loaded config.</p>
<hr>
<h2>Z Motors Configuration</h2>
<h3>Single Z Motor</h3>
<p>Standard configuration with one Z motor (possibly with belted connection to multiple leadscrews).</p>
<h3>Dual Z Motors</h3>
<p>Two independent Z motors, one on each side of the bed/gantry.</p>
<p><strong>Options:</strong></p>
<ul>
<li><strong>Z Tilt</strong>: Enables <code>[z_tilt]</code> section for automatic leveling</li>
<li><strong>None</strong>: No automatic leveling (manual tramming)</li>
</ul>
<p><strong>Generated z_tilt for Dual Z:</strong></p>
<pre><code class="language-ini">[z_tilt]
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
</code></pre>
<h3>Triple Z Motors</h3>
<p>Three Z motors, typically in a triangular pattern.</p>
<p><strong>Generated z_tilt for Triple Z:</strong></p>
<pre><code class="language-ini">[z_tilt]
z_positions:
    117, -50      # Front center
    -50, 285      # Back left
    285, 285      # Back right
points:
    30, 117
    205, 117
# ... etc
</code></pre>
<h3>Quad Z Motors</h3>
<p>Four Z motors, one at each corner. Common in Voron 2.4.</p>
<p><strong>Options:</strong></p>
<ul>
<li><strong>Z Tilt</strong>: Standard z_tilt (can correct for tilt)</li>
<li><strong>Quad Gantry Level (QGL)</strong>: Full 4-point gantry leveling</li>
</ul>
<p><strong>Generated quad_gantry_level:</strong></p>
<pre><code class="language-ini">[quad_gantry_level]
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
</code></pre>
<hr>
<h2>Driver Count Warning</h2>
<p>When your configuration requires more stepper drivers than detected on the board:</p>
<pre><code>⚠️ Insufficient Stepper Drivers
This configuration requires 6 drivers but the selected board only has 5 drivers.
Add a Secondary MCU below for additional motor outputs.
</code></pre>
<p><strong>Driver calculation:</strong></p>
<ul>
<li>X stepper: 1</li>
<li>Y stepper: 1</li>
<li>Z steppers: 1-4 (based on selection)</li>
<li>Extruder: 1 (minimum)</li>
</ul>
<p><strong>Solutions:</strong></p>
<ol>
<li>Use a board with more drivers</li>
<li>Add a [[Secondary MCUs|secondary MCU]] for extra motors</li>
<li>Reduce Z motor count</li>
</ol></body></html><!--EndFragment-->
</body>
</html>