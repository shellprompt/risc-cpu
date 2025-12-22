# Devlog 2 - 128 Bytes of Memory w/ read/write.
Date: 22/12/2025 

Today I worked on expanding my RAM system to 128 bytes, so I can write complex programs that require larger storage. 

I began by compressing the 8 byte system shown in [Devlog 1](1-basic-memory.md) so that my system can be compact. I also added direct memory reading on a large scale by connecting each register to a "Mini HEX Color Display". This object can display 1 byte of data in HEX. I used quick-not pairs for "micro-buffers" within each 8 byte module.
image1

![image1](assets/devlog-2_label_1.png)

I then connected these in an array, modifying the pointer system to allow 128 bytes. 

![image2](assets/devlog-2_label_2.png)


The modification allowed the 6th bit to serve as a pointer between which 64 byte sector I am attempting to access. I used an array of AND gates and NOT gates connected to the 'PTR' register, so that if the 6th bit was true, then the AND gate array would be true, and therefore it would be reading data from the 2nd 64 byte array.

![image3](assets/devlog-2_label_3.png)

Display (with randomized RAM):

![image4](assets/devlog-2_label_4.png)

72 in binary is: 01110010 (7th bit is omitted from the display)

The pointer system works as such:
- 7th Bit: "read" flag (when True, it will read/write the data)
- 6th Bit: "choice" (which 64 byte sector are we selecting)
- 5th - 3rd Bit: which row we are selecting
- 2nd to 0th Bit: which column are we selecting

In the pointer system with the "72" pointer, we will be reading
From the 2nd sector
on the 6th row (starts at 0)
at the 2nd column (starts at 0)

Example Pointer:

![image5](assets/devlog-2_label_5.png)




