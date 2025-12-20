# Devlog 1 - 8 Byte Module w/ read/write.
Date: 20/12/2025 

Today, I worked on the basic structure of the RAM system of the risc-cpu project. I know that RAM is not part of the CPU, however I have to store machine code somewhere.

<img width="1758" height="583" alt="label_1" src="https://github.com/user-attachments/assets/c0e8de84-8e46-40cd-8bf0-9aee4d975cfd" />
[^1]: Note: s1 is purely for switching the displays on. s2 is for the "always-on" input flags, discussed below.

---

I began by creating the Pointer System, using a 1 Bit 1:8 Demultiplexer to choose which register should have the "SET" flag toggled. This would allow the INPUT buffer (which had the "LOAD" flag always-on.) to copy data to the target register.
The reason for this is that in the game "Build Logic", there cannot be multiple inputs, however there can be multiple outputs. Therefore, I am using buffers for INPUT and OUTPUT.

The "V" input for the Demultiplexer is the value, which is set to 1 by the user when they want to store data. The 1 value is carried to the target register's "SET" input, which copies the data from the input buffer.

I am also using an 8 Bit 8:1 Multiplexer to "load" the data when reading. All registers in this 8 byte module have the "LOAD" flag always-on. I also have the OUTPUT buffer's "SET" flag always-on, but the "LOAD" flag is controlled based on a user input.
The reason for this is that if S1, S2 and S3 are 000, the demux will load the data on the PTR 0 Register, which we do not want.

<img width="865" height="366" alt="label_3" src="https://github.com/user-attachments/assets/bf0830be-5667-4cad-9397-6b36c7fd5408" />

The registers are arranged like this, synonymous to the layout of the inputs for the multiplexer.

<img width="524" height="503" alt="label_2" src="https://github.com/user-attachments/assets/b5dce813-38f7-414e-ba37-b76a1929f95d" />
