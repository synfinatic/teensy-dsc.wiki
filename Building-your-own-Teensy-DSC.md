## Simple-DSC v0.5.x

The Simple-DSC is my first tested design which supports connecting 
your computer, iPad or Android device to your telescopes encoders 
over a WiFi connection for digital setting circles.  This allows 
your to use your favorite astronomy software with your encoders 
instead of expensive, hard to use and proprietary units like the 
Sky Commander or Argo Navis.

### Build of Materials (BOM)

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
wish to build your own TeensyDSC, I've created some shopping lists which should
contain all the components for the v0.5.x boards:

 * [Digikey order](http://www.digikey.com/short/7jmhfc) $15.00 + tax/shipping
 * [SparkFun order](http://sfe.io/w99919) $60 + tax/shipping
 * [OshPark PCB](https://oshpark.com/shared_projects/RF4dgX0X) $23 + tax

![TeensyDSC 0.5.x Board](images/teensydsc-0.5.board.jpg)
