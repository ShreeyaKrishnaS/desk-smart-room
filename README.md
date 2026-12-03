# Desk Smart Room

A 6-week Home Assisstant / Iot Project to turn the learn theory into actually working projects

## Project Goal

    Build a complete, desk-sized smart room from scratch in 6 weeks
    Desk smart room turns temperature, humidity and pressure into a go / no-go light

    -Green - safe: 18-26C, 30-40% humidity - good to go
    -Yellow -caution: 27-32C, 60-75% humidity - take water, sunglasses, hat, stay in shade
    -Red - Risky over 33-35C and 75-80% humidity - avoid going out

    Pressure is the second aspect of consideration high/ stable = clear, falling+high humid = rain

    The BME280 mesures indoor conditions first. later i compare with free weather API indoor vs outdoor

[pico 2 W + BME280 + PIR] -- WiFi / MQTT --> [Pi 5: Home Assistant + Mosquitto] ---> Dashboard + Automation -> LED ------> Python + Grafana data log

**Hub:** Raspberry Pi 5 16GB, running Home Assistant OS

- **Sensor node:** Waveshare Raspberry Pi Pico 2 W (RP2350, WiFi 4 + Bluetooth 5.2, pre-soldered header)
- **Sensors:** BME280 (temperature / humidity / pressure, I2C), HC-SR501 PIR (motion)
- **Actuator:** LED as a desk light, turned on by motion

When motion is detected, the LED turns on. When temperature rises, Home Assistant logs it and alerts me. All data is stored and graphed.

## Hardware

- Raspberry Pi 5 16GB
- Waveshare Pico 2 W
- BME280 sensor, HC-SR501 PIR sensor
- Breadboard + jumper wires + LEDs / resistors kit
- Official Pi 5 27W USB-C power supply, 64GB microSD
