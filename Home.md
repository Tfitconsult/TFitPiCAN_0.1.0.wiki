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

## UML Diagram (PlantUML)

```plantuml
@startuml

class Scenario {
    -name: str
    -description: str
    -events: List<Any>
    +get_events(): List<Any>
}

class VenvSetup {
    +create_virtualenv()
    +install_dependencies()
}

class CANSimulator {
    +start_simulation()
    +pause_simulation()
    +accelerate_simulation()
    -generate_message()
}

class GUIManager {
    +initialize_gui()
    +update_message_log(message: str)
    +display_car_status(status: str)
    +set_language(lang: str)
}

class Car {
    +open_door()
    +start_engine()
    +simulate_crash()
}

class ScenarioManager {
    +execute_scenario(scenario: Scenario)
    +list_available_scenarios(): List<Scenario>
}

class ScenarioLoader {
    +load_scenarios(directory: str): List<Scenario>
}

class LibraryLoader {
    +load_libraries(directory: str): List<Library>
}

class ConfigLoader {
    +load_config(config_file: str = "config.yaml"): Config
    -parse_yaml(data: str): Config
}

class LanguageLoader {
    +load_languages(directory: str): dict
    +get_language(lang: str): dict
}

class Logger {
    +log_debug(message: str)
    +log_info(message: str)
    +log_warn(message: str)
    +log_error(message: str)
}

class SelfTest {
    +run_integrity_checks(): bool
    +check_versions(): bool
}

class TestLibrary {
    +run_all_tests()
}

class StandardCANBus {
    +init()
    +send_message(message: str)
    +receive_message(): str
}

GUIManager ..> CANSimulator : "uses"
GUIManager ..> Car : "manages"
GUIManager ..> ScenarioManager : "initiates scenarios"
GUIManager ..> ConfigLoader : "loads config"
GUIManager ..> LanguageLoader : "loads language data"
GUIManager ..> Logger : "logs events"

ScenarioManager ..> ScenarioLoader : "loads scenarios"
ScenarioManager ..> CANSimulator : "coordinates simulation"
ScenarioManager ..> Car : "performs car actions"
ScenarioManager ..> Logger : "logs scenario steps"

ScenarioLoader ..> Scenario : "returns"
LibraryLoader ..> StandardCANBus : "imports library"

SelfTest ..> Logger : "logs test results"
TestLibrary ..> Logger : "logs test outcomes"

VenvSetup ..> GUIManager : "sets up environment"

@enduml
