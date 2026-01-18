<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Understanding the Interface</h1>
<p>The Fairline Klipper Config Generator has a three-column layout designed for efficient workflow.</p>
<hr>
<h2>Interface Overview</h2>
<pre><code>┌─────────────────────────────────────────────────────────────────────────┐
│  Header: Logo, Title, Generate &amp; Download buttons                       │
├──────────────┬────────────────────────────┬────────────────────────────┤
│              │                            │                            │
│  Left Column │     Center Column          │    Right Column            │
│              │                            │                            │
│  • Board     │  • Config Sections Grid    │    Generated Config        │
│    Selection │  • Include Files           │    (printer.cfg)           │
│              │  • Secondary MCUs          │                            │
│  • Printer   │                            │                            │
│    Setup     │                            │                            │
│              │                            │                            │
│  • Endstops  │                            │                            │
│    &amp; Homing  │                            │                            │
│              │                            │                            │
└──────────────┴────────────────────────────┴────────────────────────────┘
</code></pre>
<hr>
<h2>Left Column - Input Settings</h2>
<h3>📋 Board Selection Panel</h3>

Element | Function
-- | --
Search | Filter the board list by name
Board Config | Dropdown of all available base configs
Upload custom .cfg | Load your own config file as starting point


<hr>
<h2>Responsive Behavior</h2>
<p>The interface adapts to different screen sizes:</p>
<ul>
<li><strong>Wide (&gt;1400px)</strong>: Full three-column layout</li>
<li><strong>Medium (1100-1400px)</strong>: Left + center columns, output below</li>
<li><strong>Narrow (&lt;800px)</strong>: Single column, all panels stacked</li>
</ul>
<hr>
<h2>Keyboard Shortcuts</h2>
<p>Currently no keyboard shortcuts are implemented, but you can:</p>
<ul>
<li>Use Tab to navigate between form elements</li>
<li>Press Enter in the custom include input to add it</li>
<li>Press Escape to close modal dialogs</li>
</ul></body></html><!--EndFragment-->
</body>
</html>