KNOMI is a mini round screen designed specifically for Klipper running 3D printers, offering users a unique and personalized way to monitor their printer's operation. The screen displays important information through KNOMI UI, such as heated bed temperature, nozzle temperature, leveling status, printing progress, etc...

I have made a Custom firmware for KNOMI for FLSUN V400.
It include customized UI and a fix (from Surion79) to avoid errors with G28 and homing override.

<img src="https://github.com/Guilouz/Klipper-Flsun-Speeder-Pad/assets/12702322/d083e8e4-6af1-4ad9-8140-fd973c7f7064" width="440">
<img src="https://github.com/Guilouz/Klipper-Flsun-Speeder-Pad/assets/12702322/9a332a88-3189-41e8-8138-78b5d05eb2be" width="440">



## Needed

* KNOMI available here : https://biqu.equipment/products/bigtreetech-knomi-v1-0
* USB Type-C to USB-A cable compatible with data to flash it and if you want to power it via USB
* Cable and Dupont male female connectors if you want to power it on motherboard
* V400 Fan Cover for KNOMI if you want to install it to the Hotend: [Printables](https://www.printables.com/model/495528-flsun-v400-fan-cover-for-bigtreetech-knomi)
* Stand for KNOMI if you just want to install it somewhere else: [Printables](https://www.printables.com/model/511015-bigtreetech-knomi-stand)
* Custom Firmware available here: [Printables](https://files.printables.com/media/prints/495528/other_files/4056681_43d93ad0-c82f-49af-8325-1fe7c8cea9a0/knomi-flsun-v400-custom-ui.zip?_gl=1*1g6vyif*_ga*NTU1Nzc2NjUuMTY4NDMzNzc5Mg..*_ga_3HK7B7RT5V*MTY4NzcwMzM2My4xMzQuMS4xNjg3NzA0NDQyLjAuMC4w#_ga=2.63490223.1207817816.1686994039-55577665.1684337792)

## Flash Firmware

* First it's necessary to install [Visual Studio Code](https://code.visualstudio.com/download) software.
* Then, install [Git](https://git-scm.com/downloads/) tools.
* Once installed, launch `Visual Studio Code` and click on `Extensions` icon (1) on the left:

  ![image](https://github.com/Guilouz/Klipper-Flsun-Speeder-Pad/assets/12702322/1ec62523-fe27-4163-adb8-9b2b56f7b781)

* Type `platformio` in the search field (2) and click `Install` (3) on `PlatformIO IDE` extension.
* When it's done, quit and relaunch `Visual Studio Code` software.
* Click on the new `PlatformIO` icon appeared on the left and on `Pick a folder`:

  <img width="343" alt="Capture d’écran 2023-06-25 à 16 59 29" src="https://github.com/Guilouz/Klipper-Flsun-Speeder-Pad/assets/12702322/24dfa5c7-9cf8-404d-b101-8c489e73dbf9">


* Open Custom Firmware folder previously downloaded (English or French folder).
* A new window will open asking `Do you trust the authors of the files in this folder?`, answer `Yes, I trust the authors`.
* Then click on the bottom left on the `PlatformIO: Build` icon to compile firmware:

  <img width="299" alt="Capture d’écran 2023-06-25 à 17 16 46" src="https://github.com/Guilouz/Klipper-Flsun-Speeder-Pad/assets/12702322/168fbf57-0f5d-4b7e-a6ef-4ca362555ceb">

* When you have the message `SUCCESS` in Terminal, the firmware compiled successfully:

  <img width="600" alt="Capture d’écran 2023-06-25 à 17 18 47" src="https://github.com/Guilouz/Klipper-Flsun-Speeder-Pad/assets/12702322/ca5adab8-be8c-42f3-84e4-99303b37e28d">

* Now you can flash firmware on KNOMI by clicking on the icon `PlatformIO: Upload`:

  <img width="296" alt="Capture d’écran 2023-06-25 à 17 21 45" src="https://github.com/Guilouz/Klipper-Flsun-Speeder-Pad/assets/12702322/c5499281-724b-4349-9a6b-c592254d26dc">

* Then hold down the `BOOT` button on the KNOMI and connect it via USB to the computer. It is necessary to hold the button until the flash procedure detects the KNOMI.

* When the flash reaches 100% with the success message, you can unplug the KNOMI. It's now ready!

## How to use KNOMI

* To connect KNOMI to your WiFi network and set the host IP address, please follow this documentation: https://bigtreetech.github.io/docs/KNOMI.html#configuring-wifi

* Go to your Mainsail Web interface then click on `Machine` tab.

* Open the `macros.cfg` file and add this macro:

    ```
    [gcode_macro _KNOMI_STATUS]
    variable_homing: False
    variable_probing: False
    gcode:
    ```

* With this macro, it is now possible to set the status wherever it's needed.

* To activate the Homing function of KNOMI, it's necessary to place this code on all your G28 commands such as:

    ```
    SET_GCODE_VARIABLE MACRO=_KNOMI_STATUS VARIABLE=homing VALUE=True
    G28
    SET_GCODE_VARIABLE MACRO=_KNOMI_STATUS VARIABLE=homing VALUE=False
    ```
* Here is the list of macros in which a G28 is present:

    ```
    START_PRINT
    END_PRINT
    CANCEL_PRINT
    Z_OFFSET_CALIBRATION
    ENDSTOPS_CALIBRATION
    DELTA_CALIBRATION
    BED_LEVELING
    PID_BED
    PID_HOTEND
    ```

    **Note:** If you use `homing_override` function, it's not needed to replace all G28 commands, just place this code such as:

    ```
    [homing_override]
    gcode:
    ...
    SET_GCODE_VARIABLE MACRO=_KNOMI_STATUS VARIABLE=homing VALUE=True
    G28
    SET_GCODE_VARIABLE MACRO=_KNOMI_STATUS VARIABLE=homing VALUE=False
    ...
    ```

* The probe status must also be defined in `Z_OFFSET_CALIBRATION` macro such as:

    ```
    SET_GCODE_VARIABLE MACRO=_KNOMI_STATUS VARIABLE=homing VALUE=True
    PROBE_CALIBRATE
    SET_GCODE_VARIABLE MACRO=_KNOMI_STATUS VARIABLE=homing VALUE=False
    ```

* In `DELTA_CALIBRATION` macro such as:

    ```
    SET_GCODE_VARIABLE MACRO=_KNOMI_STATUS VARIABLE=homing VALUE=True
    DELTA_CALIBRATE
    SET_GCODE_VARIABLE MACRO=_KNOMI_STATUS VARIABLE=homing VALUE=False
    ```

* And in `BED_LEVELING` macro such as:

    ```
    SET_GCODE_VARIABLE MACRO=_KNOMI_STATUS VARIABLE=homing VALUE=True
    BED_MESH_CALIBRATE
    SET_GCODE_VARIABLE MACRO=_KNOMI_STATUS VARIABLE=homing VALUE=False
    ```

* Once done, click on `SAVE & RESTART` at the top right to save the file.

* KNOMI takes care of the rest.

<br /><br />
You can find more info about KNOMI here: https://bigtreetech.github.io/docs/KNOMI.html
