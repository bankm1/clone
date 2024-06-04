- In the SSH command prompt window, enter the following command to download installer script:
    ```
    curl -L https://raw.githubusercontent.com/Guilouz/Klipper-Flsun-Speeder-Pad/main/Downloads/sp_installer1.sh -o /home/pi/sp_installer1.sh
    ```
- Then this command to start the script:
    ```
    sudo bash /home/pi/sp_installer1.sh
    ```
- You will get asked to enter your current password for verification -> `flsun`.

- After completion, your Speeder Pad will restart.

- Reconnect to the SSH session and enter the following commands (one at time):
    ```
    tmux new -s jpd1
    ```
    ```
    sudo apt-get install network-manager -y
    ```
- The installation will hang on this message **`Processing triggers for systemd`** and will return an error **`Network error: Software caused connection abort`**, this is normal.

- Unplug and plug in the Speeder Pad and wait until KlipperScreen show a connection error message and go to `Menu` --> `Network` and reconnect it to your WiFi network.

- Reconnect to the SSH session again and enter the following commands (one at time):
    ```
    sudo mkdir -p /etc/NetworkManager/conf.d
    ```
    ```
    sudo nano /etc/NetworkManager/conf.d/any-user.conf
    ```
- In the editor paste this:
    ```
    [main]
    auth-polkit=false
    ```

    <img width="500" alt="Capture d’écran 2024-05-31 à 12 15 52" src="https://github.com/Guilouz/Klipper-Flsun-Speeder-Pad/assets/12702322/55d182c7-e498-47e7-9ab6-58a21583c50d">


- Then on your keyboard press the `Ctrl + X` keys to exit, `Y` to save and `Enter` to validate and save the file.

- Enter this command to reboot again:
    ```
    sudo reboot
    ```

- Wait until KlipperScreen show a connection error message on the Speeder Pad and go to `Menu` --> `Network` and reconnect it to your WiFi network.

- Enter this commands (one at time):
    ```
    sudo systemctl -q disable dhcpcd 2> /dev/null
    ```
    ```
    sudo systemctl -q stop dhcpcd 2> /dev/null
    ```
    ```
    sudo systemctl enable NetworkManager
    ```
    ```
    sudo systemctl -q --no-block start NetworkManager
    ```

- Enter this command to display the list of available WiFi networks:
    ```
    nmcli device wifi list
    ```

    <img width="821" alt="Capture d’écran 2024-05-31 à 12 18 16" src="https://github.com/Guilouz/Klipper-Flsun-Speeder-Pad/assets/12702322/c5986141-e2e9-4d79-aee9-80f0e1aff0de">


- And connect to your network with this command by replacing `Your_SSID` and `Your_Password`:
    ```
    nmcli device wifi connect "Your_SSID" password "Your_Password"
    ```
- You can check if you are properly connected with this command:
    ```
    nmcli device status
    ```

    <img width="429" alt="Capture d’écran 2024-05-31 à 12 20 43" src="https://github.com/Guilouz/Klipper-Flsun-Speeder-Pad/assets/12702322/8f336505-2673-45f7-828c-82ea0f8ad7cc">


- If all is ok, enter this command to download the second installer script:

    ```
    curl -L https://raw.githubusercontent.com/Guilouz/Klipper-Flsun-Speeder-Pad/main/Downloads/sp_installer2.sh -o /home/pi/sp_installer2.sh
    ```

- Then this command to start the script:
    ```
    sudo bash /home/pi/sp_installer2.sh
    ```
- You will get asked to enter your current password for verification -> `flsun`.

- After completion, your system is now ready.

- **At this stage, do not restart the Speeder Pad or you will lose SSH access.**

- Follow the [Delete Flsun Builds](https://github.com/Guilouz/Klipper-Flsun-Speeder-Pad/wiki/Delete-Flsun-Builds) section to delete Flsun builds and then [Install Official Builds (1 instance)](https://github.com/Guilouz/Klipper-Flsun-Speeder-Pad/wiki/Install-Official-Builds-(1-instance)) or [Install Official Builds (Multiple instances)](https://github.com/Guilouz/Klipper-Flsun-Speeder-Pad/wiki/Install-Official-Builds-(Multiple-instances)) section to install official builds.