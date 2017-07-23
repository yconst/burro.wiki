If you are using a vanilla Raspbian image, you will need to enable the Camera and I2C before running Burro. The [image from EMLID](https://docs.emlid.com/navio2/common/ardupilot/configuring-raspberry-pi/) has both enabled already so you do not need to perform this procedure if you are using the EMLID image.

This is extremely easy through the `raspi-config` program.

###Camera

Type `sudo raspi-config` on the terminal. Navigate using the menu to `5 Interfacing Options -> P1 Camera` and Choose Yes to enable it. Exit the program and choose `YES` when asked to reboot.

[More information](https://www.raspberrypi.org/documentation/configuration/camera.md)

###I2C

Type `sudo raspi-config` on the terminal. Navigate to `5 Interfacing Options -> P5 I2C` and Choose Yes to enable it. You do not need to reboot.

[More information](https://learn.sparkfun.com/tutorials/raspberry-pi-spi-and-i2c-tutorial)