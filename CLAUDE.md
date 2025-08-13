# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a ZMK (Zephyr Mechanical Keyboard) firmware configuration repository for Ergohaven keyboards. It contains board definitions, shield configurations, and keymap files for several keyboard models including K03, OP36, Velvet V3, and their variants with Russian language support.

## Build System

### Primary Build Tool
- **West**: ZMK uses the West build tool from the Zephyr project
- Build configurations are defined in `build.yaml`
- West manifest is located at `config/west.yml`

### Common Build Commands
Do not use build commands. Build will proceed only on github actions.

### Build Targets in build.yaml
Currently active builds are for the K03 keyboard series:
- `k03_left` - Left half with USB connection and ZMK Studio support
- `k03_right` - Right half (wireless)
- `k03_qube` - Dongle/receiver with screen support
- `k03_left_qube` - Left half configured for dongle connection

Most other keyboard configurations are commented out but available.

## Architecture

### Directory Structure
- `boards/arm/ergohaven/` - Main board definition for the nRF52840-based Ergohaven controller
- `boards/shields/` - Individual keyboard shield definitions
- `config/` - Keymap files (.keymap), configuration files (.conf), and layout definitions (.json)

### Key Components

#### Board Definition (`boards/arm/ergohaven/`)
- Based on Nordic nRF52840 microcontroller
- Defines hardware capabilities: USB, BLE, battery management, GPIOs
- Main files: `ergohaven.dts`, `ergohaven.zmk.yml`, pinctrl definitions

#### Shield Definitions (`boards/shields/<keyboard>/`)
- Each keyboard model has its own shield directory
- Key files per shield:
  - `<keyboard>.dtsi` - Common hardware definitions, matrix transform, encoders
  - `<keyboard>_left.overlay` - Left half GPIO matrix configuration  
  - `<keyboard>_right.overlay` - Right half GPIO matrix configuration
  - `<keyboard>_qube.overlay` - Dongle/receiver configuration with display
  - `<keyboard>_layout.dtsi` - Physical layout definition for ZMK Studio
  - `Kconfig.*` - Build configuration options

#### Keymaps (`config/`)
- `.keymap` files define key bindings and behaviors
- `.conf` files contain build-time configuration options
- `.json` files define physical layouts for ZMK Studio integration
- `keys_ru.h` - Russian language key definitions for multilingual layouts

### Keyboard Models
1. **K03** - Currently active development focus
2. **OP36** - 36-key split keyboard  
3. **Velvet V3** - Larger split keyboard with multiple variants
4. **Velvet V3 UI** - Version with additional UI features
5. **Qube** - Standalone dongle/receiver with display

### Special Features
- **ZMK Studio Integration**: Many configurations include `studio-rpc-usb-uart` snippet for live configuration editing
- **Multilingual Support**: Russian language variants (`*_ruen`) with Cyrillic character support
- **Dongle/Receiver Support**: Qube configurations provide wireless receiver functionality with display
- **Rotary Encoder Support**: Multiple encoders per keyboard for volume/navigation control

### Dependencies
External ZMK modules are pulled via West:
- `zmk-pmw3610-driver` - Trackball support
- `prospector-zmk-module` - Additional features
- `zmk-dongle-screen` - Display support for dongles

## Development Workflow

1. **Modifying Keymaps**: Edit files in `config/<keyboard>.keymap`
2. **Hardware Changes**: Modify shield overlays in `boards/shields/<keyboard>/`
3. **Adding New Keyboards**: Create new shield directory with required files
4. **Build Configuration**: Update `build.yaml` to include/exclude specific builds
5. **Testing**: Use ZMK Studio with `studio-rpc-usb-uart` configurations for live testing

## File Patterns

- `.dtsi` - Device tree include files (hardware definitions)
- `.overlay` - Device tree overlay files (specific configurations)
- `.keymap` - ZMK keymap definitions
- `.conf` - Configuration files
- `.json` - Layout definitions for ZMK Studio