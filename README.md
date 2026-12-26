Smart Diabetic Foot Ulcer Detection System

An ESP32 prototype that monitors pressure, temperature, motion and sweat to flag possible foot ulcer risk, and sends readings and warnings to a phone over Bluetooth.

Student prototype, not a medical device. The thresholds are placeholders and are not clinically validated.

Hardware and wiring
Part	Interface	ESP32 pins
FSR pressure sensor (with voltage divider)	ADC	GPIO34
Moisture / GSR sensor	ADC	GPIO35
MLX90614 temperature sensor	I2C	SDA 21, SCL 22
MPU6050 motion sensor	I2C	SDA 21, SCL 22

Keep sensor outputs and I2C lines at 3.3 V.

How to run
Install the Arduino IDE and the ESP32 board package.
Open Diabetic_Foot_Ulcer_Monitor.ino.
Select your ESP32 board and port, then upload.
Open the Serial Monitor at 115200 baud.
View data on your phone
On an Android phone, pair with FootMonitor in Bluetooth settings.
Install a Bluetooth serial terminal app, such as Serial Bluetooth Terminal.
Connect to FootMonitor to see the readings and warnings.

This uses classic Bluetooth, which does not work with this method on iPhone or on ESP32-S2, S3 or C3 boards.
