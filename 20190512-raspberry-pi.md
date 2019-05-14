# Install Ubuntu on Raspberry Pi and run OpenCV face detection
### what we need before start
1. Raspberry Pi 3 b+
2. pi camera v2
3. SD (tf) card and its adapter
4. before control pi by VNC, you will need an HDMI screen and mouse & keyboard
5. micro USB cable (like the old ones on Android), ethernet cable

### Install Ubuntu Mate
Using etcher or Rufus etc. to flash img file into SD card.  
I used etcher: https://www.balena.io/etcher/  
Using ubuntu mate: https://ubuntu-mate.org/raspberry-pi/  
followed https://zhuanlan.zhihu.com/p/64681595?edition=yidianzixun&utm_source=yidianzixun  

### (optional) open function or change settings with raspi-config
* Resolution
* Camera
* I2C
```
(In terminal ctrl alt + T)
raspi-config
```
### Install VNC server
```
sudo apt install openssh-server
sudo apt install sshguard
```
chose realVNC: https://www.realvnc.com/en/connect/download/vnc/raspberrypi/
```
use dpkg to install: dpkg -i blah.deb
(make you VNC start at boot)
systemctl enable vncserver-x11-serviced.service
(other commands)
systemctl (enable|disable|start|stop) vncserver-x11-serviced.service

```
**trouble shooting**
* If you turn off the VNC server, and it doesn’t self-starting again, run `systemctl enable vncserver-x11-serviced.service` again
* when direct connect with ethernet, ip address provided by VNC server seems not correct. Use windows cmd `arp -a` get ip for pi, (plug in pi ethernet cable, and one more ip address will show up), on raspberry pi try `ifconfig` get ethen0 ipv4 address, which should be identical to what shown on VNC server GUI.

### Install packages for face detection
```
sudo apt-get update
sudo apt-get install libraspberrypi-dev
sudo apt install python3-pip
pip3 install picamera
sudo apt-get install python3-opencv
```
**optional packages**
```
sudo apt-get install bluefish
sudo apt install vim
sudo apt install git
```


## KNOWN ISSUES
* under voltage detected
Tried sudo apt-get update && sudo apt-get dist-upgrade -y 
on: https://www.element14.com/community/thread/64029/l/under-voltage-detection-raspberry-pi-3-b?displayFullThread=true
Doesn't work
* cannot turn on onboard (on screen keyborad)