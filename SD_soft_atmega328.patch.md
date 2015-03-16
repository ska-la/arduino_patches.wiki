PREREQUISITE. *I tried to use bundle of SD and Ethernet cards on Arduino Nano v.3 (Atmega328 chip). First of all i tested EtherShield.. without of satisfaction. Then i tested EtherEncLib with same result. When i tested bundle of SD and Ethernet libraries on Arduino Mega (Atmega2560 chip) i understood that main problem is that both libraries use own SPI protocol realization. Once, when i looked through a SD library's header files, my attention was attracted to Sd2Card.h file. It contains definition of software support of SPI protocol for SD/TF cards.*

```
/**
 * Define MEGA_SOFT_SPI non-zero to use software SPI on Mega Arduinos.
 * Pins used are SS 10, MOSI 11, MISO 12, and SCK 13.
 *
 * MEGA_SOFT_SPI allows an unmodified Adafruit GPS Shield to be used
 * on Mega Arduinos.  Software SPI works well with GPS Shield V1.1
 * but many SD cards will fail with GPS Shield V1.0.
 */
#define MEGA_SOFT_SPI 0

```

*I thought that software support of SD/TF card can resolve a problem of SD and "ethernet" libraries collisions. But it's realized only for Mega boards.*

ESSENTIAL. *The patch contains an amendment to Sd2Card.h file, which allows you to use SD card module with other SPI modules like ethernet.*

HOWTO. *Download the patch and apply it:*

```
cd ~/arduino-x.x.x/libraries/
cp ~/Downloads/SD_soft_atmega328.patch .
cd SD/
patch -p1 < ../SD_soft_atmega328.patch
```

IMPORTANT. *Don't forget to unpatch when you intend to use SD library without an ethernet library.*


```
cd SD/
patch -p1 -R < ../SD_soft_atmega328.patch
```