# How to Contribute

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