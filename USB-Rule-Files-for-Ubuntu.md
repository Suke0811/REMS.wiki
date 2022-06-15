Thanks @Yuki

Scenario:

multiple USB devices plugged via hub to a host (Linux OS based),
multiple services/programs interacting with TTY running on top (e.g. GPSd)
Problem:

At boot TTY are randomly assigned to devices causing depending services/programs instabilities. They could indeed fail to start because of different TTY configurations.

Solution:

Assign un-mutable TTY names to USB devices by creating symbolic links of physical devices
Configure then services/programs to point to these symbolic TTYs


Therefore, the short answer is: customize `udev` rules.

## `udev`: overview

`udev` allows a Linux system to use consistent names for devices such as removable drives and printers, 
which in turn allows users to experience predictable behavior when devices are added or removed from the system. 
In synthesis, it represents Linux dynamic device manager.

`udev` consists of:
* a configuration file `/etc/udev/udev.conf`, 
* permission files, and 
* rules files 

Rules files are used to determine the TTY used for removable drives currently available in the system. 
Every line within rule files defines how a specific device attribute is mapped to a dedicated device file.

The default `udev` rules file is `/etc/udev/rules.d/50-udev.rules` and should __not__ be modified by a user. 
To create new rules, add a new file in the same directory (`/etc/udev/rules.d/`) keeping in mind the following conventions:
* All rules files __must__ have a filename that ends with the `.rules` extension
* Files are read in __ascending__ order

Therefore, to create a customized file read before the default one, just type for example `/etc/udev/rules.d/49-my.rules`.

## Use case

Execute `lsusb` to see all the currently detected USB devices printed out with an essential amount of info. 

```bash
$ lsusb
 Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
 Bus 001 Device 002: ID 8087:8000 Intel Corp. 
 Bus 002 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
 Bus 003 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
 Bus 002 Device 002: ID 2109:2812  
 Bus 002 Device 003: ID 1a40:0101 Terminus Technology Inc. Hub
 Bus 003 Device 002: ID 2109:0812  
 Bus 002 Device 004: ID 1546:01a8 U-Blox AG 
 Bus 002 Device 005: ID 2341:8036 Arduino SA Leonardo (CDC ACM, HID)
 Bus 002 Device 006: ID 12d1:14db Huawei Technologies Co., Ltd. E353/E3131
 Bus 002 Device 007: ID 0529:0001 Aladdin Knowledge Systems HASP v0.06
```

In this case, two USB devices are connected via hub to the host:
* a USB GPS Receiver *U-Blox AG*, and 
* an Arduino platform

This means, they could be connected to either the device `/dev/ttyACM0` or `/dev/ttyACM1` (randomly selected). 
Besides, their services require a static configuration of the expected TTY.

Therefore, a solution here is creating a customized `udev` rule assigning the *U-Blox* device to a symbolic `/dev/ttyGPS`.

### Write a rule
Execute `udevadm info -a -p $(udevadm info -q path -n /dev/ttyACM0)` to increase the verbosity of the USB details. 
The output will look like the one reported below:
```bash
looking at device '/devices/pci0000:00/0000:00:14.0/usb2/2-3/2-3.2/2-3.2:1.0/tty/ttyACM0':
    KERNEL=="ttyACM0"
    SUBSYSTEM=="tty"
    DRIVER==""

[...]

looking at parent device '/devices/pci0000:00/0000:00:14.0/usb2/2-3/2-3.2':
    KERNELS=="2-3.2"
    SUBSYSTEMS=="usb"
    DRIVERS=="usb"
    ATTRS{configuration}==""
    ATTRS{bNumInterfaces}==" 2"
    ATTRS{bConfigurationValue}=="1"
    ATTRS{bmAttributes}=="c0"
    ATTRS{bMaxPower}=="100mA"
    ATTRS{urbnum}=="40406"
    ATTRS{idVendor}=="1546"
    ATTRS{idProduct}=="01a8"
    ATTRS{bcdDevice}=="0201"
    ATTRS{bDeviceClass}=="02"
    ATTRS{bDeviceSubClass}=="00"
    ATTRS{bDeviceProtocol}=="00"
    ATTRS{bNumConfigurations}=="1"
    ATTRS{bMaxPacketSize0}=="64"
    ATTRS{speed}=="12"
    ATTRS{busnum}=="2"
    ATTRS{devnum}=="4"
    ATTRS{version}==" 1.10"
    ATTRS{maxchild}=="0"
    ATTRS{quirks}=="0x0"
    ATTRS{authorized}=="1"
    ATTRS{ltm_capable}=="no"
    ATTRS{manufacturer}=="u-blox AG - www.u-blox.com"
    ATTRS{product}=="u-blox GNSS receiver"

[...]

So, what you need to do eventually is:

1. get KERNELS info for your hardware setup.
```bash
udevadm info -a -n /dev/ttyUSB0 | grep '{serial}'
```
2. Update the rule file like:
KERNEL=="ttyUSB*", ATTRS{serial}=="AU6FBYET", SYMLINK+="ft_sensor1"
KERNEL=="ttyUSB*", ATTRS{serial}=="AU684C7U", SYMLINK+="ft_sensor2"
KERNEL=="ttyUSB*", ATTRS{serial}=="AU5KEDBG", SYMLINK+="ft_sensor3"
KERNEL=="ttyUSB*", ATTRS{serial}=="BFT-SP-R1", SYMLINK+="ft_sensor4"

3. see if the rule is updated by running: sudo udevadm control --reload-rules. Then, reconnect sensors and connect them again to PC.

4. Now, if everything went correctly you can connect your device and type in your terminal:

ls /dev/ft_sensor3

to see if you successfully created a symlink. Since it’s a symbolic link you will be able to access both /dev/ttyUSB4 and /dev/ft_sensor4 but they will point to the same device.


5. Create a new roslaunch file which is located at 
bota_device_driver/launch

example file would be:

<?xml version="1.0"?>
<launch>
  <arg name="standalone"                default="true" />
  <!-- setting sampling rate to 0.0 means that the sampling rate is derived from the FT filter configuration of the device -->
  <arg name="time_step"                 default="0.01"/> 
  <arg name="num_spinners"              default="1" />


  <node name="rokubimini" pkg="bota_device_driver" type="bota_device_driver_node"  output="screen" required="true">
    <param name="standalone"                                type="bool"     value="$(arg standalone)"/>
    <param name="num_spinners"                              type="int"      value="$(arg num_spinners)"/>
    <param name="time_step"                                 type="double"   value="$(arg time_step)"/>

  <!-- sensor 1 -->
    <param name="ft_sensor0/setup/name"                        type="string"   value="ft_sensor0"/>
    <param name="ft_sensor0/setup/product_code"                        type="int"   value="1"/>
    <rosparam ns="ft_sensor0" command="load" file="$(find bota_device_driver)/config/rokubimini_sensor.yaml" />
    <param name="ft_sensor0/setup/port"                        type="string"   value="/dev/ttyUSB0"/>
    <param name="ft_sensor0/setup/baud_rate"                        type="int"   value="460800"/>
    
      <!-- sensor 2 -->
    <param name="ft_sensor1/setup/name"                        type="string"   value="ft_sensor1"/>
    <param name="ft_sensor1/setup/product_code"                        type="int"   value="1"/>
    <rosparam ns="ft_sensor1" command="load" file="$(find bota_device_driver)/config/rokubimini_sensor.yaml" />
    <param name="ft_sensor1/setup/port"                        type="string"   value="/dev/ttyUSB1"/>
    <param name="ft_sensor1/setup/baud_rate"                        type="int"   value="460800"/>   
    
    
  </node>
</launch>

6. Then, you can get the value from the rostopics such as:
/rokubimini/ft_sensor1/ft_sensor_readings/wrench
/rokubimini/ft_sensor_shoulder/ft_sensor_readings/wrench
