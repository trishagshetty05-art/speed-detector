# ESP32 Speed Trap Project 🚗💨

Welcome to the **ESP32 Speed Trap** repository! This project implements a speed detection system using an ESP32 DevKit V1, two IR sensors, an I2C LCD, and a piezo buzzer. It measures the time it takes for an object (like a toy car or hand) to pass between two IR sensors and calculates the speed. If the speed exceeds a set limit, it triggers a warning buzzer and alerts on the LCD.

## 🛠 Components Used
- **ESP32 DevKit V1**
- **2 x IR Obstacle Avoidance Sensors**
- **16x2 LCD Display with I2C Module**
- **Piezo Buzzer**
- **Connecting Wires & Breadboard**

## 🔌 Hardware Connections

Your hardware wiring is absolutely correct! Here's the wiring summary:

### IR Sensor 1 (Start Sensor)
- **VCC:** `3V3` on ESP32
- **GND:** `GND` on ESP32
- **OUT:** Digital Pin `D35`

### IR Sensor 2 (End Sensor)
- **VCC:** `3V3` on ESP32
- **GND:** `GND` on ESP32
- **OUT:** Digital Pin `D34`

### I2C LCD Display
- **VCC:** `Vin` (5V recommended for best backlight visibility, though some modules tolerate 3.3V)
- **GND:** `GND`
- **SDA:** `D21`
- **SCL:** `D22`

### Piezo Buzzer
- **(+) Positive:** Digital Pin `D13`
- **(-) Negative:** `GND`

## 🚀 How It Works
1. **Distance Setup:** Set `SENSOR_DISTANCE_CM` to the exact physical distance between your two IR sensors in centimeters. (Default is 15 cm in the code).
2. **Detection Loop:** 
   - When something passes the first IR sensor, an interrupt triggers and records the `startTime` in microseconds.
   - When it hits the second IR sensor, another interrupt captures the `endTime`.
3. **Calculation:** The ESP32 calculates the elapsed time and converts the distance-over-time into **km/h**.
4. **Display:** The real-time speed is output to the I2C LCD.
5. **Over-Speed Alert:** If the calculated speed breaks the `SPEED_LIMIT_KMPH` (configurable), the screen flashes a warning and the buzzer sounds the alarm!

## 💻 Uploading the Code
1. Ensure you have installed the `LiquidCrystal_I2C` library in your Arduino IDE.
2. Select your precise board (`DOIT ESP32 DEVKIT V1`) and COM Port.
3. Verify and Upload `mpcaproj1.ino`.
4. Open the Serial Monitor at `115200` baud to see debug output.

**Note:** IR sensors output standard digital signals (LOW when obstacle detected). If your environment is too bright or they behave weirdly, try adjusting the tiny potentiometer on the IR sensor modules to trim the distance sensitivity.

Happy testing! Let's catch some speedsters! 🏎️🚨
