---
title: Embedded firmware development and hardware design
heading: Firmware and hardware
subtitle: Firmware for ARM Cortex-M/A/R and RISC-V, and electronics design.
description: >-
  Bare-metal and RTOS firmware, device drivers and board bring-up, plus
  electronics design: schematic, PCB and prototype.
permalink: /firmware/
lang: en
---

## Hardware

Electronics design
: Schematic, PCB layout and prototype bring-up. Typical work includes microcontroller boards, sensor interfaces, adapters and signal converters.

Replacement modules
: Replacements for discontinued modules, compatible with the machine's existing connectors and signals.

Hardware with its firmware
: Board and firmware developed together, with one party responsible for both.

## Firmware

Board bring-up
: JTAG/SWD attach, clocks, external RAM, U-Boot, TF-A, Device Tree and peripherals.

Drivers
: Sensors and custom peripherals over SPI, I2C, CAN/CAN FD, USB and Ethernet.

Applications
: FreeRTOS, ThreadX, NuttX, Zephyr RTOS or bare-metal, depending on timing requirements. Connectivity: BLE, Wi-Fi, TCP/IP.

Multi-core
: SMP and AMP, including Linux running alongside a real-time core.

Security
: Secure boot, firmware signing and hardware security modules.

Tuning
: Boot time, sleep current, interrupt latency.

Tests
: Unit tests on the host, integration tests on target hardware.

Regulated projects
: Firmware and its supporting records inside your process, for example under IEC 62304 or ISO 26262. Product certification remains with the client.

## Ways to work together

Fixed-scope project
: For defined tasks: a board, a driver, a BSP, a port to a new MCU. Milestones and deliverables are agreed before work starts.

Team support
: Work in your repository, with participation in code reviews and planning. Suited to long-term projects with changing requirements.

Review or due diligence
: An architecture review, RTOS or SoC selection, or analysis of firmware before purchase or takeover. The result is a written report.

On completion you receive the source code, build system, test reports and design notes, and for hardware also the schematic and PCB production files.

<a class="btn" href="mailto:contact@djlabs.pl?subject=Firmware%20project&body=MCU%20or%20SoC%3A%0ARTOS%3A%0AState%20of%20the%20hardware%3A%0AProblem%20or%20goal%3A%0ADeadline%3A%0A">Ask about a project</a>
