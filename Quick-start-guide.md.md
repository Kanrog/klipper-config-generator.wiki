<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Quick Start Guide</h1>
<p>Get up and running with the Fairline Klipper Config Generator in just a few steps.</p>
<hr>
<h2>Prerequisites</h2>
<p>Before using this tool, you should have:</p>
<ul>
<li>Basic understanding of Klipper firmware</li>
<li>Knowledge of your printer's motherboard model</li>
<li>Understanding of your printer's mechanical setup (kinematics, bed size, etc.)</li>
</ul>
<hr>
<h2>Step-by-Step Guide</h2>
<h3>1. Select Your Board</h3>
<ol>
<li>Open the <a href="https://kanrog.github.io/klipper-config-generator/">Klipper Config Generator</a></li>
<li>In the <strong>Board Selection</strong> panel (left sidebar):
<ul>
<li>Use the search box to filter boards</li>
<li>Select your motherboard from the dropdown</li>
<li>Alternatively, click "Upload custom .cfg" to use your own base config</li>
</ul>
</li>
</ol>
<p><img src="https://claude.ai/chat/images/board-selection.png" alt="Board Selection Panel"></p>
<h3>2. Configure Printer Setup</h3>
<p>In the <strong>Printer Setup</strong> panel:</p>

Setting | Description
-- | --
Kinematics | Select your printer's motion system (Cartesian, CoreXY, Delta, etc.)
Bed Size | Enter your print area dimensions in mm
Z Motors | Select number of Z motors (Single, Dual, Triple, Quad)


<h3>3. Set Up Endstops &amp; Homing</h3>
<p>Configure how your printer homes:</p>
<ul>
<li><strong>X/Y Endstop Position</strong>: Min (0) or Max</li>
<li><strong>Z Endstop Type</strong>: Physical switch or probe</li>
<li><strong>Sensorless Homing</strong>: Enable if using TMC driver stallguard</li>
</ul>
<h3>4. Select Config Sections</h3>
<p>In the center panel, you'll see all available config sections organized by category:</p>
<ul>
<li>✅ <strong>Checked</strong> = Section will be enabled in output</li>
<li>⬜ <strong>Unchecked</strong> = Section will be commented out</li>
<li><em>Italicized</em> sections were originally commented in the base config</li>
</ul>
<p>Use the <strong>All/None</strong> buttons to quickly select or deselect sections.</p>
<h3>5. Add Include Files (Optional)</h3>
<p>Add common include files like:</p>
<ul>
<li><code>mainsail.cfg</code> or <code>fluidd.cfg</code> for web interface macros</li>
<li><code>macros.cfg</code> for custom macros</li>
<li><code>KAMP_Settings.cfg</code> for adaptive meshing</li>
</ul>
<h3>6. Add Secondary MCUs (Optional)</h3>
<p>If you have additional boards:</p>
<ul>
<li>CAN toolhead boards (EBB36, EBB42, SHT36)</li>
<li>Expansion boards for more stepper drivers</li>
<li>Raspberry Pi as host MCU for GPIO/accelerometer</li>
</ul>
<h3>7. Generate &amp; Download</h3>
<ol>
<li>Click the <strong>⚡ Generate</strong> button</li>
<li>Accept the disclaimer (first time only per session)</li>
<li>Review the generated config in the right panel</li>
<li>Click <strong>💾 Download</strong> to save as <code>printer.cfg</code></li>
</ol>
<hr>
<h2>After Downloading</h2>
<ol>
<li><strong>Review the config</strong> - Look for any <code>CHANGE_ME</code> placeholders</li>
<li><strong>Verify pin assignments</strong> - Cross-reference with your board's pinout</li>
<li><strong>Upload to your printer</strong> - Place in Klipper's config directory</li>
<li><strong>Test carefully</strong>:
<ul>
<li>Check endstop triggers with <code>QUERY_ENDSTOPS</code></li>
<li>Test motor directions one axis at a time</li>
<li>Verify heater function with low temperatures first</li>
</ul>
</li>
</ol>
<hr>
<h2>Common Issues</h2>
<h3>"Insufficient Stepper Drivers" Warning</h3>
<p>Your configuration requires more drivers than the board has. Solutions:</p>
<ul>
<li>Add a secondary MCU (expansion board)</li>
<li>Reduce Z motor count</li>
<li>Use a board with more drivers</li>
</ul>
<h3>Sensorless Homing Warning</h3>
<p>The base config uses sensorless homing but you disabled it. You'll need to:</p>
<ul>
<li>Add physical endstop pin definitions, OR</li>
<li>Re-enable sensorless homing</li>
</ul>
<h3>Missing Sections</h3>
<p>If expected sections are missing:</p>
<ul>
<li>Check that you selected them in the Config Sections panel</li>
<li>The base config may not include that feature</li>
</ul>
<hr>
<h2>Next Steps</h2>
<ul>
<li>[[Understanding the Interface]] - Deep dive into all UI elements</li>
<li>[[Board Selection]] - Learn about supported boards</li>
<li>[[Multi-MCU Configurations]] - Set up toolhead boards and expansion MCUs</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Quick Start Guide

Get up and running with the Fairline Klipper Config Generator in just a few steps.

---

## Prerequisites

Before using this tool, you should have:
- Basic understanding of Klipper firmware
- Knowledge of your printer's motherboard model
- Understanding of your printer's mechanical setup (kinematics, bed size, etc.)

---

## Step-by-Step Guide

### 1. Select Your Board

1. Open the [[Klipper Config Generator](https://kanrog.github.io/klipper-config-generator/)](https://kanrog.github.io/klipper-config-generator/)
2. In the **Board Selection** panel (left sidebar):
   - Use the search box to filter boards
   - Select your motherboard from the dropdown
   - Alternatively, click "Upload custom .cfg" to use your own base config

![Board Selection Panel](images/board-selection.png)

### 2. Configure Printer Setup

In the **Printer Setup** panel:

| Setting | Description |
|---------|-------------|
| **Kinematics** | Select your printer's motion system (Cartesian, CoreXY, Delta, etc.) |
| **Bed Size** | Enter your print area dimensions in mm |
| **Z Motors** | Select number of Z motors (Single, Dual, Triple, Quad) |

### 3. Set Up Endstops & Homing

Configure how your printer homes:

- **X/Y Endstop Position**: Min (0) or Max
- **Z Endstop Type**: Physical switch or probe
- **Sensorless Homing**: Enable if using TMC driver stallguard

### 4. Select Config Sections

In the center panel, you'll see all available config sections organized by category:

- ✅ **Checked** = Section will be enabled in output
- ⬜ **Unchecked** = Section will be commented out
- *Italicized* sections were originally commented in the base config

Use the **All/None** buttons to quickly select or deselect sections.

### 5. Add Include Files (Optional)

Add common include files like:
- `mainsail.cfg` or `fluidd.cfg` for web interface macros
- `macros.cfg` for custom macros
- `KAMP_Settings.cfg` for adaptive meshing

### 6. Add Secondary MCUs (Optional)

If you have additional boards:
- CAN toolhead boards (EBB36, EBB42, SHT36)
- Expansion boards for more stepper drivers
- Raspberry Pi as host MCU for GPIO/accelerometer

### 7. Generate & Download

1. Click the **⚡ Generate** button
2. Accept the disclaimer (first time only per session)
3. Review the generated config in the right panel
4. Click **💾 Download** to save as `printer.cfg`

---

## After Downloading

1. **Review the config** - Look for any `CHANGE_ME` placeholders
2. **Verify pin assignments** - Cross-reference with your board's pinout
3. **Upload to your printer** - Place in Klipper's config directory
4. **Test carefully**:
   - Check endstop triggers with `QUERY_ENDSTOPS`
   - Test motor directions one axis at a time
   - Verify heater function with low temperatures first

---

## Common Issues

### "Insufficient Stepper Drivers" Warning

Your configuration requires more drivers than the board has. Solutions:
- Add a secondary MCU (expansion board)
- Reduce Z motor count
- Use a board with more drivers

### Sensorless Homing Warning

The base config uses sensorless homing but you disabled it. You'll need to:
- Add physical endstop pin definitions, OR
- Re-enable sensorless homing

### Missing Sections

If expected sections are missing:
- Check that you selected them in the Config Sections panel
- The base config may not include that feature

---

## Next Steps

- [[Understanding the Interface]] - Deep dive into all UI elements
- [[Board Selection]] - Learn about supported boards
- [[Multi-MCU Configurations]] - Set up toolhead boards and expansion MCUs