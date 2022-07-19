# IDE

MCUXpresso IDE is an environment designed for microcontrollers from NXP. This environment is compatible with the debug circuit used and allows the main LPC4327 microcontroller to be programmed with automatically generated support files with clock, memory and peripheral configuration and Makefile for translation using the GNU Arm Embedded compiler.

## New project
The creation of a new project for our board is based on the creation of a new LPCOpen C/C++ project that will use the xkboard_mcu_4327 project or library, which extends the lpc_chip_43xx base library for programming the NXP LPC43xx microcontroller. For use in the MCUXpresso IDE, the creation of a new project can use existing projects in a given working directory or workspace if it is part of the workspace or imported through the IDE tools. When a given project is selected, a static library is automatically generated, which is then linked with your newly created project. This makes the whole development process much easier and faster.As already mentioned, for the MCU board, the manufacturer has created a program abstraction over individual writes to the SCU configuration registers and others, which allows simpler programming and eliminates the need to initialize individual I/O pins and communication buses or peripherals through the registers, which requires working with bit values and their offsets and is prone to error. All of this is already automatically preconfigured by the development environment and is mentioned for use without an IDE when compiling bare-metal, because even in this case it is advisable to use the available LPCOpen libraries. These source codes and the LPCXpresso4337 example board were used to create an API for our prototype board "XKBoard MCU v1.0", so that it was not necessary to initialize peripherals and individual pins and buses pin by pin. The generic prescription found in the board_api.h file is a set of basic functions that boards in general should provide to make their operation as simple as possible, whether for programming or debugging. This includes initializing the clock and processor or setting the multiplexer for the individual pins within a given enclosure and the assembled components. By implementing the mentioned functions in the board_api.h file, which is not mandatory to implement, but it is convenient to continue working with an already usable platform and not only with a board of non-cooperating components. The specific implementations in the case of our platform are in the files board.h and board.c, these files contain specific functions for initializing the peripherals according to the specifications of the prototype board, according to the given pins and the specific model of the microcontroller of the LPC43xx series, in the case of the prototype board the LPC4327 is fitted specifically. Next, we will briefly describe the newly created project and the possibilities of setting up the specific microcontroller.



## Flashing an application
Flashing the application is possible in several ways, it is possible via the USB interface so called drag-and-drop, i.e. by dragging the desired firmware in binary form. It is also possible to upload the firmware via UART or USB if the microcontroller enters ISP mode on the interface at startup. The basic mode that the LPC43xx enters when the dedicated pins are in logic zero in boot mode is UART ISP mode. In this mode, the microcontroller communicates on pins P2_0 and P2_1 or also pins 3 and 4 in the MCU_IO group. To enter the USB ISP mode, it is necessary to fit a 12 MHz external oscillator and the correct combination of logic levels of the boot pins.


## Debug

## Pinout
![image](https://user-images.githubusercontent.com/10815404/179639063-c54b35b8-d236-4e18-9c96-ac6863a9853b.png)
![image](https://user-images.githubusercontent.com/10815404/179639069-ea8def5d-62c8-4ebc-b388-0c12ac1521b5.png)
![image](https://user-images.githubusercontent.com/10815404/179639073-b15608c1-1230-4dec-b38a-6b3b4accb078.png)


