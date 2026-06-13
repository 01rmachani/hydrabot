## Tools
- 3D printer (PETG and TPU capable)
- Deburring tool
- Soldering iron (for heat-set inserts)
- M3 hex key
- Small Phillips head screwdriver
- Wire strippers
- Multimeter
- USB to serial adapter (for MCU programming, if not built-in)

## Assumptions
- Basic 3D printing knowledge and printer operation
- Familiarity with basic electronics wiring and safe handling practices
- Computer with Arduino IDE or similar platform for firmware upload
- Basic understanding of I2C and PWM communication protocols

## 1. Fabrication
### 1.1 3D print all structural and mounting components
*(not yet generated)*

### 1.2 3D print all leg and foot components
*(not yet generated)*

### 1.3 Clean and deburr all 3D printed parts
*(not yet generated)*

### 1.4 Install heat-set inserts into designated holes on printed parts
*(not yet generated)*

## 2. Wiring
### 2.1 Wire the LiPo battery to the charging module and then to the step-up converter
*(not yet generated)*

### 2.2 Connect the step-up converter's output to the Main Controller, Servo Motor Driver (VCC), Ultrasonic Sensor, Water Level Sensor, and RTC Module
*(not yet generated)*

### 2.3 Wire Main Controller's I2C pins (SDA, SCL) to Servo Motor Driver and RTC Module
*(not yet generated)*

### 2.4 Connect Main Controller's GPIO pins to Ultrasonic Sensor (Trig, Echo) and Water Level Sensor (OUT)
*(not yet generated)*

### 2.5 Wire all 8 servos' PWM signals to the Servo Motor Driver's PWM outputs
*(not yet generated)*

### 2.6 Connect all 8 servos' VCC and GND pins to the Servo Motor Driver's V+ and GND power rails
*(not yet generated)*

### 2.7 Perform continuity and power checks on all wired connections
*(not yet generated)*

## 3. Bring-up
### 3.1 Upload basic test firmware to the Main Controller to verify power and communication
*(not yet generated)*

### 3.2 Verify I2C device recognition for Servo Motor Driver and RTC Module
*(not yet generated)*

### 3.3 Test individual servo movements through the Servo Motor Driver
*(not yet generated)*

### 3.4 Test Ultrasonic Sensor for distance readings
*(not yet generated)*

### 3.5 Test Water Level Sensor for analog output readings
*(not yet generated)*

### 3.6 Verify RTC Module functionality (timekeeping)
*(not yet generated)*

## 4. Assembly
### 4.1 Mount the Main Controller, Servo Motor Driver, and all sensor modules into their respective 3D printed mounts
*(not yet generated)*

### 4.2 Mount all hip servos into their hip servo mounts
*(not yet generated)*

### 4.3 Attach the LiPo Battery, Charging Module, and Step-Up Converter into their mounts
*(not yet generated)*

### 4.4 Secure all mounted electronics and power components to the Main Body Chassis using M3 screws and nuts
*(not yet generated)*

### 4.5 Assemble the leg mechanisms: attach upper legs to hip servos, knee servos to upper legs, lower legs to knee servos, and foot pads to lower legs using servo horn screws and M3 bolts
*(not yet generated)*

### 4.6 Perform final cable routing, secure wires with zip ties or tape, and ensure strain relief
*(not yet generated)*

### 4.7 Execute a full system test, verifying all functions (walking, sensing, reminders)
*(not yet generated)*
