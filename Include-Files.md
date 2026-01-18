<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Include Files</h1>
<p>The Include Files panel manages <code>[include]</code> directives that load additional configuration files.</p>
<hr>
<h2>What Are Include Files?</h2>
<p>Klipper's <code>[include]</code> directive loads configuration from separate files:</p>
<pre><code class="language-ini">[include mainsail.cfg]
[include macros.cfg]
#[include adxl.cfg]  # Commented = not loaded
</code></pre>
<p>This keeps your main <code>printer.cfg</code> organized by splitting configuration into logical files.</p>
<hr>
<h2>Managing Includes</h2>
<h3>Adding Includes</h3>
<p><strong>From Presets:</strong></p>
<ol>
<li>Select from the dropdown menu</li>
<li>The include is added and enabled</li>
</ol>
<p><strong>Custom Filename:</strong></p>
<ol>
<li>Type the filename in the text box</li>
<li>Click <strong>Add</strong> or press Enter</li>
</ol>
<h3>Enabling/Disabling</h3>
<ul>
<li>✅ <strong>Checked</strong>: Include will be active</li>
<li>⬜ <strong>Unchecked</strong>: Include will be commented out</li>
</ul>
<p>Disabled includes remain in the list for easy re-enabling:</p>
<pre><code class="language-ini">[include mainsail.cfg]    # Enabled
#[include adxl.cfg]       # Disabled
</code></pre>
<h3>Removing</h3>
<p>Click the <strong>×</strong> button to remove an include entirely.</p>
<h3>Bulk Operations</h3>
<ul>
<li><strong>All</strong>: Enable all includes</li>
<li><strong>None</strong>: Disable all includes</li>
</ul>
<hr>
<h2>Common Include Presets</h2>
<h3>Web Interface</h3>

File | Purpose
-- | --
mainsail.cfg | Macros for Mainsail web interface (PAUSE, RESUME, CANCEL_PRINT)
fluidd.cfg | Macros for Fluidd web interface


<hr>
<h2>Include File Location</h2>
<p>Include files must be in Klipper's config directory (same folder as <code>printer.cfg</code>) or a subdirectory:</p>
<pre><code>~/printer_data/config/
├── printer.cfg
├── mainsail.cfg
├── macros.cfg
└── includes/
    ├── steppers.cfg
    └── leds.cfg
</code></pre>
<p>For subdirectories:</p>
<pre><code class="language-ini">[include includes/steppers.cfg]
</code></pre>
<hr>
<h2>Includes from Uploaded Configs</h2>
<p>When you upload a config file, any existing <code>[include]</code> directives are automatically extracted and shown in the Include Files panel.</p>
<p>This preserves your include structure when modifying an existing config.</p>
<hr>
<h2>Generated Output</h2>
<p>Includes are placed at the top of the generated config:</p>
<pre><code class="language-ini">##########################################################
#  Made with Fairline Klipper Config Generator           #
#  ...                                                   #
##########################################################

#=====================================#
#         INCLUDE FILES               #
#=====================================#

[include mainsail.cfg]
[include macros.cfg]
#[include adxl.cfg]

[mcu]
serial: /dev/serial/by-id/...

# ... rest of config
</code></pre>
<hr>
<h2>Best Practices</h2>
<h3>Organize by Function</h3>
<pre><code>macros/
├── start_end.cfg      # Print start/end macros
├── filament.cfg       # Filament change, load/unload
├── calibration.cfg    # PID tune, input shaper, etc.
└── lights.cfg         # LED control macros
</code></pre>
<p>Then in printer.cfg:</p>
<pre><code class="language-ini">[include macros/start_end.cfg]
[include macros/filament.cfg]
[include macros/calibration.cfg]
[include macros/lights.cfg]
</code></pre>
<h3>Comment Temporarily Unused</h3>
<p>Instead of deleting includes, comment them:</p>
<pre><code class="language-ini">[include mainsail.cfg]
#[include adxl.cfg]  # Enable when running input shaper
</code></pre>
<h3>Order Can Matter</h3>
<p>Some includes may depend on others. Generally:</p>
<ol>
<li>Hardware configs first (MCU, steppers)</li>
<li>Feature configs (bed mesh, probe)</li>
<li>Macro libraries last</li>
</ol>
<h3>Verify Files Exist</h3>
<p>Klipper will error on startup if an included file doesn't exist:</p>
<pre><code>!! Error: Unable to open include file '/home/pi/printer_data/config/missing.cfg'
</code></pre>
<hr>
<h2>Troubleshooting</h2>
<h3>"Unable to open include file"</h3>
<p>The file doesn't exist at the specified path:</p>
<ul>
<li>Check spelling</li>
<li>Verify file is in config directory</li>
<li>Check file permissions</li>
</ul>
<h3>Duplicate Section Error</h3>
<p>If both <code>printer.cfg</code> and an include define the same section:</p>
<pre><code>!! Error: Section 'fan' already exists
</code></pre>
<p>Solution: Remove the section from one file.</p>
<h3>Include Not Loading</h3>
<ul>
<li>Check if it's commented out: <code>#[include file.cfg]</code></li>
<li>Verify the file has valid syntax</li>
<li>Check Klipper logs for parse errors</li>
</ul>
<h3>Circular Includes</h3>
<p>File A includes File B, which includes File A:</p>
<pre><code>!! Error: Recursive include
</code></pre>
<p>Solution: Reorganize to avoid circular references.</p></body></html><!--EndFragment-->
</body>
</html>