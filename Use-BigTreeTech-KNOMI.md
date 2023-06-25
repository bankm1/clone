KNOMI is a mini round screen designed specifically for Klipper running 3D printers, offering users a unique and personalized way to monitor their printer's operation. The screen displays important information through KNOMI UI, such as heated bed temperature, nozzle temperature, leveling status, printing progress, etc...

I have made a Custom firmware for KNOMI for FLSUN V400.
It include customized UI and a fix (from Surion79) to avoid errors with G28 and homing override.

<img src="https://github.com/Guilouz/Klipper-Flsun-Speeder-Pad/assets/12702322/d083e8e4-6af1-4ad9-8140-fd973c7f7064" width="440">
<img src="https://github.com/Guilouz/Klipper-Flsun-Speeder-Pad/assets/12702322/9a332a88-3189-41e8-8138-78b5d05eb2be" width="440">



## Needed

* KNOMI available here : https://biqu.equipment/products/bigtreetech-knomi-v1-0
* USB Type-C to USB-A cable to flash it and if you want to power it via USB
* Cable and Dupont male female connectors if you want to power it on motherboard
* V400 Fan Cover for KNOMI if you want to install it to the Hotend: [Printables](https://www.printables.com/model/495528-flsun-v400-fan-cover-for-bigtreetech-knomi)
* Stand for KNOMI if you just want to install it somewhere else: [Printables](https://www.printables.com/model/511015-bigtreetech-knomi-stand)
* Custom Firmware available here: [Printables](https://files.printables.com/media/prints/495528/other_files/4056681_43d93ad0-c82f-49af-8325-1fe7c8cea9a0/knomi-flsun-v400-custom-ui.zip?_gl=1*1g6vyif*_ga*NTU1Nzc2NjUuMTY4NDMzNzc5Mg..*_ga_3HK7B7RT5V*MTY4NzcwMzM2My4xMzQuMS4xNjg3NzA0NDQyLjAuMC4w#_ga=2.63490223.1207817816.1686994039-55577665.1684337792)

## Flash Firmware

* First it's necessary to install [Visual Studio Code](https://code.visualstudio.com/download) software.
* Once installed, launch it and click on `Extensions` icon (1) on the left:

  ![image](https://github.com/Guilouz/Klipper-Flsun-Speeder-Pad/assets/12702322/1ec62523-fe27-4163-adb8-9b2b56f7b781)

* Type `platformio` in the search field (2) and click `Install` (3) on `PlatformIO IDE` extension.

<br /><br />
You can find more info about KNOMI here: https://bigtreetech.github.io/docs/KNOMI.html