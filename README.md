# 🤖 Baymax ESP32 - AI Healthcare Companion

> Personal AI assistant with touch sensor, button interaction, and web chat interface powered by Groq AI

![Baymax Overview](fotos/01_overview.jpg)

## 🌟 Features

- 💬 **AI Chat Interface** - Web-based chat powered by Groq (Llama 3.1)
- 👆 **Touch Sensor** - Capacitive touch interaction (GPIO 4)
- 🎮 **Button Control** - Physical button for quick interactions
- 🖥️ **OLED Display** - Animated faces and status messages
- 📱 **Mobile Friendly** - Responsive web interface
- 🔋 **Portable** - Works with power bank
- 🔔 **Real-time Notifications** - Web notifications for interactions
- 🎭 **Smart Animations** - Context-aware display animations

## 🛠️ Hardware

- **ESP32 Dev Module**
- **0.96" I2C OLED Display (128x64)**
- **Push Button**
- **Touch Sensor** (capacitive wire)
- **Breadboard & Jumper Wires**

## 📸 Gallery

### Hardware Setup
![ESP32 Closeup](fotos/02_esp32_closeup.jpg)
![Connections](fotos/03_protoboard.jpg)

### OLED Faces
![Happy Face](fotos/07_face_happy.jpg)
![Eyes](fotos/06_face_eyes.jpg)
![Ops Face](fotos/08_face_ops.jpg)

### Web Interface
![Chat Interface](screenshots/chat_principal.png)
![Mobile View](screenshots/mobile_view.png)

### In Action
![Touch Interaction](fotos/09_interacao_touch.jpg)
![Button Press](fotos/10_interacao_button.jpg)
![Portable Setup](fotos/11_portatil.jpg)

## 🔌 Wiring Diagram
```
ESP32 Connections:
├─ OLED Display (I2C)
│  ├─ SDA → GPIO 21
│  ├─ SCL → GPIO 22
│  ├─ VCC → 3.3V
│  └─ GND → GND
├─ Touch Sensor
│  └─ Wire → GPIO 4 (T0)
└─ Button
   ├─ One side → GPIO 5
   └─ Other side → GND
```

## 💻 Installation

### 1. Arduino IDE Setup
```bash
# Install ESP32 Board
File → Preferences → Additional Board Manager URLs:
https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json

Tools → Board → Boards Manager → Search "ESP32" → Install
```

### 2. Libraries Required
```
- WiFi (built-in)
- WebServer (built-in)
- HTTPClient (built-in)
- ArduinoJson (install via Library Manager)
- Wire (built-in)
- Adafruit_GFX (install via Library Manager)
- Adafruit_SSD1306 (install via Library Manager)
```

### 3. Configuration

Edit these lines in the code:
```cpp
const char* ssid = "YOUR_WIFI_SSID";
const char* password = "YOUR_WIFI_PASSWORD";
const char* groqApiKey = "YOUR_GROQ_API_KEY";  // Get from groq.com
```

### 4. Upload

1. Connect ESP32 via USB
2. Select **Tools → Board → ESP32 Dev Module**
3. Select **Tools → Port → (your COM port)**
4. Click **Upload** (→)
5. Open **Serial Monitor** (115200 baud)
6. Note the IP address

### 5. Access Web Interface

Open browser and go to:
```
http://[ESP32_IP_ADDRESS]
```

## 🎯 Usage

### Touch Sensor
- Touch the wire connected to GPIO 4
- Baymax shows happy face
- Web interface shows notification

### Button
- Press the physical button
- Baymax shows surprised face
- "Ops! Button Clicked!" appears

### Web Chat
- Open the web interface on any device
- Type messages to chat with Baymax
- AI responds using Groq (Llama 3.1)

### Animations
- Smart animations appear after 30 seconds of inactivity
- Any interaction resets the timer
- Faces alternate between eyes and happy

## 🔧 Troubleshooting

### Touch Sensor Not Working
Check your touch values in Serial Monitor and adjust:
```cpp
#define TOUCH_THRESHOLD 700  // Adjust based on your values
```

### WiFi Connection Failed
- Verify SSID and password
- Check if ESP32 is in range
- Try 2.4GHz network (ESP32 doesn't support 5GHz)

### OLED Not Displaying
- Check I2C connections (SDA/SCL)
- Verify OLED address (0x3C or 0x3D)
- Try different I2C pins if needed

## 📚 API Reference

### Groq AI
This project uses [Groq](https://groq.com/) for AI inference:
- Model: `llama-3.1-8b-instant`
- Max tokens: 150
- Temperature: 0.7

Get your free API key at: https://console.groq.com/

## 🎨 Customization

### Change Animation Delay
```cpp
const unsigned long ANIMATION_DELAY = 30000;  // 30 seconds (adjust as needed)
```

### Add Custom Faces
Create new bitmap arrays and add display functions

### Modify Touch Sensitivity
```cpp
#define TOUCH_THRESHOLD 700  // Lower = more sensitive
```

### Change Button Pin
```cpp
#define BUTTON_PIN 5  // Use any available GPIO
```

## 📊 Technical Details

- **Microcontroller:** ESP32 (dual-core, 240MHz)
- **Flash:** 4MB
- **RAM:** 520KB
- **WiFi:** 802.11 b/g/n
- **Display:** 128x64 OLED (SSD1306)
- **Web Server:** Async responses
- **AI Backend:** Groq Cloud API

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest features
- Submit pull requests

## 📝 License

MIT License - Feel free to use and modify!

## 🙏 Acknowledgments

- Groq for AI API
- Adafruit for display libraries
- ESP32 community
- Inspired by Disney's Baymax character

## 📧 Contact

Have questions? Open an issue or reach out!

---

⭐ **If you found this project helpful, please star this repository!** ⭐

Made with ❤️ and ESP32
