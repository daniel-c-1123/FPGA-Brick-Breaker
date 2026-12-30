# FPGA Brick Breaker

## Project Overview
This project recreates brick breaker using an FPGA. The FGPA drives a VGA monitor to display the game and takes inputs from buttons, switches, and an accelerometer chip to control the game. The switch inputs can adjust the puck speed, reset the game, and swap between button and tilt controls. With button controls, the paddle can be moved left and right by pressing two buttons. With tilt controls, the paddle can be moved by tilting the board left and right. To measure tilt, the FPGA communicates with an accelerometer chip via 3-wire SPI. I started this project for the purposes of learning digital design, SystemVerilog, and FPGA.

## Demo Video
A short demo video of the game can be viewed [here](https://drive.google.com/file/d/1CqT_u96qDHR4IjhVdggwrSt6mOE15Dk5/view).  
0:00 : I start the game with button controls with and a slow moving puck.  
0:16 : I increase the speed of the puck.  
0:40 : I reset the game, switch to tilt controls, and slow the puck slightly.

## Core File Summary
These are the main modules required to run the brick breaker game. I wrote all of the modules from scratch, with the exception of one IP Core used to instantiate a PLL. 
| Module  | Description |
| ------------- | ------------- |
| pong_logic.sv  | Contains the game's core logic; instantiates all game objects, tracks object positions & collisions, and calculates the VGA pixel color.  |
| vga_sync.sv  | Generates the Vsync and Hsync signals to drive the VGA monitor.  |
| border.sv  | Draws the boundaries of the playing area.  |
| brick.sv  | Draws the breakable brick objects.  |
| object.sv  | Draws a generic object; used for the paddle & puck objects.  |
| accelerometer_read_y.sv  | Reads tilt measured by the accelerometer chip; also initializes the accelerometer settings.|
| spi_controller_v3.sv  | Controller to communicate with the accelerometer chip via 3-wire SPI.|
| signed_to_unsigned.sv | Converts the signed reading of the accelerometer to an unsigned number. |
| pll_50_to_1.v  | PLL IP core used to generate a 1 MHz clock from the on-board 50 MHz clock.  |
| synchronizer.sv  | Synchronizer used for clock domain crossing from the accelerometer interface (1MHz) to the main game logic (50 MHz).  |
| pong_top_level.sv  | Top-level module used to package everything into an instance of the brick-breaker game |
| vga_top_wrapper.sv  | Wrapper module used to connect pins of the FPGA. |

## VGA Signal Generation
In order to drive a VGA monitor, the FPGA needs to produce 5 signals: **RED**, **GREEN**, **BLUE**, **HSYNC**, and **VSYNC**. Each clock cycle, the FPGA sends one pixel of data with color determined by the values of **RED**, **GREEN**, and **BLUE**. **VSYNC** and **HSYNC** define the dimensions of the screen. Imagine starting in the upper left pixel of the monitor and moving to the right one pixel with each clock cycle; a pulse on **HSYNC** indicates that the end of the row has been reached and that we should move back to the left and start a new row (aka scanline). After drawing several hundred scanlines, a pulse on **VSYNC** indicates that the bottom of the screen has been reached and we should move back to the upper left corner to begin a new frame.

The exact timing of **HSYNC** and **VSYNC** can be fully described by four parameters: display area, front porch, sync pulse, and back porch, depicted below:

![image1](https://github.com/daniel-c-1123/FPGA-Brick-Breaker/blob/main/images/vga_timing.jpg)

I used a monitor with non-standard resolution (1024 x 600) but with some experimentation, I found the following timings suitable. Given these timings and a 50MHz pixel clock, I'm able to drive the VGA monitor at 61 FPS.

<div align="center">
  
|   | HSYNC (pixels) |VSYNC (lines)|
| ------------- | ------------- |-----------|
| display| 1024 | 600 |
| front porch  | 40| 3|
| sync pulse  | 104 |10 |
| back porch  | 144 |11 |

</div>


## Drawing objects
Each object is represented by its own module which tracks its properties like position, color, speed, etc. Every clock cycle, each object checks the current pixel coordinates and outputs an RGB pixel: black if the coordinate does not contain the object, or white if it does (note: I only use white rectangular objects in this project, but this can also include other colors to draw complex sprites). Then, the pixel is sent to the VGA monitor.

While VGA signals need to be calculated every clock cycle, the game state should only update once per full video frame (equivalent to once every 818688 pixel clocks). Thus, a secondary clock pulses once per frame and signals a game-state update during the vertical blanking period. Values that get updated include puck position, puck direction of movement, paddle speed, and brick status (broken/unbroken). 

## Collision logic

Keeping the paddle within playing boundaries is a simple task: since it can only move on one axis and the boundaries do not change, I can impose an upper and lower limit on the x-position of the paddle. On the other hand, the puck can move anywhere on the screen and collide with disappearing bricks & and a moving paddle. In order to detect collisions, I mark four "hot spots" on each side of the puck as shown below in red:
<div align="center">
  
![image2](https://github.com/daniel-c-1123/FPGA-Brick-Breaker/blob/main/images/puck%20hotspots.bmp)

</div>

Whenever one of the hotspots overlaps with a game object (border, paddle, or brick), it raises a collision "flag", keeping in mind which side the collision was on. Between frames, all flags are reset and objects update based on which were active. The relevant objects to update are bricks (which disappear on collision) and the puck (which changes direction depending on which sides were hit).  

Note that a small area around each puck corner is excluded from the collision region. This is necessary because the corners are shared by two directions (e.g. a collision on the left side of the puck might include the top left corner and incorrectly flag a collision with the top side).

## Accelerometer interfacing & SPI

In addition to button inputs, it's also possible to pick up the FPGA board and tilt it left and right to control the paddle. This made use of an ADXL345 accelerometer chip to measure the tilt of the device. In order to configure & read measurements off the accelerometer, the FPGA must read and write to the accelerometer's register map using SPI. 3-wire SPI requires the FPGA to drive three signals: **CS**, **SCLK**, and **SDIO**. 

<div align="center">
  
![image3](https://github.com/daniel-c-1123/FPGA-Brick-Breaker/blob/main/images/spi%20timing.png)

</div>

When idle, **CS** and **SCLK** remain HI. To initiate a transaction, the FPGA asserts **CS** and begins pulsing **SCLK**. Then, bits are transmitted on **SDIO** once per clock pulse. A breakdown of the transmission is as follows:

**Byte 1**
* **Bit 0: R/W.** 1 indicates a read transaction and 0 indicates a write transaction. Read transactions instruct the ADXL345 to return the value of a register; this is mostly used to read acceleration data. Write transactions write a byte into the ADXL345's memory; this is mostly used to configure device settings (e.g. 0x08 must be written to the "POWER_CTL" register to begin taking measurements).
* **Bit 1: MB.** 0 indicates that a single register will be read/written, for a total of two bytes in the transmission. 1 indicates that multiple registers will be read/written, for a total of three or more bytes in the transmission. I use multi-byte reads to fetch y-acceleration data, which spans two bytes in the register. 
* **Bits 2-7:** Register address. These 6 bits specify which register address will be read/written.

**Byte 2**  

* **Bits 0-7: Data byte.** During a read transaction, the ADXL345 drives **SDIO** to transmit a byte in its register. During a write transaction, the FPGA drives **SDIO** and the ADXL345 writes the data byte into its register. 

**Bytes 3+**
* **Bits 0-7: Data byte.** This is the same as byte 2, but bytes 3+ are only transmitted in multi-byte transactions (when MB is set).

To test my SPI controller, I tried to read address 0x00. This points to the "DEVID" (device ID) register, which is a read-only register that always contains 0xE5. Below is the resulting transaction. These waveforms are actual on-board signals I took using Quartus's Signal Tap Logic Analyzer: 

<div align="center">

![image4](https://github.com/daniel-c-1123/FPGA-Brick-Breaker/blob/main/images/read_devid.bmp)

</div>

The first byte transmitted reads 10000000. This indicates a read request(1), single byte (0), of register 0x00 (000000).  The second byte of transmission, sent by the ADXL345, reads 11100101. This matches the expected value, 0xE5. Note that the ADXL345 samples **SDIO** on the rising edge of **SCLK** and updates **SDIO** on the falling edge of **SCLK**.

## SPI Controller Design

I designed two modules to handle accelerometer interfacing. The first one "spi_controller_v3" handles the SPI signals, specifically the serialization/deserialization of **SDIO** and driving the **CS** and **SCLK** signals. The second module "accelerometer_read_y" controls which messages are sent; to be specific, it invokes the first module to initialize the ADXL345's settings with a few write transactions, then periodically sends read requests to poll the acceleration reading. 

Here's the FSM design of "spi_controller_v3":

<div align="center">

![image5](https://github.com/daniel-c-1123/FPGA-Brick-Breaker/blob/main/images/SPI%20Controller%20FSM.jpg)

</div>

While **IDLE**, the module waits for a **START** signal. When the **START** signal is received, it checks the R/W bit and enters either the **READ** or **WRITE** state. An internal counter **i** starts at 15 and counts down each with each transmitted bit; when **i** reaches 0,  two full bytes have been transmitted and the state moves from **READ**/**WRITE** to **DONE** for one cycle. The FSM pulses a "done" signal to indicate the completion of transmission, then returns to **IDLE**. For a multibyte read/write, the counter **i** is increased to transmit extra bits. 

The FSM for "accelerometer_read_y" is simpler:

<div align="center">

![image6](https://github.com/daniel-c-1123/FPGA-Brick-Breaker/blob/main/images/READ%20Y%20FSM.jpg)

</div>

During the **IDLE** state, the module prepares the SPI message and waits for a **START** signal which pulses periodically at 100Hz. Then, it enters the **START** state for one cycle and signals "spi_controller_v3" to begin the SPI transaction. Then, the module waits for the SPI transaction to finish before returning to **IDLE**. On power-up, the module first sends WRITE transactions to initialize a few settings, then switches to READ transactions to poll the y-acceleration.


## Parts & Technologies used
* DE10-Lite Development Board (MAX-10 FPGA chip)
* ADXL345 Accelerometer Chip (G-Sensor)
* VGA Monitor
  
* Quartus for synthesizing HDL
* Questa-Altera FPGA edition for testbenching
