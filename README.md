# ESP32 Motor / 5V Water Pump Monitor (MicroPython + Java, Zero Arduino)

This project monitors the **temperature** (DS18B20) and **vibration** (MPU6050) of a **5V water pump** using an **ESP32** running **MicroPython** (no Arduino IDE), paired with a **JDK 21 Java Desktop Dashboard** on your PC.

## Project Files
- [esp32/main.py](esp32/main.py) — MicroPython firmware for the ESP32. Reads DS18B20 + MPU6050, cuts off the 5V water pump relay and sounds the buzzer on any fault, and streams live `JSON:{...}` over **USB Serial** while also serving a **Wi-Fi HTTP** dashboard and API (`/status`, `/relay/on`, `/relay/off`, `/relay/polarity`, `/reset`, `/stop`).
- [java/MotorDashboard.java](java/MotorDashboard.java) — Pure JDK 21 Swing Desktop GUI supporting **USB Serial (COM)**, **Wi-Fi (HTTP)**, and **Demo Mode**, with working **RELAY ON**, **RELAY OFF**, **RESET FAULT**, and **Flip Relay Polarity** buttons plus CSV logging (`motor_log.csv`).
- [java/MotorMonitor.java](java/MotorMonitor.java) — Pure JDK 21 console monitor & CSV logger.
- [run_dashboard.bat](run_dashboard.bat) — One-click Windows launcher for `MotorDashboard`.
- [WIRING_GUIDE.md](WIRING_GUIDE.md) — Pinout table, `4.7 kΩ` DS18B20 pull-up resistor placement, and safe 5V battery + relay wiring.

---

## Step 1: Wire the Hardware
Follow [WIRING_GUIDE.md](WIRING_GUIDE.md):
- **DS18B20** → `GPIO 4` with **4.7 kΩ pull-up resistor** to `3V3`.
- **MPU6050** → `SDA = GPIO 21`, `SCL = GPIO 22`, `VCC = 3V3`.
- **5V Relay** → `IN = GPIO 26`, switching the 5V battery supply to the **5V Water Pump**.
- **Buzzer** → `GPIO 25` (with optional 100–220 Ω series resistor).

---

## Step 2: Upload MicroPython Firmware to ESP32 (No Arduino)
1. Install **Thonny IDE** (https://thonny.org/) and connect the ESP32 over USB (e.g. `COM6`).
2. In Thonny: **Tools → Options → Interpreter** → select **MicroPython (ESP32)** and your COM port, and install MicroPython firmware if needed.
3. Open [esp32/main.py](esp32/main.py) in Thonny and save it onto the **MicroPython device** as **`main.py`**.
4. Press the **EN / RST** button on the ESP32, then **close Thonny** (or click **Stop/Disconnect**) so the COM port is free for the Java Dashboard.

---

## Step 3: Run the Java Dashboard
Double-click [run_dashboard.bat](run_dashboard.bat) (or run `java MotorDashboard` from [java](java)):

- **USB Serial (COM) Mode (Easiest):**
  - Select **USB Serial (COM)**, choose your port (e.g. **`COM6`**), and click **Connect COM**.
  - When the motor is ON, the **real DS18B20 temperature** and **real MPU6050 vibration** update live every second, and **RELAY ON / RELAY OFF / Flip Relay Polarity** control the physical relay directly.
  - If your relay clicks backward (turns OFF when it says ON), click **Flip Relay Polarity**.
- **Wi-Fi (HTTP) Mode:**
  - Connect your PC to **`MotorMonitor-AP`** (password `motor1234`), choose **Wi-Fi (HTTP)**, keep `192.168.4.1`, and click **Connect Wi-Fi**.
- **Demo Mode:**
  - Select **Demo Mode** to test all relay controls and simulate `OVER_TEMPERATURE`, `EXCESSIVE_VIBRATION`, `TEMP_SENSOR_ERROR`, and `VIB_SENSOR_ERROR` without hardware.

---

## Fault Detection Modes

| Fault | Trigger Condition | ESP32 Action |
|---|---|---|
| `OVER_TEMPERATURE` | DS18B20 ≥ `45.0 °C` for 3 cycles | Relay **OFF**, steady 1 Hz beep |
| `EXCESSIVE_VIBRATION` | MPU6050 RMS ≥ `0.65 g` after startup grace | Relay **OFF**, rapid urgent beep |
| `LOW_VIBRATION_STALL` | Optional (`ENABLE_STALL_DETECTION = True`): `< 0.02 g` while ON | Relay **OFF**, rapid urgent beep |
| `TEMP_SENSOR_ERROR` | DS18B20 missing/disconnected or out of range | Relay **OFF**, slow diagnostic beep |
| `VIB_SENSOR_ERROR` | MPU6050 I2C read failure / hung | Relay **OFF**, slow diagnostic beep |
"# 2117250020496_WATERSORT" 
"# 2117250020496_WaterTreatmentApp" 
"# 2117250020496_WaterTreatmentApp" 
