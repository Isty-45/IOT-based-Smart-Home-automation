# IoT-Based Smart Home Automation System: Ensuring Safety for the Elderly

**An affordable, safety-oriented smart home prototype integrating embedded systems, environmental sensors, and IoT-based remote monitoring and control.**

## Overview

This project introduces an IoT-based smart home automation system designed to improve household safety, convenience, and accessibility, particularly for elderly individuals. The system combines an Arduino UNO R3, a NodeMCU ESP8266, multiple sensors, and the Blynk IoT platform to automate routine household activities, detect potential hazards, and notify users remotely.

The prototype integrates local sensor-based automation with Wi-Fi-enabled monitoring and appliance control, offering a cost-conscious alternative to more complex smart home systems. Users can control selected appliances through a mobile application and receive alerts when potentially hazardous conditions or movement near the entrance are detected.

## Project Objectives

- Develop an affordable and accessible smart home automation prototype.
- Detect potential fire and gas leakage hazards and generate timely warnings.
- Monitor temperature and humidity inside the home.
- Automate lighting and fans based on environmental conditions and detected movement.
- Enable remote appliance control and event notifications through the Internet of Things (IoT).
- Support safer and more convenient independent living for elderly individuals.

## Key Features

| Feature | Description |
| --- | --- |
| Fire detection | A flame sensor detects flame radiation and triggers a local buzzer and remote warning. |
| Gas leakage detection | A gas sensor detects elevated gas levels and activates a buzzer and remote notifications. |
| Entrance monitoring | An infrared sensor detects presence near the entrance and notifies the user. |
| Automatic lighting | Light-dependent resistor (LDR) sensors activate lighting when ambient light is low. |
| Motion-based automation | IR sensors control selected lights and fans according to detected movement. |
| Environmental monitoring | A DHT11 sensor measures indoor temperature and humidity. |
| Remote appliance control | Users can operate selected lights and fans through virtual switches in Blynk. |
| IoT alerts | The system sends event notifications and email alerts through its connected platform. |

## System Architecture

The system follows a hybrid architecture that combines local automation with Internet-connected control.

```mermaid
flowchart LR
    subgraph Local["Local automation"]
        LDR["LDR sensor"] --> UNO["Arduino UNO R3"]
        IR1["IR sensors"] --> UNO
        DHT["DHT11 sensor"] --> UNO
        UNO --> ACT["Automatic lights and fans"]
        UNO --> MON["Temperature and humidity monitoring"]
    end

    subgraph Connected["IoT-enabled automation"]
        FLAME["Flame sensor"] --> ESP["NodeMCU ESP8266"]
        GAS["Gas sensor"] --> ESP
        IR2["Entrance IR sensor"] --> ESP
        ESP --> BUZZER["Local buzzer"]
        ESP <-->|Wi-Fi| BLYNK["Blynk IoT platform"]
        BLYNK <-->|Remote control| USER["Mobile app / user"]
        BLYNK --> ALERT["Event and email alerts"]
        ESP --> DEV["Remotely controlled appliances"]
    end
```

- **Arduino UNO R3:** Processes local sensor inputs and supports automated lighting, movement-based control, and environmental monitoring.
- **NodeMCU ESP8266:** Provides Wi-Fi connectivity, processes safety-related sensor events, and connects the system to Blynk.
- **Blynk IoT platform:** Provides a user-facing interface for remote appliance control and event notifications.
- **Sensors and actuators:** Monitor household conditions and respond through lights, fans, audible warnings, and alerts.

## Hardware Components

| Component | Purpose |
| --- | --- |
| Arduino UNO R3 | Local sensor processing and automation |
| NodeMCU ESP8266 | Wi-Fi connectivity and IoT-enabled control |
| IR sensor | Presence and movement detection |
| LDR sensor | Ambient light detection |
| DHT11 sensor | Temperature and humidity measurement |
| Flame sensor | Flame detection |
| Gas sensor (reported as M2Q in the paper) | Detection of elevated gas levels |
| Active buzzer | Audible hazard warning |
| Lights and fans | Demonstration of automated and remotely controlled appliances |

## Technologies Used

- **Embedded systems:** Arduino UNO R3 and NodeMCU ESP8266
- **Programming environment:** Arduino IDE
- **IoT platform:** Blynk
- **Communication:** Wi-Fi / Internet of Things
- **Sensors:** IR, LDR, DHT11, flame, and gas sensors
- **Output devices:** Lights, fans, and active buzzer

## How It Works

1. Sensors continuously monitor relevant environmental and household conditions.
2. The Arduino UNO and NodeMCU process their respective sensor readings.
3. Local automation rules control lights and fans based on movement or ambient light.
4. When a potential fire or gas-related event is detected, the system activates an audible alarm.
5. The NodeMCU communicates with the Blynk platform over Wi-Fi to send configured remote alerts.
6. Users can also control selected appliances through virtual switches in the Blynk mobile application.

### Smart Home Functionality by Area

| Location | Functionality |
| --- | --- |
| Entrance | Presence detection and user notification |
| Corridor | Automatic lighting in low-light conditions |
| Drawing and dining rooms | Movement-based lights and fans, dim lighting, and flame detection |
| Bedroom | Remote control of lights and fans using Blynk |
| Kitchen | Gas leakage warnings and movement-based lighting |

## Getting Started

### Prerequisites

- Arduino IDE with support for the Arduino UNO and ESP8266 boards.
- Arduino UNO, NodeMCU ESP8266, and the required sensors and output devices.
- A Blynk account and an internet-connected Wi-Fi network.
- The firmware sketches corresponding to the two microcontrollers.

### Setup Workflow

1. Obtain the firmware sketches and the wiring configuration for the prototype.
2. Install the necessary board support and sensor/Blynk libraries in the Arduino IDE.
3. Connect the sensors and outputs according to the corresponding firmware pin assignments and verified circuit diagram.
4. Configure the Blynk device, virtual switches, and notification events required by the firmware.
5. Set the Wi-Fi credentials and Blynk authentication parameters locally.
6. Upload each firmware sketch to its respective microcontroller.
7. Verify sensor readings, automatic control, remote switches, and warning behavior using safe test conditions.

> Exact pin assignments, dependencies, and Blynk configuration must match the firmware used in the prototype. Never commit Wi-Fi passwords or Blynk authentication tokens to a public repository.

## Results and Demonstration

The physical prototype demonstrated automatic lighting, motion-based appliance control, indoor temperature and humidity monitoring, entrance notifications, gas and flame warnings, and remote operation of selected appliances through Blynk.

The project emphasizes functional integration and affordability. The reported results are based on prototype demonstrations rather than a formal evaluation of detection accuracy, notification latency, power savings, or performance in occupied homes.

## Limitations

- Remote alerts and remote appliance control depend on network connectivity and the availability of the IoT platform.
- Sensor performance may vary depending on placement, calibration, and environmental conditions.
- The reported evaluation does not establish long-term reliability or energy savings quantitatively.
- This is an academic prototype, not a certified home safety, fire detection, gas detection, or emergency response system. It should not replace approved alarms or professionally installed safety equipment.

## Future Improvements

- Extend the system toward a fully Wi-Fi-enabled architecture.
- Integrate ESP32-CAM for visual monitoring.
- Introduce smart door locking and fingerprint-based access control.
- Enable voice-assisted appliance control.
- Improve sensor calibration, fault detection, and offline operation.
- Evaluate system reliability, energy consumption, and event-notification latency under realistic conditions.

## Research Publication

The project is associated with the following conference paper:

**IoT-Based Smart Home Automation System: Ensuring Safety for the Elderly**

Fahmida Anjum, Raiyan Gani, Maherun Nessa Isty, Md. Sawkat Ali, and Mahamudul Hasan.

*2024 International Conference on Advancement in Computation & Computer Technologies (InCACCT), IEEE.*

If you use or build upon this work in academic research, please cite the paper:

```bibtex
@inproceedings{anjum2024iotsmarthome,
  author    = {Anjum, Fahmida and Gani, Raiyan and Isty, Maherun Nessa and Ali, Md. Sawkat and Hasan, Mahamudul},
  title     = {{IoT}-Based Smart Home Automation System: Ensuring Safety for the Elderly},
  booktitle = {2024 International Conference on Advancement in Computation \& Computer Technologies (InCACCT)},
  year      = {2024},
  publisher = {IEEE}
}
```

## Project Team

Developed at the Department of Computer Science and Engineering, **East West University, Dhaka, Bangladesh**.

- Raiyan Gani
- Maherun Nessa Isty
- Fahmida Anjum

**Course instructor:** Dr. Md. Sawkat Ali (as identified in the project poster)

## Acknowledgements

We acknowledge the Department of Computer Science and Engineering, East West University, for supporting the development of this academic project.

---

*Combining embedded intelligence and IoT connectivity to make everyday living more accessible, convenient, and safety-conscious.*
