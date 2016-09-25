# Install Bluetooth [[1](https://wiki.archlinux.org/index.php/Bluetooth)],[[2](https://www.youtube.com/watch?v=GSMThZINNsc)]

* update system:
* `$ sudo apt-get update`
* `$ sudo apt-get upgrade`
    * optional `$ sudo apt-get install -y build-essential`
* delete duplicates:
* `$ sudo apt-get autoremove`

* install tools for bluetooth:
* `$ sudo apt-get install bluetooth`
* `$ sudo apt-get install blueman`
* restart Raspberry Pi 
    * `$ sudo reboot`

---

# Working with bluetooth on Linux command line.

## BlueZ installation

`$ sudo apt-get install libdbus-1-dev libdbus-glib-1-dev libglib2.0-dev libical-dev libreadline-dev libudev-dev libusb-dev make`

`$ mkdir -p work/bluepy`

## Work with Bluetooth from console [more](https://wiki.debian.org/BluetoothUser)

* scan and connect from terminal (linux):
    * `/etc/init.d/bluetooth status`
    * `sudo /etc/init.d/bluetooth start`
    * `sudo systemctl start bluetooth`
    * `hcitool scan`


## Play around with Bluetooth Dongle


* comment in all variables in _`/etc/bluetooth/main.conf`_ that the file looks like:

```
[General]

# Default adaper name
# %h - substituted for hostname
# %d - substituted for adapter id
# Defaults to 'BlueZ'
Name = %h-%d

# Default device class. Only the major and minor device class bits are
# considered. Defaults to '0x000000'.
#Class = 0x000100
Class = 0x100100

# How long to stay in discoverable mode before going back to non-discoverable
# The value is in seconds. Default is 180, i.e. 3 minutes.
# 0 = disable timer, i.e. stay discoverable forever
DiscoverableTimeout = 0

# How long to stay in pairable mode before going back to non-discoverable
# The value is in seconds. Default is 0.
# 0 = disable timer, i.e. stay pairable forever
PairableTimeout = 0

# Automatic connection for bonded devices driven by platform/user events.
# If a platform plugin uses this mechanism, automatic connections will be
# enabled during the interval defined below. Initially, this feature
# intends to be used to establish connections to ATT channels. Default is 60.
AutoConnectTimeout = 60

# Use vendor id source (assigner), vendor, product and version information for
# DID profile support. The values are separated by ":" and assigner, VID, PID
# and version.
# Possible vendor id source values: bluetooth, usb (defaults to usb)
DeviceID = bluetooth:1234:5678:abcd
```

`$ sudo nano /etc/bluetooth/main.conf`

`$ sudo hciconfig hci0 up`
`$ hciconfig -a hci0`
`$ sudo hciconfig hci0 down`

* set a bluetooth device class (according to [Link: Bluetooth Major Device Class: Computer](http://www.question-defense.com/tools/class-of-device-bluetooth-cod-list-in-binary-and-hex) / default: 0x000100)

`$ hciconfig class 0x100100`



---

(eventually do:)
### install bluez

* `$ sudo apt-get install libusb-dev libdbus-1-dev libglib2.0-dev libudev-dev libical-dev libreadline-dev`
* `$ sudo mkdir bluez`
* `$ cd bluez`
* `$ sudo wget www.kernel.org/pub/linux/bluetooth/bluez-5.36.tar.xz`
* `$ sudo unxz bluez-5.36.tar.xz`
* `$ sudo tar xvf bluez-5.36.tar`
* `$ cd bluez-5.36`
* `$ sudo ./configure --disable-systemd`
* `$ sudo make`
* `$ sudo make install`
