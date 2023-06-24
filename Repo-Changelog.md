**24/06/2023:**
  - Added Wiki for more visibilities.
  - Added configurations files for V400 and MKS Nano V3.0/V3.1.
  - Updated macros.cfg files.

**22/05/2023:**
  - Updated macros.cfg files to support new PID menu on KlipperScreen.

**17/04/2023:**
  - Improved all files.
  - Added support for FLSUN ADXL.

**15/03/2023:**
  - Replace FLSUN restoration image file by new V1.2.

**12/03/2023:**
  - Improve Gcode Arc support.

**05/03/2023:**
  - Updated macros files to load default Bed Mesh at startup.

**19/02/2023:**
  - Fixed "default" bed mesh in START_PRINT macro.

**18/02/2023:**
  - Fixed V400 Hotend LED for some configuration files
  - Fixed Z-Offset in configuration files

**17/02/2023:**
  - Updated all configuration files so that they are in line with the new version of KlipperScreen. **All your files need to be replaced with the new ones**
  - New version of KlipperScreen which now allows to calibrate the Z-Offset and apply a safety Gcode Offset of 2mm before starting the first print
  - Added configuration files for Super Racer with BigTreetech SKR 2.0 Rev A and Rev B
  - Added new section to fix Shutdown button in Mainsail
  - Improved 'Calibrate your Printer' section for new changes
  - Added Start / End Gcode for Simplify3D

**10/02/2023:**
  - Added new section to fix Shutdown button in Mainsail (need to have latest update of Moonraker)

**30/12/2022:**
  - Fixed bad character in `printer.cfg` files for Super Racer

**24/12/2022:**
  - Updated `macros.cfg` file ([gcode_macro START_PRINT])

**16/12/2022:**
  - Fixed Start Gcode for PrusaSlicer / SuperSlicer (Thanks to Julien Geffray)
  - Changed Hotend preheat to 150C° instead of 100C° in START_PRINT macro

**13/12/2022:**
  - Fixed delete `.gitconfig` file before installing Kiauh in [Delete Flsun Builds](#delete-flsun-builds) section

**12/12/2022:**
  - Updated `macros.cfg` file ([gcode_macro START_PRINT]) for latest Klipper changes with gcode_arcs
  - Added how to add camera support on Speeder Pad screen in [Improve Webcams Support](#improve-webcams-support) section
  - Updated `KlipperScreen.conf` file to support camera url

**11/12/2022:**
  - Changes in [Install Official Builds (1 instance)](#install-official-builds-1-instance) & [Install Official Builds (3 instances)](#install-official-builds-3-instances) sections to install Klipper with Python 3.x as recommended
  - Added new section to [Update V400 Motherboard Firmware (BigTreeTech SKR 3.0)](#update-v400-motherboard-firmware-bigtreetech-skr-30)
  - Added new BigTreeTech SKR 3.0 config files for V400