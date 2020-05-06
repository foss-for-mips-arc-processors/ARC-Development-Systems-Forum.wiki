Welcome to the ARC-Development-Systems-Forum wiki!


# Table of Contents

### [Development Platforms for ARC EM Processors](#development-platforms-for-arc-em-processors-1)

#### [ARC EM Software Development Platform (SDP)](#arc-em-software-development-platform-sdp-1)

#### [ARC IoT Development Kit](#arc-iot-dev-kit-1)

#### [ARC EM Starter Kit](#arc-em-starter-kit-1)

#### [ARC AXS101 Software Development Platform](#arc-axs101-software-development-platform-1)

### [Development Platforms for ARC HS Processors](#development-platforms-for-arc-hs-processors-1)

#### [ARC HS Development Kit](#arc-hs-development-kit-1)

#### [ARC HS4x/HS4xD Development Kit](#arc-hs4xhs4xd-development-kit-1)

#### [ARC AXS103 Software Development Platform](#arc-axs103-software-development-platform-1)

​

# Development Platforms for ARC EM Processors

## ARC EM Software Development Platform (SDP)

### Overview

![ARC EM Software Development Platform (SDP)](https://github.com/foss-for-synopsys-dwc-arc-processors/foss-for-synopsys-dwc-arc-processors.github.io/blob/master/images/arc_em_sdp_photo.jpg)

The DesignWare® ARC® EM Software Development Platform (SDP) is a flexible platform for rapid software development on ARC EM processors and subsystems. It is intended to accelerate software development and debug of ARC EM processor-based systems for a wide range of ultra-low power embedded applications such as IoT, sensor fusion, and voice applications.

The EM SDP includes an FPGA-based hardware board with commonly used peripherals and interfaces for extensibility. Downloadable platform packages containing different hardware configurations enable the board to be programmed with different ARC EM processors and subsystems. The packages also contain the necessary software configuration information for the toolchain and embARC Open Software Platform.
The development platform is supported by Synopsys’ ARC MetaWare Development Toolkit, which includes a compiler, debugger and libraries optimized for maximum performance with minimal code size. The embARC Open Software Platform (OSP), available online from embARC.org, gives developers online access to device drivers, FreeRTOS, middleware and examples that enables them to quickly start software development for their ARC-based embedded systems.

Key Features
- Xilinx Kintex-7 XC7K325T-2FBG676C
- 32 MByte Quad-SPI Flash memory (for configuration and operation)
- USB-JTAG bridge FT2232H
- FPGA configuration through:
  - JTAG
  - SPI Flash memory
- SPI Flash configuration through:
  - JTAG
  - USB
- Connectors
  - Arduino compatible pin headers
  - MicroBUS compatible pin headers
  - 3x Pmod compatible pin headers
  - 50 pin header 2.54mm (40 single-ended IO, 20 differential lanes, variable VCCIO)
  - Mictor Debug connector
  - 10 pin Debug connector 2mm
- 2 x 8 MByte PSRAM IS66WVC4M16EALL
- 32 MByte User Quad-SPI Flash memory
- Micro SDcard Socket
- Wireless module RS9113-NBZ-D1C (Wi-Fi/BT/BLE)
- 3-axis gyroscope, 3-axis accelerometer, 3-axis magnetometer MPU-9250
- Stereo Audio Codec MAX9880A
- 2 x PDM Microphones SPK0641HT4H-1
- 2 x 3.5mm RCA audio jacks (input/output)
- 100MHz User Clock Oscillator SiT8008
- Status LEDs, Power LED
  - 8 x User LEDs
  - Reset Buttons
  - User Button
  - 2 x 4bit User DIP switches
- 12V Power Supply
- 12V fan

### Documentation

- [ARC EM Software Development Platform (SDP)  - User Guide](docs/ARC_EM_SDP_User_Guide.pdf)
- [embarc Open Software Platform Documentation](https://embarc.org/embarc_osp)

### Software

- [embarc Open Software Platform](https://github.com/foss-for-synopsys-dwc-arc-processors/embarc_osp/releases)
- More [Free Open Source Software](https://embarc.org/iot.html) for DesignWare ARC EM Processors

### How to order

The boards can be [ordered online](http://www.trenz-electronic.de/DesignWare_ARC_EM) from the Trenz Electronic GmbH web site.

### Platform Packages

The platform packages can be requested [here](https://www.synopsys.com/cgi-bin/dwarcsw/req1.cgi)

### Support

- [Ask a question, report a bug or request an enhancement](Reporting-a-bug)


## ARC IoT Development Kit

### Overview

![ARC IoT Development Kit](https://github.com/foss-for-synopsys-dwc-arc-processors/foss-for-synopsys-dwc-arc-processors.github.io/blob/master/images/arc_iot_dev_kit2.png)

The DesignWare® ARC® IoT Development Kit includes a silicon implementation of the ARC EM9D-based ARC Data Fusion IP Subsystem running at 144 MHz on SMIC’s 55-nm, ultra-low power process. The SoC also integrates a wide range of common peripheral interfaces, on-board Bluetooth low-energy module for wireless connectivity and a 9-axis (gyro, accelerometer and compass) sensor for wearables and other IoT applications.

The ARC IoT Development Kit is further extensible through available Arduino, mikroBus and Pmod connectors.

The ARC IoT Development Kit includes the following features:
- ARC IoT SoC
  - 144 MHz EM9D Processor based Data Fusion Subsystem
  - 256KB Closely Coupled Memory for instructions
  - 128KB Closely Coupled Memory for data
  - 32KB X-Memory
  - 32KB Y-Memory
- Rich set of peripherals including USB 2.0 OTG, SDIO (x2), SPI, I2C, UART, I3C, RTC,ADC and PWM
- Memory and Storage
  - 128KB SRAM
  - 256KB eFLASH
  - 2MB SPI Flash (x2)
- Interfaces and Modules
  - USB2.0 OTG port
	- USB Data port (JTAG/UART)
	- Micro-SD Card
	- 9D Sensor
	- Bluetooth Low-Energy module
	- ADC (16 channels)
	- JTAG
	- Power Management IC

### Documentation

- [ARC IoT Development Kit  - User Guide](docs/ARC_IoTDK_User_Guide.pdf)
- [embarc Open Software Platform Documentation](https://embarc.org/embarc_osp)

### Software

- [embarc Open Software Platform](https://github.com/foss-for-synopsys-dwc-arc-processors/embarc_osp/releases)
- More [Free Open Source Software](https://embarc.org/iot.html) for DesignWare ARC EM Processors

### How to order

The boards can be [ordered online](https://www.synopsys.com/apps/arc-em/) from the Synopsys web site.

### Support

- [Ask a question, report a bug or request an enhancement](Reporting-a-bug)


## ARC EM Starter Kit

### Overview

![ARC EM Starter Kit](images/ARC_EM_Starter_Kit_Board_Photo.jpg)

The DesignWare® ARC® EM Starter Kit is a low-cost, versatile solution enabling rapid software development, software debugging, and profiling for the ARC EM Family of processors, including the EM4, EM6, EM5D, EM7D, EM9D and EM11D cores. The ARC EM Starter Kit consists of a hardware platform, including pre-installed FPGA images of different ARC EM processor configurations with peripherals. A comprehensive suite of free and open source software is available from the embARC.org website for use with the board. Over fifty example applications are included to help get started quickly with developing software for ARC EM processors.

The development board is based on a Xilinx Spartan®-6 LX150 FPGA and supports a variety of hardware extensions via six 2x6 connectors supporting a total of 48 user I/O pins (plus power and ground pins) that can be used to connect components such as sensors, actuators, memories, displays, buttons, switches, and communication devices. A Digilent Pmod™ Compatible extension board containing a 4-channel 12-bit A/D converter with an I2C interface and an AC power adapter is included in the package.

- Supports all ARC EM cores
- Closely Coupled Memory for instructions and for data
- 128 MByte DDR3 RAM
- Six connectors for hardware extensions
- Flexible selection of UART, SPI, I2C and GPIO peripherals
- JTAG and serial console over USB
- Standard 20-pin JTAG connector also supporting 4-wire JTAG for ARC EM processor
- 8 Mbyte for application software available in on-board flash
- SD-card for additional application software and data storage

### Documentation

- [ARC EM Starter Kit  - User Guide](docs/EM_Starter_Kit_User_Guide.pdf)
- [ARC EM Starter Kit  - Release Notes](docs/EM_Starter_Kit_Release_Notes.pdf)

### Software

- [embarc Open Software Platform](https://github.com/foss-for-synopsys-dwc-arc-processors/embarc_osp/releases)
- More [Free Open Source Software](https://embarc.org/iot.html) for DesignWare ARC EM Processors

### How to order

The boards can be [ordered online](https://www.synopsys.com/apps/arc-em/) from the Synopsys web site.

### Support

- [Ask a question, report a bug or request an enhancement](Reporting-a-bug)





## ARC AXS101 Software Development Platform

![AXS101 Software Development Platform](images/arc_axs101_sdp.jpg)

### Overview

The ARC AXS101 Software Development Platform, which includes the AXC001 CPU Card hardware, has an ARC Processor IC with a total of four ARC CPUs that allow processor operation at the following target speeds:

- ARC 770D33 - 800 MHz
- ARC 625D/AS221BD33 – 600 MHz
- ARC EM4/EM633 – 475 MHz

One of the cores of the AS221BD can boot individually as an ARC 625D. The ARC EM6 can be used as an ARC EM4 by disabling the caches.
The ARC Processor IC also includes audio peripherals and 128 kByte of on-chip SRAM and the CPU Card features 512 MByte of DDR2-SDRAM. The deliverables include a software package containing a pre-built Linux image, U-Boot, pre-built MQX Real-Time Operating System (RTOS) binaries, bare metal drivers and application examples. Code development is made easy using the ARC MetaWare Development Toolkit, including the free MetaWare Lite tools. For Linux development, the ARC GNU tools can be used to develop software on the ARC 770D processor.

### Documentation

- [AXS Main Board User Guide](docs/AXS_Mainboard_User_Guide.pdf)
- [AXC001 User Guide](docs/AXC001_User_Guide.pdf)

### Software

- [Prebuilt Linux Distribution for AXS101 Software Development Platform](https://github.com/foss-for-synopsys-dwc-arc-processors/buildroot/releases/tag/arc-2016.02-rc2)
- More [Free Open Source Software](https://embarc.org/linux.html) for DesignWare ARC HS Processors

### How to order

The boards can be [ordered online](https://www.synopsys.com/cgi-bin/dwarcsdp/req1.cgi) from the Synopsys web site.

### Support

- [Ask a question, report a bug or request an enhancement](Reporting-a-bug)



# Development Platforms for ARC HS Processors

## ARC HS Development Kit

![ARC HS Development Kit](images/arc_hsdk3.png)

### Overview

The ARC HS Development Kit (HSDK) Platform supports the ARC HS34, HS36 and HS38x4 quad core processors running at 1GHz.

The ARC HSDK features 256 kByte of on-chip SRAM and 4 GByte of DDR3-SDRAM. The software available from Synopsys for the ARC HSDK includes pre-built SMP Linux image (plus the U-boot bootloader) and the embARC OSP distribution for embedded systems. embARC OSP source code includes bare metal and FreeRTOS device drivers and example applications . Code development is made easy using the MetaWare Development Toolkit, MetaWare Lite tools or the ARC GNU Tool Chain.

### Documentation

- [ARC HS Development Platform v1.0 - User Guide](docs/ARC_HSDK_User_Guide.pdf)
- [Prebuilt Linux Distribution for HSDK - Release Notes](https://github.com/foss-for-synopsys-dwc-arc-processors/buildroot/releases/tag/arc-2017.11-hsdk-rc1)
- [U-Boot for HSDK Command Reference](https://github.com/foss-for-synopsys-dwc-arc-processors/linux/wiki/Uboot-HSDK-Command-Reference)

### Software

- [Prebuilt Linux Distribution for ARC HSDK Platform](https://github.com/foss-for-synopsys-dwc-arc-processors/buildroot/releases)
- [embarc Open Software Platform](https://github.com/foss-for-synopsys-dwc-arc-processors/embarc_osp/releases)
- More [Free Open Source Software](https://embarc.org/linux.html) for DesignWare ARC HS Processors

### How to order

- The boards can be [ordered online](https://www.synopsys.com/apps/arc-shopping-cart/) from the Synopsys web site.

### Support

- [Ask a question, report a bug or request an enhancement](Reporting-a-bug)



## ARC HS4x/HS4xD Development Kit

![ARC HS4xD Development Kit](images/arc_hsdk-4xd.jpg)

### Overview

The ARC HS4x/HS4xD Development Kit Platform supports the ARC HS45D, HS47D and HS48 quad core processors running at 1GHz.

The ARC HS4x/HS4xD Development Kit features 256 kByte of on-chip SRAM and 4 GByte of DDR3-SDRAM. The software available from Synopsys for the ARC HS4x/HS4xD Development Kit includes pre-built SMP Linux image (plus the U-boot bootloader). Code development is made easy using the MetaWare Development Toolkit, MetaWare Lite tools or the ARC GNU Tool Chain.

### Documentation

- [ARC HS4xD Development Platform v1.0 - User Guide](docs/ARC_HSDK_4xD_User_Guide.pdf)
- [Prebuilt Linux Distribution for ARC HS4x/HS4xD Development Kit - Release Notes](https://github.com/foss-for-synopsys-dwc-arc-processors/buildroot-demos/releases/tag/hsdk-4xD-rc3)
- [U-Boot for ARC HS4x/HS4xD Development Kit Command Reference](https://github.com/foss-for-synopsys-dwc-arc-processors/linux/wiki/Uboot-HSDK-4xD-Command-Reference)

### Software

- [Prebuilt Linux Distribution for ARC HS4x/HS4xD Development Kit](https://github.com/foss-for-synopsys-dwc-arc-processors/buildroot-demos/releases)
- More [Free Open Source Software](https://embarc.org/linux.html) for DesignWare ARC HS Processors

### How to order

- The boards can be [ordered online](https://www.synopsys.com/apps/arc-shopping-cart/) from the Synopsys web site.

### Support

- [Ask a question, report a bug or request an enhancement](Reporting-a-bug)


## ARC AXS103 Software Development Platform

![AXS103 Software Development Platform](images/AXS103_1.scaled.png)

### Overview

The ARC AXS103 Software Development Platform includes the AXC003 CPU Card and supports the ARC HS34, HS36 and HS38 processors. It allows processor operation at the following speeds:

- ARC HS34/HS36 - 100 MHz
- ARC HS38x2 (dual core) - 100 MHz

The ARC AXC003 CPU card contains 256 kByte of on-chip SRAM and features 1 GByte of DDR3-SDRAM. The software delivered as part of the ARC AXC003 CPU Card includes pre-built SMP Linux image (plus the U-boot bootloader) and the MQX RTOS in binary format. Bare metal and MQX RTOS device driver source code for a subset of the peripherals and example applications. Code development is made easy using the MetaWare Development Toolkit, MetaWare Lite tools or the ARC GNU Tool Chain.

### Documentation

- [AXS Main Board User Guide](docs/AXS_Mainboard_User_Guide.pdf)
- [AXC003 User Guide](docs/AXC003_User_Guide.pdf)
- [AXS103 Release Notes](docs/AXS103_Release_Notes.pdf)

### Software

- [Prebuilt Linux Distribution for ARC AXS103 Software Development Platform](https://github.com/foss-for-synopsys-dwc-arc-processors/buildroot/releases/tag/arc-2016.02-rc2)
- [embarc Open Software Platform](https://github.com/foss-for-synopsys-dwc-arc-processors/embarc_osp/releases)
- More [Free Open Source Software](https://embarc.org/linux.html) for DesignWare ARC HS Processors

### How to order

The boards can be [ordered online](https://www.synopsys.com/cgi-bin/dwarcsdp/req1.cgi) from the Synopsys web site.

### Support
