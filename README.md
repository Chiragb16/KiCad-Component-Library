# KiCad Component Library

A personal collection of custom KiCad symbols, footprints, and 3D models developed while designing embedded systems, IoT devices, wearable electronics, FPGA boards, and production-ready PCBs.

This repository serves as a reusable component library that I use across my hardware projects, helping maintain consistency, reduce design time, and simplify future PCB development.

---

## About

While working on various PCB projects, I found that many components either lacked official KiCad support or required modifications before they could be confidently used in a design.

Instead of recreating symbols and footprints for every project, I started building a centralized library containing verified components that could be reused across future designs.

Every component included here has either been:

- Created from scratch
- Modified from existing libraries
- Verified against manufacturer datasheets
- Used in real PCB designs

The library continues to grow as I work on new hardware projects.

---

## Library Contents

### Symbols

Custom schematic symbols for:

- Microcontrollers
- Sensors
- Power Management ICs
- RF Modules
- Communication Interfaces
- Connectors
- Crystals & Oscillators
- Passive Components

---

### Footprints

Verified PCB footprints including:

- QFN Packages
- QFP Packages
- DFN Packages
- LGA Packages
- USB Type-C Connectors
- JST Connectors
- RF Modules
- Custom Mechanical Footprints

---

### 3D Models

Available in:

- STEP
- WRL

These models can be used directly within KiCad for mechanical verification and enclosure design.

---

### Datasheets

The repository also includes manufacturer datasheets used while creating and verifying symbols and footprints.

These documents provide quick access to:

- Pin configurations
- Package dimensions
- Recommended land patterns
- Electrical characteristics
- Design references

---

## Featured Components

Some of the components currently available include:

### Microcontrollers

- Nordic nRF52840
- RP2040
- ESP32 Series

### Sensors

- MAX30102
- MAX30207
- MLX90614
- MPU6050
- BMI270
- HX711
- SHT30

### Power Management

- TPS62172
- TPS7A05
- MCP73831
- TP4056
- MCP7940N

### RF & Communication

- nRF24L01+
- PCB Antennas
- USB Type-C Connectors
- SIM Card Connectors

### Miscellaneous

- Crystal Oscillators
- Battery Connectors
- Headers
- Mechanical Components

---

## Repository Structure

```text
KiCad-Component-Library/

├── Symbols/
├── Footprints/
├── Models/
│   ├── STEP/
│   └── 3D/
├── Datasheets/
├── README.md
├── LICENSE
└── .gitignore
```

---

## Design Principles

Every component in this repository is developed with the following goals:

- Accurate schematic symbols
- Correct pin mapping
- Reliable footprint dimensions
- Clean silkscreen placement
- Proper courtyard definitions
- 3D model compatibility
- Manufacturing-ready footprints
- Easy integration into future designs

---

## Projects Using This Library

Components from this library have been used while designing:

- HoneyGuard
- NeonCore
- SentraNode
- SmartRing Prototype
- EdgeSense
- HeartGlow
- ShadowPulse
- ElectroXcape
- Various sensor breakout boards

---

## Tools

- KiCad
- FreeCAD
- Git
- GitHub

---

## Future Additions

The library is continuously updated as new projects are developed.

Planned additions include:

- STM32 Components
- Additional RP2040 Modules
- FPGA Components
- High-Speed Connectors
- Additional RF Modules
- Mechanical Components
- More Sensor Libraries

---

## Contributing

Suggestions, corrections, and improvements are always welcome.

If you notice an issue with a symbol, footprint, or 3D model, feel free to open an issue or submit a pull request.

---

## License

This repository is shared for educational purposes and open hardware development.
