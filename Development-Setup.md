Set up a local development environment to contribute to the Fairline Klipper Config Generator.

---

## Prerequisites

You'll need:
- **Git** - Version control
- **Web browser** - Chrome, Firefox, Safari, or Edge
- **Text editor** - VS Code, Sublime Text, or your preference
- **Local web server** (optional but recommended) - Python, Node.js, or similar

---

## Getting the Code

### Clone the Repository

```bash
git clone https://github.com/Kanrog/klipper-config-generator.git
cd klipper-config-generator
```

### Fork First (for contributions)

1. Go to [github.com/Kanrog/klipper-config-generator](https://github.com/Kanrog/klipper-config-generator)
2. Click **Fork** in the top right
3. Clone your fork:
   ```bash
   git clone https://github.com/YOUR_USERNAME/klipper-config-generator.git
   cd klipper-config-generator
   ```
4. Add upstream remote:
   ```bash
   git remote add upstream https://github.com/Kanrog/klipper-config-generator.git
   ```

---

## Project Structure

```
klipper-config-generator/
├── index.html              # Main HTML file - UI structure and styles
├── app.js                  # Application logic - all JavaScript
├── README.md               # Project documentation
├── LICENSE                 # GPL v3 license
├── fairline_logo.png       # Logo image
└── config-examples/        # Board configuration files
    ├── generic-bigtreetech-skr-mini-e3-v3.0.cfg
    ├── generic-bigtreetech-octopus-v1.1.cfg
    ├── sample-bigtreetech-ebb-canbus-v1.2.cfg
    └── ...
```

### Key Files

| File | Purpose |
|------|---------|
| `index.html` | Complete UI - HTML structure, CSS styles, modal dialogs |
| `app.js` | All application logic - parsing, generation, UI interactions |
| `config-examples/*.cfg` | Base configuration files for boards |

---

## Running Locally

### Option 1: Direct File Access

Simply open `index.html` in your browser:

```bash
# macOS
open index.html

# Linux
xdg-open index.html

# Windows
start index.html
```

⚠️ **Limitation**: Loading configs from `config-examples/` may fail due to CORS restrictions. Uploading custom configs will still work.

### Option 2: Python HTTP Server (Recommended)

```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

Then open [http://localhost:8000](http://localhost:8000)

### Option 3: Node.js

Using `serve`:
```bash
npx serve
```

Using `http-server`:
```bash
npx http-server
```

### Option 4: VS Code Live Server

1. Install the "Live Server" extension
2. Right-click `index.html`
3. Select "Open with Live Server"

---

## Code Overview

### Global State

```javascript
window.currentConfigData = {
    raw: '',              // Original config text
    sections: [],         // Parsed section objects
    fileName: '',         // Current file name
    driverCount: 0,       // Detected stepper driver count
    saveConfigBlock: '',  // SAVE_CONFIG section content
    savedValues: {},      // Values from SAVE_CONFIG
    defaultValues: {},    // Extracted default values
    includes: [],         // Include file entries
    secondaryMcus: []     // Secondary MCU configurations
};
```

### Important Constants

```javascript
// Include file presets
const INCLUDE_PRESETS = [...]

// What functions each MCU type can handle
const MCU_FUNCTIONS = {...}

// Preset secondary MCU boards
const SECONDARY_MCU_PRESETS = {...}

// Kinematics definitions
const KINEMATICS = {...}
```

### Key Functions

#### Config Loading
| Function | Purpose |
|----------|---------|
| `loadConfigFromRepo(fileName)` | Load config from config-examples/ |
| `handleFileUpload(event)` | Process uploaded .cfg file |
| `processConfig(text, fileName)` | Parse and initialize config data |
| `parseConfigSections(text)` | Extract sections from config text |

#### UI Rendering
| Function | Purpose |
|----------|---------|
| `renderSectionCheckboxes(sections)` | Build section checkbox UI |
| `renderIncludesUI()` | Build include files UI |
| `renderSecondaryMcusUI()` | Build secondary MCU UI |
| `updateDriverWarning()` | Show/hide driver count warning |

#### Config Generation
| Function | Purpose |
|----------|---------|
| `generate()` | Main generation function |
| `applyLineModifications(...)` | Apply settings to config lines |
| `generateAdditionalZMotors(...)` | Create extra Z stepper sections |
| `generateSecondaryMcuBlocks()` | Create secondary MCU config |

---

## Making Changes

### Modifying the UI

The UI is in `index.html`:

**CSS Variables** (line ~10):
```css
:root {
    --bg-primary: #1a1a1a;
    --accent: #F88701;        /* Fairline orange */
    --accent-secondary: #981FAC; /* Fairline purple */
    /* ... */
}
```

**HTML Structure**: Look for the panel you want to modify (search for `panel-title`).

### Modifying Logic

All JavaScript is in `app.js`:

**Adding a new include preset**:
```javascript
const INCLUDE_PRESETS = [
    { name: 'mainsail.cfg', description: 'Mainsail web interface macros' },
    // Add your new preset:
    { name: 'my_macros.cfg', description: 'My custom macros' },
];
```

**Adding a new MCU preset**:
```javascript
const SECONDARY_MCU_PRESETS = {
    'ebb36-v1.2': { ... },
    // Add your new preset:
    'my-board': {
        name: 'My Custom Board',
        mcuName: 'myboard',
        type: 'toolhead',
        connectionType: 'canbus',
        description: 'My custom toolhead board',
        defaultFunctions: {
            steppers: ['extruder'],
            fans: ['part_fan', 'hotend_fan'],
        }
    },
};
```

**Adding a new kinematics type**:
```javascript
const KINEMATICS = {
    cartesian: { ... },
    // Add your new type:
    my_kinematics: {
        name: 'My Kinematics',
        hint: 'Description of how it works',
        usesXYEndstops: true,
        usesDelta: false,
        klipperName: 'my_kinematics'
    },
};
```

### Adding Board Configs

1. Create your `.cfg` file following [[Adding Board Configs]] guidelines
2. Add to `config-examples/` folder
3. The board list populates automatically from GitHub API

---

## Testing

### Manual Testing Checklist

Before submitting changes, test:

- [ ] Board selection works (search, select, load)
- [ ] Custom upload works
- [ ] All kinematics types work
- [ ] Bed dimensions apply correctly
- [ ] Z motor count changes work
- [ ] Endstop settings apply
- [ ] Sensorless homing toggle works
- [ ] Section enable/disable works
- [ ] Include files add/remove/toggle
- [ ] Secondary MCUs add/configure/remove
- [ ] Generate produces valid config
- [ ] Download works
- [ ] Responsive layout works (resize window)

### Browser Testing

Test in multiple browsers:
- Chrome / Chromium
- Firefox
- Safari (if available)
- Edge

### Config Validation

Test generated configs are valid:
```bash
# If you have Klipper installed
~/klippy-env/bin/python ~/klipper/klippy/klippy.py --check your_config.cfg
```

---

## Git Workflow

### Creating a Feature Branch

```bash
# Make sure you're up to date
git checkout main
git pull upstream main

# Create feature branch
git checkout -b feature/my-new-feature
```

### Making Commits

```bash
git add .
git commit -m "Add feature: description of what you did"
```

Write clear commit messages:
- `Add feature: BLTouch offset visualization`
- `Fix: Sensorless homing pin not uncommented`
- `Update: SKR Mini E3 V3 pin mappings`

### Pushing Changes

```bash
git push origin feature/my-new-feature
```

### Creating a Pull Request

1. Go to your fork on GitHub
2. Click "Compare & pull request"
3. Fill in the PR template:
   - What does this change?
   - Why is it needed?
   - How was it tested?
4. Submit the PR

---

## Debugging Tips

### Console Logging

Add logging to understand flow:
```javascript
console.log('Sections parsed:', sections);
console.log('Current config data:', window.currentConfigData);
```

### Browser DevTools

- **Elements tab**: Inspect/modify HTML/CSS live
- **Console tab**: See errors and logs
- **Network tab**: Check if config files load
- **Sources tab**: Set breakpoints in app.js

### Common Issues

**Config doesn't load from repo**:
- CORS issue - use a local server
- Check Network tab for 404 errors
- Verify file exists in config-examples/

**Sections not rendering**:
- Check `parseConfigSections()` output
- Verify section regex matches your format
- Look for JavaScript errors in console

**Generated config is wrong**:
- Add logging in `generate()` function
- Check `applyLineModifications()` logic
- Verify settings object values

---

## Getting Help

- **Open an issue** for bugs or questions
- **Check existing issues** for similar problems
- **Join the discussion** in PR comments

---

## Code Style

### JavaScript
- Use `const` and `let`, avoid `var`
- Use template literals for strings with variables
- Add comments for complex logic
- Keep functions focused and reasonably sized

### CSS
- Use CSS variables for colors
- Follow existing naming conventions
- Maintain responsive breakpoints

### HTML
- Use semantic elements where appropriate
- Keep accessibility in mind
- Follow existing structure patterns