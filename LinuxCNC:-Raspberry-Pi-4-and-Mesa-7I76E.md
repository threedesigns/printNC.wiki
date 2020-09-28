LinuxCNC is control software that will allow you to control your CNC machine with either a parallel port or an ethernet connection. The purpose of this article is to help you configure your Raspberry Pi 4 to run LinuxCNC and to communicate with a Mesa 7I76E card via ethernet. Optional instructions are included to enable SSH/VNC to allow remote terminal and desktop access.

## Preliminary Work
### Downloading LinuxCNC
First, you'll want to get the latest version of LinuxCNC for the Raspberry Pi. LinuxCNC itself is software that runs on Linux, but it is distributed as a full operating system image that is set up and ready to run. As of the time of this article, LinuxCNC 2.8.0 was the latest version. On the [LinuxCNC downloads page](http://linuxcnc.org/downloads/) there is an entry titled **LinuxCNC 2.8.0 Raspberry Pi OS based on Debian 10 Buster** that you need to download. The file size is about 1.2GB.

### Flashing your Raspberry Pi MicroSD Card
To "install" an operating system on your Raspberry Pi, you must flash the OS image onto the MicroSD card. There are various software packages available to flash images and [balenaEtcher](https://www.balena.io/etcher/) is among the easiest.
* Download/install balenaEtcher
* Using a MicroSD/SD card adapter, connect your MicroSD card to your computer
* Launch balenaEtcher
* Select the .zip file that you downloaded from the LinuxCNC website
* Ensure that the MicroSD card is selected in the middle of the application (IMPORTANT!! don't accidentally flash the wrong drive)
* Flash!

## Setting up the Mesa 7I76E Board
The configuration of the Mesa 7I76E board to communicate with your Raspberry Pi is very simple. Pin W2 and W3 on the board work together to configure the IP address of the device. In our case, we want to use the EEPROM setting of 10.10.10.10, which requires W2 to be set in the DOWN position and W3 to be in the UP position. NOTE: UP/DOWN/LEFT/RIGHT are relative positions, and it is assumed that the Ethernet port is pointing to your left.

After configuring pin W2 and W3, you'll need to supply power to your Mesa board. There are two different schemes for powering your Mesa board and both methods are described in the [Mesa 7I76E manual](http://www.mesanet.com/pdf/parallel/7i76eman.pdf). For a PrintNC, it is sufficient to share Field I/O power with Logic Power (pin W1 in the LEFT position).

With W1 set in the LEFT position, connect your power supply as shown below.

## Setting up the Raspberry Pi
### First Launch
Using your MicroSD card flashed with the LinuxCNC-provided operating system:
* While powered off, install the MicroSD card into your Raspberry Pi
* Connect the Raspberry Pi to a monitor and keyboard/mouse
* Power up the Raspberry Pi

There will be a series of dialog boxes that will take you through the initial setup of the device. Optionally, connect to your WiFi when prompted.

### Configuring your Ethernet port
Next, you will set up a static IP address on your Raspberry Pi eth0 interface. Open a terminal and enter the following command:
```
sudo nano /etc/network/dhcpd.conf
```
Navigate to the bottom of the file using your arrow key and enter the following:
```
interface eth0
static ip_address=10.10.10.1/24
```
Then, save the file using `CTRL+X`, `Y`, and then `Enter`.
Finally, for these settings to take effect you will reboot your Pi using
```
sudo reboot
```
### Verifying Communication
Once your Pi is online and has been configured with a static IP address on the eth0 interface, connect it to your Mesa board and ensure the Mesa board is connected to power. Open a terminal and test the connection to the Mesa board using `ping` as follows:
```
ping 10.10.10.10
```
If successful, you should get ping responses as shown below:
```
example ping response
```
To cancel the pinging operation and regain control of your terminal, press `CTRL+C`. If you did not get any successful ping responses, you *might* have a problem with your configuration. Before trying further troubleshooting, simply power down the Mesa board and the Raspberry Pi and then power them back on. After rebooting, try pinging the Mesa board again to see if it works. If not, consult the #LinuxCNC channel on the Discord server for further assistance.

### (Optional) Enabling VNC and SSH
A Raspberry Pi can be used by connecting a monitor and keyboard/mouse as you've likely done up until this point; however, sometimes it is more convenient to connect to the Pi remotely from another computer such as a laptop or desktop. VNC is a tool that will allow you do control your Pi similar to Windows' Remote Desktop functionality. SSH will 
SSH is a tool that will allow you to connect to the terminal of the Pi, and VNC is a tool that will allow you to do something similar to Windows' Remote Desktop functionality. Essentially, you'll view the "screen" of the Pi remotely on your laptop/desktop and you will have full control over the Pi.

To enable these options, go to Menu (top left - the Raspberry icon) -> Preferences -> Raspberry Pi Configuration. Click "Interfaces" and Enable "SSH" and "VNC". If you are unfamiliar with SSH and VNC there are numerous articles on the web that will walk you through utilizing these tools. One of each are included for your convenience:
* [VNC: Remote access a Raspberry Pi](https://magpi.raspberrypi.org/articles/vnc-raspberry-pi)
* [SSH: Remote control your Raspberry Pi](https://magpi.raspberrypi.org/articles/ssh-remote-control-raspberry-pi)