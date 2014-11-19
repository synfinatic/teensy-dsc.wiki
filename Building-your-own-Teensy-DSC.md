## Simple-DSC v0.5.x

The Simple-DSC is my first tested design which supports connecting 
your computer, iPad or Android device to your telescopes encoders 
over a WiFi connection for digital setting circles.  This allows 
your to use your favorite astronomy software with your encoders 
instead of expensive, hard to use and proprietary units like the 
Sky Commander or Argo Navis.

### Required Parts for v0.5.x boards

    Part     Value            Package          Library                    Position (mil)        Orientation
    C1       1.0uF            C0805            resistor                   (1650 800)            MR0
    C2       4.7uF            C0805            resistor                   (1600 500)            MR90
    J1       USB-B            USB-B-PTH        SparkFun-Connectors        (2380 1450)           R270
    J3       RJ45-8PTH        RJ45-8           SparkFun-Connectors        (1150 1620)           R180
    M1       XBEERX-VN        RX-VN            xbee_r1                    (2100 665)            R270
    U$1      TEENSY 3.1       Teensy 3.1       Teensy_3_Series_Board_v1.0 (455 965)             R180
    U$3      MCP1825          SOT-223          SteelCaveRobotics-Power    (1900 600)            MR90

### Optional Parts for v0.5.x boards for 12V DC power

    Part     Value            Package          Library                    Position (mil)        Orientation
    C8       10uF             C0805            resistor                   (1050 700)            MR180
    C9       10uF             C0805            resistor                   (1250 700)            MR0
    D5       10V Zener        SOD-123          adafruit                   (2690 970)            MR0
    J2       POWER_JACKPTH    POWER_JACK_PTH   SparkFun-Connectors        (1780 1950)           R180
    Q1       IRLML6344        SOT23            synfinatic                 (2650 1150)           MR0
    R15      13.3k            M0805            resistor                   (2775 1250)           MR90
    U$4      Murata OKI-78SR  OKI-78SR-H       synfinatic                 (1345 950)            R180

The parts which are not required are if you wish to power it via a 12V using a
standard 5.5mm/2.1mm barrel power plug.  Otherwise, you can power it via the 
USB port using your computer or battery pack using only the "required" components.

[View the BOM in Google Docs](https://docs.google.com/spreadsheets/d/1a7_2opiN1vhGUgxhHVnzchrYXOFebRz4V7wG2VkERFg/edit?usp=sharing)

### Notes

 * I recommend using female headers so you don't need to solder the Teensy 3.1 and 
     RX-VN 171 WiFi boards to the PCB since they are relatively expensive and 
     should you ever wish to upgrade to a later TeensyDSC PCB design, this will
     save you money later on.
 * On the upper right side bottom of the Teensy 3.1 board, there is a trace that
     you should cut to separate VIN from VUSB. [See here](images/teensy31b.jpg)
 * The PCB has reverse polarity protection on the 12V barrel jack, but not
     on the USB port so only use power sources which conform to the USB standard!
 * The XBEERX-VN is the Roving Networks RN171 XBee board.  You need to have 
     [firmware version 4.00 or later](http://www.curiousmarc.com/r2-touch-r2-d2-remote-control-iphone-app/setting-up-the-wifly-radio).
 * The PCB boards can be ordered from [OSH Park here](https://oshpark.com/shared_projects/AmBE9CQm) 
     in quantities of 3.
 
### Ordering

I haven't decided yet if I will be selling completed kits.  I suppose some 
people might be afraid of soldering- especially the small capacitors. If you 
wish to build your own TeensyDSC, I've created two shopping lists which should
contain all the neccessary components for the v0.5.x boards:

 * [Digikey order](http://www.digikey.com/short/7jmhfc) $15.00 + tax/shipping
 * [SparkFun order](http://sfe.io/w99919) $60 + tax/shipping
 * [OshPark PCB](https://oshpark.com/shared_projects/AmBE9CQm) $23 + tax

![TeensyDSC 0.5.x Board](images/teensydsc-0.5.board.jpg)
