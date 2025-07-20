

# 🧰 EchoSweep-360 — Installation Guide

Welcome to the official installation guide for **EchoSweep-360**, a microcontroller-powered radar scanner that visualizes ultrasonic data in real-time using a rotating servo and GUI.

---

## 🛒 Requirements

### 🧑‍🔧 Hardware
- Arduino Uno or compatible board  
- SG90/MG996R Servo Motor  
- HC-SR04 Ultrasonic Sensor  
- Breadboard and jumper wires  
- USB Cable for Arduino  
- PC with USB port

### 💾 Software
- Arduino IDE (https://www.arduino.cc/en/software)  
- Python 3.8+  
- Git (https://git-scm.com/downloads)  
- Optional: Processing IDE (https://processing.org/download/)

---

## 🚀 Step-by-Step Installation

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/edunoluwadarasimidavid/EchoSweep-360.git
cd EchoSweep-360


---

2️⃣ Upload the Arduino Sketch

1. Open radar.ino in Arduino IDE


2. Go to: Tools > Board > Arduino Uno


3. Select the correct port from: Tools > Port > COMx (Windows) or /dev/ttyUSB0 (Linux)


4. Click the ✅ Upload button




---

3️⃣ Install Python Dependencies

pip install pygame pyserial

If pip is not recognized, try:

python -m pip install pygame pyserial


---

4️⃣ Run the Radar GUI

python radar_gui.py

Make sure the serial port in the script (radar_gui.py) matches your actual Arduino COM port.


---

🖥️ Optional: Run the Processing Version

1. Open processing_radar.pde in Processing IDE


2. Set the correct serial port


3. Click the Run button



> ⚠️ Used as an alternate visual representation (more creative freedom)




---

⚡ Connection Guide

Sensor Pin	Arduino Pin

VCC (Ultrasonic)	5V
GND (Ultrasonic)	GND
TRIG	D10
ECHO	D11
Servo (Signal)	D9
Servo (Power)	5V
Servo (GND)	GND



---

🧾 Notes

Double-check your USB cable supports data (not just charging).

If radar visual doesn't start, confirm the correct COM port in the Python script.

For advanced display, use Processing for smoother radar visuals.



---

🧠 Support

For issues or contributions, visit the GitHub repo:

🔗 EchoSweep-360 GitHub


---

© 2025 Edun Oluwadarasimi David — Smart Tech Programming

