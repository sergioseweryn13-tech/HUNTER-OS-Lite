# HUNTER OS Lite

Lightweight native Linux automotive dashboard and industrial HMI (human-machine interface) for repurposed Android smartphones and embedded ARM64 devices.

**Development status:** Experimental prototype v0.8.8b. This repository currently documents the project; source distribution and licensing are pending.

## Purpose

Reuse older smartphones as dedicated low-resource vehicle information computers, offline GNSS terminals and embedded HMI panels instead of discarding functional hardware.

## Reference hardware and software

- Xiaomi Redmi 4X (santoni), Qualcomm Snapdragon 435 / MSM8940, ARM64 Cortex-A53, 3 GB RAM.
- Nura / Alpine Linux and postmarketOS-derived Linux kernel 7.1.3-msm89x7.
- Native C, LVGL 9.2.2, CMake, Linux framebuffer, evdev, systemd and D-Bus.
- NetworkManager, BlueZ and ModemManager.

## Prototype features

- Read-only OBD-II vehicle telemetry through Bluetooth ELM327, including experimental diesel particulate filter (DPF) metrics.
- GNSS position and satellite sky view using ModemManager and NMEA sentences (RMC, GSV, GSA, GNS).
- Wi-Fi and Bluetooth management, weather and air-quality information.
- Battery monitoring, configurable charging current and display brightness.
- Drive, standby and parking power profiles.
- System diagnostics, service monitoring and software watchdog.
- Touchscreen interface designed for dedicated operation without a conventional desktop.

## Preliminary measurements

Developer-reported measurements on the Redmi 4X, 2026-12-17, experimental v0.8.8b:

| Metric | Observation |
| --- | --- |
| HMI service cgroup MemoryCurrent | 3.20 MiB (3,350,528 bytes) |
| HMI service cgroup MemoryPeak | 5.43 MiB |
| Total system RAM | 2,831 MiB |
| Available system RAM | 2,212 MiB |
| Swap used | 0 MiB |
| Service restarts at snapshot | 0 |

These are preliminary snapshots, not independently reproduced benchmarks. Service cgroup memory is not the memory footprint of the entire operating system. Long-duration and cross-device validation remain pending.

## Roadmap

- Reproducible source builds and installation documentation.
- Hardware abstraction and additional smartphone device profiles.
- Extended GNSS testing, offline navigation and GPX logging.
- Accelerometer, gyroscope and magnetometer integration with calibration.
- Industrial HMI experiments, including Modbus and MQTT.
- Long-duration reliability, thermal and power consumption testing.

## Compatibility and safety

This is an experimental Linux application and integration project, not a universal bootable Android replacement. Other devices require compatible Linux kernels, device trees and drivers. Do not rely on this prototype for safety-critical vehicle control or navigation. Installation instructions and redistribution license are not yet published.

## Discovery keywords

embedded Linux, smartphone repurposing, Xiaomi Redmi 4X santoni, postmarketOS, Alpine Linux, Nura, ARM64, LVGL, native C, automotive HMI, car computer, OBD2, ELM327, DPF monitoring, GNSS, GPS satellite skyplot, NMEA, ModemManager, BlueZ, systemd watchdog, low memory footprint, industrial HMI, e-waste reuse.

## Project

https://github.com/sergioseweryn13-tech/HUNTER-OS-Lite
