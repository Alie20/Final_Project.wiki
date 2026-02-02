Welcome to the Final_Project wiki!

# Final Project Wiki: Minimal ARM64 Embedded Linux Image using Buildroot for Raspberry Pi 5

## Project Overview

This project implements a minimal ARM64 embedded Linux system using Buildroot for the Raspberry Pi 5. The goal is to create a small, reliable, and reproducible Linux image that boots successfully on real hardware, provides basic networking and SSH access, and runs a custom startup script during system initialization.

The project focuses on demonstrating core embedded Linux concepts such as cross-compilation, kernel integration, root filesystem creation, and system startup configuration.

## Project Goals and Motivation

- Build a minimal ARM64 Linux image using Buildroot
- Boot successfully on Raspberry Pi 5 hardware
- Enable Ethernet networking
- Enable SSH access
- Integrate a custom startup script executed at boot time
- Keep the system simple and easy to understand

This mirrors real-world embedded Linux bring-up workflows.

## High-Level System Architecture
```
+----------------------------------+
| Custom Buildroot Root Filesystem |
|                                  |
| - BusyBox                        |
| - Init system                    |
| - Networking                     |
| - Dropbear (SSH)                 |
| - Custom startup script          |
|                                  |
+---------------+------------------+
|       Linux Kernel (ARM64)       |
|      Raspberry Pi 5 Hardware     |
+---------------+------------------+

```

## Target Build System

- **Buildroot**

## Hardware Platform

- **Raspberry Pi 5**
- Architecture: ARM64 (AArch64)
- SoC: Broadcom BCM2712
- Networking: Ethernet
- Storage: microSD

Buildroot provides support for Raspberry Pi platforms with ARM64 configurations compatible with Raspberry Pi 5.

## Open Source Projects Used

No additional open-source projects will be used beyond the base Buildroot components:

- Buildroot
- Linux Kernel
- BusyBox
- Dropbear SSH

## Previously Discussed Course Content Used

- Cross-compilation for ARM64
- Buildroot configuration
- Linux kernel integration
- Root filesystem creation
- Init scripts and system startup
- Networking configuration
- Git version control

## New Content

- Raspberry Pi 5 bring-up and validation
- Custom startup script integration
- Basic system logging during boot

## Shared Material

This project does not leverage content from other coursework or previous semesters.

## Source Code Organization

**Buildroot / Project Repository:**  
[https://github.com/cu-ecen-aeld/final-project-Alie20](https://github.com/cu-ecen-aeld/final-project-Alie20)

No additional repositories are required.

## Team Members

This is an individual project.

- **Alie Eldeen Omar** – Buildroot configuration, kernel setup, system integration, testing, and documentation

## Schedule

The project schedule, sprint planning, and issue tracking are documented on the Schedule page:

👉 [Schedule](./Schedule.md)