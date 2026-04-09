# finalproject
HAND GESTURE TO SPEECH CONVERSION SYSTEM
The Hand Gesture to Speech Conversion System is an assistive technology project designed to help speech-impaired individuals communicate effectively. The system detects hand gestures using sensors and converts them into corresponding voice output, text display, and mobile notifications.

🚀 Features
✋ Detects hand gestures using flex sensors and accelerometer
🔊 Converts gestures into speech output
📱 Sends real-time notifications via IoT (Blynk App)
🖥️ Displays gesture text on LCD
⚡ Fast and real-time response
👩‍🦽 Helpful for specially-abled individuals
🛠️ Components Used
Arduino (Uno/Nano)
Flex Sensors
GY-61 Accelerometer (ADXL335)
APR33A3 Voice Module
LCD Display (16x2)
ESP8266 (WiFi Module)
Breadboard & Connecting Wires
Power Supply
🔧 Working Principle
Flex sensors detect finger bending.
Accelerometer detects hand orientation.
Microcontroller processes sensor data.
Predefined gestures are matched.
Corresponding output is generated:
Speech via APR module
Text on LCD
Notification on Blynk app
🔌 Hardware Interfacing
Flex sensors connected to analog pins of Arduino
GY-61 accelerometer connected to analog inputs
LCD connected using I2C interface
APR33A3 connected to digital pins
ESP8266 connected via serial communication
💻 Software Used
Arduino IDE
Embedded C Programming
Blynk IoT Platform
📊 Applications
Communication aid for deaf & mute people
Healthcare assistance
Smart wearable technology
Human-computer interaction systems
🌟 Advantages
Easy to use
Portable system
Low cost
Real-time communication
⚠️ Limitations
Limited predefined gestures
Requires calibration for accuracy
Sensitive to improper sensor placement
🔮 Future Scope
Integration with Machine Learning for dynamic gesture recognition
Mobile app with voice assistant
Smaller and more compact design
Multi-language speech output
