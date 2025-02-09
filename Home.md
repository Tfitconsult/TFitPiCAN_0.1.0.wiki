# TFitPiCAN – Architecture Overview

## Overview
**TFitPiCAN** is a modular Python application aimed at simulating CAN-Bus functionality for automotive and security workshops. It automatically sets up a Python virtual environment, loads scenarios, and supports both Raspberry Pi and macOS. The GUI is built with **PySide6**, and configurations, scenarios, and language packs are YAML-based.

### Key Goals
- **Real-time CAN-Bus** simulation and logging  
- **Modular design** for easy extensibility  
- Automated **virtual environment** setup and dependency management  
- **Self-test** routine to verify file integrity and versions  
- Smooth **workshop experience** on Raspberry Pi and macOS

---

## Module Structure

| Module              | Responsibilities                                                                      |
|---------------------|---------------------------------------------------------------------------------------|
| **VenvSetup**       | Creates & manages the Python virtual environment; installs dependencies.              |
| **GUIManager**      | Initializes the PySide6 GUI, manages logs, displays car status, and handles multi-language settings. |
| **CANSimulator**    | Starts, pauses, and accelerates CAN message simulation (virtual or real hardware).    |
| **Car**             | Represents the car’s internal state (engine, doors, etc.) and simulates events (crash, door open). |
| **ScenarioManager** | Executes user-selected scenarios and coordinates between `Car` and `CANSimulator`.    |
| **ScenarioLoader**  | Loads YAML-based scenario files from `/scenarios/`.                                   |
| **LibraryLoader**   | Dynamically imports external modules (e.g., `StandardCANBus`) from `/libraries/`.     |
| **ConfigLoader**    | Loads application-wide settings from `config.yaml`.                                   |
| **LanguageLoader**  | Loads and manages multi-language files from `/languages/`.                            |
| **Logger**          | Central logging for debugging, info, warning, and error messages.                     |
| **SelfTest**        | Checks integrity and version consistency of key files (scenarios, config, etc.).      |
| **TestLibrary**     | Contains automated tests (unit/integration).                                          |
| **StandardCANBus**  | A reference library providing basic CAN send/receive functions.                       |
| **Scenario**        | A simple data class representing scenario details (e.g., name, events).              |

---


