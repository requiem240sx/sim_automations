# Sim Automations

## Purpose

Sim Automations is a modular Python project that automates configuration of simulation racing setups across multiple applications. The project helps users switch between different racing styles (grip racing vs. drift) and display options (TV vs. VR headset) by selecting pre-configured presets in various sim racing applications.

Automation scripts for sim racing setup configurations, using PyAutoGUI and PyWinAuto for GUI automation across JoyToKey, Fanatec Control Panel, Fanalab, and Content Manager.

## Architecture

1. **Modularity**: Each application has its own script that can be used independently
2. **Command-line driven**: Scripts accept arguments to specify which presets to use
3. **Orchestration**: A main script coordinates calls to the application-specific scripts
4. **Flexibility**: Users can create shortcuts with specific arguments for different scenarios

Core applications:
- **JoyToKey**: Handles button mapping for different steering wheels
- **Fanatec Control Panel**: Manages force feedback and wheel settings
- **Fanalab**: Controls game-specific profiles
- **Content Manager**: Configures Assetto Corsa game settings

Key files:
- **main.py**: Orchestrates calls to application-specific scripts
- **joytokey.py**: Selects presets in JoyToKey for button mapping
- **fanatec_control_panel_preset.py**: Sets force feedback profiles in Fanatec Control Panel
- **fanalab.py**: Selects game profiles in Fanalab
- **cm_presets.py**: Configures Content Manager/Assetto Corsa settings
- **CMPreset_to_ACINI_converter.py**: Utility for converting Content Manager presets to Assetto Corsa INI

## Conventions

- **Imports**: Standard library first, then third-party, then local modules
- **Formatting**: 4-space indentation, 120 character line limit
- **Types**: Use type hints for function parameters and return values
- **Naming**: snake_case for variables and functions; CamelCase for classes; UPPERCASE for constants
- **Error Handling**: Use try/except blocks for GUI interactions that may fail
- **Documentation**: Docstrings for modules and functions, inline comments for complex operations
- **GUI Automation**: Always include timing delays between actions to ensure reliability

When contributing:
1. **Maintain modularity** when implementing new features
2. **Preserve backward compatibility** with existing scripts and shortcuts
3. **Follow existing patterns** when adding new application integrations
4. **Consider the user experience** for both developers and end users

Technical considerations:
1. **UI Automation**: Scripts use pywinauto and pyautogui for GUI interaction
2. **Configuration**: Currently uses command-line arguments but may benefit from config files
3. **Error Handling**: Need robust handling for applications that don't respond
4. **Portability**: Scripts should work on Windows machines with varying display setups
5. **Performance**: Scripts should execute quickly to minimize setup time
6. **Usability**: Consider developers and non-technical end users

## Development Commands

```bash
# Run main script
python main.py
# Run specific module
python <module_name>.py

python joytokey.py "Assetto Corsa - GT"
python fanatec_control_panel_preset.py 2
python .\fanalab.py "Assetto Corsa" "Grip-V2"
```

### Testing & Validation

```bash
```

## Boundaries & Gotchas

1. Don't convert to a monolithic application
2. Don't remove the ability to run individual scripts independently
3. Don't over-engineer solutions beyond the project's scope
4. Don't introduce dependencies that would make installation difficult

This project interfaces with external applications through GUI automation - changes to those applications may require updates to the automation scripts.
