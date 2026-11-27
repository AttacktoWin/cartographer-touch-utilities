# Cartographer Touch Utilities

This is a suite of klipper macros designed for use with Klipper Toolchanger with the Cartographer probe in touch mode.
The suite currently contains the following helpers
- `SET_Z_OFFSET_TOUCH` - a macro called in your `PRINT_START` to set a z-offset for the print based on the difference between the `gcode_z_offset` of the current tool and the result of a touch probe at the current level of heatsoaking
- `CARTOGRAPHER_SET_NOZZLE_TEMP_OFFSET` - a calibration routine macro along with a few macros to call during the print lifecycle to account for thermal expansion between touch probe and printing temperatures

## Setup 

1. Download the config files for the helpers you want to use to your printer and include them in your printer config. You'll need to have a printer setup with a flavour of Klipper Toolchanger with a Cartographer probe mounted between 2.6-3mm above the nozzles of your tools. Setup the scan and touch models of your Cartographer according to the [official Cartographer docs](https://docs.cartographer3d.com/) using whatever tool you'd like for calibration.
2. For each of your tools, calibrate their `gcode_z_offset` by doing a scan home then calling `CARTOGRAPHER_TOUCH_PROBE`. The result of the probe should be set as the `gcode_z_offset` in the tool's config. Note: this includes T0 as tool z_offsets are now relative to the kinematic 0 set by the scan home.
3. In your `PRINT_START`, ensure you do a scan home for Z. This ensures that the correct baseline is used as mentioned above. After picking up the initial printing tool, you can call `SET_Z_OFFSET_TOUCH`. This will set the tool's temperature to 150°C, do a touch probe, then set the z offset for the print to the difference between the result of the probe and the `gcode_z_offset` of the current tool. It's assumed that this difference is consistent across all tools due to thermal expansion in the gantry and frame from heatsoaking. After calling the macro, ensure the tool is heated up to printing temperature before the end of your `PRINT_START`
4. If you want to use the thermal expansion helper you'll need to do the following calibration steps:
     1. Add a `[save_variables]` section to your printer config. You'll need to specify a `filename` within this section such as `filename: ~/printer_data/config/variables.txt`
     2. In your Cartographer config, temporarily add `UNSAFE_max_touch_temperature: 250` in the `[cartographer touch]` section. If that section doesn't already exist, create it. `FIRMWARE_RESTART` to load the new config.
     3. Heatsoak your printer, home, QGL, then for each tool that may start a print, pick up the tool and run `CARTOGRAPHER_CALIBRATE_NOZZLE_TEMP_OFFSET`. This will run through the thermal expansion calibration cycle and you can verify that a coefficient was written to your variables file for the extruder.
     4. Remove the `UNSAFE_max_touch_temperature` line from your Cartographer config.
     5. In your `PRINT_START` after calling `SET_Z_OFFSET_TOUCH`, call `CARTOGRAPHER_SET_NOZZLE_TEMP_OFFSET`. This macro uses the coefficient for the currently selected tool and modifies the z-offset based on how much the nozzle expands between probing and printing temperatures. In your `PRINT_END`, call both `CARTOGRAPHER_REMOVE_NOZZLE_TEMP_OFFSET` and `CARTOGRAPHER_SET_NOZZLE_TEMP_OFFSET RESET=True` to reset state variables to 0. `FIRMWARE_RESTART` to load up the new config.
     6. Start a print and watch the first layer, you can change the amount of squish applied by the thermal expansion helper by modifying the `variable_cartographer_touch_expansion_multiplier` at the top of the config file. A higher multiplier will result in less squish as the nozzle is moved higher, a lower multiplier will result in more squish as the nozzle isn't moved as high.
5. If you ever change nozzles or rebuild a tool, you'll need to redo step 2 and 4.3 for that specific tool. Since the `gcode_z_offset` values for each tool is relative to the scan home instead of relative to T0, you won't need to redo offsets for any other tool.

## Uninstalling

Remove the macros from your `PRINT_START` and `PRINT_END`, remove any `[include]` limes referring to the config files from here, remove the config files from your printer, then `FIRMWARE_RESTART`.
