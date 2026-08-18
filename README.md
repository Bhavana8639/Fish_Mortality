# Fish_Mortality
🐟 IoT-Based Fish Mortality Risk Monitoring System

An IoT-based Fish Mortality Risk Monitoring System developed using NodeMCU ESP8266, Blynk IoT, and multiple water/environment monitoring sensors.

The system continuously monitors important parameters such as temperature, humidity, pH, turbidity, water level, water leakage, and tank water level status. When unsafe conditions are detected, the system activates a buzzer alert and sends the sensor information to the Blynk IoT dashboard.

«Note: This project does not use a Dissolved Oxygen (DO) sensor.»

---

📌 Features

- 🌡️ Real-time water/environment temperature monitoring
- 💧 Humidity monitoring using DHT11
- 🧪 pH monitoring
- 🌫️ Turbidity monitoring
- 📏 Water-level measurement using HC-SR04 ultrasonic sensor
- 💦 Water-leak detection
- 🪣 Low-level and overflow detection using float switches
- 🔔 Automatic buzzer alert during unsafe conditions
- 📱 Real-time monitoring through Blynk IoT
- ⚠️ Automatic risk/alert indication
- 🌐 Wi-Fi-based IoT connectivity
- 🔋 Can be adapted for battery/solar-powered operation

---

🧰 Hardware Requirements

Component| Quantity| Purpose
NodeMCU ESP8266| 1| Main controller and Wi-Fi connectivity
DHT11 Sensor| 1| Temperature and humidity
pH Sensor| 1| Measures water pH
Turbidity Sensor| 1| Measures water clarity
HC-SR04 Ultrasonic Sensor| 1| Measures water level
Water Leak Sensor| 1| Detects water leakage
Float Switch| 2| Detects low and overflow water levels
Buzzer| 1| Provides audible alert
Breadboard| 1| Circuit prototyping
Jumper Wires| As required| Connections
74HC4051 Multiplexer| Optional| Allows multiple analog sensors to share A0

---

🔌 Pin Configuration

NodeMCU ESP8266

Sensor/Component| NodeMCU Pin
DHT11 Data| D4
Turbidity Sensor| A0
pH Sensor| A0*
HC-SR04 Trigger| D6
HC-SR04 Echo| D7
Leak Sensor| D3
Low-Level Float Switch| D0
High-Level Float Switch| D1
Buzzer| D8

* The provided code assigns both pH and turbidity to "A0". If both analog sensors are physically connected simultaneously, an analog multiplexer such as the 74HC4051 should be used to select between them.

---

🧠 System Working

The NodeMCU ESP8266 acts as the central controller.

1. Temperature and Humidity

The DHT11 sensor measures:

- Temperature
- Relative humidity

The readings are periodically sent to the Blynk dashboard.

2. pH Monitoring

The pH sensor produces an analog signal. The ESP8266 reads the analog value and converts it into a pH value.

The current code uses:

float ph = (phRaw / 1023.0) * 14.0;

This is a simulated/basic conversion. For accurate measurements, the pH sensor should be calibrated using standard buffer solutions.

3. Turbidity Monitoring

The turbidity sensor provides an analog reading representing the clarity of the water.

The code currently uses:

int turbidity = analogRead(TURBIDITY);

A turbidity threshold is used to determine whether the water condition requires an alert.

4. Water-Level Monitoring

The HC-SR04 ultrasonic sensor measures the distance between the sensor and water surface.

The distance is calculated using:

waterLevel = duration * 0.034 / 2;

The result is expressed approximately in centimeters.

5. Float Switch Monitoring

Two float switches are used:

- Low-level float switch
- High-level float switch

The system identifies:

- "Low" → Water level is low
- "Overflow" → Water level is too high
- "Normal" → Water level is within the expected range

6. Leak Detection

The leak sensor monitors for unwanted water leakage.

When the leak condition is detected, the system activates the buzzer and reports an alert through Blynk.

7. Alert System

The buzzer is activated when one or more unsafe conditions occur:

pH < 6.0
pH > 8.5
Water Level < 10 cm
Leak detected
Turbidity > 700
Low-level float activated
High-level float activated

---

🚨 Alert Logic

The system uses the following condition:

if (ph < 6.0 || 
    ph > 8.5 || 
    waterLevel < 10 || 
    leak == HIGH || 
    turbidity > 700 || 
    floatLow == LOW || 
    floatHigh == HIGH)

If any condition becomes true:

Sensor detects unsafe condition
          ↓
      NodeMCU
          ↓
     Buzzer ON
          ↓
   Blynk Alert Message

Otherwise:

All conditions normal
          ↓
      Buzzer OFF
          ↓
    Blynk → Normal

---

📱 Blynk Virtual Pin Configuration

The following virtual pins are used in the project:

Virtual Pin| Parameter| Data
V0| Temperature| °C
V1| Humidity| %
V2| Water Level| cm
V3| pH| pH value
V4| Turbidity| Raw ADC value
V5| Leak Status| 0/1
V6| Tank Status| Low/Normal/Overflow
V7| Alert Status| Alert/Normal
V8| Buzzer Status| 0/1

---

📲 Blynk Dashboard

The Blynk dashboard can contain widgets for:

- Temperature Gauge
- Humidity Gauge
- Water-Level Gauge
- pH Gauge
- Turbidity Display
- Leak Status
- Tank Status
- Alert Message
- Buzzer Status

Example dashboard structure:

┌───────────────────────────────┐
│     🐟 FISH MONITORING        │
├───────────────────────────────┤
│ Temperature     28°C          │
│ Humidity        72%           │
│ Water Level     15 cm         │
│ pH               7.2          │
│ Turbidity        350          │
│ Leak             Normal       │
│ Tank Status      Normal       │
│ Alert            Normal       │
│ Buzzer           OFF          │
└───────────────────────────────┘

---

💻 Software Requirements

- Arduino IDE
- ESP8266 Board Package
- Blynk IoT
- DHT Sensor Library
- ESP8266WiFi Library
- Blynk Library

Required Libraries

#include <ESP8266WiFi.h>
#include <BlynkSimpleEsp8266.h>
#include <DHT.h>

---

⚙️ Configuration

Before uploading the code, replace the following values:

#define BLYNK_TEMPLATE_ID "YourTemplateID"
#define BLYNK_TEMPLATE_NAME "FishMonitoring"
#define BLYNK_AUTH_TOKEN "YourAuthToken"

Enter your Wi-Fi credentials:

char ssid[] = "YourSSID";
char pass[] = "YourPassword";

Replace them with your actual:

- Blynk Template ID
- Blynk Template Name
- Blynk Authentication Token
- Wi-Fi SSID
- Wi-Fi Password

---

🚀 Installation and Setup

Step 1 — Install Arduino IDE

Install Arduino IDE and configure it for the ESP8266.

Step 2 — Install ESP8266 Board Package

Add the ESP8266 board package to Arduino IDE and select:

NodeMCU 1.0 (ESP-12E Module)

Step 3 — Install Required Libraries

Install:

Blynk
DHT sensor library
Adafruit Unified Sensor

Step 4 — Create Blynk Template

Create a Blynk template named:

FishMonitoring

Create the required datastreams:

V0 → Temperature
V1 → Humidity
V2 → Water Level
V3 → pH
V4 → Turbidity
V5 → Leak
V6 → Tank Status
V7 → Alert
V8 → Buzzer

Step 5 — Configure the Code

Enter your Wi-Fi and Blynk credentials in the Arduino code.

Step 6 — Connect Hardware

Connect the sensors according to the pin configuration described above.

Step 7 — Upload

Connect the NodeMCU to your computer using USB and upload the program.

Step 8 — Monitor

Open the Blynk application/dashboard and monitor the sensor readings.

---

🔋 Power Supply

For development and testing, the easiest option is:

5V USB Power Supply
        ↓
     NodeMCU
        ↓
      Sensors

For a portable implementation, a rechargeable battery system can be used with appropriate voltage regulation.

A typical battery arrangement is:

18650 Li-Ion Battery
        ↓
TP4056 Charging/Protection Module
        ↓
Boost Converter
        ↓
5V
        ↓
NodeMCU

«Always verify the output voltage before connecting a battery-powered circuit.»

---

⚠️ Important Notes

Analog Sensor Limitation

The ESP8266 has a single analog input, "A0".

The provided code contains:

#define TURBIDITY A0
#define PH_SENSOR A0

Therefore, the pH and turbidity sensors cannot independently provide analog readings at the same time without additional hardware.

For simultaneous operation, use a:

74HC4051 Analog Multiplexer

The multiplexer can allow both analog sensors to share the ESP8266's A0 input.

pH Calibration

The current pH conversion is only a basic/simulated conversion:

float ph = (phRaw / 1023.0) * 14.0;

For a real deployment, calibrate the pH sensor and use its actual voltage-to-pH relationship.

HC-SR04 Echo Protection

The HC-SR04 Echo output can be 5V, while ESP8266 GPIO pins operate at 3.3V logic.

Use an appropriate voltage divider/level-shifting circuit on the Echo line to protect the ESP8266.

Thresholds

The values used in the program are project thresholds and should be adjusted according to the fish species, tank size, sensor calibration, and experimental results.

---

📂 Project Structure

Fish-Mortality-Monitoring/
│
├── Fish-Mortality-Monitoring.ino
├── README.md
└── images/
    ├── circuit-diagram.png
    └── blynk-dashboard.png

---

🔄 Data Flow

       Sensors
          │
          ▼
 ┌─────────────────┐
 │ NodeMCU ESP8266 │
 └─────────────────┘
          │
          ├──────────► Buzzer
          │
          ▼
       Wi-Fi
          │
          ▼
    ┌──────────┐
    │  Blynk   │
    │  Cloud   │
    └──────────┘
          │
          ▼
   Mobile/Web Dashboard

---

🎯 Project Objective

The primary objective of this project is to develop a low-cost IoT monitoring system capable of continuously observing important fish-tank environmental parameters and providing early warnings when potentially unsafe conditions are detected.

The system helps reduce the need for continuous manual monitoring by providing real-time sensor information and automatic alerts.

---

🔮 Future Enhancements

- Add accurate calibrated pH measurement
- Add 74HC4051 multiplexer for multiple analog sensors
- Add real-time turbidity conversion
- Add cloud-based data logging
- Add historical graphs in Blynk
- Add SMS/email notifications
- Add solar-powered operation
- Add automatic water pump control
- Add automatic aeration control
- Add machine-learning-based fish mortality risk prediction
- Add camera-based fish activity monitoring

---

📜 License

This project is intended for educational and research purposes. You may modify and improve the project according to your requirements.

---

👨‍💻 Author

Purna Sunkara

IoT-Based Fish Mortality Risk Monitoring System
Built using NodeMCU ESP8266 + Blynk IoT + Environmental Sensors
