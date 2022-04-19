# Welcome to the AT24Cxx wiki, the first Arduino EEPROM tutorial that makes sense.

I love libraries that folks make and upload to GitHub. They save so much time, and can make tackling new projects a little less intimidating. The problem I continue to run into however is the fact that no one seems to want to take the time to explain how their code works. They're pretty much just like if your setup isn't exactly like mine, than good luck figuring out how to use my library that I put 4 comments on :). 

What I'm here to do is change that. I want to explain the in-depth concepts, so that when it comes time for you to customize the code to your applications, you have a great starting place. So if you're interested in how this library works, grab yourself a cup of joe and get ready for good teaching. 

### For Reference: 
* Figures correspond with the AT24CXX datasheet
* Annotations refer to my uploaded images for easy explanations
* The module that I'm using a DS3231 AT24C32 IIC RTC Module Clock. I'm not going to bother posting a link because it is a Chinese-made module and they can be found just about anywhere by typing in that description. It's obviously a DS3231 clock module with an AT24C32 EEPROM module included on a nice PCB with a battery holder. 
* Every time I reference bits, they will be 0-indexed, just like our code is. This standard will keep us from having any confusion about which bit I'm referring to. 
* This tutorial is not for absolute beginners; You'll need to do some studying and get a good foundational understanding of I2C communication, the Arduino Wire Library, binary, and bit shifting. You can find links to references below. There are also plenty of excellent tutorials online about these topics taught by folks much more knowledgeable than myself. If you are a beginner, these concepts are not to terribly complicated. Give yourself a week and get studied up!
* [How I2C Works](https://www.youtube.com/watch?v=6IAkYpmA1DQ)
* [Arduino Wire Library](https://www.arduino.cc/reference/en/language/functions/communication/wire/)
* [Bitshift operators](https://www.arduino.cc/en/reference/bitshift)
* [Binary/DEC/HEX conversion chart](https://tonystrains.com/download/DCC_DecBiHex_Chart.pdf)
* [RapidTables](https://www.rapidtables.com/convert/number/decimal-to-binary.html) to convert from Hex/Dec/Binary. It's extremely useful. For the purposes of this tutorial, **you will need to use the Dec->Binary converter, not the all in one converter.** The AIO converter takes a number like 4095 and separates it into two bytes (16bits). For our purposes, we just want to convert the decimal number into as many bits as it takes `4095 -> 111111111111`. 

## Gloves Off, AT24Cxx Datasheet

As most good projects begin, we are going to start by studying the [AT24Cxx datasheet.](https://ww1.microchip.com/downloads/en/DeviceDoc/doc0336.pdf) I just want to make a quick note: If you are trying to understand how to use a device, you are going to need to put some quality time in with the datasheet. I've read this datasheet over and over, and somehow I kept on missing very important bits of information. It is helpful to know what to look for yes, but also don't slack on the datasheet studying. 

* *Data Organization:* Let's start by understanding how the AT24C32 organizes data. It can store up to 4096 bytes of data (AT24C64 = 8192 bytes). **We can address each byte location with a number between 0 and 4095**. 
* *Device Addressing:* This device has 3 configurable address pins, A0, A1, and A2. These pins can be configured high or low to change the device's actual address to add up to 8 AT24xxs on the same I2C line. The datasheet states "*These bits must compare to their corresponding hardwired
input pins.*" i.e. if the pin is high, the bit needs to be high and vice versa. If we take a look at Figure 1 we can see which bits they are referring to.

### Figure 1:

![deviceAddressing](https://user-images.githubusercontent.com/4484755/163756411-af59890d-6245-4168-b5bc-0927af4759da.png)

You can see by the binary table below in the green columns how we can configure the device to add up to 8 devices. **Remember, everything we talk about is zero-indexed.**
 
![binarytablesmall](https://user-images.githubusercontent.com/4484755/163755639-097fc704-62ee-46b0-b970-f2eec3fd5f64.png)

Also important to note is that if the pins are left not connected (NC) or "floating", they are tied to GND internally (logic low). This is described in the datasheet. On the breakout board that I got for this device, the pins are left floating, so I know that bits A0, A2, and A3 are going to be 0. What I still don't understand is they never give you a default device address!? Either way, doesn't affect us. 

Lets go about finding a device address for this chip. I ran the [Arduino I2C Scanner](https://playground.arduino.cc/Main/I2cScanner/) to find out what the device address was. Since my breakout board had a DS3231 clock module, I saw 2 devices. I looked up the first address I saw which was `0x57`. If you convert that to binary, you can see that the lower 3 bits are 1s, so that one's already out, leaving me with **`0x68`**. `0x68` converts to `01101000`, and we can see the lower three bits are low, corresponding with the hardware; we are good to go! 

Now here is something that is very important. If you're like me, you studied up on how I2C works, and you know that I2C only uses 7- or 10-bit addresses, so why does the datasheet keep saying "8-bit address"? This is technically incorrect terminology. There's ones sentence on page 9 that took me 15 reads to finally see, *"The eighth bit of the device address is the read/write operation select bit."* Okay so instead of calling it a 7-bit address like everyone else, they call it an 8-bit because they are including the R/W bit. Thanks for following standard terminology! This means that we can only use the 7 highest bits of the byte for the device address. If this chip had the option to update a register containing the device address, we'd only be able to go up to 127 (highest 7-bit number possible). But we can't so not a huge deal right now. 

* *Memory organization:* The AT24C32 has a 12 bit memory addressing system while the AT24C64 has a 13 bit address. We are going to focus on the 32K version for now. In order to write/read from a specific place in memory, we are going to need to send a 12-bit address. Why 12 bits? Well remember we have 4096 "slots" of memory. **That last slot has a decimal address of `4095`**, NOT 4096, because it's **zero-indexed**. If we convert `4095` to binary, we get `111111111111`. You can see that is 12 bits which corresponds with our 12-bit addressing system! Since I2C communicates only 1 byte at a time, we're going to have to split this 12 bit address up over two different bytes. We'll get into the coding portion of that a bit later. <br/><br/> *Note:* For the AT24C64, the last byte has a decimal address of `8191`. This converts to `1111111111111` which is 13 ones. The datasheet says that this 13th `1` will go into the 4th bit of the *first word address* byte, see **Figure 2**. 

## The Byte Write Data Packet

Normally at this point, folks would jump into programming their Arduino. Let's pump the brakes, forget about the Arduino for a few minutes, and just figure out what exactly we need to send to read and write to the AT24Cxx. 

### Byte Write:

Our example values are:
- Device "Write" Address = *HEX*`0x68`, *BIN*`11010000` (lowest bit being the R/W bit is set to **WRITE**)
- Byte write location = *DEC*`4095`, *BIN*`111111111111` 
- Data byte = *HEX*`0x3E`, *BIN*`00111110`

Let's start with the most basic write. Take a look at **Figure 2** to see how we need to organize our data packet. 

### Figure 2:
![bytewrite](https://user-images.githubusercontent.com/4484755/163761687-d9617c88-6ba5-469f-bd94-c7fd41b0042f.png)

1. Device Address & R/W bit: Our address is `0x68` or in binary, `01101000`. Since we are not using the most significant bit (MSB) in our address byte (we're using a 7-bit address), we can bitshift everything to the left by 1 bit, leaving a free "spot" for our R/W bit. So `01101000 << 1` becomes `11010000`. The AT24Cxx knows that are only using the 7 highest bits for the address, so it knows that `11010000` is `0x68`. We understand this to be true because in Figure 2, they show the 7th bit of the first packet as MSB and the 1st bit as LSB, with the 0th bit being the R/W bit. (remember, I'm using 0-indexed numbers). The 0th bit R/W is set to 0 indicating a write to the AT24Cxx.

2. Byte Address: **(Don't confuse this with device address!)** Let's address the 4096th byte of the AT24C32's memory (the last byte) so we can see how the split 12-bit address works. Remember the 4096th byte is going to be addressed with the number `4095` (the last time I'll call attention to 0-indexing!). If we convert `4095` to binary, we get `111111111111`. Looking at **Figure 2**, you can see how the first 4 bits of our 12 bit address go into the lowest bits of the *first word address byte*, and the remaining 8 bits go into the *second word address byte*. **What about the highest 4 bits of the *first word address*?** The 4th highest bits of the *first word address* are "don't care" bits for the AT24C32. We can write ones or zeros to those bits as it does not matter, as our address is only 12 bits, with our MSB being in the 3rd (or 4th for 64K) bit of the *first word address*. In my annotation, the AT24C32's MSB is in bold, and the AT24C64's MSB is regular font. I left them as the stars and cross for reference as they don't matter.  


3. Data: Now all we need to do is send one byte of data over that we want to EEPROM to store! Our example byte is *HEX*`0x3E` or *BIN*`00111110`. Let's take a look at what our packet will look like:


### Annotation 1: 

![examplewrite1](https://user-images.githubusercontent.com/4484755/163901548-a370d5cb-c046-44ab-b21f-e58206cc12e9.png)


Hopefully by now you understand where all the bits go and what they mean. Let's focus our attention now on how to read from the device. 

## The Read Byte Data Packet:

Scrolling along in the datasheet brings us to this figure for reading a singular byte from the EEPROM. Thankfully this is very similar to our write function, so it won't be too hard at all to add it to our coding toolbox. 

### Figure 5:

![randomread](https://user-images.githubusercontent.com/4484755/163898788-6dcc9df0-9a3e-42b4-940f-12cf293e835c.png)

You at first might be tempted to use the "Current Address" read function which would be absolutely whopper, but sadly it's not very helpful for reading the byte we just wrote. Here's what the datasheet has to say for itself: "*The internal data word address counter maintains the last
address accessed during the last read or write operation, incremented by one.*" Keyword being *incremented by one*, so we can't use that function to read the byte we just wrote. I'm sure this function has its uses, but I'm just not seeing it right now!

Let's start by reading page 10 of the datasheet: *"RANDOM READ: A random read requires a “dummy” byte write sequence to load in the data word address. Once the device address word and data word address are clocked in and acknowledged by the EEPROM, the microcontroller must generate another start condition. The microcontroller now initiates a current address read by sending a device address with the read/write select bit high. The EEPROM acknowledges the device address and serially clocks out the data word. The microcontroller does not respond with a zero but does generate a following stop condition (refer to Figure 5).* Righttt... let's see if we can make that easier to understand. Here are the steps we need to follow in order to read a byte from a specific address:

1. Send a device address with the R/W bit set to WRITE as before
2. Send the two-byte word address of the data byte we want to read from
3. Once we receive an ACK bit from the AT24Cxx, send *another I2C start condition*.
4. Send device address again, this time however with the *R/W bit set to READ*. The AT24Cxx will first send an ACK condition, then proceed to shoot us over our requested byte. 

If these starts and stops don't make a lot of sense, don't worry, it'll be much easier to understand in the coding portion of this tutorial. I'm purposefully skipping over the ins and outs of the actual I2C protocol because there are plenty of tutorials that explain how that works. 

What is our data byte going to look like? Once again we'll use our example variables, excluding the data packet:
- Device "Write" Address = *HEX*`0x68`, *BIN*`11010000` (R/W bit set to **WRITE**)
- Byte write location = *DEC*`4095`, *BIN*`111111111111` 
- Device "Read" Address = *HEX*`0x68`, *BIN*`11010001` (R/W bit set to **READ**)
- Incoming data byte = *HEX*`0x3E`, *BIN*`00111110`

**Note: The second send of the device address is being sent with the R/W bit set to READ.**


### Annotation 2:

![exampleread1](https://user-images.githubusercontent.com/4484755/163901604-cfefb7c4-4ea0-4fb0-80fb-aa13d7624972.png)

Alrighty! That sums up the singular bit write and read portion of the AT24Cxx datasheet. In the next few pages, we are going to cover how to do sequential writes/reads, and of course how to actually program the Arduino to carry out these functions!
 