# 🌱 AgriRobo – Smart Farming Robot Simulator

**Smart Farming • Sustainable Future**

AgriRobo is an interactive 3D smart farming robot simulator designed to demonstrate how robotics, automation, sensors, and renewable energy can make agriculture smarter and more sustainable.

The simulator allows users to operate a virtual agricultural robot, monitor environmental conditions, automate irrigation, customize robot components, and evaluate performance through different farming scenarios.

## 🚀 Features

### 🤖 Robot Simulation
- Interactive 3D agricultural robot.
- Automatic field navigation.
- Manual robot control using keyboard (W, A, S, D) or on-screen controls.
- Multiple camera views: Follow, Field, Top, and Side.
- Adjustable simulation speed (1x, 2x, and 4x).

### 🌱 Smart Farming
- Automatic soil moisture monitoring.
- Intelligent irrigation based on soil conditions.
- Automated seed sowing.
- Simulated ploughing operations.
- Field coverage tracking.
- Rain detection and obstacle avoidance logic.

### 📡 Sensor Monitoring
Monitor and control simulated sensor inputs:
- Soil moisture sensor.
- Temperature sensor.
- Humidity sensor.
- Water level sensor.
- Battery monitoring.
- Sunlight sensor.
- Rain detection.
- Obstacle detection.

### ☀️ Solar Power Management
- Solar panel power generation simulation.
- Battery monitoring.
- Energy consumption tracking.
- Automatic return-to-base charging logic.
- Eco mode for reduced energy consumption.

### 🛠️ Design Lab
Customize the robot by changing:
- Solar panel capacity.
- Battery capacity.
- Water tank size.
- Wheel size.
- Plough configuration.
- Chassis type.

Three predefined configurations are available:
- Report Baseline
- Smart Upgrade
- Max Efficiency

### 🧪 Testing & Simulation
- Guided demonstration mode.
- Quick farming scenarios.
- Emergency stop (E-STOP).
- Mission performance summary.
- Water and energy consumption analysis.
- Test checklist for important robot functions.

### 📊 Monitoring Dashboard
- Live robot status.
- Field map and robot position.
- Soil moisture and water tank levels.
- Battery percentage.
- Pump and plough status.
- Decision engine explanations.
- Real-time event logs.

## 🧠 How It Works

AgriRobo follows a simple Sense–Think–Act approach.

1. **Sense:** Sensors monitor soil moisture, temperature, humidity, water level, battery, and sunlight.
2. **Think:** The decision engine processes sensor readings and determines the required farming operation.
3. **Act:** The robot performs movement, irrigation, ploughing, and seed sowing operations.
4. **Power:** The solar panel generates electricity to support the robot's energy requirements.
5. **Monitor:** The dashboard displays sensor readings, robot status, and mission performance.

## 🛠️ Technologies Used

- HTML5 – Application structure.
- CSS3 – Responsive interface and styling.
- JavaScript – Simulation logic and robot control.
- Three.js (r128) – 3D robot and environment visualization.
- HTML Canvas – Field map and graphical elements.

## ▶️ How to Run

1. Clone this repository:

   ```bash
   git clone https://github.com/dishap1912/agrirobo-simulation.git
   ```

2. Open the project folder.

3. Launch the HTML file in a modern web browser.

   ```text
   AgriRobo.html
   ```

4. Make sure you have an internet connection to load the Three.js library from the CDN.

No additional installation or build process is required.

## 🎮 How to Use

1. Open the simulator.
2. Click **Start** to begin an automatic farming mission.
3. Explore the Sensors panel to change environmental conditions.
4. Use Quick Scenarios to simulate different weather and soil conditions.
5. Open the Design Lab to customize robot components.
6. Use Manual Drive to control the robot.
7. Try Guided Demo to understand the robot's decision-making process.
8. Check the mission summary to evaluate performance.

## ⚠️ Important Note

AgriRobo is currently a browser-based simulation and demonstration project. Sensor readings, robot movements, irrigation, solar charging, and hardware operations are simulated in software.

The interface includes an ESP32-based hardware control concept, but this version does not directly communicate with a physical robot.

## 🔮 Future Improvements

- Integration with a real ESP32 microcontroller.
- Live sensor data from physical hardware.
- Real-time GPS tracking.
- Mobile application connectivity.
- AI-based crop disease detection.
- Advanced obstacle avoidance.
- Weather API integration.
- Automated precision farming.

## 🌍 Project Goal

The main goal of AgriRobo is to demonstrate how smart robotics, automation, and renewable energy can contribute to efficient, sustainable, and technology-driven agriculture.

**AgriRobo – Farming Smarter, Growing Greener.** 🌱

---

*Developed as a smart agriculture and robotics simulation project.*
