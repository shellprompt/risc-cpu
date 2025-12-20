# Devlog 1 - 8 Byte Module w/ read/write.
Date: 20/12/2025 

Today, I worked on the basic structure of the RAM system of the risc-cpu project. I know that RAM is not part of the CPU, however I have to store machine code somewhere.

![image1](assets/devlog-1_label_1.png)
Note: s1 is purely for switching the displays on. s2 is for the "always-on" input flags, discussed below. 

---

I began by creating the Pointer System, using a 1 Bit 1:8 Demultiplexer to choose which register should have the "SET" flag toggled. This would allow the INPUT buffer (which had the "LOAD" flag always-on.) to copy data to the target register.
The reason for this is that in the game "Build Logic", there cannot be multiple inputs, however there can be multiple outputs. Therefore, I am using buffers for INPUT and OUTPUT.

The "V" input for the Demultiplexer is the value, which is set to 1 by the user when they want to store data. The 1 value is carried to the target register's "SET" input, which copies the data from the input buffer.

I am also using an 8 Bit 8:1 Multiplexer to "load" the data when reading. All registers in this 8 byte module have the "LOAD" flag always-on. I also have the OUTPUT buffer's "SET" flag always-on, but the "LOAD" flag is controlled based on a user input.
The reason for this is that if S1, S2 and S3 are 000, the demux will load the data on the PTR 0 Register, which we do not want.

![image1](assets/devlog-1_label_3.png)

The registers are arranged like this, synonymous to the layout of the inputs for the multiplexer.

![image1](assets/devlog-1_label_2.png)
