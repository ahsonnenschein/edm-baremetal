# EDM Bare Metal Controller

## Overview
Bare metal EDM controller for QMTech ZYJZGW Zynq-7010 with AD9226 dual-channel ADC.
No Linux — runs directly on the ARM Cortex-A9 with lwIP for TCP networking.

## Why bare metal?
The Vivado 2023.2 FSBL doesn't boot on the QMTech board (PLL parameter incompatibility
with the vendor's Vivado 2018.3 design). On Linux, the bitstream must be loaded before
the kernel starts, but without a working FSBL we can't include it in BOOT.BIN. Bare metal
eliminates this problem — the standalone app loads the bitstream as part of initialization.

## Architecture
```
BOOT.BIN contains:
  1. FSBL (from vendor's HWH — must match board's DDR/PLL config)
  2. EDM bitstream (our PL design with AXI interconnect + EDM + AD9226)
  3. Standalone app ELF (lwIP TCP server + EDM register access + PSU UART)
```

The standalone app replaces Linux entirely. It:
- Initializes PS7 (DDR, UART, Ethernet, GPIO)
- Configures lwIP TCP/IP stack with DHCP
- Runs a TCP server on port 5006 (same protocol as xadc_server.py)
- Reads EDM registers via direct memory access (0x43C00000)
- Controls DPH8909 PSU via PS UART1
- Streams status JSON and waveform data to the operator console

## Requirements
- **Vitis 2023.2** (or Xilinx SDK) — for ARM cross-compiler and BSP libraries
- **Vivado 2023.2** — for bitstream (already built in edm-fpga repo)
- **QMTech ZYJZGW board** — XC7Z010-1CLG400C
- **AD9226 ADC board** — dual channel 12-bit 65 MSPS

## Reference
- Vendor lwIP example: `qmtech_ref/Test_Examples_Non_Linux/Project05_LwIP.zip`
- EDM FPGA design: `github.com/ahsonnenschein/edm-fpga` (bitstream, RTL, constraints)
- Operator console: `edm-fpga/software/operator_console.py` (PySide6 GUI — unchanged)

## Board details
- IP: DHCP (fallback 192.168.2.10)
- UART0: serial console (115200 baud, CH340 USB)
- Ethernet: MII via PS GEM0 EMIO (IP101GA PHY)
- AXI GP0: EDM registers at 0x43C00000 (4KB)
- FCLK0: 50 MHz (must match vendor's IO PLL — do NOT change to 100 MHz)
- ADC clock: 12.5 MHz (50 MHz / 4, via ad9226_capture.v)

## Key lesson: FCLK0 must be 50 MHz
The vendor's IO PLL is configured for 1200 MHz (33.333 MHz × 36). Changing FCLK0
from 50 MHz to 100 MHz causes Vivado to recalculate the IO PLL parameters, which
breaks DDR initialization. Keep FCLK0 at 50 MHz and use a clock wizard in PL if
higher frequencies are needed.
