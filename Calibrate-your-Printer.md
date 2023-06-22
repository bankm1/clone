This calibrations can be done by Mainsail Interface with Macros or on Speeder Pad directly.

- Calibrate your extruder by calculing Rotation Distance (see this documentation : <a href="https://www.klipper3d.org/Rotation_Distance.html" target="blank">Rotation Distance | Klipper</a>)

- Calibrate Z-OFFSET with `Z_OFFSET_CALIBRATION` macro.

  - :warning: The leveling sensor must be connected for this operation !

  - This function performs a palpation on the bed, then raises the hotend and starts the manual adjustment function:

    <img src="https://user-images.githubusercontent.com/12702322/219629680-28b7180f-5293-4198-9ac6-2da4fea12d1e.png" width="400">
    
  - Then remove the leveling sensor and using a piece of "copy machine paper" between the bed and the nozzle, adjust the height of the Z until you feel a little friction when pushing the paper back and forth. This helps determine the actual distance between the nozzle and the bed.
    
    Note: Prefer to use the buttons in the `ADVANCED` section, they are more precise and this could prevent the nozzle from forcing on the bed.
  
  - Once these steps are completed, you can click on `ACCEPT` to validate the Z-Offset measurement.
  
  - It's necessary to save the configuration by clicking on the `SAVE` macro.

- Calibrate ENDSTOPS with `ENDSTOPS_CALIBRATION` macro and save the configuration by clicking on the `SAVE` macro.

- Start DELTA CALIBRATION with `DELTA_CALIBRATION` macro and save the configuration by clicking on the `SAVE` macro.

  - :warning: The leveling sensor must be connected for this operation !

- Start BED LEVELING with `BED_LEVELING` macro and save the configuration by clicking on the `SAVE` macro.

  - :warning: The leveling sensor must be connected for this operation !

- Start BED PID with `PID_BED_65` macro and save the configuration by clicking on the `SAVE` macro.

- Start HOTEND PID with `PID_HOTEND_220` macro and save the configuration by clicking on the `SAVE` macro.

- After all the calibrations done, I recommend to apply a Safety Offset of 2 mm via the `SECURITY_OFFSET` macro.

  This could prevent the nozzle from scratching or sinking on the bed in the event of an incorrect adjustment of the Z-Offset.
  
- After performing all printer calibrations, then start a print and adjust the first layer using babysteps via the `Adjustments` button in KlipperScreen or via the `Headline` section in Mainsail:

  <img src="https://user-images.githubusercontent.com/12702322/219790848-3df39a8d-f5e8-4d1b-97bf-976226c09b20.png" width="400">

- :warning: Don't save the Z-Offset value, a macro save automatically this value in the variables.cfg file and reload it automatically when Klipper starts:

  <img src="https://user-images.githubusercontent.com/12702322/219791279-35edfc40-e84c-4f77-a7e7-993d28d28dec.png" width="400">

- You can find a test STL to print to fit your first layer here: <a href="https://github.com/Guilouz/Klipper-Flsun-Speeder-Pad/raw/main/Downloads/First_Layer_Test.stl">First_Layer_Test.stl</a>

- To adjust Pressure Advance, see documentation here: <a href="https://www.klipper3d.org/Pressure_Advance.html" target="blank">Pressure Advance | Klipper</a>
