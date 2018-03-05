<img src="images/logo.png" width="75%">

# Step 7
> The final reboot, you can now unplug the HDMI from the Raspberry Pi

```shell
sudo nano /boot/cmdline.txt
```

```shell
dwc_otg.lpm_enable=0 console=tty1 console=ttyAMA0,115200 root=/dev/mmcblk0p2 rootfstype=ext4 elevator=deadline rootwait fbcon=map:10 fbcon=font:6x12 logo.nologo
```


Reboot
```shell
sudo reboot now
```

RetroPie will reboot and start EmulationStation *(all on the tiny screen)*

Once EmulationStation is up, you will again see the 'No Device Configured' screen...  ...***Don't Panic***

With your keyboard plugged in, press and hold 'Enter' until the Controller Configuration shows up on the screen

Hit your keys on your keyboard as mapped above, skip the analog sticks
* **pro tip**: When you get to the section*
