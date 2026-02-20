# VHDL UART Transmitter (TX) – 8N1 (Start + 8 Data + Stop)

FPGA-ready UART TX module written in VHDL. Implements standard **8N1** framing:
**1 start bit (0)**, **8 data bits (LSB-first)**, **1 stop bit (1)**.
Includes a simulation-ready testbench for functional verification.

## Features
- UART TX frame generator: start/data/stop (8N1)
- Configurable baud rate via generics (clock frequency + baud rate)
- Clean, synthesizable RTL (no vendor-specific primitives)
- Testbench included (ModelSim/Vivado simulator friendly)
- Optional: busy/ready handshake (if your design has it)

## UART Frame (8N1)
Idle line = '1'  
Start bit = '0'  
Data bits = D0..D7 (LSB-first)  
Stop bit = '1'

## File Structure
- `src/` : UART TX RTL (VHDL)
- `tb/`  : Testbench (VHDL)
- `sim/` : (optional) scripts/wave configs
- `docs/`: (optional) frame diagram / notes

## Quick Start (Simulation)
1. Create a new project in **ModelSim** or **Vivado**.
2. Add VHDL sources from `src/` and the testbench from `tb/`.
3. Set generics:
   - `G_CLK_HZ = [e.g., 50_000_000]`
   - `G_BAUD   = [e.g., 115200]`
4. Compile and run simulation.
5. Observe `txd` waveform: start bit → 8 data bits → stop bit.

## Interface (Typical)
This module assumes an interface like:
- `clk`, `rst`
- `data_in(7 downto 0)`
- `send` / `start`
- `txd` (serial output)
- `busy` (optional) / `ready` (optional) / `done` (optional)

> If your exact port names differ, check the entity in `src/uart_tx.vhd`.

## Notes
- Designed to be a reusable block; you can pair it with UART RX for a full UART core.
- Verified by waveform inspection and testbench-driven stimulus.

## Need Custom FPGA/VHDL Work?
If you need help integrating UART into your FPGA design (or any RTL/VHDL work):
- RTL design & verification
- Vivado/ModelSim debug, timing closure
- Practical VHDL training (Farsi/English)

Email: mahyar.mohebnia.jahromi@gmail.com  
Telegram: https://t.me/mahyar_mohebnia
