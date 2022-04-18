# Welcome to the AT24CXX wiki!

I love libraries that folks make and upload to GitHub. They save so much time, and can make tackling new projects a little less intimidating. The problem I continue to run into however is the fact that no one seems to want to take the time to explain how their code works. They're pretty much just like if your setup isn't exactly like mine, than good luck figuring out how to use my library that I put 4 comments on :). 

What I'm here to do is change that. I want to explain the in-depth concepts, so that when it comes time for you to customize the code to your applications, you have a great starting place. So if you're interested in how this library works, grab yourself a cup of joe and get ready for good teaching. 

### For Reference: 
* Figures correspond with the AT24CXX datasheet
* Annotations refer to my uploaded images for easy explanations
* The module that I'm using a DS3231 AT24C32 IIC RTC Module Clock. I'm not going to bother posting a link because it is a Chinese-made module and they can be found just about anywhere by typing in that description. It's obviously a DS3231 clock module with an AT24C32 EEPROM module included on a nice PCB with a battery holder. 
* Use [RapidTables](https://www.rapidtables.com/convert/number/decimal-to-binary.html) to convert from Hex/Dec/Binary. It's extremely useful. For the purposes of this tutorial, you will need to use the Dec->Binary converter, not the all in one converter. I'm not exactly sure why - I haven't yet figured out why the AIO version gives you different results than the Dec->Binary one. I'll try to figure it out before I post this. 

## Gloves Off, AT24CXX Datasheet

As most good projects begin, we are going to start by studying the [AT24CXX datasheet.](https://ww1.microchip.com/downloads/en/DeviceDoc/doc0336.pdf) I just want to make a quick note: If you are trying to understand how to use a device, you are going to need to put some quality time in with the datasheet. I've read this datasheet over and over, and somehow I kept on missing very important bits of information. It is helpful to know what to look for yes, but also don't slack on the datasheet studying. 

* *Data Organization:* Let's start by understanding how the AT24CXX organizes data. It can store up to 32,758 bits, or 4096 bytes of data. **We can address each byte location with a number between 0 and 4095**. 
* *Device Addressing:* This device has 3 configurable address pins, A0, A1, and A2. These pins can be configured high or low to change the device's actual address to add up to 8 AT24CXXs on the same I2C line. Some devices allow you to change the I2C address by updating a register, but this one is kinda strange because it's hardware and software - I'll explain. The datasheet states "*These bits must compare to their corresponding hardwired
input pins.*" i.e. if the pin is high, the bit needs to be high and vice versa. If we take a look at Figure 1 we can see which bits they are referring to.

### Figure 1:

![deviceAddressing](https://user-images.githubusercontent.com/4484755/163756411-af59890d-6245-4168-b5bc-0927af4759da.png)

You can see by the binary table below in the green columns how we can configure the device to add up to 8 devices. **Remember, everything we talk about is zero-indexed.**
 
![binarytablesmall](https://user-images.githubusercontent.com/4484755/163755639-097fc704-62ee-46b0-b970-f2eec3fd5f64.png)

Also important to note is that if the pins are left not connected (NC) or "floating", they are tied to GND internally (logic low). This is described in the datasheet. On the breakout board that I got for this device, the pins are left floating, so I know that bits A0, A2, and A3 are going to be 0. What I still don't understand is they never give you a starting device address!? Either way, doesn't affect us. 

Lets go about finding a device address for this chip. I ran the [Arduino I2C Scanner](https://playground.arduino.cc/Main/I2cScanner/) to find out what the device address was. Since my breakout board had a DS3231 clock module, I saw 2 devices. I looked up the first address I saw which was `0x57`. If you convert that to binary, you can see that the lower 3 bits are 1s, so that one's already out, leaving me with **`0x68`**. `0x68` converts to `01101000`, and we can see the lower three bits are low, corresponding with the hardware; we are good to go! 

Now here is something that is very important. If you're like me, you studied up on how I2C works, and you know that I2C only uses 7- or 10-bit addresses, so why does the datasheet keep saying "8-bit address"? This is technically incorrect terminology. There's ones sentence on page 9 that took me 15 reads to finally see, *"The eighth bit of the device address is the read/write operation select bit."* Okay so instead of calling it a 7-bit address like everyone else, they call it an 8-bit because they are including the R/W bit. Thanks for following standard terminology! This means that we can only use the 7 highest bits of the byte for the device address. If we were able to change this using a register, we'd only be able to go up to 127 (highest 7-bit number possible). But we can't so not a huge deal right now. 

* *Memory organization:* Okay we are now getting into the fun stuff. The AT24C32 has a 12 bit memory addressing system while the AT24C64 has a 13 bit address. We are going to focus on the 32K version for now. In order to write/read from a specific place in memory, we are going to need to send a 12-bit address. Why 12 bits? Well remember we have 4096 "slots" of memory. **That last slot has an address of 4095**, *NOT 4096*, because it's **zero-indexed**. If we convert 4095 to binary, we get `111111111111`. You can see that is 12 bits which corresponds with our 12-bit addressing system! Since I2C communicates only 1 byte at a time, we're going to have to split this 12 bit address up over two different bytes. We'll get into the coding portion of that a bit later. 

## Arranging the Data Packet

Okay let's forget about the Arduino for a minute and just figure out what exactly we need to send to read and write to the AT24CXX. 

### Byte Write:

Let's start with the most basic write. Let's take a look at **Figure 2** to see how we need to organize our data packet. 

![bytewrite](https://user-images.githubusercontent.com/4484755/163761687-d9617c88-6ba5-469f-bd94-c7fd41b0042f.png)

1. Address: Our address is `0x68` or in binary, `01101000`. Since we are not using the most significant bit (MSB) in our address, we can bitshift everything to the left by 1 bit, leaving a free "spot" for our R/W bit. So `01101000 << 1` becomes `11010000`. The AT24CXX knows that are only using the 7 highest bits for the address, so it knows that `11010000` is `0x68` and to "ignore" the last zero (that would make the address `0xD0`). 







More to come!

 