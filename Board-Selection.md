<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Board Selection</h1>
<p>The Board Selection panel is your starting point for generating a Klipper configuration.</p>
<hr>
<h2>Selecting a Board</h2>
<h3>From the Built-in List</h3>
<ol>
<li>Use the <strong>Search</strong> box to filter by board name</li>
<li>Select your board from the dropdown</li>
<li>The config is automatically loaded and parsed</li>
</ol>
<p>The board list is populated from the <code>config-examples/</code> folder in the repository.</p>
<h3>Uploading a Custom Config</h3>
<p>If your board isn't in the list, or you want to modify an existing config:</p>
<ol>
<li>Click <strong>📁 Upload custom .cfg</strong></li>
<li>Select your <code>.cfg</code> file</li>
<li>The file name appears below the button</li>
<li>The config is parsed and sections appear in the center panel</li>
</ol>
<p><strong>Good sources for base configs:</strong></p>
<ul>
<li><a href="https://github.com/Klipper3d/klipper/tree/master/config">Official Klipper config examples</a></li>
<li>Your printer manufacturer's GitHub</li>
<li>Community configs from Discord/Reddit</li>
</ul>
<hr>
<h2>What Happens When You Select a Board</h2>
<p>When a config is loaded, the tool:</p>
<h3>1. Parses All Sections</h3>
<p>Every <code>[section_name]</code> block is identified, including:</p>
<ul>
<li>Active sections (uncommented)</li>
<li>Disabled sections (commented with <code>#[section_name]</code>)</li>
</ul>
<h3>2. Detects Default Values</h3>
<p>The tool extracts values from the config:</p>

Detected Value | From Section
-- | --
Kinematics type | [printer] → kinematics:
Bed X size | [stepper_x] → position_max:
Bed Y size | [stepper_y] → position_max:
Bed Z size | [stepper_z] → position_max:
Delta radius | [printer] → print_radius:
Delta height | [stepper_a] → position_endstop:
Probe X offset | [probe] or [bltouch] → x_offset:
Probe Y offset | [probe] or [bltouch] → y_offset:


<p>These values populate the form fields as defaults.</p>
<h3>3. Counts Stepper Drivers</h3>
<p>The tool counts how many stepper drivers the board has by:</p>
<ol>
<li>Looking for <code>[tmc2209 stepper_x]</code> type sections</li>
<li>If not found, matching board name patterns (e.g., "octopus" = 8 drivers)</li>
<li>Falling back to counting stepper sections</li>
</ol>
<p>This count is used for the "Insufficient Stepper Drivers" warning.</p>
<h3>4. Extracts Include Files</h3>
<p>Any <code>[include filename.cfg]</code> lines are extracted and shown in the Include Files panel.</p>
<h3>5. Preserves SAVE_CONFIG</h3>
<p>If the config has a <code>#*# &lt;---------------------- SAVE_CONFIG</code> section, it's preserved in the output. This keeps your calibrated values like:</p>
<ul>
<li>PID tuning results</li>
<li>Probe Z offset</li>
<li>Bed mesh data</li>
<li>Input shaper values</li>
</ul>
<hr>
<h2>Supported Board Types</h2>
<p>The tool works with any Klipper config file, but the <code>config-examples/</code> folder includes configs for:</p>
<h3>BigTreeTech</h3>
<ul>
<li>SKR Mini E3 (v1.2, v2.0, v3.0)</li>
<li>SKR 1.3, 1.4, 2.0</li>
<li>SKR Pro</li>
<li>Octopus (v1.0, v1.1, Pro)</li>
<li>Manta M5P, M8P</li>
</ul>
<h3>Fysetc</h3>
<ul>
<li>Spider (v1.0, v2.2)</li>
<li>S6</li>
</ul>
<h3>Creality</h3>
<ul>
<li>Stock boards (4.2.2, 4.2.7)</li>
</ul>
<h3>Others</h3>
<ul>
<li>MKS boards</li>
<li>Duet boards</li>
<li>Various toolhead boards (EBB, SHT)</li>
</ul>
<hr>
<h2>Config File Requirements</h2>
<p>For best results, your config file should:</p>
<h3>✅ Good Config Structure</h3>
<pre><code class="language-ini"># Comment lines are fine
[printer]
kinematics: corexy
max_velocity: 300
max_accel: 3000

[stepper_x]
step_pin: PF13
dir_pin: PF12
enable_pin: !PF14
microsteps: 16
rotation_distance: 40
endstop_pin: PG6
position_endstop: 0
position_max: 235

# Commented sections work too
#[bltouch]
#sensor_pin: ^PB7
#control_pin: PB6
</code></pre>
<h3>⚠️ Things to Avoid</h3>
<pre><code class="language-ini"># Avoid: Sections split across files (use [include] instead)
# Avoid: Non-standard section formatting
# Avoid: Binary or corrupted files
</code></pre>
<hr>
<h2>Adding Board Configs to the Repository</h2>
<p>If you have a working config for a board that's not in the list:</p>
<ol>
<li>Fork the repository</li>
<li>Add your <code>.cfg</code> file to <code>config-examples/</code></li>
<li>Name it following the pattern: <code>generic-manufacturer-model-version.cfg</code></li>
<li>Submit a pull request</li>
</ol>
<p>See [[Adding Board Configs]] for detailed guidelines.</p>
<hr>
<h2>Troubleshooting</h2>
<h3>Board Not in List</h3>
<ul>
<li>Use the search to make sure it's not there with a different name</li>
<li>Upload your own config file</li>
<li>Check the <a href="https://github.com/Klipper3d/klipper/tree/master/config">Klipper config repo</a> for a base config</li>
</ul>
<h3>Config Won't Parse</h3>
<ul>
<li>Ensure the file is a valid <code>.cfg</code> text file</li>
<li>Check for encoding issues (should be UTF-8)</li>
<li>Look for syntax errors in the original config</li>
</ul>
<h3>Wrong Default Values Detected</h3>
<ul>
<li>Default detection is best-effort</li>
<li>Manually adjust values in the Printer Setup panel</li>
<li>The generated config will use your entered values, not detected ones</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Board Selection

The Board Selection panel is your starting point for generating a Klipper configuration.

---

## Selecting a Board

### From the Built-in List

1. Use the **Search** box to filter by board name
2. Select your board from the dropdown
3. The config is automatically loaded and parsed

The board list is populated from the `config-examples/` folder in the repository.

### Uploading a Custom Config

If your board isn't in the list, or you want to modify an existing config:

1. Click **📁 Upload custom .cfg**
2. Select your `.cfg` file
3. The file name appears below the button
4. The config is parsed and sections appear in the center panel

**Good sources for base configs:**
- [[Official Klipper config examples](https://github.com/Klipper3d/klipper/tree/master/config)](https://github.com/Klipper3d/klipper/tree/master/config)
- Your printer manufacturer's GitHub
- Community configs from Discord/Reddit

---

## What Happens When You Select a Board

When a config is loaded, the tool:

### 1. Parses All Sections

Every `[section_name]` block is identified, including:
- Active sections (uncommented)
- Disabled sections (commented with `#[section_name]`)

### 2. Detects Default Values

The tool extracts values from the config:

| Detected Value | From Section |
|----------------|--------------|
| Kinematics type | `[printer]` → `kinematics:` |
| Bed X size | `[stepper_x]` → `position_max:` |
| Bed Y size | `[stepper_y]` → `position_max:` |
| Bed Z size | `[stepper_z]` → `position_max:` |
| Delta radius | `[printer]` → `print_radius:` |
| Delta height | `[stepper_a]` → `position_endstop:` |
| Probe X offset | `[probe]` or `[bltouch]` → `x_offset:` |
| Probe Y offset | `[probe]` or `[bltouch]` → `y_offset:` |

These values populate the form fields as defaults.

### 3. Counts Stepper Drivers

The tool counts how many stepper drivers the board has by:

1. Looking for `[tmc2209 stepper_x]` type sections
2. If not found, matching board name patterns (e.g., "octopus" = 8 drivers)
3. Falling back to counting stepper sections

This count is used for the "Insufficient Stepper Drivers" warning.

### 4. Extracts Include Files

Any `[include filename.cfg]` lines are extracted and shown in the Include Files panel.

### 5. Preserves SAVE_CONFIG

If the config has a `#*# <---------------------- SAVE_CONFIG` section, it's preserved in the output. This keeps your calibrated values like:
- PID tuning results
- Probe Z offset
- Bed mesh data
- Input shaper values

---

## Supported Board Types

The tool works with any Klipper config file, but the `config-examples/` folder includes configs for:

### BigTreeTech
- SKR Mini E3 (v1.2, v2.0, v3.0)
- SKR 1.3, 1.4, 2.0
- SKR Pro
- Octopus (v1.0, v1.1, Pro)
- Manta M5P, M8P

### Fysetc
- Spider (v1.0, v2.2)
- S6

### Creality
- Stock boards (4.2.2, 4.2.7)

### Others
- MKS boards
- Duet boards
- Various toolhead boards (EBB, SHT)

---

## Config File Requirements

For best results, your config file should:

### ✅ Good Config Structure

```ini
# Comment lines are fine
[printer]
kinematics: corexy
max_velocity: 300
max_accel: 3000

[stepper_x]
step_pin: PF13
dir_pin: PF12
enable_pin: !PF14
microsteps: 16
rotation_distance: 40
endstop_pin: PG6
position_endstop: 0
position_max: 235

# Commented sections work too
#[bltouch]
#sensor_pin: ^PB7
#control_pin: PB6
```

### ⚠️ Things to Avoid

```ini
# Avoid: Sections split across files (use [include] instead)
# Avoid: Non-standard section formatting
# Avoid: Binary or corrupted files
```

---

## Adding Board Configs to the Repository

If you have a working config for a board that's not in the list:

1. Fork the repository
2. Add your `.cfg` file to `config-examples/`
3. Name it following the pattern: `generic-manufacturer-model-version.cfg`
4. Submit a pull request

See [[Adding Board Configs]] for detailed guidelines.

---

## Troubleshooting

### Board Not in List

- Use the search to make sure it's not there with a different name
- Upload your own config file
- Check the [[Klipper config repo](https://github.com/Klipper3d/klipper/tree/master/config)](https://github.com/Klipper3d/klipper/tree/master/config) for a base config

### Config Won't Parse

- Ensure the file is a valid `.cfg` text file
- Check for encoding issues (should be UTF-8)
- Look for syntax errors in the original config

### Wrong Default Values Detected

- Default detection is best-effort
- Manually adjust values in the Printer Setup panel
- The generated config will use your entered values, not detected ones