# Wi-Fi Temperature Monitoring System

### 🌡️ ESP32-Based Temperature & Humidity Monitoring with FreeRTOS

**Wi-Fi Temperature Monitoring System** is an embedded systems and PCB design project built around the **Arduino Nano ESP32**. It uses a DHT22 sensor to monitor temperature and humidity, Wi-Fi connectivity for wireless communication, and a buzzer for alerts when temperature exceeds a predefined threshold.

The project incorporates **FreeRTOS** to organize monitoring and alert operations into separate tasks. The hardware schematic and PCB layout are designed using **KiCad 9**.

---

## 🔧 Hardware Components

| Component | Purpose |
| --- | --- |
| **Arduino Nano ESP32** | Main microcontroller and Wi-Fi connectivity |
| **DHT22** | Temperature and humidity measurement |
| **Buzzer** | Audible temperature alerts |
| **Resistors** | Circuit support and signal connections |
| **Pin Headers** | External component connections |

---

## ⚙️ How It Works

1. **Temperature & Humidity Sensing:** The DHT22 measures the surrounding temperature and humidity.
2. **Data Processing:** The Arduino Nano ESP32 reads and processes sensor data.
3. **FreeRTOS Task Management:** Separate tasks handle sensor monitoring and alert operations.
4. **Wi-Fi Connectivity:** The ESP32 provides wireless communication capabilities.
5. **Temperature Alert:** When the temperature exceeds the configured threshold, the buzzer provides an audible alert.

---

## 📐 Schematic Design

The circuit schematic was created in **KiCad 9**, covering the Arduino Nano ESP32, DHT22 sensor, buzzer, power connections and signal interfaces.

### Wi-Fi Temperature Monitoring Schematic

![Wi-Fi Temperature Monitoring Schematic](./Schematic_Wifi_TempratureMonitor.png)

### Schematic Design Work

- Schematic capture and circuit connectivity
- Component symbol integration
- GPIO and sensor connections
- Power and ground connections
- Buzzer interfacing
- Net labelling and schematic organization

---

## 🖥️ PCB Design

The project follows a complete PCB design workflow using KiCad 9.

```text
Schematic Capture
       ↓
Symbol & Footprint Assignment
       ↓
PCB Layout
       ↓
Component Placement
       ↓
Routing
       ↓
Silkscreen & Final Design
```

### PCB Layout

![Wi-Fi Temperature Monitoring PCB Layout](./LayoutDesign_Wifi_TempratureMonitoring.png)

### 3D PCB View

![Wi-Fi Temperature Monitoring 3D View](./3D_Viewer.png)

### PCB Design Work

- PCB layout and board organization
- Component placement
- Footprint assignment and management
- Power and signal routing
- GPIO connection routing
- Silkscreen labelling
- PCB 3D visualization

---

## 🧠 Embedded Systems Concepts

- Arduino Nano ESP32 programming
- Embedded C / Arduino framework
- DHT22 sensor interfacing
- GPIO configuration
- Digital input and output
- Wi-Fi communication
- FreeRTOS task management
- Task scheduling and synchronization
- Threshold-based alert system

---

## 🛠️ Tools & Technologies

**PCB Design**
- KiCad 9
- Schematic Capture
- PCB Layout
- 3D Viewer

**Embedded Development**
- Arduino IDE
- ESP32
- FreeRTOS
- Wokwi Simulation

**Version Control**
- Git
- GitHub

---

## 📂 Repository Contents

```text
WiFi_Temperature_Monitor/
│
├── WiFi_Temperature_Monitor.kicad_sch
├── WiFi_Temperature_Monitor.kicad_pcb
├── WiFi_Temperature_Monitor.kicad_pro
│
├── Schematic_Wifi_TempratureMonitor.png
├── LayoutDesign_Wifi_TempratureMonitoring.png
├── 3D_Viewer.png
│
├── .gitignore
└── README.md
```

---

## 🎯 Skills Demonstrated

`Embedded C` `ESP32` `FreeRTOS` `Wi-Fi Communication`

`DHT22 Interfacing` `GPIO` `KiCad 9` `Schematic Capture`

`PCB Layout` `Component Placement` `Routing` `3D Visualization`

`Git` `GitHub`

---

## 👨‍💻 Author

**Siddharth Kote**

[GitHub](https://github.com/siddharthkote25) · [Portfolio](https://siddharth-kote-pcb.vercel.app/)
