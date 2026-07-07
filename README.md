# M8Find

M8Find is a sensor-driven prototype that visualizes live radiowave and
audiowave readings from an ESP32-based handle. The web app connects to the
sensor over WebSocket, shows connection status, renders radiowave coordinate
detections in a 3D scene, and displays audiowave direction data as an arrow and
telemetry panel.

The project was created as part of a Blended Intensive Program (BIP) project in
Spring 2026. It was done in collaboration with Lapland University of Applied Sciences, Fontys University and Technikum Wien. The full project was unfortunately deleted, so the original commit history could not be salvaged. This is a new repository done from a local branch and includes only the frontend of the full project. 

## Features

- React and Vite frontend for the M8Find user flow.
- WebSocket connection to an ESP32 sensor endpoint.
- 3D visualization with React Three Fiber and Three.js.
- Radiowave detection history rendered as colored markers.
- Audiowave angle, energy, and lag telemetry.
- ESP32 sketches for mock coordinate data, ultrasonic distance data, and
  I2S microphone direction detection.
- Optional FastAPI WebSocket backend for local testing.

## Project Structure

```text
M8Find/
+-- Enclosure/                  # Enclosure notes and design placeholder
+-- Hardware/                   # Hardware notes and design placeholder
+-- Software/
|   +-- ESP32_sensors/          # Arduino/ESP32 sketches
|   +-- M8Find/                 # React + Vite frontend
|   +-- MFind_backend/          # Optional Python WebSocket backend
+-- package.json
+-- README.md
```

## Tech Stack

- Frontend: React, Vite, React Router, React Three Fiber, Drei, Three.js
- Sensor firmware: ESP32 Arduino, WiFi, WebSocketServer, ArduinoJson, I2S
- Backend: FastAPI, Uvicorn, websockets

## Requirements

- Node.js and npm
- Python 3.10+ for the optional backend
- Arduino IDE or another ESP32-compatible upload workflow
- ESP32 board support installed in Arduino IDE
- Arduino libraries:
  - `ArduinoJson`
  - `WebSocketServer`

## Frontend Setup

Run the web app from the frontend directory:

```bash
cd Software/M8Find
npm install
npm run dev
```

Vite will print a local development URL, usually `http://localhost:5173`.

The frontend currently connects directly to an ESP32 WebSocket URL configured in:

```text
Software/M8Find/src/context/SensorContext.jsx
```

Update this line to match the IP address printed by the ESP32 serial monitor:

```js
const ESP_IP = "ws://xxx.xx.xx.xx/";
```

For example:

```js
const ESP_IP = "ws://192.168.1.42/";
```

## ESP32 Setup

The ESP32 sketches live in:

```text
Software/ESP32_sensors/
```

Available sketches:

- `fake_data.ino` sends mock radiowave coordinate data over WebSocket.
- `mic_dummy_data_detection_websocket.ino` sends mock radiowave coordinates and
  live audio angle telemetry.
- `mic_detection.cpp` reads stereo I2S microphone data and prints detected
  angle/energy values over serial.
- `distance_sensor_websocket.ino` sends ultrasonic distance readings over
  WebSocket.

Basic upload flow:

1. Open the sketch you want to use in Arduino IDE.
2. Replace the placeholder WiFi SSID and password values.
3. Select the correct ESP32 board and serial port.
4. Upload the sketch.
5. Open the serial monitor and copy the ESP32 IP address.
6. Paste that IP address into `SensorContext.jsx`.
7. Start the frontend and open the app.

## WebSocket Data Format

The frontend reads JSON messages from the ESP32 WebSocket connection.

Radiowave coordinate messages:

```json
{
  "type": "radio-coordinates",
  "sensorModel": "XM-125",
  "source": "esp32-mock",
  "seq": 1,
  "timestampMs": 123456,
  "valid": true,
  "x": 12.4,
  "y": -4.2,
  "z": 3.7,
  "rssi": -67
}
```

Audiowave angle messages:

```json
{
  "type": "audio-angle",
  "angle": -22.5,
  "energy": 456000,
  "lag": -3,
  "timestampMs": 123456
}
```

The 3D scene maps incoming `x`, `y`, and `z` values into a visual area. Recent
valid detections are kept in memory and rendered as colored markers. Audio angle
data controls the direction arrow.

## Optional Backend

The backend is a small FastAPI WebSocket echo service. It is useful for local
experiments, but the frontend currently connects directly to the ESP32 unless
you change the WebSocket URL.

```bash
cd Software/MFind_backend
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload
```

The backend WebSocket endpoint is:

```text
ws://localhost:8000/ws/sensor
```

You can send test messages with:

```bash
python test_sensor.py
```

## App Flow

1. Home screen: start the M8Find flow or open the about page.
2. Instructions: mount the phone horizontally on the handle and keep the handle
   against the wall surface.
3. Connect: wait for the ESP32 WebSocket connection.
4. Visualization: view radiowave coordinates, audiowave direction data, and
   connection status.

## Troubleshooting

- If the app stays on "Connecting", check that the ESP32 and browser device are
  on the same network.
- If the app shows a connection error, verify the IP address in
  `SensorContext.jsx`.
- If the ESP32 does not print an IP address, check the WiFi SSID/password and
  serial monitor baud rate.
- If audio angle values do not change, confirm the I2S microphone pins and the
  microphone spacing in the sketch.
- If the 3D scene has no markers, confirm that messages include
  `"valid": true` and numeric `x`, `y`, and `z` values.

## Team

Created by the M8's team during BIP Spring 2026:

Frontend team:
- Done in collaboration with @saarailtanen
- Project has been forked between the participants for more freedom in further development and ideas.

## License

No license file is currently included in this repository.
