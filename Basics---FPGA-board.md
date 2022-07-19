## FPGA platform
In a similar fashion  to the tools we have presented for programming, recording and debugging applications for the microcontroller platform, we will also present tools for working with the FPGA board. The FT2232HL chip from FTDI is embedded within the board and serves as a JTAG adapter to communicate with the JTAG interface in the FPGA. The development environment supplied with the FPGA can also work with this chip connected to the PC host via USB. In this chapter, we will introduce the configuration tool for the FT2232HL, which is used as a JTAG adapter, as well as the Lattice Diamond development environment itself. We will outline the necessary steps for successful synthesis and upload of the configuration chain, and we will also discuss debugging our design using the Reveal logic analyzer. In a similar vein to the tools we have listed for programming, recording, and debugging applications for the microcontroller platform, we will also list the tools for working with the FPGA board. Embedded within the board is FTDI's FT2232HL chip, which serves as a JTAG adapter to communicate with the JTAG interface in the FPGA. The development environment supplied with the FPGA can also work with this chip connected to the PC host via USB. In this chapter, we will introduce the configuration tool for the FT2232HL, which is used as a JTAG adapter, as well as the Lattice Diamond development environment itself. We will outline the necessary steps for successful synthesis and upload of the configuration chain, and we will also discuss debugging our design using the Reveal logic analyzer. 

##IDE
In contrast to the translation of a microcontroller program, it is not nearly possible to choose an IDE-free translation approach for FPGA configuration string synthesis using only LSE for synthesis and a translation manager such as CMake or Automake. Lattice Diamond is a complete development platform that allows a developer to completely design, write and de-simulate a circuit design for an FPGA chip and then use the available utilities to create the necessary JEDEC file, i.e. a configuration file, which is then written to the FPGA's internal flash memory or directly to SRAM using the JTAG interface. We will briefly introduce the development environment and show the basic "workflow" and the necessary utilities. In general, it is a classic project-oriented design editor in a form similar to the MCUXpresso tool from the previous chapter. 
![image](https://user-images.githubusercontent.com/10815404/179640848-b9ce7dab-ccab-4c63-82f4-dbf61926f4f2.png)

## New Project

## Synthesis

## Logical analyzer
## Pinout
![image](https://user-images.githubusercontent.com/10815404/179638879-40bc7fa6-3084-4822-9dcc-f157f1cc59bc.png)
![image](https://user-images.githubusercontent.com/10815404/179638927-0f44e568-9d8b-4785-b46d-0b84c2260a21.png)
![image](https://user-images.githubusercontent.com/10815404/179638946-165ff923-c8c1-48ff-964c-87695e90a4f5.png)