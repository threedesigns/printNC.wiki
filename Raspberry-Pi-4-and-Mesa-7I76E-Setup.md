# LinuxCNC: Raspberry Pi 4 and Mesa 7I76E
## Preface
LinuxCNC is control software that will allow you to control your CNC machine with either a parallel port or an ethernet connection. The purpose of this article is to help you completely configure your Raspberry Pi 4 to run LinuxCNC and to communicate with a Mesa 7I76E card via ethernet. Optional instructions are included to simultaneously connect your Raspberry Pi 4 to WiFi and enable SSH/VNC to allow remote terminal and desktop access.

## Preliminary Work
### Downloading LinuxCNC
First, you'll want to get the latest version of LinuxCNC for the Raspberry Pi. LinuxCNC itself is software that runs on Linux, but it is distributed as a full operating system image that is set up and ready to run. As of the time of this article, LinuxCNC 2.8.0 was the latest version. On the [LinuxCNC downloads page](http://linuxcnc.org/downloads/) there is an entry titled **LinuxCNC 2.8.0 Raspberry Pi OS based on Debian 10 Buster** that you need to download. The file size is about 1.2GB.

### Flashing your Raspberry Pi SD Card
To "install" an operating system on your Raspberry Pi, you must flash the OS image onto the SD card. There are various software packages available to flash images and [balenaEtcher](https://www.balena.io/etcher/) is among the easiest.
* Download/install balenaEtcher
* Using a MicroSD/SD card adapter, connect your SD card to your computer
* Launch balenaEtcher
* Select the .zip file that you downloaded from the LinuxCNC website
* Ensure that the SD card is selected in the middle of the application (IMPORTANT!! don't accidentally flash the wrong drive)
* Flash!

## Setting up the Raspberry Pi
### First Launch
After you've flashed your SD card with the LinuxCNC-provided operating system:
* While powered off, install the SD card into your Raspberry Pi
* Connect the Raspberry Pi to a monitor and keyboard/mouse
* Plug it in to boot up the Raspberry Pi

There will be a series of dialog boxes that will take you through the initial setup of the device. Optionally, connect to your WiFi when prompted.