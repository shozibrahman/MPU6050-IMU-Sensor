# MPU6050 IMU Sensor — Complete Learning Notes
### Reading IMU Data via I2C from Zero

---

## Table of Contents
1. [What is MPU6050?](#what-is-mpu6050)
2. [How Sensor I2C is Different](#how-sensor-i2c-is-different)
3. [What are Registers?](#what-are-registers)
4. [How to Read a Register](#how-to-read-a-register)
5. [Why Two Bytes Per Value?](#why-two-bytes-per-value)
6. [All Registers — Complete Guide](#all-registers--complete-guide)
7. [Configuration Registers — Setup Only](#configuration-registers--setup-only)
8. [Data Registers — Read Every Loop](#data-registers--read-every-loop)
9. [Converting Raw Values to Real Units](#converting-raw-values-to-real-units)
10. [Full Code — Raw Register Reading](#full-code--raw-register-reading)
11. [Full Code — Using Library](#full-code--using-library)
12. [Setup vs Loop — What Goes Where](#setup-vs-loop--what-goes-where)
13. [Recommended Settings for Soccer Robot](#recommended-settings-for-soccer-robot)
14. [Key Takeaways](#key-takeaways)

---

## What is MPU6050?

MPU6050 is an **IMU — Inertial Measurement Unit** sensor. It measures:

```
Accelerometer → measures LINEAR acceleration (movement, tilt, gravity)
                X, Y, Z axes
                Unit: g force (1g = 9.8 m/s²)

Gyroscope     → measures ROTATIONAL speed (how fast it is spinning)
                X, Y, Z axes
                Unit: degrees per second (°/s)

Temperature   → measures chip temperature
                Unit: celsius (°C)
```

It communicates via **I2C protocol** and is already a slave from the factory.

---

## How Sensor I2C is Different

```
What you learned (Arduino to Arduino):
Arduino Master ◄──── I2C ────► Arduino Slave
                                address you choose

Real world sensor:
Arduino Master ◄──── I2C ────► MPU6050 Sensor
                                address FIXED = 0x68 or 0x69
                                set by AD0 pin
```

```
AD0 pin LOW  (connect to GND) → address = 0x68
AD0 pin HIGH (connect to 5V)  → address = 0x69

This lets you connect TWO MPU6050 sensors on same bus.
```

---

## What are Registers?

MPU6050 has many **registers** inside — like a table of boxes, each with an address:

```
MPU6050 Internal Registers (like hotel rooms):

Room 0x3B → Accelerometer X data
Room 0x3D → Accelerometer Y data
Room 0x3F → Accelerometer Z data
Room 0x41 → Temperature data
Room 0x43 → Gyroscope X data
Room 0x45 → Gyroscope Y data
Room 0x47 → Gyroscope Z data
Room 0x6B → Power Management (sleep/wake)
Room 0x1A → DLPF filter setting
Room 0x1B → Gyroscope range setting
Room 0x1C → Accelerometer range setting
Room 0x19 → Sample rate setting
Room 0x75 → Who Am I (identity check)
```

Two types of registers:

```
Configuration registers → you WRITE values to set them up
                          only in setup(), once
                          sensor remembers until power off

Data registers          → you READ values from them
                          every loop to get fresh sensor data
                          sensor updates them automatically
```

---

## How to Read a Register

Reading is always a **2 step process**:

```
Step 1: Tell sensor WHICH register you want
        Master → Sensor: "I want register 0x3B"

Step 2: Ask sensor to send that data
        Master → Sensor: "Now send me the bytes"
        Sensor → Master: sends the bytes
```

```cpp
// Step 1: Point to register
Wire.beginTransmission(0x68);
Wire.write(0x3B);               // which register
Wire.endTransmission(false);    // false = keep bus open!

// Step 2: Read bytes
Wire.requestFrom(0x68, 2);      // how many bytes
byte highByte = Wire.read();
byte lowByte  = Wire.read();

// Combine into one value
int16_t value = (highByte << 8) | lowByte;
```

> ⚠️ Always use `Wire.endTransmission(false)` — `false` keeps the bus open so sensor remembers which register you pointed to.

---

## Why Two Bytes Per Value?

Each sensor value is a **16-bit number** — too big for one byte:

```
1 byte  = 8 bits  → max value 255
2 bytes = 16 bits → max value 32767 (signed)

Accelerometer raw value can be up to 32767
So it needs 2 bytes — high byte and low byte

High byte:  0x04  = 0000 0100
Low  byte:  0xD2  = 1101 0010

Combine:    0x04D2 = 1234  ← actual raw value
```

How combining works:

```cpp
int16_t value = (highByte << 8) | lowByte;

highByte = 0x04 = 0000 0100
After << 8:       0000 0100 0000 0000

lowByte  = 0xD2 = 0000 0000 1101 0010
OR:               0000 0100 1101 0010 = 1234 ✅
```

---

## All Registers — Complete Guide

### Identity Register

```
Register 0x75 — WHO AM I
```

```cpp
Wire.beginTransmission(0x68);
Wire.write(0x75);
Wire.endTransmission(false);
Wire.requestFrom(0x68, 1);
byte id = Wire.read();
// id = 0x68 → sensor connected ✅
// id = anything else → wrong sensor ❌
```

> Always check this first to confirm sensor is connected correctly.

---

### Power Management Registers

#### Register 0x6B — Power Management 1

```
MOST IMPORTANT — sensor sleeps by default on power up!
Must write 0x00 to wake it up first.
```

```
Bit 7   Bit 6   Bit 5   Bit 4   Bit 3   Bit 2   Bit 1   Bit 0
RESET   SLEEP   CYCLE    —     TEMP    ────── CLKSEL ──────
                               _DIS

RESET    = 1 → reset all registers
SLEEP    = 1 → sleep mode (DEFAULT on power up!)
           0 → wake up ✅
TEMP_DIS = 1 → disable temperature sensor
CLKSEL   = 000 → internal 8MHz oscillator
           001 → PLL with X gyro (recommended — more stable)
```

```cpp
// Wake up (minimum required)
Wire.beginTransmission(0x68);
Wire.write(0x6B);
Wire.write(0x00);   // 0000 0000 — awake ✅
Wire.endTransmission();

// Wake up + stable gyro clock (recommended)
Wire.beginTransmission(0x68);
Wire.write(0x6B);
Wire.write(0x01);   // 0000 0001 — awake + X gyro clock
Wire.endTransmission();
```

#### Register 0x6C — Power Management 2

```
Turn off individual sensors to save power.

Bit 5 = STBY_XA → turn OFF accelerometer X
Bit 4 = STBY_YA → turn OFF accelerometer Y
Bit 3 = STBY_ZA → turn OFF accelerometer Z
Bit 2 = STBY_XG → turn OFF gyroscope X
Bit 1 = STBY_YG → turn OFF gyroscope Y
Bit 0 = STBY_ZG → turn OFF gyroscope Z
```

```cpp
// All sensors ON (default)
Wire.beginTransmission(0x68);
Wire.write(0x6C);
Wire.write(0x00);   // 0000 0000 — all on ✅
Wire.endTransmission();

// Gyroscope OFF — only accelerometer
Wire.beginTransmission(0x68);
Wire.write(0x6C);
Wire.write(0x07);   // 0000 0111 — gyro X Y Z off
Wire.endTransmission();
```

---

### Configuration Registers

#### Register 0x19 — Sample Rate Divider

```
Controls how many times per second sensor updates data.

Formula: Sample Rate = 1000Hz / (1 + divider)
```

```
Value   Divider   Sample Rate   Update interval
0x00      0       1000Hz        every 1ms   (default, fastest) ✅
0x01      1       500Hz         every 2ms
0x03      3       250Hz         every 4ms
0x09      9       100Hz         every 10ms
0x13      19      50Hz          every 20ms
```

```cpp
// 1000Hz — fastest (default, good for 4ms loop)
Wire.beginTransmission(0x68);
Wire.write(0x19);
Wire.write(0x00);
Wire.endTransmission();
```

> If you do NOT set this register — default is 1000Hz which is perfect for a 4ms loop.

#### Register 0x1A — DLPF Configuration

```
DLPF = Digital Low Pass Filter
Smooths out noise. Higher filter = smoother but slower response.
```

```
Value   Accel Bandwidth   Gyro Bandwidth   Delay
0x00    260 Hz            256 Hz           ~1ms   (no filter, fastest)
0x01    184 Hz            188 Hz           ~2ms
0x02     94 Hz             98 Hz           ~3ms
0x03     44 Hz             42 Hz           ~5ms   ← good balance ✅
0x04     21 Hz             20 Hz           ~9ms
0x05     10 Hz             10 Hz          ~14ms
0x06      5 Hz              5 Hz          ~19ms   (smoothest, slowest)
```

What delay means:

```
Delay = how long sensor takes to react to real movement

0x00 → sensor reacts in ~1ms  → fast but noisy
0x05 → sensor reacts in ~14ms → slow but very smooth

Your loop = 4ms → use 0x02 or 0x03 for best balance
```

```cpp
Wire.beginTransmission(0x68);
Wire.write(0x1A);
Wire.write(0x03);   // 44Hz filter — good balance
Wire.endTransmission();
```

#### Register 0x1B — Gyroscope Configuration

```
Sets measurement range of gyroscope.
More range = handles faster rotation but less precise.
```

```
Bit4  Bit3   Value    Range       Sensitivity         Divider
  0     0    0x00     ±250°/s     131 LSB per °/s    ÷ 131.0
  0     1    0x08     ±500°/s     65.5 LSB per °/s   ÷ 65.5
  1     0    0x10     ±1000°/s    32.8 LSB per °/s   ÷ 32.8
  1     1    0x18     ±2000°/s    16.4 LSB per °/s   ÷ 16.4
```

```cpp
// ±250°/s — most precise, slow movements
Wire.beginTransmission(0x68);
Wire.write(0x1B);
Wire.write(0x00);
Wire.endTransmission();
// Convert: raw / 131.0 = degrees per second

// ±2000°/s — fast spinning (soccer robot) ✅
Wire.beginTransmission(0x68);
Wire.write(0x1B);
Wire.write(0x18);
Wire.endTransmission();
// Convert: raw / 16.4 = degrees per second
```

#### Register 0x1C — Accelerometer Configuration

```
Sets measurement range of accelerometer.
More range = handles bigger forces but less precise.
```

```
Bit4  Bit3   Value    Range    Sensitivity         Divider
  0     0    0x00     ±2g      16384 LSB per g    ÷ 16384.0
  0     1    0x08     ±4g      8192  LSB per g    ÷ 8192.0
  1     0    0x10     ±8g      4096  LSB per g    ÷ 4096.0
  1     1    0x18     ±16g     2048  LSB per g    ÷ 2048.0
```

```
g = gravity = 9.8 m/s²

±2g  → measures up to 2  × 9.8 = 19.6  m/s²  (precise, small moves)
±8g  → measures up to 8  × 9.8 = 78.4  m/s²  (good for robots)
±16g → measures up to 16 × 9.8 = 156.8 m/s²  (heavy impacts)
```

```cpp
// ±8g — handles vibration and bumps (soccer robot) ✅
Wire.beginTransmission(0x68);
Wire.write(0x1C);
Wire.write(0x10);   // 0001 0000 = bit4 high = ±8g
Wire.endTransmission();
// Convert: raw / 4096.0 = g force
```

> ⚠️ Always divide by the number that matches your setting. Wrong divider = wrong readings!

---

### Data Registers — Read Only

```
Sensor fills these automatically — you only read from them.
Each value = 2 bytes (high byte + low byte).
All 14 bytes are contiguous starting from 0x3B.
```

```
Register   Name            Description
0x3B       ACCEL_XOUT_H   Accelerometer X high byte  ← start reading here
0x3C       ACCEL_XOUT_L   Accelerometer X low byte
0x3D       ACCEL_YOUT_H   Accelerometer Y high byte
0x3E       ACCEL_YOUT_L   Accelerometer Y low byte
0x3F       ACCEL_ZOUT_H   Accelerometer Z high byte
0x40       ACCEL_ZOUT_L   Accelerometer Z low byte
0x41       TEMP_OUT_H     Temperature high byte
0x42       TEMP_OUT_L     Temperature low byte
0x43       GYRO_XOUT_H    Gyroscope X high byte
0x44       GYRO_XOUT_L    Gyroscope X low byte
0x45       GYRO_YOUT_H    Gyroscope Y high byte
0x46       GYRO_YOUT_L    Gyroscope Y low byte
0x47       GYRO_ZOUT_H    Gyroscope Z high byte
0x48       GYRO_ZOUT_L    Gyroscope Z low byte
```

---

## Converting Raw Values to Real Units

```
Raw value is always between -32768 and +32767.
Divide by sensitivity to get real unit.

Accelerometer (±8g setting):
  raw / 4096.0 = g force
  Example: 8192 / 4096.0 = 2.0g

Gyroscope (±250°/s setting):
  raw / 131.0 = degrees per second
  Example: 1310 / 131.0 = 10.0 °/s

Temperature:
  (raw / 340.0) + 36.53 = celsius
  Example: (3400 / 340.0) + 36.53 = 46.53°C
```

---

## Complete Register Summary Table

```
┌──────────┬─────────────────────────┬───────┬────────────────────────────┐
│ Register │ Name                    │ R/W   │ Purpose                    │
├──────────┼─────────────────────────┼───────┼────────────────────────────┤
│ 0x19     │ SMPLRT_DIV              │ Write │ Sample rate divider        │
│ 0x1A     │ CONFIG (DLPF)           │ Write │ Low pass filter            │
│ 0x1B     │ GYRO_CONFIG             │ Write │ Gyro range ±250 to ±2000  │
│ 0x1C     │ ACCEL_CONFIG            │ Write │ Accel range ±2g to ±16g   │
│ 0x3B     │ ACCEL_XOUT_H            │ Read  │ Accel X high byte          │
│ 0x3C     │ ACCEL_XOUT_L            │ Read  │ Accel X low byte           │
│ 0x3D     │ ACCEL_YOUT_H            │ Read  │ Accel Y high byte          │
│ 0x3E     │ ACCEL_YOUT_L            │ Read  │ Accel Y low byte           │
│ 0x3F     │ ACCEL_ZOUT_H            │ Read  │ Accel Z high byte          │
│ 0x40     │ ACCEL_ZOUT_L            │ Read  │ Accel Z low byte           │
│ 0x41     │ TEMP_OUT_H              │ Read  │ Temperature high byte      │
│ 0x42     │ TEMP_OUT_L              │ Read  │ Temperature low byte       │
│ 0x43     │ GYRO_XOUT_H             │ Read  │ Gyro X high byte           │
│ 0x44     │ GYRO_XOUT_L             │ Read  │ Gyro X low byte            │
│ 0x45     │ GYRO_YOUT_H             │ Read  │ Gyro Y high byte           │
│ 0x46     │ GYRO_YOUT_L             │ Read  │ Gyro Y low byte            │
│ 0x47     │ GYRO_ZOUT_H             │ Read  │ Gyro Z high byte           │
│ 0x48     │ GYRO_ZOUT_L             │ Read  │ Gyro Z low byte            │
│ 0x6B     │ PWR_MGMT_1              │ Write │ Sleep/wake/clock           │
│ 0x6C     │ PWR_MGMT_2              │ Write │ Individual sensor on/off   │
│ 0x75     │ WHO_AM_I                │ Read  │ Returns 0x68 if connected  │
└──────────┴─────────────────────────┴───────┴────────────────────────────┘
```

---

## Full Code — Raw Register Reading

No library — shows exactly what is happening:

```cpp
#include <Wire.h>

#define MPU_ADDR 0x68

int16_t ax, ay, az;
int16_t gx, gy, gz;
int16_t temp;

float accelX, accelY, accelZ;
float gyroX,  gyroY,  gyroZ;
float tempC;

void setup() {
  Wire.begin();
  Wire.setClock(400000);
  Serial.begin(115200);

  // Wake up
  Wire.beginTransmission(MPU_ADDR);
  Wire.write(0x6B);
  Wire.write(0x01);   // wake + gyro X clock
  Wire.endTransmission();

  // DLPF filter 44Hz
  Wire.beginTransmission(MPU_ADDR);
  Wire.write(0x1A);
  Wire.write(0x03);
  Wire.endTransmission();

  // Gyro ±250°/s
  Wire.beginTransmission(MPU_ADDR);
  Wire.write(0x1B);
  Wire.write(0x00);
  Wire.endTransmission();

  // Accel ±8g
  Wire.beginTransmission(MPU_ADDR);
  Wire.write(0x1C);
  Wire.write(0x10);
  Wire.endTransmission();

  // Sample rate 1000Hz
  Wire.beginTransmission(MPU_ADDR);
  Wire.write(0x19);
  Wire.write(0x00);
  Wire.endTransmission();

  Serial.println("MPU6050 ready!");
}

void loop() {
  unsigned long loopStart = micros();

  // Point to 0x3B — read all 14 bytes at once
  Wire.beginTransmission(MPU_ADDR);
  Wire.write(0x3B);
  Wire.endTransmission(false);
  Wire.requestFrom(MPU_ADDR, 14);

  ax   = Wire.read() << 8 | Wire.read();  // 0x3B+0x3C
  ay   = Wire.read() << 8 | Wire.read();  // 0x3D+0x3E
  az   = Wire.read() << 8 | Wire.read();  // 0x3F+0x40
  temp = Wire.read() << 8 | Wire.read();  // 0x41+0x42
  gx   = Wire.read() << 8 | Wire.read();  // 0x43+0x44
  gy   = Wire.read() << 8 | Wire.read();  // 0x45+0x46
  gz   = Wire.read() << 8 | Wire.read();  // 0x47+0x48

  // Convert to real units
  accelX = ax / 4096.0;          // ±8g range
  accelY = ay / 4096.0;
  accelZ = az / 4096.0;

  gyroX  = gx / 131.0;           // ±250°/s range
  gyroY  = gy / 131.0;
  gyroZ  = gz / 131.0;

  tempC  = (temp / 340.0) + 36.53;

  Serial.print("Accel(g): ");
  Serial.print(accelX); Serial.print("  ");
  Serial.print(accelY); Serial.print("  ");
  Serial.println(accelZ);

  Serial.print("Gyro(°/s): ");
  Serial.print(gyroX); Serial.print("  ");
  Serial.print(gyroY); Serial.print("  ");
  Serial.println(gyroZ);

  Serial.print("Temp(°C): ");
  Serial.println(tempC);

  while (micros() - loopStart < 4000);
}
```

---

## Full Code — Using Library

Library does all register work automatically:

```cpp
#include <Wire.h>
#include <MPU6050.h>   // Install from Library Manager

MPU6050 mpu;

void setup() {
  Wire.begin();
  Serial.begin(115200);

  mpu.initialize();

  if (mpu.testConnection()) {
    Serial.println("MPU6050 connected ✅");
  } else {
    Serial.println("MPU6050 not found ❌");
  }
}

void loop() {
  int16_t ax, ay, az, gx, gy, gz;

  mpu.getMotion6(&ax, &ay, &az, &gx, &gy, &gz);

  Serial.print("Accel: ");
  Serial.print(ax / 16384.0); Serial.print("g  ");
  Serial.print(ay / 16384.0); Serial.print("g  ");
  Serial.println(az / 16384.0);

  Serial.print("Gyro: ");
  Serial.print(gx / 131.0); Serial.print("°/s  ");
  Serial.print(gy / 131.0); Serial.print("°/s  ");
  Serial.println(gz / 131.0);

  delay(100);
}
```

---

## Setup vs Loop — What Goes Where

```
setup() — configure once, sensor remembers:
  ✅ Wire.begin()
  ✅ Wire.setClock()
  ✅ Wake up sensor      → 0x6B
  ✅ Set DLPF filter     → 0x1A
  ✅ Set gyro range      → 0x1B
  ✅ Set accel range     → 0x1C
  ✅ Set sample rate     → 0x19

loop() — read fresh data every loop:
  ✅ Point to 0x3B       → Wire.write(0x3B)
  ✅ Read 14 bytes       → Wire.requestFrom(addr, 14)
  ✅ Convert raw values
  ✅ Use in PID, motors, control logic
```

> Sensor remembers configuration until power is removed. No need to reconfigure every loop.

---

## Recommended Settings for Soccer Robot

```cpp
void setupMPU6050() {

  // Wake up + stable clock
  Wire.beginTransmission(0x68);
  Wire.write(0x6B);
  Wire.write(0x01);
  Wire.endTransmission();

  // 44Hz DLPF — fast enough, smooth enough
  Wire.beginTransmission(0x68);
  Wire.write(0x1A);
  Wire.write(0x03);
  Wire.endTransmission();

  // ±2000°/s gyro — robot spins fast!
  Wire.beginTransmission(0x68);
  Wire.write(0x1B);
  Wire.write(0x18);
  Wire.endTransmission();

  // ±8g accel — handles vibration and bumps
  Wire.beginTransmission(0x68);
  Wire.write(0x1C);
  Wire.write(0x10);
  Wire.endTransmission();

  // 1000Hz sample rate — fastest
  Wire.beginTransmission(0x68);
  Wire.write(0x19);
  Wire.write(0x00);
  Wire.endTransmission();
}
```

---

## Key Takeaways

```
1. MPU6050 address = 0x68 (AD0 LOW) or 0x69 (AD0 HIGH)

2. Sensor sleeps by default — MUST write 0x00 to 0x6B first

3. Configuration registers (setup once):
   0x6B → wake up
   0x1A → filter speed
   0x1B → gyro range
   0x1C → accel range
   0x19 → sample rate

4. Data registers (read every loop):
   0x3B → start of all sensor data (14 bytes total)
   0x43 → start of gyro only (6 bytes)

5. Each value = 2 bytes (high + low)
   Combine: (highByte << 8) | lowByte

6. Convert raw to real:
   Accel ÷ 4096   = g force        (±8g  setting)
   Accel ÷ 16384  = g force        (±2g  setting)
   Gyro  ÷ 131    = °/s            (±250°/s setting)
   Gyro  ÷ 16.4   = °/s            (±2000°/s setting)
   Temp formula   = (raw/340)+36.53

7. Always use endTransmission(false) before requestFrom()
   Keeps bus open so sensor remembers register position

8. Sample rate default = 1000Hz
   Perfect for 4ms loop — no need to change it
```

---

*Notes compiled from learning session — MPU6050 IMU Sensor via I2C*
*Project: Soccer robot with GPS + altitude + IMU telemetry*
