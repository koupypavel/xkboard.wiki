# Examples
The demonstration examples for the LPC4327 are based on a set of examples from the microcontroller manufacturer. Based on the libraries for the LPC43xx series chips and the library for the proposed board described above, it is easy to use virtually all available peripherals, timers and support circuits integrated directly into the microcontroller.
For the FPGA, various custom demonstration uses are provided by the manufacturer especially for manufacturer specific components. Within the FPGA, the example of using an EFB module and programming the FPGA using the I2C bus was used. 

## Blink
In order to program the MCU using the debug circuit, the correct firmware must be loaded into the MCU debug circuit. Alternatively, the firmware can be loaded using an external adapter or using a serial link in ISP mode. The MCU board provides three general purpose LEDs connected to pins P6_7, P6_9, P6_11. The LEDs will flash at a frequency of 1 Hz. The example also uses buttons embedded under identifiers SW3 and SW4. These are connected to pins P6_3 and P6_6.The buttons are used to change the flashing frequency. As already indicated above, the src directory where the source files are located contains the given API for the PCB labeled as "XKboard MCU 1.0" i.e. the files board.c and board.h in library form. An application compiled using the development environment, cross compiler and debug configuration can be tested using a GDB server running within the OpenOCD environment. The microcontroller application uses the Board_Init() function which is always called and contains calls to initialize the debug output on UART0, setting the pins available on the board to the basic GPIO function. Initialization of LEDs and buttons. Flashing of LEDs is possible e.g. by using the auxiliary function Board_LED_Toggle(pin), which inverts the state of the specified pin. In this case, just use the numbering 0-2

![image](https://user-images.githubusercontent.com/10815404/179639465-973eaa77-a3b1-4880-a19e-8a3a9ab6551f.png)

The example with the flashing of the LEDs depending on the pressed buttons is implemented on the FPGA as a circuit with counters simulating different flashing frequency and using the buttons and multiplexer the flashing source is selected, which is fed to all three assembled LEDs D1-D3. The circuit in the FPGA is illustrated in Figure 10.2. This circuit is then augmented with a Reveal logic analyzer to monitor the individual signals used in the circuit. The change captured by the Reveal analyzer in Figure 10.3 shows the moment when the S1 button was pressed and an output with a 10 Hz flicker rate is selected.

Translated with www.DeepL.com/Translator (free version)
![image](https://user-images.githubusercontent.com/10815404/179639561-d0aed662-b3d1-4bd7-9b61-333b41a6445d.png)


## Arduino shield
## 3D printed servo arm with joystick