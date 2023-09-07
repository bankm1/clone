By default, Root access is not allowed on Speeder Pad. To enable it, follow these instructions to restore OS image file:

Note: A microSD card of at least 32 GB is required.

- Download this restoration image and unzip it: <a href="https://drive.google.com/file/d/11FraKdFJ5tIX5uzo8qZxaVx9p5Q_Lzoa/view?usp=share_link" target="_blank">Speeder Pad Restoration Image V1.2</a>

  ⚠ **Latest V1.4 image no longer allows SSH access, please use V1.2**

- Download and install Raspberry Pi Imager here: https://www.raspberrypi.com/software/

- Launch Raspberry Pi Imager:

  <img src="https://user-images.githubusercontent.com/12702322/194968538-4aa44d04-9965-4a57-88c0-99a5deed1670.png">

- Select `Speeder_Pad_V1.2_Restoration-230303.xz` image file as `Operating System` by selecting `Use custom`.

- Select your microSD card as `Storage`.

- Then click `Write`.

- Once the image is written, turn off Speeder Pad if is on and remove all devices plugged into the USB ports.

- Insert microSD card in Speeder Pad and turn on it.

- A loading bar should appear:

  <img src="https://user-images.githubusercontent.com/12702322/196795418-12e3064a-59bd-4bfe-b326-036553e77808.png" width="700">

- And wait until the bar is fully charged and green, this may take several minutes (10/15 minutes):

  <img src="https://user-images.githubusercontent.com/12702322/196795445-4f680693-a39d-4f79-a605-bb0b380cf57c.png" width="700">

- When it's done, turn off Speeder Pad and remove the microSD card.

- Turn Speeder Pad back on, it should start normally and arrive on KlipperScreen splashscreen.

- Wait until KlipperScreen show a connection error message on the Speeder Pad and go to `Menu` --> `Network` and connect it to your WiFi network.

- Once connected, restart the Speeder Pad for the connection to take effect.

- You can now connect to SSH with this login: 
    ```
    user: pi
    password: flsun
    ```
