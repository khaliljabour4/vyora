# VYORA — See More, Walk Safer

VYORA is a smart assistive white cane designed to improve
mobility, independence and safety for visually impaired people.

## Project Versions

### VYORA LITE

An economical solution based on:

- ESP32-C3 SuperMini
- HC-SR04 ultrasonic obstacle detection
- LDR light sensor
- Emergency SOS button
- Vibration motor and buzzer
- Smartphone for GPS, camera, internet and voice assistance
- Bluetooth Low Energy (BLE) communication

### VYORA PRO

An enhanced autonomous solution based on:

- Raspberry Pi Zero 2 W
- ESP32-C3
- Dedicated camera
- NEO-6M GPS module
- Waterproof JSN-SR04T ultrasonic sensors
- SOS system
- Audio assistance
- Independent processing capabilities

## Architecture

VYORA LITE:
Sensors → ESP32-C3 → Bluetooth LE → Mobile Application

VYORA PRO:
Sensors → ESP32-C3 → Raspberry Pi → Camera / GPS
→ Mobile Application or Cellular Communication

## Repository Structure

- docs/       Project documentation and architecture
- hardware/   Electronic components and wiring
- firmware/   ESP32 and Raspberry Pi firmware
- mobile/     Mobile application
- backend/    Backend services and APIs
- ai/         Computer vision and AI
- tests/      Testing and validation

## Development Roadmap

1. Design and validate VYORA LITE hardware.
2. Implement ESP32 sensor integration.
3. Implement obstacle detection and SOS functionality.
4. Develop BLE communication with the mobile application.
5. Test and validate the LITE prototype.
6. Develop VYORA PRO with Raspberry Pi and camera.
7. Integrate GPS and advanced assistance features.

## Development Status

Currently in the prototype and development phase.

## Important Notice

VYORA is a complementary assistive device.
It does not replace the traditional white cane,
mobility training or a guide dog.

All hardware components and detection systems
must be tested under real-world conditions.
