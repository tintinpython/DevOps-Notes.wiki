SCript to simulate boot process:
----------------------


#!/bin/bash

# === [ Module 1: Power-On Simulation ] ===
power_on() {
  echo "[POWER] System receiving power..."
  sleep 1
  echo "[CPU] Reset vector triggered. CPU begins execution."
}

# === [ Module 2: Firmware Initialization (BIOS/UEFI) ] ===
firmware_init() {
  echo "[FIRMWARE] BIOS/UEFI initializing hardware..."
  sleep 1
  echo "[POST] Running Power-On Self-Test..."
  sleep 1
  echo "[POST] RAM, CPU, GPU, and peripherals OK."
}

# === [ Module 3: Boot Device Selection ] ===
boot_device_select() {
  echo "[BOOT] Checking boot order..."
  sleep 1
  echo "[BOOT] Bootable device found: /dev/sda"
}

# === [ Module 4: MBR/GPT Read ] ===
read_partition_table() {
  echo "[DISK] Reading partition table..."
  sleep 1
  echo "[MBR] Bootstrap code loaded."
}

# === [ Module 5: Bootloader Execution ] ===
bootloader_exec() {
  echo "[BOOTLOADER] GRUB loaded. Presenting menu..."
  sleep 1
  echo "[BOOTLOADER] Loading Linux kernel..."
}

# === [ Module 6: Kernel Initialization ] ===
kernel_init() {
  echo "[KERNEL] Initializing memory, devices, and drivers..."
  sleep 1
  echo "[KERNEL] Mounting root filesystem..."
}

# === [ Module 7: Init System Start ] ===
init_system() {
  echo "[INIT] Starting system services..."
  sleep 1
  echo "[INIT] Launching login manager..."
}

# === [ Module 8: User Login ] ===
user_login() {
  echo "[LOGIN] Awaiting user credentials..."
  sleep 1
  echo "[LOGIN] Welcome, Nitin. Boot process complete."
}

# === [ Main Execution Flow ] ===
main() {
  power_on
  firmware_init
  boot_device_select
  read_partition_table
  bootloader_exec
  kernel_init
  init_system
  user_login
}