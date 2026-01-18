# Fairline Klipper Config Generator

Welcome to the **Fairline Klipper Config Generator** wiki! This tool helps you create Klipper configuration files for your 3D printer by providing a visual interface to customize settings based on your motherboard and hardware setup.

> ⚠️ **Work in Progress**: This tool is under active development. If you're new to Klipper, please wait for a stable release or use official Klipper documentation.

---

## Quick Links

- 🌐 [[Live Tool](https://kanrog.github.io/klipper-config-generator/)](https://kanrog.github.io/klipper-config-generator/)
- 📦 [[GitHub Repository](https://github.com/Kanrog/klipper-config-generator)](https://github.com/Kanrog/klipper-config-generator)
- 🐛 [[Report Issues](https://github.com/Kanrog/klipper-config-generator/issues)](https://github.com/Kanrog/klipper-config-generator/issues)

---

## Wiki Contents

### Getting Started
- [[Quick Start Guide]]
- [[Understanding the Interface]]
- [[Generating Your First Config]]

### Features
- [[Board Selection]]
- [[Printer Setup Options]]
- [[Endstops and Homing]]
- [[Config Sections]]
- [[Include Files]]
- [[Secondary MCUs]]

### Advanced Topics
- [[Multi-MCU Configurations]]
- [[Sensorless Homing Setup]]
- [[Multiple Z Motors]]
- [[Custom Board Configs]]

### Contributing
- [[How to Contribute]]
- [[Adding Board Configs]]
- [[Development Setup]]

---

## What Does This Tool Do?

Setting up Klipper requires a `printer.cfg` file that tells the firmware about your hardware. This tool simplifies that process by:

1. **Starting from a base config** - Select your motherboard from a list of supported boards
2. **Visual section management** - Enable/disable config sections with checkboxes
3. **Automatic adjustments** - Bed size, endstop positions, and probe offsets are calculated
4. **Multi-MCU support** - Add toolhead boards, expansion boards, or Raspberry Pi as secondary MCUs
5. **Include file management** - Easily add common includes like mainsail.cfg or macros.cfg

---

## Important Safety Notice

⚠️ **Always verify your configuration before use!**

- Check all pin assignments before powering motors or heaters
- Incorrect pins can damage your printer or cause fires
- Test carefully: home each axis individually, verify motor directions
- Heat components slowly and monitor temperatures
- Keep a fire extinguisher nearby when testing new configurations

---

## Support the Project

If you find this tool useful:
- ⭐ Star the repository on GitHub
- 🐛 Report bugs and issues
- 💡 Suggest new features
- 🤝 Contribute board configs or code improvements

---

*Created by Kanrog Creations*