<html>
<body>
<!--StartFragment--><html><head></head><body><h1>How to Contribute</h1>
<p>The Fairline Klipper Config Generator is an open-source project that welcomes contributions from the community.</p>
<hr>
<h2>Ways to Contribute</h2>
<h3>🐛 Report Issues</h3>
<p>Found a bug? Let us know!</p>
<ol>
<li>Go to <a href="https://github.com/Kanrog/klipper-config-generator/issues">Issues</a></li>
<li>Click "New Issue"</li>
<li>Describe the problem:
<ul>
<li>What board/config you selected</li>
<li>What you expected to happen</li>
<li>What actually happened</li>
<li>Browser and OS version</li>
</ul>
</li>
</ol>
<h3>💡 Suggest Features</h3>
<p>Have an idea to improve the tool?</p>
<ol>
<li>Check existing issues to avoid duplicates</li>
<li>Open a new issue with the "enhancement" label</li>
<li>Describe:
<ul>
<li>The feature you want</li>
<li>Why it would be useful</li>
<li>How it might work</li>
</ul>
</li>
</ol>
<h3>📄 Add Board Configs</h3>
<p>Have a working config for a board that's not in the list?</p>
<p>See [[Adding Board Configs]] for detailed instructions.</p>
<h3>🛠️ Fix Bugs or Add Features</h3>
<ol>
<li>Fork the repository</li>
<li>Create a feature branch</li>
<li>Make your changes</li>
<li>Test thoroughly</li>
<li>Submit a pull request</li>
</ol>
<hr>
<h2>Development Setup</h2>
<h3>Prerequisites</h3>
<ul>
<li>Git</li>
<li>A web browser</li>
<li>(Optional) A local web server for testing</li>
</ul>
<h3>Getting the Code</h3>
<pre><code class="language-bash">git clone https://github.com/Kanrog/klipper-config-generator.git
cd klipper-config-generator
</code></pre>
<h3>Running Locally</h3>
<p><strong>Option 1: Direct file access</strong>
Open <code>index.html</code> in your browser.</p>
<p>Note: Some features may not work due to CORS restrictions when loading configs.</p>
<p><strong>Option 2: Local server (recommended)</strong></p>
<p>Using Python:</p>
<pre><code class="language-bash"># Python 3
python -m http.server 8000

# Then open http://localhost:8000
</code></pre>
<p>Using Node.js:</p>
<pre><code class="language-bash">npx serve
</code></pre>
<h3>Project Structure</h3>
<pre><code>klipper-config-generator/
├── index.html          # Main HTML file
├── app.js              # All application logic
├── README.md           # Project readme
├── fairline_logo.png   # Logo image
└── config-examples/    # Board configuration files
    ├── generic-bigtreetech-skr-mini-e3-v3.0.cfg
    ├── generic-bigtreetech-octopus-v1.1.cfg
    └── ...
</code></pre>
<hr>
<h2>Code Overview</h2>
<h3>app.js Structure</h3>
<p>The main JavaScript file contains:</p>
<p><strong>Global Data:</strong></p>
<pre><code class="language-javascript">window.currentConfigData = {
    raw: '',           // Original config text
    sections: [],      // Parsed sections
    fileName: '',      // Current file name
    driverCount: 0,    // Detected driver count
    saveConfigBlock: '',// SAVE_CONFIG section
    defaultValues: {}, // Extracted defaults
    includes: [],      // Include files
    secondaryMcus: []  // Secondary MCU configs
};
</code></pre>
<p><strong>Constant Definitions:</strong></p>
<ul>
<li><code>INCLUDE_PRESETS</code> - Common include files</li>
<li><code>MCU_FUNCTIONS</code> - What each MCU type can control</li>
<li><code>SECONDARY_MCU_PRESETS</code> - Preset secondary boards</li>
<li><code>KINEMATICS</code> - Supported kinematics types</li>
</ul>
<p><strong>Key Functions:</strong></p>

Function | Purpose
-- | --
processConfig() | Parse uploaded/selected config
parseConfigSections() | Extract sections from config text
renderSectionCheckboxes() | Build the section UI
generate() | Create output config
applyLineModifications() | Apply user settings to config lines
generateSecondaryMcuBlocks() | Create secondary MCU config


<hr>
<h2>Coding Guidelines</h2>
<h3>JavaScript Style</h3>
<ul>
<li>Use <code>const</code> and <code>let</code>, not <code>var</code></li>
<li>Use template literals for string building</li>
<li>Add comments for complex logic</li>
<li>Keep functions focused and small</li>
</ul>
<h3>HTML/CSS</h3>
<ul>
<li>Keep styles in the <code>&lt;style&gt;</code> block in <code>index.html</code></li>
<li>Use CSS variables for colors (defined in <code>:root</code>)</li>
<li>Maintain responsive design breakpoints</li>
</ul>
<h3>Config Files</h3>
<ul>
<li>Follow Klipper's config format exactly</li>
<li>Include helpful comments</li>
<li>Use consistent indentation (spaces, not tabs)</li>
</ul>
<hr>
<h2>Testing Your Changes</h2>
<h3>Manual Testing Checklist</h3>
<ol>
<li>
<p><strong>Board Selection:</strong></p>
<ul>
<li>[ ] Select different boards</li>
<li>[ ] Search/filter works</li>
<li>[ ] Upload custom config works</li>
</ul>
</li>
<li>
<p><strong>Printer Setup:</strong></p>
<ul>
<li>[ ] All kinematics types work</li>
<li>[ ] Bed dimensions apply correctly</li>
<li>[ ] Z motor count changes work</li>
<li>[ ] Driver warnings appear when needed</li>
</ul>
</li>
<li>
<p><strong>Endstops &amp; Homing:</strong></p>
<ul>
<li>[ ] Endstop position changes work</li>
<li>[ ] Z endstop type changes work</li>
<li>[ ] Probe offsets apply</li>
<li>[ ] Sensorless homing toggle works</li>
</ul>
</li>
<li>
<p><strong>Config Sections:</strong></p>
<ul>
<li>[ ] Sections render correctly</li>
<li>[ ] Enable/disable works</li>
<li>[ ] Category toggles work</li>
<li>[ ] All/None buttons work</li>
</ul>
</li>
<li>
<p><strong>Include Files:</strong></p>
<ul>
<li>[ ] Adding includes works</li>
<li>[ ] Removing includes works</li>
<li>[ ] Enable/disable works</li>
<li>[ ] Presets add correctly</li>
</ul>
</li>
<li>
<p><strong>Secondary MCUs:</strong></p>
<ul>
<li>[ ] Adding presets works</li>
<li>[ ] Uploading configs works</li>
<li>[ ] Connection types work</li>
<li>[ ] Functions panel works</li>
<li>[ ] Generated output is correct</li>
</ul>
</li>
<li>
<p><strong>Output:</strong></p>
<ul>
<li>[ ] Generation creates valid config</li>
<li>[ ] Download works</li>
<li>[ ] Editing output works</li>
</ul>
</li>
</ol>
<h3>Cross-Browser Testing</h3>
<p>Test in:</p>
<ul>
<li>Chrome/Chromium</li>
<li>Firefox</li>
<li>Safari</li>
<li>Edge</li>
</ul>
<h3>Mobile Testing</h3>
<ul>
<li>Verify responsive layout</li>
<li>Test touch interactions</li>
</ul>
<hr>
<h2>Submitting a Pull Request</h2>
<h3>Before Submitting</h3>
<ol>
<li>Test your changes thoroughly</li>
<li>Update documentation if needed</li>
<li>Keep commits focused and well-described</li>
</ol>
<h3>PR Process</h3>
<ol>
<li>Push your branch to your fork</li>
<li>Open a PR against <code>main</code></li>
<li>Describe your changes:
<ul>
<li>What does this PR do?</li>
<li>Why is this change needed?</li>
<li>How was it tested?</li>
</ul>
</li>
<li>Wait for review</li>
</ol>
<h3>PR Guidelines</h3>
<ul>
<li><strong>Small PRs are better</strong> - easier to review</li>
<li><strong>One feature per PR</strong> - don't bundle unrelated changes</li>
<li><strong>Include screenshots</strong> - for UI changes</li>
<li><strong>Update the roadmap</strong> - if completing a planned feature</li>
</ul>
<hr>
<h2>Questions?</h2>
<ul>
<li>Open an issue for questions</li>
<li>Contact: <a href="https://kanrog.github.io/">kanrog.github.io</a></li>
<li>Join the discussion in issues/PRs</li>
</ul>
<hr>
<h2>Recognition</h2>
<p>Contributors will be recognized in the project. Thank you for helping make this tool better!</p></body></html><!--EndFragment-->
</body>
</html># How to Contribute

The Fairline Klipper Config Generator is an open-source project that welcomes contributions from the community.

---

## Ways to Contribute

### 🐛 Report Issues

Found a bug? Let us know!

1. Go to [[Issues](https://github.com/Kanrog/klipper-config-generator/issues)](https://github.com/Kanrog/klipper-config-generator/issues)
2. Click "New Issue"
3. Describe the problem:
   - What board/config you selected
   - What you expected to happen
   - What actually happened
   - Browser and OS version

### 💡 Suggest Features

Have an idea to improve the tool?

1. Check existing issues to avoid duplicates
2. Open a new issue with the "enhancement" label
3. Describe:
   - The feature you want
   - Why it would be useful
   - How it might work

### 📄 Add Board Configs

Have a working config for a board that's not in the list?

See [[Adding Board Configs]] for detailed instructions.

### 🛠️ Fix Bugs or Add Features

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

---

## Development Setup

### Prerequisites

- Git
- A web browser
- (Optional) A local web server for testing

### Getting the Code

```bash
git clone https://github.com/Kanrog/klipper-config-generator.git
cd klipper-config-generator
```

### Running Locally

**Option 1: Direct file access**
Open `index.html` in your browser.

Note: Some features may not work due to CORS restrictions when loading configs.

**Option 2: Local server (recommended)**

Using Python:
```bash
# Python 3
python -m http.server 8000

# Then open http://localhost:8000
```

Using Node.js:
```bash
npx serve
```

### Project Structure

```
klipper-config-generator/
├── index.html          # Main HTML file
├── app.js              # All application logic
├── README.md           # Project readme
├── fairline_logo.png   # Logo image
└── config-examples/    # Board configuration files
    ├── generic-bigtreetech-skr-mini-e3-v3.0.cfg
    ├── generic-bigtreetech-octopus-v1.1.cfg
    └── ...
```

---

## Code Overview

### app.js Structure

The main JavaScript file contains:

**Global Data:**
```javascript
window.currentConfigData = {
    raw: '',           // Original config text
    sections: [],      // Parsed sections
    fileName: '',      // Current file name
    driverCount: 0,    // Detected driver count
    saveConfigBlock: '',// SAVE_CONFIG section
    defaultValues: {}, // Extracted defaults
    includes: [],      // Include files
    secondaryMcus: []  // Secondary MCU configs
};
```

**Constant Definitions:**
- `INCLUDE_PRESETS` - Common include files
- `MCU_FUNCTIONS` - What each MCU type can control
- `SECONDARY_MCU_PRESETS` - Preset secondary boards
- `KINEMATICS` - Supported kinematics types

**Key Functions:**

| Function | Purpose |
|----------|---------|
| `processConfig()` | Parse uploaded/selected config |
| `parseConfigSections()` | Extract sections from config text |
| `renderSectionCheckboxes()` | Build the section UI |
| `generate()` | Create output config |
| `applyLineModifications()` | Apply user settings to config lines |
| `generateSecondaryMcuBlocks()` | Create secondary MCU config |

---

## Coding Guidelines

### JavaScript Style

- Use `const` and `let`, not `var`
- Use template literals for string building
- Add comments for complex logic
- Keep functions focused and small

### HTML/CSS

- Keep styles in the `<style>` block in `index.html`
- Use CSS variables for colors (defined in `:root`)
- Maintain responsive design breakpoints

### Config Files

- Follow Klipper's config format exactly
- Include helpful comments
- Use consistent indentation (spaces, not tabs)

---

## Testing Your Changes

### Manual Testing Checklist

1. **Board Selection:**
   - [ ] Select different boards
   - [ ] Search/filter works
   - [ ] Upload custom config works

2. **Printer Setup:**
   - [ ] All kinematics types work
   - [ ] Bed dimensions apply correctly
   - [ ] Z motor count changes work
   - [ ] Driver warnings appear when needed

3. **Endstops & Homing:**
   - [ ] Endstop position changes work
   - [ ] Z endstop type changes work
   - [ ] Probe offsets apply
   - [ ] Sensorless homing toggle works

4. **Config Sections:**
   - [ ] Sections render correctly
   - [ ] Enable/disable works
   - [ ] Category toggles work
   - [ ] All/None buttons work

5. **Include Files:**
   - [ ] Adding includes works
   - [ ] Removing includes works
   - [ ] Enable/disable works
   - [ ] Presets add correctly

6. **Secondary MCUs:**
   - [ ] Adding presets works
   - [ ] Uploading configs works
   - [ ] Connection types work
   - [ ] Functions panel works
   - [ ] Generated output is correct

7. **Output:**
   - [ ] Generation creates valid config
   - [ ] Download works
   - [ ] Editing output works

### Cross-Browser Testing

Test in:
- Chrome/Chromium
- Firefox
- Safari
- Edge

### Mobile Testing

- Verify responsive layout
- Test touch interactions

---

## Submitting a Pull Request

### Before Submitting

1. Test your changes thoroughly
2. Update documentation if needed
3. Keep commits focused and well-described

### PR Process

1. Push your branch to your fork
2. Open a PR against `main`
3. Describe your changes:
   - What does this PR do?
   - Why is this change needed?
   - How was it tested?
4. Wait for review

### PR Guidelines

- **Small PRs are better** - easier to review
- **One feature per PR** - don't bundle unrelated changes
- **Include screenshots** - for UI changes
- **Update the roadmap** - if completing a planned feature

---

## Questions?

- Open an issue for questions
- Contact: [[kanrog.github.io](https://kanrog.github.io/)](https://kanrog.github.io/)
- Join the discussion in issues/PRs

---

## Recognition

Contributors will be recognized in the project. Thank you for helping make this tool better!