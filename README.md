# STM32 Active Aero Control System

This project implements an active aerodynamics control system (inspired by automotive DRS mechanisms) using an STM32 microcontroller, an MPU6050 accelerometer, and a servo motor. The system dynamically adjusts the servo position based on the vehicle's tilt, determined by real-time sensor data.

## Features
- **Real-time IMU Data Acquisition**: Communicates with the MPU6050 via the I2C protocol to read acceleration values.
- **Signal Filtering**: Implements a simple IIR low-pass filter to smooth out sensor noise and ensure stable servo movement.
- **PWM Servo Control**: Generates a high-precision PWM signal using TIM1 to position the servo accurately within a specific range.
- **Optimized Loop**: The control loop runs at 50 Hz (20 ms interval), matching standard servo requirements.

## Hardware Requirements
- **Microcontroller**: STM32F103C8T6 (or compatible STM32 board).
- **Sensor**: MPU6050 Accelerometer/Gyroscope.
- **Actuator**: Standard hobby servo motor.

## Wiring (Typical Configuration)
| Component | Pin (Component) | STM32 Pin |
| :--- | :--- | :--- |
| **MPU6050** | SDA | PB9 (I2C1_SDA) |
| **MPU6050** | SCL | PB8 (I2C1_SCL) |
| **Servo** | Signal | PA8 (TIM1_CH1) |

## Software Architecture
- **Toolchain**: STM32CubeIDE.
- **Libraries**: STM32 HAL (Hardware Abstraction Layer).
- **Control Logic**: The main logic resides in the `DRS_Control()` function, which maps filtered sensor inputs to PWM pulse widths.

## How to use
1. Import the project into **STM32CubeIDE**.
2. Ensure the I2C and TIM1 peripherals are configured as per the project settings (`.ioc` file).
3. Build and flash the firmware to your STM32 board.
4. The system will automatically calibrate and begin adjusting the servo position based on the MPU6050 tilt.