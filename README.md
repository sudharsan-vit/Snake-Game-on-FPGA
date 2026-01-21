# FPGA-Based Snake Game using Verilog and VGA

This repository contains the RTL design and FPGA implementation of a real-time Snake Game developed using **Verilog HDL** and a **VGA interface**.  
The project was implemented on the **Basys-3 FPGA (Xilinx Artix-7)** as part of an academic laboratory course.

The complete project is implemented purely in hardware, without using any processor or embedded software.

---

## Project Overview

- Platform: Basys-3 FPGA (Xilinx Artix-7)
- Language: Verilog HDL
- Display Interface: VGA (640×480 @ 60 Hz)
- Development Tool: Xilinx Vivado Design Suite
- Input: On-board push buttons
- Output: VGA monitor and seven-segment display

The design demonstrates real-time graphics generation, hardware-based game logic, and synchronous digital design techniques using FPGA technology.

---

## Key Features

- Fully hardware-based Snake Game implementation
- Real-time VGA signal generation (HSYNC, VSYNC, RGB)
- Modular RTL design
- FSM-based game control (start, play, game over)
- Collision detection and score tracking
- Smooth, flicker-free VGA output
- No use of soft processors or external memory

---

## System Architecture

The design is organized into the following major modules:

- Clock Divider (100 MHz → 25 MHz VGA pixel clock)
- VGA Timing Controller
- Game Logic Unit
- Snake Movement and Growth Logic
- Random Food Generator (LFSR-based)
- Collision Detection Logic
- Button Interface
- Seven-Segment Display Controller

Each module operates concurrently, highlighting the parallel nature of hardware design.

---

## Hardware Requirements

- Basys-3 FPGA Development Board (Artix-7)
- VGA Monitor
- VGA Cable
- USB cable for programming and power

---

## Software Requirements

- Xilinx Vivado Design Suite

Vivado is used for RTL design, simulation, synthesis, implementation, timing analysis, and bitstream generation.

---

## How to Run

1. Open the project in Xilinx Vivado
2. Add all Verilog source files and constraint (.xdc) file
3. Run synthesis and implementation
4. Generate the bitstream
5. Program the Basys-3 board using USB-JTAG
6. Connect the VGA output to a monitor
7. Use on-board push buttons to control the snake

---

## Results Summary

- Successful real-time hardware execution on FPGA
- VGA output at 640×480 resolution with stable refresh rate
- Correct snake movement, food generation, and collision detection
- Low logic utilization with no timing violations


---

## Reference

N. Singhal and M. S. Narula,  
"FPGA Implementation of Snake Game Using Verilog HDL,"  
International Research Journal of Engineering and Technology (IRJET), 2018.
