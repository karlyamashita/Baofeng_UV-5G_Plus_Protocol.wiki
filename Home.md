Welcome to the Baofeng UV-5G Plus Protocol wiki!

### So the software that Baofeng provides has one major limitation. 
* In the **GM5R CPS** software you can't move channels around easily. You have to cut/copy, paste and delete. You can't insert a frequency so moving a block of frequencies is a PITA.
### Then there are these annoying bugs
* When you Cancel in the middle of reading or writing, the program crashes and closes.
* When it finishes reading, it pops up a dialog that it has finished. You only need a dialog if there is an error.
* When it finishes writing, it pops up a dialog as well when finished. When you close it, there is still the write dialog that you have to close.

## So I'm on a mission to crack the programming protocol!
To start off, I modified a [Baofeng Programming Cable](https://amzn.to/49JC5MN) by soldering two wires to the Rx and Tx pins of the FTDI chip.

![20240309_DSC04140_FTDI programmer](https://github.com/karlyamashita/Baofeng_UV-5G_Plus_Protocol/assets/344712/258f700c-ce6c-45bd-9f61-1801aca3b456)\
I am using two [USB to TTL Adapters SH-U09C2](https://amzn.to/3v7ZQ2b). I've never had luck with the cheap USB adapters so opted to purchase these two adapters that use the FTDI FT232RL IC's. They cost more but are well worth it.
![20240309_DSC04142_FTDI programmer](https://github.com/karlyamashita/Baofeng_UV-5G_Plus_Protocol/assets/344712/5bc4ee91-e0fc-47d4-8d57-58b5a0a02976)
I am using a couple of USB hubs. One hub [an Anker 4 port hub](https://amzn.to/3wHBM6C) is mounted under the monitor risers and have the two USB to TTL adapters plugged in. Because they are wide adapters, they don't fit into the inputs adjacent to each other so had to skip an input. Then the FTDI adapter is plugged into another [SSK USB Hub](https://amzn.to/3TscVNg) just below them. So each of the wires connect to the RX inputs of each adapter. Yeah, one day I'll have to purchase another USB hub that I can plug these 3 adapters into. 
![20240309_DSC04145_FTDI programmer](https://github.com/karlyamashita/Baofeng_UV-5G_Plus_Protocol/assets/344712/092604d6-9b36-42a3-97a5-1f4f9c4e4c21)

I then set up [Docklight Serial program](https://docklight.de/) for dual monitor mode. If you can afford it, you should get the scripting version. Being able to write scripts in Visual Basic format makes automation simple.


## Monitoring data communication
So I've dedicated a few hours after work to reverse engineer Baofeng's protocol.\
I am using the [UV-5G Plus](https://www.baofengradio.com/pages/download) software to read/write to the HT.

I'm writing to the first 2 channels with the name "012345678901" which is 12 characters, the max that you can write to this HT. Technically I could just write to only the 1st channel as that is the channel i use for reverse engineering the protocol.
<img width="758" alt="GMRS_CPS" src="https://github.com/karlyamashita/Baofeng_UV-5G_Plus_Protocol/assets/344712/cef0502a-b37f-4646-ad5e-116ef7f91b36">

So one of the first things I've noticed when starting a read/write is the software sends this byte packet\
`50 52 4F 47 52 41 4D 42 46 47 4D 52 53 30 35 55`\
In which the HT will go into programming mode indicated by an image of Computer/Keyboard on the display.

The packet, when looking at it in ASCII is\
`PROGRAMBFGMRS05U`

The HT will respond with\
`06`

A couple more commands exchanging and the HT will return a string indicating what part number it is. This is probably for the software to verify what kind of information it will expect from the HT when reading the Channels and Settings.

This is a screenshot of some data capture in Docklight. The blue text is from the PC software and the red text is the HT replying back.\
![Screenshot 2024-03-11 222919](https://github.com/karlyamashita/Baofeng_UV-5G_Plus_Protocol/assets/344712/f40fdc61-72a9-4790-88ca-cd59d4dcadbd)

So it took I think the 2nd or 3rd night to start seeing a pattern in the encryption. Here is what I've observed...

### The SEND Key packet
This is the most important packet that is sent by the software. This is one of the data captures shown below. All the other bytes looks to be a don't care so they can be 0x00 without affecting the scrambled packet any further.\
`53 45 4E 44 13 00 00 00 00 00 00 0C 00 00 00 00 00 00 00 00 00 00 00 00 00`

### The first key byte
The first 4 bytes in ASCII is **SEND**. The next byte, at index 4, is the 1st key byte. 

In this **1st key byte**, the high nibble is always a 1 or a 2, never anything else. It is an argument for adding a value to the low nibble index pointer.\
1 = +0\
2 = +1

Now, the low nibble is an index pointer that indicates where the **2nd key byte** is going to be in the packet. \
0 = next byte\
1 = 3rd byte\
2 = 5th byte\
3 = 7th byte\
4 = 9th byte\
In this case, **0x13** indicates that the 2nd key byte is 7 bytes over from it, plus adding the argument value of the high nibble. So the high nibble is a +0 so it doesn't increment so the 2nd key byte is still 7 bytes over. If the high nibble is a 2 then the 2nd key byte would be 7+1 = 8 bytes from the **1st key byte**. 

### The second key byte
The 2nd byte, **0x0C**, indicates the type of algorithm the Channel packet is formed/scrambled with. The **0x0C** also indicates where every 4th byte in the **Name** of the string that will actually be a non-scramble character. Or basically the actual ASCII value. More about that in the **Channel Packet**  section.

**Note: **If this 2nd key byte is the same byte value no matter what position it is at, the ASCII string uses the same algorithm. Cool huh? We're on our way cracking this algorithm protocol! Wait until you see the algorithm, you're going to be like, WTF!?


### The Channel Packet
So this is another packet example for writing the channels to the HT. Each packet consist of 2 channels. It is the exact same data when reading from the HT.\
`57 00 00 40 0A 2D 25 14 0A 2D 25 14 00 00 00 00 00 00 00 37 FF FF FF FF 6A 7E 32 61 6E 7A 36 65 62 76 30 63 0A C8 25 14 0A C8 25 14 00 00 00 00 00 00 00 37 FF FF FF FF 6A 7E 32 61 6E 7A 36 65 62 76 30 63`\
The **0x57** looks to be a command for **Writing** to memory. The next 2 bytes, **0x00 0x00**, is the address to write the rest of the packet to. This value will change depending which channel you're writing to.

The **0x40** indicates how many bytes to write, in this case hex 0x40 is 64 bytes in decimal. So byte **0x0A** at index 4 is the start of the 64 byte packet. The 1st 32 bytes of the 64 bytes is one channel of information, and the last 32 bytes is the next channel information.

So for `0A 2D 25 14` that is the Rx Frequency. The next 4 bytes is the Tx Frequency. They both match because the Rx and Tx frequency is the same for GMRS Channel 1.

Remember when I mentioned that every 4 bytes the hex value is the actual value? Where the 4th value is indexed depends on the **2nd key byte**. We'll reference this 4th value as **TRUE_BYTE**. So for this packet, the **TRUE_BYTE** starts with the hex number 0x25 at index 6. The next **TRUE_BYTE** is also 0x25 at index 10. Then 0x00, 0x00, 0xFF, 0x32 and so on. The **TRUE_BYTE** 0x25 when converted to BCD value "25", is the last part of Channel 1 GMRS frequency of 462.5625 MHz.

So for testing I named Channel 1 and 2 as "012345678901". The HT can only show a maximum of 12 characters. In the packet above you can see \
`6A 7E 32 61 6E 7A 36 65 62 76 30 63`\
which is the scrambled hex values of the channel name. So 0x6A is "0", 0x73 is "1" and 0x32 is the **TRUE_BYTE** which is "2". You can see 4 more bytes down the value is 0x36, which is the **TRUE_BYTE** of "6". Starting to see the pattern of the **TRUE_BYTE**?

The four "0xFF" in front of this string is probably reserved memory to show up to 16 characters for maybe a screen that can show more characters? That is just an assumption. But for now we only get 12 characters max to show on the HT screen. 

Ok so you're asking yourself, we know that the first "1" is 0x7E, but the 2nd "1" at the end of the string is 0x63. Shouldn't they match? HaHaHa! That's where the algorithm gets weird. So not only is there a **TRUE_BYTE** for every 4th byte, there is also what I'll call a **1st_BYTE**, **2nd_BYTE** and **3rd_BYTE** algorithm. The 2nd "1" at the end of the string which is 0x63, falls under the "1st_BYTE" algorithm.

### The Algorithm
So Baofeng is using the standard ASCII table values from 0x20-07F. For demonstration I am grouping them in 4 lines so they fit on the web page.\
![image](https://github.com/karlyamashita/Baofeng_UV-5G_Plus_Protocol/assets/344712/338d50c8-f96f-4f82-afdf-04d0b9863d06)\
What is interesting is that Baofeng is grouping the ASCII characters in groups of 4. More on that later.

Currently the **2nd key byte** highest value is 0x13, which is 20 in decimal. So there are 20 possible algorithm patterns. Each algorithm has 3 sub algorithm patterns, so there are a total of 60 patterns.

![Under Construction2](https://github.com/karlyamashita/Baofeng_UV-5G_Plus_Protocol/assets/344712/f36eda3e-af06-4393-abe7-9f18d700665f)



