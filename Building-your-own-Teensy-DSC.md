## Simple-DSC
The Simple-DSC is my first tested design which supports connecting your computer, iPad or Android device to your telescopes encoders over a WiFi connection for digital setting circles.  This allows your to use your favorite astronomy software with your encoders instead of expensive, hard to use and proprietary units like the Sky Commander or Argo Navis.

### Parts

    Part     Value            Package          Library                    Position (mil)        Orientation   Required
    C1       1.0uF            C0805            resistor                   (1650 800)            MR0            Yes
    C2       4.7uF            C0805            resistor                   (1600 500)            MR90           Yes
    C8       10uF             C0805            resistor                   (1050 700)            MR180          No
    C9       10uF             C0805            resistor                   (1250 700)            MR0            No
    D5       10V Z            SOD-123          adafruit                   (2690 970)            MR0            No
    J1       USB-B            USB-B-PTH        SparkFun-Connectors        (2380 1450)           R270           Yes
    J2       POWER_JACKPTH    POWER_JACK_PTH   SparkFun-Connectors        (1780 1950)           R180           No
    J3       RJ45-8PTH        RJ45-8           SparkFun-Connectors        (1150 1620)           R180           Yes
    M1       XBEERX-VN        RX-VN            xbee_r1                    (2100 665)            R270           Yes
    Q1       IRLML6344        SOT23            synfinatic                 (2650 1150)           MR0            No
    R15      13.3k            M0805            resistor                   (2775 1250)           MR90           No
    U$1      TEENSY_3.1_BASIC TEENSY_3.1_BASIC Teensy_3_Series_Board_v1.0 (455 965)             R180           Yes
    U$3      MCP1825SOT-223-3 SOT-223          SteelCaveRobotics-Power    (1900 600)            MR90           Yes
    U$4      OKI-78SR         OKI-78SR-H       synfinatic                 (1345 950)            R180           No

The parts which are not required are if you wish to power it via a 12V using a standard 5.5mm/2.1mm barrel power plug.  Otherwise, you can power it via the USB port using your computer or battery pack using only the "required" components.

### Notes
 * On the upper right side bottom of the Teensy 3.1 board, there is a trace you should cut to separate VIN from VUSB. (See image the card which came with your Teensy for the exact location.)
 * The board has reverse polarity protection on the 12V barrel jack, but not on the USB port.
 * The XBEERX-VN is the Roving Networks RN171 XBee board.  You need to have firmware version 4.00 or later.
 * The PCB boards can be ordered from [OSH Park here](https://oshpark.com/shared_projects/AmBE9CQm) in quantities of 3 or individually by contacting me directly.
 
### Ordering
 
 I haven't decided yet if I will be selling completed kits.  I suppose some people might be afraid of soldering- especially the small capacitors, but really it's a pretty simple project.  I've made a [Sparkfun wish list](http://sfe.io/w99919) with most of the necessary components, but you'll still need to get a couple of capacitors and the MCP1825 SOT-223-3 3.3V power regulator from somewhere like [Digikey](http://www.digikey.com/product-detail/en/MCP1825S-3302E%2FDB/MCP1825S-3302E%2FDB-ND/1636103).


