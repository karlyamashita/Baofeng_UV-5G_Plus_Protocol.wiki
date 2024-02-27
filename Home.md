Welcome to the Baofeng_UV-5G_Plus_Protocol wiki!

### So the software that Baofeng provides has one major limitation. 
* In **GM5R CPS** you can't move channels around easily. You have to cut/copy, paste and delete. You can't insert a frequency so moving a block of frequencies is a PITA.
### Then there is these annoying bugs
* When you Cancel in the middle of reading or writing, the program crashes and closes.
* When it finishes reading, it pops up a dialog that it has finished. You only need a dialog if there is an error.
* When it finishes writing, it pops up a dialog as well when finished. When you close it, there is still the write dialog that you have to close.

## So I'm on a mission to crack the programming protocol!
So one of the first things I've noticed when starting a read/write is the software sends this byte packet\
`50 52 4F 47 52 41 4D 42 46 47 4D 52 53 30 35 55`\
In which the HT will go into programming mode indicated by a image of Computer/Keyboard.

The packet, which looking at it in ASCII is\
`PROGRAMBFGMRS05U`

The HT will respond with\
`06`


### The SEND Key packet
This is the most important packet that is sent by the software\
`53 45 4E 44 13 00 00 00 00 00 00 0C 00 00 00 00 00 00 00 00 00 00 00 00 00`

The first 4 bytes in ASCII is **SEND**. The next byte is a key byte. The high nibble is always a 1 or a 2, never anything else. The low nibble is a key that indicates where the 2nd key byte is going to be in the packet. In this case, **0x13** indicates that the 2nd key byte is 7 bytes over. Then **0x0C** indicates the algorithm of how the Channel packet is formed/scrambled. The **0x0C** also indicates where every 4th byte in the **Name** of the string is actually a non-scramble character. All the other bytes looks to be a don't care so they can be 0x00 without affecting the scrambled packet any further.

Note: There isn't any encryption to this protocol but more of a scrambled packets. If there were any type of encryption like AES, then I wouldn't figure out the pattern.

### The Channel Packet
So this is the packet for the channels. Each packet consist of 2 channels.\
`57 00 00 40 0A 2D 25 14 0A 2D 25 14 00 00 00 00 00 00 00 37 FF FF FF FF 6A 7E 32 61 6E 7A 36 65 62 76 30 63 0A C8 25 14 0A C8 25 14 00 00 00 00 00 00 00 37 FF FF FF FF 6A 7E 32 61 6E 7A 36 65 62 76 30 63`\
The **0x57** looks to a command for **Write**. The next 2 bytes is the address to write the rest of the packet to. The **0x40** indicates how many bytes to write, in this case is 64 bytes.





### Documentation work in progress...