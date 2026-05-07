# Caprock Core G4

**Caprock Core G4** is an STM32G474-based robot control board designed for mobile robots, motor-control experiments, ROS 2 platforms, and embedded robotics education.

This board is part of **Caprock Autonomous Technologies (CAT)**.

## Features

- STM32G474 microcontroller
- 4 DC motor control channels
- Infineon IFX007 half-bridge motor-driver interface
- Quadrature encoder inputs
- IMU interface
- FDCAN communication
- micro-ROS / ROS 2 integration
- Expansion headers for robotics experiments
- Designed for mobile robots and teaching labs

## Repository Structure

- `hardware/` — schematic, PCB, Gerbers, BOM, and board images
- `firmware/` — STM32 firmware and test code
- `docs/` — pinout, bring-up notes, interface documentation
- `mechanical/` — mounts, enclosures, and mechanical references

## Hardware Status

| Item | Status |
|---|---|
| Schematic | In development |
| PCB layout | In development |
| Firmware | Early development |
| Bring-up testing | Not started |

## Bring-Up Checklist

- [ ] Verify 3.3 V rail
- [ ] Verify MCU programming through SWD
- [ ] Test clock configuration
- [ ] Test GPIO outputs
- [ ] Test PWM outputs
- [ ] Test motor-driver enable pins
- [ ] Test encoder inputs
- [ ] Test IMU communication
- [ ] Test FDCAN communication
- [ ] Test micro-ROS communication

## Product Family

- **CAT Core** — robot controller boards
- **CAT Drive** — motor-driver boards
- **CAT Power** — robot power systems
- **CAT Rover** — mobile robot platforms
- **CAT ROS** — ROS 2 software packages

## License

License to be selected.
