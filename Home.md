
<img width="2048" height="2048" alt="swep1" src="https://github.com/user-attachments/assets/aff37d7b-8e23-4e6a-b288-99e61bfc45e2" />


# 📘 Welcome to the EchoSweep-360 Wiki!

> A complete guide to setting up, installing, and running the **EchoSweep-360 Arduino Radar Scanner** on your local system.

---

## 📦 What Is EchoSweep-360?
<img width="1536" height="1024" alt="swep" src="https://github.com/user-attachments/assets/36b0ba39-e8f0-4e5b-8a84-267b9b4717b6" />

**EchoSweep-360** is a microcontroller-powered ultrasonic radar scanner that combines:
- A **servo motor** (to rotate),
- An **ultrasonic sensor** (to measure distance), and
- A **Python GUI** (to visualize objects in real-time like a radar).

Perfect for:
- Robotics beginners  
- DIY home security developers  
- Students learning embedded systems  
- Rapid prototyping of scanning technologies  

---

## 🛠️ Prerequisites

Before installing, make sure you have:

### 🧰 Hardware:
- ✅ Arduino Uno or compatible board  
- ✅ HC-SR04 Ultrasonic Sensor  
- ✅ SG90 or MG996R Servo Motor  
- ✅ USB Cable (for Arduino)  
- ✅ Jumper wires & Breadboard  
- ✅ PC with USB port (Windows/Linux/macOS)  

### 💻 Software:
- ✅ Arduino IDE  
- ✅ Python 3.8+  
- ✅ Git  

---

## 🚀 Installation & Setup Guide

### 🔁 1. Clone the Repository

Open your terminal or command prompt:

```bash
git clone https://github.com/edunoluwadarasimidavid/EchoSweep-360.git
cd EchoSweep-360


---

🔌 2. Upload the Arduino Code

1. Open radar.ino in Arduino IDE


2. Select your board:
Tools → Board → Arduino Uno


3. Select the port:
Tools → Port → COMx (or /dev/ttyUSB0 on Linux)


4. Click ✅ Upload




---

🖥️ 3. Run the Python Radar GUI

> Used to visualize the ultrasonic radar sweep in real-time.



Install Dependencies:

pip install pygame pyserial

Start the GUI:

python radar_gui.py

> ⚠️ Ensure the correct COM port is selected in the radar_gui.py file.




---

🧪 Optional: Use the Processing Radar

1. Install Processing IDE


2. Open processing_radar.pde


3. Update the serial port to match your device


4. Click the Run button to start the radar display




---

🧰 Wiring Diagram

Component	Connects To (Arduino)

HC-SR04 VCC	5V
HC-SR04 GND	GND
HC-SR04 TRIG	D10
HC-SR04 ECHO	D11
Servo Motor (Signal)	D9
Servo Motor (VCC)	5V
Servo Motor (GND)	GND


> All components share the same 5V and GND rails. Use a breadboard to connect easily.




---

📂 Project Structure

EchoSweep-360/
├── radar.ino              # Arduino sketch
├── radar_gui.py           # Python radar visualizer
├── processing_radar.pde   # Processing IDE radar version (optional)
├── README.md
└── INSTALL.md             # You're reading it now!


---

✨ Credits

Project developed by Edun Oluwadarasimi David
CEO, Smart Tech Programming


---

🔗 Repository Link

👉 https://github.com/edunoluwadarasimidavid/EchoSweep-360

