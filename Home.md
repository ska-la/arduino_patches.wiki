### Welcome to the arduino_patches wiki###

**LiquidCrystal_I2C.patch**

PREREQUISITE. *Now I see many various repos on GitHub with LiquidCrystal_i2c library realization. In spring of 2013 i bought first LCD 16x2 with I2C/TWI interface for Arduino project. I didn't use GitHub at that time. eBay seller provided a reference on the [LiquidCrystal_i2c library](http://www.xs4all.nl/~hmario/arduino/LiquidCrystal_I2C/). I tested it, but got nothing. LCD was putted aside. A month later i bought another LCD 20x4 with I2C/TWI interface and tested him with same library and result. More month later i commenced to burrow the problem and fixed it after some days. Both LCDs have had PCF8574P chip on I2C/TWI interface boards, which had slightly different a circuit layout. As result the patch was borned.*

ESSENTIAL. *On* `*nix` *simply download the [genuine library](http://www.xs4all.nl/~hmario/arduino/LiquidCrystal_I2C/LiquidCrystal_I2C.zip), unpack it to* arduino-x.x.x/libraries/ *then download and copy the patch to* arduino-x.x.x/libraries/LCD_I2C/ *and apply it:*

```
cd ~/arduino-x.x.x/libraries/
copy ~/Downloads/LiquidCrystal_I2C.patch .
mkdir LCD_I2C
cd LCD_I2C
unzip ~/Downloads/LiquidCrystal_I2C.zip .
patch -p1 < ../LiquidCrystal_i2c.patch
```

---