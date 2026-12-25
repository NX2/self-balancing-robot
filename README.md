# Self-Balancing Robot (Arduino UNO, MPU6050, L298N)
A closed-loop two-wheel self-balancing robot integrating inertial sensing, real-time PID stabilization, and dual H-bridge motor control.

## Hardware Architecture
* **Microcontroller:** Arduino UNO (ATmega328P)
* **IMU Sensor:** MPU6050 (3-axis Accelerometer + 3-axis Gyroscope)
* **Motor Driver:** L298N Dual H-Bridge
* **Power Supply:** 3S Li-ion Battery Pack (3 × 3.7V, ~11.1V nominal)

## Pinout & Wiring
| Component | Pin | Arduino UNO Pin | Notes |
| :--- | :--- | :--- | :--- |
| **L298N** | ENA | D5 (PWM) | Left motor speed control |
| **L298N** | IN1 | D6 | Left motor direction |
| **L298N** | IN2 | D7 | Left motor direction |
| **L298N** | IN3 | D8 | Right motor direction |
| **L298N** | IN4 | D9 | Right motor direction |
| **L298N** | ENB | D10 (PWM) | Right motor speed control |
| **MPU6050** | VCC / GND | 3.3V / GND | Sensor power rail |
| **MPU6050** | SDA / SCL | A4 (SDA) / A5 (SCL) | I2C communication bus |
| **MPU6050** | INT | D2 | External hardware interrupt |

## Schematic
![Hardware Schematic](docs/Schematic.jpeg)

## Control Loop Overview
1. **Sensor Acquisition:** MPU6050 triggers an external interrupt on `D2` to signal fresh IMU data over I2C.
2. **Sensor Fusion:** Combines accelerometer tilt angle and gyroscope angular rate to estimate pitch with reduced drift and noise.
3. **PID Controller:** Computes corrective motor effort from the tilt error (`Kp`, `Ki`, `Kd`) to keep the chassis balanced upright.
4. **Actuation:** Outputs directional signals (`IN1–IN4`) and PWM duty cycles (`ENA`/`ENB`) to the L298N H-bridge.
5. **Obstacle Handling:** Incorporates basic obstacle detection and avoidance logic.

## Planned Upgrades
* [ ] Re-implement firmware in bare-metal AVR C (`Microchip Studio`) with layered `MCAL`/`HAL`/`APP` architecture.
* [ ] Document PID tuning logs and step-response observations.
