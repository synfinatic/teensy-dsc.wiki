## Manual for 0.5.x

### Required Software
1. First you should download the following software/libraries:
 * [Arduino IDE v1.0.5](http://arduino.cc/en/Main/Software) - Beta version is not yet supported!
 * [Teensyduino](http://pjrc.com/teensy/td_download.html) - Teensy addon for the Arduino IDE
 * [TeensyDSC Software](https://github.com/synfinatic/teensy-dsc/archive/simple-dsc.zip)
 * [AnySerial](https://github.com/synfinatic/AnySerial/archive/master.zip) - Serial port abstraction layer for Arduino
 * [WiFly_Shield](https://github.com/synfinatic/WiFly_Shield/archive/master.zip) - Customized to use AnySerial
 * [Flash](https://github.com/mikalhart/Flash/archive/master.zip) - Easy access to EEPROM flash memory
 * [MsTimer2](https://github.com/PaulStoffregen/MsTimer2/archive/master.zip) - MsTimer2 with Teensy3.x support
1. Install the Arduino IDE software
1. Install the Teensyduino addons for the Arduino IDE
1. Unzip the AnySerial, WiFly_Shield, Flash and MsTimer2 libraries and move the files to your Arduino IDE library directory (For example, on OS X you'd move them to: _/Applications/Arduino.app/Contents/Resources/Java/libraries_)
1. Unzip teensy-dsc-simple-dsc.zip
1. Start the Arduino IDE and open the file: teensy-dsc-simple-dsc/src/teensy_dsc/teensy_dsc.ino

### Uploading the Firmware
1. Use a micro-USB cable to plug the Teensy 3.1 board to your computer
1. In the Arduino IDE, from the main menu select: 
 * Tools->Board->Teensy 3.1
 * Tools->CPU Speed->72Mhz
 * Tools->Serial Port->_Teensy3.1 USB Device Name_
1. To compile & upload the code, select: File->Upload 

### Initial Configuration

1. With the Teensy 3.1 board still connected to your computer, select: Tools->Serial Monitor
1. A new window should pop up and you should see something like:
`
     WiFly Version: 4.00
     Initializing CLI's...  OK!
`

If not, make sure your settings are "Carriage Return" and "9600 baud" and restart the serial monitor.

1. Type: ? and press the "Send" button.  You should see something like:
`
     Q                      => get encoder values
     R xxxx xxxx            => set encoder resolution
     G                      => get encoder resolution
     V                      => get TeensyDSC version
     ?                      => Help
     MODE [WIFI|CONFIG]     => change CLI mode
`

### Using Your TeensyDSC