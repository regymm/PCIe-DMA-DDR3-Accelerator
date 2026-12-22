# Kintex 7 FPGA PCIe Card on Tentalab Usage Guide
## Hardware Setups

Rapberry Pi CM5 and PCIe bridge chip baseboard is replaced by Tentalab

Tentalab has component Raspberry Pi CM5

Tentalab has component PCIe slots

Tentalab has component JTAG access either with external FT232 based dongle or access by RPi CM5 GPIO bitbang

Tentalab has many copies of Power supplies including 5V USB-C jack 12V jack 12V ATX 12-pin jack 12V ATX 6-pin jack

Tentalab has purpose or intent Provide a low-cost versatile low-power reconfigurable accelerator platform

Tentalab has prerequisite 12V Power supply

Tentalab has prerequisite Ethernet or WiFi network

Tentalab has prerequisite No mandatary SD Card or USB slot or Ethernet slot or HDMI output

Tentalab has prerequisite Need proper thermal management to avoid overheat

Tentalab has behaviour Remotely accessible board and power button

Tentalab has behaviour Passes 10 Gbps loopback on the PCIe lanes

Tentalab note/remark funded by NLnet NGI0 Entrust

Any Xilinx or other FPGA PCIe card is replaced by Card

Card has prerequisite 12V Power supply

Card has prerequisite JTAG connector

Card has behaviour Work as a PCIe device under the RPi CM5

Card has behaviour Run custom FPGA bitstream

Card has component DDR3 memory

## Our FPGA Card

K480T card has name YPCB-00338-1P1

K480T card named after FPGA part xc7k480tffg1156-2

K480T card has component FPGA part xc7k480tffg1156-2

K480T card has prerequisite Using licensed earlier Vivado version or free latest version or OpenXC7

K480T card has component Two DDR3 channels MT41K256M8 2 Gb x8 total 4 GB with no DM pins thus no write gating and on HR banks without ODELAYE2

K480T card has component 200 MHz differential oscillator on the DDR3 bank

K480T card has component 50 MHz common oscillator on pin AA28

K480T card has component Standard 2x7 2 mm pitch JTAG connector

K480T card has prerequisite 100 MHz PCIe REFCLK from the slot on MGTREFCLK0_116

K480T card has property PCIe lane 0 is GTX X0Y23 in quads 115 and 116

K480T card has property reset pin for PERST is Y26 in pcie_7x constraints

K480T card has property unclear information of board reset input AC24 with unused pins pulled up that may depends on board variations

K480T card has property banks 14 and 15 are 1V8 but using LVCMOS33 in OpenXC7 also works

K480T card has prerequisite Unlike most PCIe cards it requires 3V3 input on PCIe slot to work

K480T card has prerequisite Need proper thermal management to avoid overheat with default bitstream while custom PCIe plus DDR3 bitstream does not provide a lot of heat

## Bringup Software Requirements

Vivado release 2023.2 is used, but any version should suffice.

OpenXC7 consists of yosys and nextpnr and prjxray-db and prjxray

OpenXC7 has version docker image regymm/openxc7:202611 with nextpnr himbaechel 42d06c5 and prjxray-db 0c3504f which is mainly used for Kintex 7 PCIe dev

OpenXC7 has version native arm64 image regymm/openxc7:202611-arm64 for the CM5 that may easily run out of memory on 4 GB CM5

OpenXC7 has version openxc7 toolchain-nix flake with its own Makefile requirements

OpenXC7 has prerequisite chipdb generation of Kintex 7 480t may need 16 GB memory

OpenXC7 has behaviour Uses 2 to 3 hours to compile the ZTAChip design

OpenXC7 has behaviour Can try specify seed to try luck with routing timing usage

OpenXC7 has behaviour A 12 hour compilation can also give a working bitstream

pcie_7x defined as free software PCIe endpoint for Xilinx 7 Series FPGAs under CERN OHL license

pcie_7x has source GitHub regymm/pcie_7x

pcie_7x used for endpoint on the Kintex 7 cards

UberDDR3 used for open DDR3 controller with AXI4 interface

ZTAChip used for accelerator SoC with a VexRiscv CPU with many official demos

openFPGALoader used for programming cards over CM5 GPIO by bitbang

OpenOCD RISC-V fork used for debugging and ELF loading for the ZTAChip SoC over JTAG

Vivado IBERT used for loopback and card-to-card QSFP link tests

Vivado IBERT note/remark Must reset receiver on link establishment or bitstream programming or BER will not shown correctly

## PCIe Bringup Guide

Board power on, check card running [4 side LEDs on], make sure 1. RPi 2. Bridge chip 3. Power mozdules and big inductors 4. FPGA Cards not overheat.

Program bitstream, using both GPIO bitbang and JTAG Dongle is not OK!!

PCIe bringup:

setpci -s 02:02.0 "CAP_EXP+30.w=0001:001f"

setpci -s 02:02.0 "CAP_EXP+10.w=0010:0010"

setpci -s 02:02.0 "CAP_EXP+10.w=0000:0010"

echo 1 > /sys/bus/pci/rescan

lspci

Good lspci showup but BAR not shown even after reboot, wrong FFFF BAR content, or MSI not working are possible errors with marginal timing

E.g. UART kernel driver test:

cd pcie_7x/pcie_7x_uart && make && sudo insmod pcie_7x_uart.ko

picocom -b 115200 /dev/ttyS1

## ZTAChip Testing

This section discusses the testing procedures of Tentalab through the deployment of the ZTAChip accelerator along with the PCIe component.

## ZTAChip Testing

Intially,one should know that the ZTAChip is not a standalone project. It is an accelerating chip for AI and DSP applications that are run counting on the RISC-V ISA-based orchestration. However, it is more generic than typical accelerators counting on the DSA it has allowing for hosting different applications on it.

One can then conclude that the ZTAChip is a hardware design with capability of doing AI and and DSP related processing faster than the standalone RISC-V. This is what we call acceleration.

ZTAChip enables AI acceleration.

ZTAChip enables DSP acceleration.

ZTAChip enables tensor processing acceleration.

ZTAChip contains dedicated programmable tensor processing cores.

DSP stands for Digital Signal Processing.

DSP has example edge detection.

DSA stands for Domain-Specific Architecture.

DSA is used by ZTAChip.

An important concept has to be explained as well is Hardware/Software Co-design. It is where both hardware and software are working together in the same system targetting the completion of a certain processing. It is now clear that the ZTAChip is the hardware part while the RISC-V is representing the software part. It is worth mentioning that the ZTAChip itself involves tensor cores in its architecture that need to be programmed as well.

ZTAChip Project is based on Hardware/Software Co-design.

ZTAChip Project contains Hardware Part is represented/modelled by ZTAChip.

ZTAChip Project contains Software Part is represented/modelled by RISC-V.

ZTAChip Project makes use of RISC-V for orchestration.

The ZTAChip hardware block is embedded in an FPGA-hosted SoC that contains both the ZTAChip and the RISC-V.

For OpenXC7 compatibility, Xilinx primitives in the SoC were replaced by open-source ones that were verified against the Xilinx designs output. Additionally, the clocking wizard was replaced by MMCM instance to avoid using proprietary blocks. Moreover, the MIG memory controller was replaced by UberDDR3 memory controller configured on using 1 lane of the memory.

OpenXC7 does not contain proprietary Xilinx primitives.

MIG controller is replaced by UberDDR3.

Clocking wizard is replaced by MMCM.

proprietary Xilinx primitives is replaced by Open-source primitives tested by SystemVerilog testbenches contains original primitives.

The software program is loaded to the RISC-V via JTAG interface using GDB Debugger and OpenOCD.

Software Program loading makes use of JTAG.

Software Program loading makes use of OpenOCD.

Software Program loading makes use of GDB Debugger.

The build procedures for the software programming of the ZTAChip are to be discussed. It mentions both infomation coming from the original project repository and a demo for a computer vision program.

The ZTAChip documentation uploaded on "https://ztachip.github.io/GettingStarted.html#1-software-build-procedure" has the essential requirements for building the toolchain and getting the environment ready for proper compilation.

ZTAChip documentation contains procedures for building the toolchain.

ZTAChip documentation contains procedures for compiling and building demo and custom softwares.

At regymm repository, "https://github.com/regymm/PCIe-DMA-DDR3-Accelerator/tree/main/4-ZTAChip%20Porting/software%20files", there are 2 scripts uploaded openocd_launch.sh and program1_run.sh besides the compiled program for a computer vision demo that was provided originally in the main ZTAChip repository.

openocd_launch&period;sh represents/models creating an OpenOCD terminal for listening on the JTAG port connected to the PC.

program1_run&period;sh represents/models opening GDB debugger terminal for uploading the compiled software.

program1&period;txt represents/models loading and running the program GDB commands.

For running the demo on the board, one should open two terminals where in the first one the openocd_launch.sh should be run while for the second terminal the program1_run.sh should be run. It should be noted that for the openocd terminal, the user should be guranteed sudo access. Additionally, in the second terminal after running the program1_run.sh, one should copy the program1_run.txt content to the second terminal in order to execute the demonstration.

Running the demo on the board has prerequisite opening a terminal and running openocd_launch&period;sh.

Running the demo on the board has prerequisite opening a terminal and running program1_run&period;sh.

Running the demo on the board has prerequisite executing commands present in program1_run&period;txt in the second terminal.

Running the demo on the board has prerequisite the user should have sudo access.

