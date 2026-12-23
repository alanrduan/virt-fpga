# Virtual FPGA Overlay

Using the Zynq-7000 SoC on the PYNQ-Z2 board, we create a virtual FPGA fabric on
top of an already existing physical FPGA. To program this virtual FPGA, a custom
compiler that acts as a replacement for Vivado is used. With this, it is
possible to emulate the ability to reprogram FPGA fabric without having a flash
a new bitstream onto the physical FPGA.
