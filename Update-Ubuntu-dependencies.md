- In the SSH command prompt window, enter the following command to download updates list (you will need to enter your user password):
    ```
    sudo apt update
    ```
- Then this command to install all of them:
    ```
    sudo apt full-upgrade -y
    ```
- Then remove not needed dependencies if present (one command at a time):
    ```
    sudo apt autoremove
    ```
    ```
    sudo apt autoclean
    ```
    ```
    sudo apt clean
    ```
- And this command to reboot:
    ```
    sudo reboot
    ```
