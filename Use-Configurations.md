**In case you use 1 instance:**

<details>
<summary>Show / Hide</summary>
<br />

- Download and unzip configurations files [here](https://github.com/Guilouz/Klipper-Flsun-Speeder-Pad/archive/refs/heads/main.zip).

- Go to your Mainsail Web interface then click on `Machine` tab.

- Then upload `KlipperScreen.conf`, `printer.cfg`, `macros.cfg`, `neopixels.cfg`, `adxl345_pico.cfg`, `adxl345_fysetc.cfg` and `adxl345_flsun.cfg` files located in `Configurations` directory according to your printer.

- Restart Speeder Pad and printer to take effect.

</details>

<br />

**In case you use more than 1 instance:**

<details>
<summary>Show / Hide</summary>
<br />

- Download and unzip configurations files [here](https://github.com/Guilouz/Klipper-Flsun-Speeder-Pad/archive/refs/heads/main.zip).

- Go to your Mainsail Web interface then click on `Machine` tab.

- Then upload `KlipperScreen.conf`, `printer.cfg`, `macros.cfg`, `neopixels.cfg`, `adxl345_pico.cfg`, `adxl345_fysetc.cfg` and `adxl345_flsun.cfg` files located in `Configurations` directory according to your printer.

- Open the `KlipperScreen.conf` file and edit it to enable multiple instance by removing the `#` symbols like this:

  <img src="https://user-images.githubusercontent.com/12702322/197651386-5a33d848-0416-421a-871f-c25288c84d4d.jpg" width="700">

- Go to the Mainsail settings (gear at the top right of the interface) and select `PRINTERS` tab.

- Add as many printers as you have installed instances of Klipper/Moonraker by adding the IP address of your Speeder Pad and the port of each instance (The same IP addresses and ports obtained after installing Moonraker) like this:

  <img src="https://user-images.githubusercontent.com/12702322/197652480-330ed03f-4820-4507-a0e1-755ce286ea44.jpg" width="700">

- You can now select `Printers` on left tab and switch to others printers.

- You need to upload `printer.cfg`, `macros.cfg`, `neopixels.cfg`, `adxl345_pico.cfg`, `adxl345_fysetc.cfg` and `adxl345_flsun.cfg` files for each printer.

- Open `printer.cfg` file, find `[save_variables]` and `[virtual_sdcard]` sections and edit paths for each configured printer:

**For 1st printer:**

```
[save_variables]
filename: ~/printer_1_data/config/variables.cfg

[virtual_sdcard]
path: ~/printer_1_data/gcodes
```

**For 2nd printer:**

```
[save_variables]
filename: ~/printer_2_data/config/variables.cfg

[virtual_sdcard]
path: ~/printer_2_data/gcodes
```

**For 3rd printer:**

```
[save_variables]
filename: ~/printer_3_data/config/variables.cfg

[virtual_sdcard]
path: ~/printer_3_data/gcodes
```

**Note:** Changes in the `KlipperScreen.conf` file only have an effect on the first configured printer, it's not needed on others.

- Restart Speeder Pad and printer to take effect.

**Note:** You can select printer you want at startup on the screen. You can also enable `default_printer` setting in `KlipperScreen.conf` to start directly on printer you want and switch to others with shuffle button on the left side.
