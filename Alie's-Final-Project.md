# Final Project – Raspberry Pi 5 Video Player

**By:** Alie-Eldeen Omar

---

## Overview

This project builds a custom embedded Linux OS for the **Raspberry Pi 5** using **Buildroot**.
The system boots into a minimal Linux environment and automatically plays a video using **CVLC**
(VLC command-line) on a **Wayland** display server — no desktop, no extra software, just a clean
video player that starts on boot.

---

## Video Outline

See: (https://youtube.com/shorts/FSg0o-H54rE?feature=share)

The video demonstrates:

- Booting the Raspberry Pi 5 into the custom Buildroot image
- Wayland compositor starting automatically on boot
- CVLC launching and playing a video without any manual input
- The full system running from the generated SD card image

---

## Challenges

The most difficult challenges when implementing this project were:

- **Buildroot configuration** – Figuring out which packages to enable and how to structure
  the rootfs for a working graphical environment was complex and required a lot of trial and error.
- **Wayland integration** – Getting Wayland (Weston) to run properly on the Raspberry Pi 5
  inside a Buildroot image was tricky due to missing dependencies and GPU support configuration.
- **CVLC automation** – Automating VLC to launch at startup without a desktop environment,
  and making sure it runs correctly under Wayland, required custom init scripts and careful
  environment variable setup.
- **Large image files with Git** – The generated images (`rootfs.ext2`, `sdcard.img`, etc.)
  exceeded GitHub's 100MB limit and had to be removed using `.gitignore` and `git filter-repo`.

---

## Lessons Learned

The most important things I learned from this project were:

- **Buildroot & rootfs creation** – How to configure and build a complete Linux root filesystem
  from scratch, selecting only what the system needs.
- **Linux boot process** – How the bootloader (U-Boot), kernel, and init system work together
  to bring up a Linux system on embedded hardware.
- **Embedded systems workflow** – How to cross-compile software, manage build configurations,
  and iterate on an embedded image efficiently.
- **Wayland on embedded Linux** – How display servers work at a low level and what it takes
  to run a graphical app on minimal hardware without a full desktop.

---

## How to Build
```bash
# Clone the repo
git clone https://github.com/Alie20/Final_Project.git
cd Final_Project

# Load the Buildroot config
make raspberrypi5_defconfig

# Build the image (this will take a while)
make -j$(nproc)

# Flash to SD card (replace sdX with your card)
sudo dd if=images/sdcard.img of=/dev/sdX bs=4M status=progress
```

> **Note:** Image files (`images/`) are excluded from this repo due to size.
> You need to build them locally.

---

## Project Structure
```
Final_Project/
├── board/          # RPI5-specific config and overlays
├── configs/        # Buildroot defconfig
├── package/        # Custom packages (if any)
├── .gitignore      # Excludes large image files
└── README.md
```

---
