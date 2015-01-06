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

### Verify Communication
1. With the Teensy 3.1 board still connected to your computer, select: Tools->Serial Monitor
1. A new window should pop up and you should see something like:
````
WiFly Version: 4.00
Initializing CLI's...  OK!
````
If not, make sure your settings are "Carriage Return" and "9600 baud" and restart the serial monitor.

### TeensyDSC Modes
TeensyDSC has three different modes:
 1. **DSC** mode.  This is the default mode and runs as a digital setting circle adapter.
 1. **CONFIG** mode.  This mode allows you to change the TeensyDSC settings
 1. **WIFI** mode. This mode is useful for debugging the RN-XV WiFi adapter and allows you to talk to it directly.

To change modes, type: **MODE _ModeName_ \<ENTER\>**

### Initial Configuration
Type: **? \<ENTER\>**  You should see something like:
````
Q                      => get encoder values
R xxxx xxxx            => set encoder resolution
G                      => get encoder resolution
V                      => get TeensyDSC version
?                      => Help
MODE [WIFI|CONFIG]     => change CLI mode
````

Switch to config mode by typing: **MODE CONFIG \<ENTER\>**
````
OK
````

Get a list of configuration commands by typing: **? \<ENTER\>**
````
AP SAVE               => Save WiFi access point config
AP SHOW               => Shows the WiFi configuration
AP RESET              => Reset WiFi to factory defaults
SET SSID <ssid>       => Set the WiFi SSID
SET PASS <pass>       => Set the WiFi passphrase
SET IP <x.x.x.x>      => Set the WiFi IP address
SET MASK <x.x.x.x>    => Set the WiFi netmask
SET CHAN <x>          => Set the WiFi channel [0-12]
SET PORT <x>          => Set the TCP PORT [1-65535]
SET RATE <x>          => Set the WiFi rate [0-15]
SET TXP <x>           => Set the WiFi TX Power [0-12]
SET AUTH [WPA2|OPEN]  => Enable WPA2-PSK or no security
SET MODE [AP|CLIENT]  => Enable AP or client mode
SET ALT xxxx          => set ALT encoder resolution
SET AZ xxxx           => set AZ encoder resolution
GET <OPTION>          => Get a config option
GET IPA               => Get IP of WiFi AP
GET ALL               => Get all saved EEPROM settings
SAVE                  => Save settings to EEPROM
RESET                 => Reset all EEPROM settings
?                     => Help
MODE [DSC|WIFI]       => Change CLI mode
````

Note: TeensyDSC has three different places for configuration:
 1. Teensy 3.1 RAM.  Running a _SET_ command modifies the changes in RAM.  If you power cycle the TeensyDSC then the settings will be lost unless they are saved in the EEPROM. 
 1. Teensy 3.1 EEPROM.  When the TeensyDSC is turned on, the settings in the EEPROM are loaded into RAM.  You can save the current RAM settings to the EEPROM via the **SAVE** command. 
 1. RN-XV (WiFi module) EEPROM.  The RN-XV has it's own EEPROM where its settings are saved.  If you make any changes to any of the networking settings, you'll need to run **AP SAVE** to apply the changes.

|**Stored In**|RAM|Teensy EEPROM|WiFi EEPROM|
|---|:-:|:-----------:|:---------:|
|Encoders| X | X | |
|Networking| X | X | X |

|**Used**|RAM|Teensy EEPROM|WiFi EEPROM|
|---|:-:|:-----------:|:---------:|
|Encoders| X | X | |
|Networking| | | X |


 * _AP_ commands save/read the WiFi EEPROM settings
 * _SET_ commands allow you to change a setting in RAM.
 * _GET_ commands allow return the current RAM value of a setting.
 * Be sure to use the **SAVE** command to save the settings to the EEPROM so that your settings will be reloaded the next time you turn on the TeensyDSC.
 * The **RESET** returns the EEPROM settings to the factory defaults.



### Using Your TeensyDSC