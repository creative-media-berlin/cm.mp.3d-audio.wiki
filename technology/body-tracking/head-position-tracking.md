# track view direction with pi and gyroscope/accelerometer sensor

Progress 

* [x] setup pi 
* [x] setup git repo on pi
* [x] install tools to read from 
* [x] connect sensor correct ?
* [x] read data from sensor  (works from raspberry pi3)

## [setup pi](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/wikis/technology/communication/set-up-raspbian)

-----

# Head position tracking

* Raspberry Pi + MPU-6050 (MEMS accelerometer and a MEMS gyro)

## Instruction 

* [here >>](http://blog.bitify.co.uk/2013/11/interfacing-raspberry-pi-and-mpu-6050.html)

![](http://3.bp.blogspot.com/-2604CaZam3k/UnlQY-50ejI/AAAAAAAAA3A/-UKwowAWSmA/s1600/IIC-to-6050.png) 

(source: [http://3.bp.blogspot.com](http://3.bp.blogspot.com))

* sources: same for pi 2 and pi 3 [source](https://www.raspberrypi.org/documentation/usage/gpio-plus-and-raspi2/), additional instructions [here](http://www.runeaudio.com/forum/how-to-enable-i2c-t1287.html)

1) install the relevant Linux drivers for the I2C board

* open /etc/modules:

`sudo vi /etc/modules`

* add the following lines to the bottom of the file

```
i2c-bcm2708
i2c-dev
```

 * reboot!

2) Install:

`sudo apt-get install i2c-tools`

advanced:

`sudo apt-get install i2c-tools libi2c-dev python-dev python-smbus`


3) Open /boot/config.txt with:

`sudo nano /boot/config.txt`

* comment in or add this line:

`dtparam=i2c_arm=on`

2) Open /boot/cmdline.txt with:

`sudo nano /boot/cmdline.txt`

* And at the end of the file add this:

`bcm2708.vc_i2c_override=1`


3) Open /etc/modules-load.d/raspberrypi.conf with:


`sudo nano /etc/modules-load.d/raspberrypi.conf`


* And add this at the end:

```
i2c-bcm2708
i2c-dev
```

4) Reboot!

### Now:

* use `i2cdetect -y 1` to see connected sensor

* then you should see output showing any I2C devices that are attached and their addresses (the address of our sensor)
* result should look similar to:

```
[root@username ~]# i2cdetect -y 1
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:          -- -- -- -- -- -- -- -- -- -- -- -- --
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
60: -- -- -- -- -- -- -- -- 68 -- -- -- -- -- -- --
70: -- -- -- -- -- -- -- --

```

---- 

### To check functionality of device:

`i2cdetect -F 1`

output example:

```
Functionalities implemented by /dev/i2c-1:
I2C                              yes
SMBus Quick Command              yes
SMBus Send Byte                  yes
SMBus Receive Byte               yes
SMBus Write Byte                 yes
SMBus Read Byte                  yes
SMBus Write Word                 yes
SMBus Read Word                  yes
SMBus Process Call               yes
SMBus Block Write                yes
SMBus Block Read                 no
SMBus Block Process Call         no
SMBus PEC                        yes
I2C Block Write                  yes
I2C Block Read                   yes
```

------

# Reading the values

## With python --> to nodejs

### To read raw data with Python

* install on pi 
    * `sudo apt-get install i2c-tools libi2c-dev python-dev python-smbus`

### Use code from [here](http://blog.bitify.co.uk/2013/11/reading-data-from-mpu-6050-on-raspberry.html) to check functionality

**WORKS!**

![Screen_Shot_2016-05-02_at_23.20.41](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/c1cae4bbdd693f0a00723048bbfe5219/Screen_Shot_2016-05-02_at_23.20.41.png)

* could be send to node js app via [`python-shell module`](https://github.com/extrabacon/python-shell)
----

# Problem on pi2

* python script ([source](http://blog.bitify.co.uk/2013/11/reading-data-from-mpu-6050-on-raspberry.html))


```
#!/usr/bin/python

import smbus
import math

# Power management registers
power_mgmt_1 = 0x6b
power_mgmt_2 = 0x6c

def read_byte(adr):
    return bus.read_byte_data(address, adr)

def read_word(adr):
    high = bus.read_byte_data(address, adr)
    low = bus.read_byte_data(address, adr+1)
    val = (high << 8) + low
    return val

def read_word_2c(adr):
    val = read_word(adr)
    if (val >= 0x8000):
        return -((65535 - val) + 1)
    else:
        return val

def dist(a,b):
    return math.sqrt((a*a)+(b*b))

def get_y_rotation(x,y,z):
    radians = math.atan2(x, dist(y,z))
    return -math.degrees(radians)

def get_x_rotation(x,y,z):
    radians = math.atan2(y, dist(x,z))
    return math.degrees(radians)

bus = smbus.SMBus(1) # or bus = smbus.SMBus(0) for Revision 1 boards
address = 0x68       # This is the address value read via the i2cdetect command

# Now wake the 6050 up as it starts in sleep mode
bus.write_byte_data(address, power_mgmt_1, 0)

print "gyro data"
print "---------"

gyro_xout = read_word_2c(0x43)
gyro_yout = read_word_2c(0x45)
gyro_zout = read_word_2c(0x47)

print "gyro_xout: ", gyro_xout, " scaled: ", (gyro_xout / 131)
print "gyro_yout: ", gyro_yout, " scaled: ", (gyro_yout / 131)
print "gyro_zout: ", gyro_zout, " scaled: ", (gyro_zout / 131)

print
print "accelerometer data"
print "------------------"

accel_xout = read_word_2c(0x3b)
accel_yout = read_word_2c(0x3d)
accel_zout = read_word_2c(0x3f)

accel_xout_scaled = accel_xout / 16384.0
accel_yout_scaled = accel_yout / 16384.0
accel_zout_scaled = accel_zout / 16384.0

print "accel_xout: ", accel_xout, " scaled: ", accel_xout_scaled
print "accel_yout: ", accel_yout, " scaled: ", accel_yout_scaled
print "accel_zout: ", accel_zout, " scaled: ", accel_zout_scaled

print "x rotation: " , get_x_rotation(accel_xout_scaled, accel_yout_scaled, accel_zout_scaled)
print "y rotation: " , get_y_rotation(accel_xout_scaled, accel_yout_scaled, accel_zout_scaled)

```


* getting error when running python script:

![Screen_Shot_2016-05-02_at_17.20.53](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/b39f69aa783fdcfb46dab674516da9ef/Screen_Shot_2016-05-02_at_17.20.53.png)


```
gyro data
---------
Traceback (most recent call last):
  File "sensor-reader.py", line 48, in <module>
    gyro_zout = read_word_2c(0x47)
  File "sensor-reader.py", line 20, in read_word_2c
    val = read_word(adr)
  File "sensor-reader.py", line 15, in read_word
    low = bus.read_byte_data(address, adr+1)
IOError: [Errno 5] Input/output error
```

![Screen_Shot_2016-05-02_at_17.17.30](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/b837eeac9f6485d7c76a52707a58cb92/Screen_Shot_2016-05-02_at_17.17.30.png)

![Screen_Shot_2016-05-02_at_17.17.40](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/e65fe228cf1a0ca8f516d776aa1c800f/Screen_Shot_2016-05-02_at_17.17.40.png)
