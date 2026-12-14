🤖 Desk Buddy — ESP32-Based Interactive Desktop Companion
Desk Buddy is a compact interactive desktop companion built around an ESP32. It responds to touch, blinks animated eyes on an OLED display, shows the time, and gives sound/voice feedback — designed and built end-to-end, from circuit and PCB design in KiCad to a 3D-printed enclosure.

Arduino ESP32 KiCad C

📸 Demo
(Add a photo or short GIF/video of Desk Buddy running here)

✨ Features
Animated eyes on an OLED display with natural, randomized blinking
Live clock synced over Wi-Fi via NTP, shown on touch
Touch interaction via a TTP223 touch sensor — auto-switches between eyes and clock, then returns to eyes on its own
Physical movement — servo-driven head and leg motion
Sound feedback via buzzer and DFPlayer Mini with speaker
Custom PCB designed in KiCad (schematic capture, ERC, footprint assignment, layout)
3D-printable enclosure sized for a desk
🧰 Hardware Used
Component	Purpose
ESP32	Main microcontroller
SSD1306 OLED (I2C)	Eyes / clock display
TTP223 Touch Sensor	User interaction input
WS2812B LEDs	Visual feedback
Servo motors	Head & leg movement
Buzzer	Simple audio cues
DFPlayer Mini + speaker	Voice/sound playback
🔌 Circuit & PCB
Designed in KiCad — schematic, ERC-checked, with custom footprints and PCB layout.

Desk Buddy schematic

💻 Firmware
Main firmware: DeskBuddy_Eyes_Clock.ino

Built with:

Adafruit GFX Library
Adafruit SSD1306
ESP32 WiFi + NTP (built into the ESP32 Arduino core)
How it works
Idles on animated blinking eyes by default
A touch on the sensor switches the display to the current time (synced over Wi-Fi), then returns to the eyes automatically after a few seconds
Designed to feel "alive" even with no active interaction
Flashing it yourself
Install the Arduino IDE and the ESP32 board package
Install the Adafruit GFX and Adafruit SSD1306 libraries
Open DeskBuddy_Eyes_Clock.ino, set your Wi-Fi credentials and GMT offset
Select your ESP32 board and port, then Upload
Desk-Buddy/
├── DeskBuddy_Eyes_Clock.ino   # ESP32 firmware
├── schematic.png              # Circuit schematic (preview)
├── schematic.pdf              # Circuit schematic (full resolution)
└── README.md
