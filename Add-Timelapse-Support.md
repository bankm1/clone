- To use Timelapse function, see documentation here: <a href="https://github.com/mainsail-crew/moonraker-timelapse/blob/main/docs/configuration.md" target="blank">Moonraker Timelapse | Mainsail</a>
  - PDF with settings can be found here: [Instructions for timelapse (corrected).pdf](https://github.com/Guilouz/Klipper-Flsun-Speeder-Pad/files/9842081/Instructions.for.timelapse.corrected.pdf)

- In the SSH command prompt window, enter the following commands (one at a time):

- **In case you use 1 instance:**

<details>
<summary>Show / Hide</summary>
<br />

```
cd ~ && git clone https://github.com/mainsail-crew/moonraker-timelapse.git
```
```
ln -sf "/home/pi/moonraker-timelapse/component/timelapse.py" "/home/pi/moonraker/moonraker/components/timelapse.py"
```
```
ln -sf "/home/pi/moonraker-timelapse/klipper_macro/timelapse.cfg" "/home/pi/printer_data/config/timelapse.cfg"
```
```
sudo reboot
```

</details>

- **In case you use 3 instances:**
<details>
<summary>Show / Hide</summary>
<br />

```
cd ~ && git clone https://github.com/mainsail-crew/moonraker-timelapse.git
```
```
ln -sf "/home/pi/moonraker-timelapse/component/timelapse.py" "/home/pi/moonraker/moonraker/components/timelapse.py"
 ```
```
ln -sf "/home/pi/moonraker-timelapse/klipper_macro/timelapse.cfg" "/home/pi/printer_1_data/config/timelapse.cfg"
```
```
ln -sf "/home/pi/moonraker-timelapse/klipper_macro/timelapse.cfg" "/home/pi/printer_2_data/config/timelapse.cfg"
```
```
ln -sf "/home/pi/moonraker-timelapse/klipper_macro/timelapse.cfg" "/home/pi/printer_3_data/config/timelapse.cfg"
```
```
sudo reboot
```

</details>

- Go to your Mainsail Web interface then click on `Machine` tab.

- Open `printer.cfg` and uncomment (remove the #) to the following line like that:

    ```
    [include timelapse.cfg]  #Enable if you want to use Timelapse
    ```

- Click on `SAVE & RESTART` at the top right to save the file.

- Then, open the `moonraker.conf` file and add the following lines at the end of the file:
    ```
    [timelapse]
    
    [update_manager timelapse]
    type: git_repo
    primary_branch: main
    path: ~/moonraker-timelapse
    origin: https://github.com/mainsail-crew/moonraker-timelapse.git
    managed_services: klipper moonraker
    ```
- Once done, click on `SAVE & RESTART` at the top right to save the file.

- You can now click the refresh button (still in the Machine tab) on the `Update Manager` tile.

- You will see a new `timelapse` line appear.

  <img src="https://user-images.githubusercontent.com/12702322/188324381-3ab16337-e7da-4029-a318-ba41a4884ded.jpg" width="700">
