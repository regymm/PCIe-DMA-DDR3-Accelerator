**Disclaimer: The Documentation is AI-generated and may make mistakes**

### Hardware Setups

The Tentalab system replaces the Raspberry Pi CM5 and the PCIe bridge chip baseboard with a new setup. The Tentalab system includes a Raspberry Pi CM5, PCIe slots, JTAG access via either an external FT232-based dongle or GPIO bitbang on the Raspberry Pi CM5, and various power supplies such as 5V USB-C, 12V ATX 12-pin, and 12V ATX 6-pin. The Tentalab system is designed to provide a low-cost, versatile, and low-power reconfigurable accelerator platform, requiring a 12V power supply, an Ethernet or WiFi network, and proper thermal management to avoid overheating. It also features a power button and remote accessibility.

### Our FPGA Card

The K480T card, named YPCB-00338-1P1, is based on the xc7k480tffg1156-2 FPGA part. It includes two DDR3 channels with MT41K256M8 2 GB x8 memory, a 200 MHz differential oscillator on the DDR3 bank, a 50 MHz common oscillator on pin AA28, and a standard 2x7 2 mm pitch JTAG connector. The card requires a 12V power supply, a JTAG connector, and proper thermal management to avoid overheating. It operates as a PCIe device under the Raspberry Pi CM5 and can run custom FPGA bitstreams. The card has a 100 MHz PCIe REFCLK from the slot on MGTREFCLK0_116, and PCIe lane 0 is GTX X0Y23 in quads 115 and 116. The reset pin for PERST is Y26 in pcie_7x constraints, and the banks 14 and 15 are 1.8V but use LVCMOS33 in OpenXC7, which also works. Unlike most PCIe cards, it requires 3V3 input on the PCIe slot to function. Proper thermal management is also necessary to avoid overheating with the default bitstream, and custom PCIe plus DDR3 bitstreams do not provide significant heat.

### Bringup Software Requirements

Vivado release 2023.2 is used, but any version should suffice. OpenXC7 consists of yosys, nextpnr, prjxray-db, and prjxray, with a Docker image regymm/openxc7:202611 containing nextpnr himbaechel 42d06c5 and prjxray-db 0c3504f, which is mainly used for Kintex 7 PCIe development. OpenXC7 also includes a native arm64 image regymm/openxc7:202611-arm64 for the Raspberry Pi CM5, which may run out of memory on a 4 GB CM5. OpenXC7 has a toolchain-nix flake with its own Makefile requirements and requires 16 GB memory for chipdb generation of Kintex 7 480t. It takes 2 to 3 hours to compile the ZTAChip design and can try specifying a seed to improve routing and timing usage. A 12-hour compilation can also yield a working bitstream. pcie_7x is a free software PCIe endpoint for Xilinx 7 Series FPGAs under CERN OHL license, with source code available on GitHub (regymm/pcie_7x). UberDDR3 is an open DDR3 controller with an AXI4 interface, and ZTAChip is an accelerator SoC with a VexRiscv CPU, featuring many official demos. openFPGALoader is used for programming cards over the Raspberry Pi CM5 GPIO by bitbang, and OpenOCD is a RISC-V fork used for debugging and ELF loading for the ZTAChip SoC over JTAG. Vivado IBERT is used for loopback and card-to-card QSFP link tests, and it requires resetting the receiver on link establishment or bitstream programming to ensure correct BER display.

### PCIe Bringup Guide

To bring up the PCIe interface, power the board on and ensure all components, including the Raspberry Pi CM5, the PCIe bridge chip, power modules, and big inductors, are not overheating. Program the bitstream using both GPIO bitbang and JTAG dongle is not recommended. For PCIe bringup, setpci -s 02:02.0 "CAP_EXP+30.w=0001:001f". Ensure the card is running by checking the 4 side LEDs.
### ZTAChip Testing

This section outlines the testing procedures for the ZTAChip accelerator, which is integrated into a System on Chip (SoC) alongside the RISC-V processor. The ZTAChip is designed to accelerate AI and DSP applications, leveraging the RISC-V Instruction Set Architecture (ISA) for orchestration. It includes dedicated tensor processing cores, enabling faster processing of tensor operations and DSP tasks.

#### ZTAChip Acceleration Capabilities

The ZTAChip accelerates both AI and DSP tasks. It supports tensor processing, enabling faster execution of tensor operations. The ZTAChip also includes DSP cores, capable of performing edge detection and other signal processing tasks. The ZTAChip operates on a Domain-Specific Architecture (DSA), which is a hardware/software co-design approach. This means both hardware and software components work together to achieve a specific processing task.

#### Hardware/Software Co-design

The ZTAChip is a hardware design that works in conjunction with the RISC-V processor. The ZTAChip itself involves tensor cores that need to be programmed. The RISC-V processor acts as the software part, orchestrating the hardware. The ZTAChip is embedded in an FPGA-hosted SoC, which includes both the ZTAChip and the RISC-V processor.

#### OpenXC7 Compatibility

To ensure compatibility with OpenXC7, the SoC's Xilinx primitives were replaced with open-source alternatives. Additionally, the clocking wizard was replaced with an MMCM instance, and the MIG memory controller was replaced with an UberDDR3 memory controller configured using a single lane of the memory. This process involved verifying the open-source alternatives against the original Xilinx designs.

#### Software Program Loading

The software program is loaded to the RISC-V processor via the JTAG interface using GDB Debugger and OpenOCD. The build procedures for the software programming of the ZTAChip are detailed in the ZTAChip documentation, which includes essential requirements for building the toolchain and setting up the environment for proper compilation. The ZTAChip documentation also provides procedures for building the toolchain and compiling and building demos and custom software.

#### Demo Execution

For running the demo on the board, two terminals are required. In the first terminal, the `openocd_launch.sh` script should be executed to create an OpenOCD terminal listening on the JTAG port. In the second terminal, the `program1_run.sh` script should be executed to open a GDB debugger terminal for uploading the compiled software. The `program1.txt` file contains the commands to load and run the program. To execute the demonstration, the content of `program1.txt` should be copied to the second terminal and executed.

### ZTAChip Software Build Procedure

The ZTAChip documentation on "https://ztachip.github.io/GettingStarted.html#1-software-build-procedure" provides essential requirements for building the toolchain and setting up the environment for proper compilation. The infomation includes procedures for building the toolchain and compiling and building demos and custom software. At the regymm repository, "https://github.com/regymm/PCIe-DMA-DDR3-Accelerator/tree/main/4-ZTAChip%20Porting/software%20files", there are two scripts, `openocd_launch.sh` and `program1_run.sh`, along with the compiled program for a computer vision demo provided originally in the main ZTAChip repository.

#### OpenOCD Terminal

The `openocd_launch.sh` script creates an OpenOCD terminal for listening on the JTAG port connected to the PC.

#### GDB Debugger Terminal

The `program1_run.sh` script opens a GDB debugger terminal for uploading the compiled software.

#### Program Execution

The `program1.txt` file contains the commands to load and run the program. To execute the demonstration, the content of `program1.txt` should be copied to the second terminal and executed.
