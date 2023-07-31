To upgrade to official builds, it's necessary to uninstall the existing builds by following these instructions:

- In the SSH command prompt window, enter the following command to install Kiauh:
    ```
    cd ~ && git clone https://github.com/th33xitus/kiauh.git
    ```
- Launch Kiauh by entering this command:
    ```
    ./kiauh/kiauh.sh
    ```
- This window should appear:

<img width="1302" alt="remove1" src="https://user-images.githubusercontent.com/12702322/225440262-79329b4c-b4ad-4199-9534-7003a701c82c.png">

- Enter in `3) [Remove]` menu by typing `3` then `Enter`:

<img width="1302" alt="remove2" src="https://user-images.githubusercontent.com/12702322/225440293-56ccef51-b580-4f92-aaad-459980b8a22f.png">

- Remove `10) [MJPG-Streamer]` by typing `10` then `Enter` (you will need to enter your user password).

- Remove `7) [KlipperScreen]` by typing `7` then `Enter`.

- Remove `3) [Mainsail]` by typing `3` then `Enter`.

- Remove `2) [Moonraker]` by typing `2` then `Enter`.

- When it's done, remove `1) [Klipper]` by typing `1` then `Enter`.

- When it's done, go back to main menu by typing `B` then `Enter`.

- Exit Kiauh by typing `Q` then `Enter`.

- Enter the following commands (one at a time):
    ```
    sudo rm -rf ~/.moonraker_database_1 && rm -rf ~/.moonraker_database_2 && rm -rf ~/.moonraker_database_3
    ```
    ```
    sudo rm -rf ~/klipper_config && rm -rf ~/klipper_logs && rm -rf ~/moonraker-timelapse
    ```
    ```
    sudo rm ~/savedVariables1.cfg && rm ~/savedVariables2.cfg && rm ~/savedVariables3.cfg
    ```
    ```
    sudo rm -rf ~/.cache && rm -rf ~/.gnupg && rm -rf ~/.local && rm -rf ~/.config && rm -rf ~/.dbus && rm -rf ~/.gitconfig
    ```
