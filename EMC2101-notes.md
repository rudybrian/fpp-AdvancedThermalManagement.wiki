### Default device register state
```
fpp@FPP-dev:~ $ sudo i2cdump -r 0x00-0xff 1 0x4c b
WARNING! This program can confuse your I2C bus, cause data loss and worse!
I will probe file /dev/i2c-1, address 0x4c, mode byte
Probe range limited to 0x00-0xff.
Continue? [Y/n]
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f    0123456789abcdef
00: 18 7f 16 80 08 46 00 46 00 80 08 46 00 46 00 00    ?????F.F.??F.F..
10: 00 00 00 00 00 00 a4 12 08 55 00 00 00 00 00 00    ......???U......
20: 00 0a 00 00 00 00 00 00 00 00 00 00 00 00 00 00    .?..............
30: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00    ................
40: 00 00 00 00 00 00 ff ff ff ff 20 3f 00 17 01 04    .......... ?.???
50: 7f 3f 7f 3f 7f 3f 7f 3f 7f 3f 7f 3f 7f 3f 7f 3f    ????????????????
60: 06 06 00 00 00 00 00 00 00 00 00 00 00 00 00 00    ??..............
70: 06 06 00 00 00 00 00 00 00 00 00 00 00 00 00 00    ??..............
80: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00    ................
90: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00    ................
a0: 00 00 00 00 58 00 00 00 00 00 00 00 28 12 00 a7    ....X.......(?.?
b0: 20 20 00 00 00 00 00 00 00 00 00 00 00 00 00 00      ..............
c0: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00    ................
d0: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00    ................
e0: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00    ................
f0: 00 00 00 00 00 00 00 00 00 00 00 00 00 16 5d 01    .............?]?
```


Need to install python3-smbus package as bullseye uses python3, and the python-smbus package for python2 has ben deprecated: 
```
sudo apt-get install -y python3-smbus
```

Need to add the fpp user to the i2c group (or need to sudo for everything) as per the following, but must reboot to take effect
```
sudo usermod -a -G i2c fpp
```

### Installing circuitpython
```
sudo apt-get install python3-pip
sudo apt-get install python3-libgpiod (Note that this is removed in the FPP base image (see SD/FPP_Install.sh), so we need to install it again)
pip3 install --upgrade RPi.GPIO
pip3 install --upgrade adafruit-blinka
Note that this installs a bunch of stuff in /home/fpp/.local because it doesn't have root permission
-running sudo pip3 install --upgrade RPi.GPIO complains about:Installing collected packages: RPi.GPIO
  Attempting uninstall: RPi.GPIO
    Found existing installation: RPi.GPIO 0.7.0
    Not uninstalling rpi.gpio at /usr/lib/python3/dist-packages, outside environment /usr
    Can't uninstall 'RPi.GPIO'. No files were found to uninstall.
	Successfully installed RPi.GPIO-0.7.1
Running sudo pip3 install --upgrade adafruit-blinka succeeeds
sudo pip3 install adafruit-circuitpython-emc2101
```

### Misc
* Per the EMC2101 data sheet on page 31, beta compensation must be disabled when using an external 2N3904.
* Fairchild 2N3904 ideality is 1.0046, so must pick closest ideality factor available (1.0040 =>0x0F)
* Initial external temp readings are throwing open circuit exception, and subsequent runs showing 127.75 C (internal is 25 C). Corrected by shortening the base to collector wire
* The Adafruit EMC2101 breakout does not have an EEPROM, so all settings must be re-applied on power-cycle

