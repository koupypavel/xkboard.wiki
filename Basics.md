# IDE

MCUXpresso IDE is an environment designed for microcontrollers from NXP. This environment is compatible with the debug circuit used and allows the main LPC4327 microcontroller to be programmed with automatically generated support files with clock, memory and peripheral configuration and Makefile for translation using the GNU Arm Embedded compiler.

## New project
The creation of a new project for our board is based on the creation of a new LPCOpen C/C++ project that will use the xkboard_mcu_4327 project or library, which extends the lpc_chip_43xx base library for programming the NXP LPC43xx microcontroller. For use in the MCUXpresso IDE, the creation of a new project can use existing projects in a given working directory or workspace if it is part of the workspace or imported through the IDE tools. When a given project is selected, a static library is automatically generated, which is then linked with your newly created project. This makes the whole development process much easier and faster.


## Flashing an application
Flashing the application is possible in several ways, it is possible via the USB interface so called drag-and-drop, i.e. by dragging the desired firmware in binary form. It is also possible to upload the firmware via UART or USB if the microcontroller enters ISP mode on the interface at startup. The basic mode that the LPC43xx enters when the dedicated pins are in logic zero in boot mode is UART ISP mode. In this mode, the microcontroller communicates on pins P2_0 and P2_1 or also pins 3 and 4 in the MCU_IO group. To enter the USB ISP mode, it is necessary to fit a 12 MHz external oscillator and the correct combination of logic levels of the boot pins, see Table 8.1.
