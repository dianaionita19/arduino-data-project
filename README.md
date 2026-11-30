# DeskMate

## Concept:
DeskMate is a smart desk assistant designed for students. It uses an Ultrasonic sensor for tracking presence and posture, an LDR for monitoring ambient light, and a DHT11 for room temperature. It calculates live statistics like Focus Time and an Environment Score to help students optimize their study sessions.

## 
Tier 2

## Parts List
- 1x Arduino Uno
- 1x Ultrasonic Sensor
- 1x LDR (Light Sensor)
- 1x DHT11 (Temperature & Humidity)
- 1x Buzzer
- 1x Breadboard & Jumper Wires
- 1x Joystick
- 1x LED



## Live Statistics & Features
- **Focus Time & Average Session Length**: Tracks how long the user stays at the desk.
- **Pomodoro Mode**: A 25-minute timer controlled from the dashboard.
- **Posture Alert**: If the Ultrasonic sensor detects the user is too close to the desk for over 20 minutes, a buzzer sounds.
- **Environment Score**: A combined metric of light and temperature.

## How to run it
1.Conect the Arduino Uno and upload the `/arduino/deskmate.ino` sketch.
2.Import the `/node-red/flows.json` into Node-RED
3.Install the required Node-RED dashboard nodes
4.Set the correct COM port in the Node-RED serial node
5.Open the Node-RED dashboard in your browser
