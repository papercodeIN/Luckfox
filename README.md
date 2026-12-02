<img align="right" src="https://visitor-badge.laobi.icu/badge?page_id=papercodeIN.Luckfox" height="20" />

<h1 align="center">🌟 Luckfox 🌟</h1>

<p align="center">
  <em>Luckfox Pico boards and 10.1-inch DSI display — setup guides, scripts, OS images, MQTT broker and PWM tutorials</em>
</p>

<p align="center">
  <a href="https://www.youtube.com/@Fusion_Automate"><img src="https://img.shields.io/badge/YouTube-FusionAutomate-%23FF0000?style=for-the-badge&logo=youtube" alt="YouTube"></a>
  <a href="https://www.instagram.com/fusion_automate"><img src="https://img.shields.io/badge/Instagram-fusion__automate-%23E4405F?style=for-the-badge&logo=instagram" alt="Instagram"></a>
  <a href="https://x.com/fusion_automate"><img src="https://img.shields.io/badge/X-fusion__automate-000000?style=for-the-badge&logo=x" alt="X (Twitter)"></a>
  <a href="https://t.me/fusionautomate"><img src="https://img.shields.io/badge/Telegram-%40fusionautomate-%2326A5E4?style=for-the-badge&logo=telegram" alt="Telegram"></a>
  <a href="https://fusionautomate.in/"><img src="https://img.shields.io/badge/Website-fusionautomate.in-blueviolet?style=for-the-badge" alt="Website"></a>
  <a href="https://wa.me/919974477759"><img src="https://img.shields.io/badge/WhatsApp-%2B91_99744_77759-%2325D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp"></a>
  <a href="mailto:eng.innovativ@gmail.com"><img src="https://img.shields.io/badge/Email-eng.innovativ%40gmail.com-c71610?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

---

### 📺 Luckfox Board Playlists

- 📺 [Luckfox 10.1 Inch DSI Display](https://www.youtube.com/playlist?list=PLxrSjjYyzaaKkCSFwW2EPx51K1N1F_dE6)
- 📺 [Luckfox Pico Ultra W](https://www.youtube.com/playlist?list=PLxrSjjYyzaaK-F9B8FRyhgABSoP0v2uVJ)
- 📺 [Luckfox Pico WebBee](https://www.youtube.com/playlist?list=PLxrSjjYyzaaIyLMGM9yzD_BpymMIL3XZD)
- 📺 [Luckfox Lyra Plus](https://www.youtube.com/playlist?list=PLxrSjjYyzaaIfoefwG6OIVaBsXJNullh7)
- 📺 [Luckfox Pico Pro/MAX](https://www.youtube.com/playlist?list=PLxrSjjYyzaaKBNxngSduTRWyQ9XKxYcNd)
- 📺 [Luckfox Pico Mini B](https://www.youtube.com/playlist?list=PLxrSjjYyzaaIBwyhv4WN4LDKUhGNPnQ5F)

---

To clear all SSH known hosts entries:  
```cmd
echo. > %userprofile%\.ssh\known_hosts
```

---

# **📌 Check CPU Details on Buildroot OS**

To check CPU details, use the following commands:

```sh
cat /proc/cpuinfo
```

```sh
uname -a
```

---

# **📌 Install Mosquitto MQTT Broker on Luckfox Pico Ultra W**

## **1️⃣ Download & Run the Script**  
Run the following commands:  

```bash
wget --no-check-certificate https://raw.githubusercontent.com/papercodeIN/Embedded_Devices/refs/heads/main/LuckFox/Script/install_mosquitto.sh
```

```bash
chmod +x install_mosquitto.sh
```

```bash
./install_mosquitto.sh
```

## **2️⃣ Check Mosquitto Status**  
```bash
systemctl status mosquitto
```

## **3️⃣ Start/Stop/Restart Mosquitto**  
- **Start:**
```bash
sudo systemctl start mosquitto
```

- **Stop:**
```bash
sudo systemctl stop mosquitto
```

- **Restart:**  
```bash
sudo systemctl restart mosquitto
```

## **4️⃣ Test Mosquitto**  
- **Subscribe:**  
  ```bash
  mosquitto_sub -h localhost -t test/topic
  ```
- **Publish:**  
  ```bash
  mosquitto_pub -h localhost -t test/topic -m "Hello, MQTT!"
  ```

If working, you'll see **"Hello, MQTT!"** in the subscriber terminal. ✅  

🎉 **Done! Mosquitto is installed and running!** 🚀

---

# **📌 Install NanoMQ MQTT Broker on Luckfox Pico Ultra W**  

This guide provides step-by-step instructions to install and run the **NanoMQ** MQTT broker on a **Luckfox Pico Ultra W**.  

## **1️⃣ Download NanoMQ Package**  
Run the following command to download the **NanoMQ** `.deb` package:  

```bash
wget https://www.emqx.com/en/downloads/nanomq/v0.18.2/nanomq-0.18.2-linux-armhf.deb
```

## **2️⃣ Change File Ownership (Fix Permission Issue)**  
Set the correct ownership to prevent **permission errors** when installing:  

```bash
sudo chown _apt nanomq-0.18.2-linux-armhf.deb
```

## **3️⃣ Install NanoMQ**  
Run the following command to install the downloaded package:  

```bash
sudo apt install ./nanomq-0.18.2-linux-armhf.deb
```

## **4️⃣ Start NanoMQ**  
Once installed, start the NanoMQ broker:  

```bash
nanomq start -d
```

## **5️⃣ Verify Installation**  
Check if NanoMQ is running:  

```bash
ps aux | grep nanomq
```

If it's running, you should see an output with `nanomq` listed.  

## **6️⃣ Configure NanoMQ (Optional)**  
To modify NanoMQ settings, edit its configuration file:  

```bash
sudo nano /etc/nanomq.conf
```

After making changes, restart NanoMQ:  

```bash
nanomq restart
```

## **7️⃣ Test NanoMQ Broker**  
### **Subscribe to a topic**  
Open a terminal and run:  
```bash
mosquitto_sub -h localhost -t test/topic
```

### **Publish a message**  
In another terminal, send a test message:  
```bash
mosquitto_pub -h localhost -t test/topic -m "Hello, NanoMQ!"
```

If working correctly, the subscriber terminal should display:  
```
Hello, NanoMQ!
```

## **8️⃣ Get Device IP for MQTT Connection**  
To connect external clients, find your device’s IP address:  

```bash
hostname -I | awk '{print $1}'
```

Use this IP with **port 1883** in your MQTT client.  

## **🎉 NanoMQ is now installed and running!** 🚀  
You can now use **NanoMQ** for MQTT-based IoT applications on the **Luckfox Pico Ultra W**.

---

# **📌 Install Node-RED and Node.js (Ubuntu)**

### **One-Step Installation**
```bash
bash <(curl -sL https://raw.githubusercontent.com/node-red/linux-installers/master/deb/update-nodejs-and-nodered)
```

---

# **📌 File Transfer Using `scp`**

### **1. Transfer a ZIP File**
```bash
scp python-periphery-master.zip pico@172.32.0.70:/home/pico
```

### **2. Transfer a Directory**
```bash
scp -r python-periphery-master pico@172.32.0.70:/home/pico
```

---

# **📌 Install Python Library (Ubuntu)**
## Option 1
### **1. Navigate to the Transferred Directory**
```bash
cd python-periphery-master
```

### **2. Install the Python Library**
```bash
sudo python3 setup.py install
```
## Option 2
```bash
pip install python-periphery
```
---

# **📌 Control GPIO Using `periphery` in Python**

### **1. Open Python 3**
```bash
sudo python3
```

### **2. Control GPIO Pins**
```python
from periphery import GPIO

# GPIO pin number
Write_Pin = 41
Write_GPIO = GPIO(Write_Pin, "out")

# Set GPIO pin high
Write_GPIO.write(True)

# Set GPIO pin low
Write_GPIO.write(False)
```

---

<a name="ubuntu-images"></a>

$\color{Orange}\Huge{\textbf{Luckfox Board Ubuntu Images}}$

Ready-to-flash Ubuntu images for Luckfox Pico and Lyra boards. Every file below is stored as a **regular GitHub release asset** on the
[**Ubuntu Images release**](https://github.com/papercodeIN/Luckfox/releases/tag/ubuntu-images) — no Git LFS and no repository clone needed.
Click a download link to fetch the `.zip` straight from GitHub, extract it, and flash the contained `.img` file with `balenaEtcher` / `dd` / the Luckfox flashing tool.

The build date is encoded in each file name as `YYMMDD` (e.g. `..._250313.zip` = 13 March 2025).

| 📦 Device Model | 💾 Image Type | 📏 Size | 📥 Direct Download |
|-----------------|---------------|---------|--------------------|
| Luckfox Pico | MicroSD Card | 659 MB | [Ubuntu_Luckfox_Pico_MicroSD_250313.zip](https://github.com/papercodeIN/Luckfox/releases/download/ubuntu-images/Ubuntu_Luckfox_Pico_MicroSD_250313.zip) |
| Luckfox Pico Mini A | MicroSD Card | 659 MB | [Ubuntu_Luckfox_Pico_Mini_A_MicroSD_250313.zip](https://github.com/papercodeIN/Luckfox/releases/download/ubuntu-images/Ubuntu_Luckfox_Pico_Mini_A_MicroSD_250313.zip) |
| Luckfox Pico Mini B | MicroSD Card | 659 MB | [Ubuntu_Luckfox_Pico_Mini_B_MicroSD_250313.zip](https://github.com/papercodeIN/Luckfox/releases/download/ubuntu-images/Ubuntu_Luckfox_Pico_Mini_B_MicroSD_250313.zip) |
| Luckfox Pico Mini B | MicroSD Card (7z) | 407 MB | [Luckfox_Pico_Mini_B_Ubuntu_MicroSD.7z](https://github.com/papercodeIN/Luckfox/releases/download/ubuntu-images/Luckfox_Pico_Mini_B_Ubuntu_MicroSD.7z) |
| Luckfox Pico Plus | MicroSD Card | 659 MB | [Ubuntu_Luckfox_Pico_Plus_MicroSD_250313.zip](https://github.com/papercodeIN/Luckfox/releases/download/ubuntu-images/Ubuntu_Luckfox_Pico_Plus_MicroSD_250313.zip) |
| Luckfox Pico Pro | MicroSD Card | 674 MB | [Ubuntu_Luckfox_Pico_Pro_MicroSD_250313.zip](https://github.com/papercodeIN/Luckfox/releases/download/ubuntu-images/Ubuntu_Luckfox_Pico_Pro_MicroSD_250313.zip) |
| Luckfox Pico Max | MicroSD Card | 674 MB | [Ubuntu_Luckfox_Pico_Max_MicroSD_250313.zip](https://github.com/papercodeIN/Luckfox/releases/download/ubuntu-images/Ubuntu_Luckfox_Pico_Max_MicroSD_250313.zip) |
| Luckfox Pico Pro / Max | MicroSD Card (7z) | 423 MB | [Luckfox_Pico_Pro_Max_Ubuntu_MicroSD.7z](https://github.com/papercodeIN/Luckfox/releases/download/ubuntu-images/Luckfox_Pico_Pro_Max_Ubuntu_MicroSD.7z) |
| Luckfox Pico Pi | EMMC Image | 665 MB | [Ubuntu_Luckfox_Pico_Pi_EMMC_250313.zip](https://github.com/papercodeIN/Luckfox/releases/download/ubuntu-images/Ubuntu_Luckfox_Pico_Pi_EMMC_250313.zip) |
| Luckfox Pico Pi W | EMMC Image | 675 MB | [Ubuntu_Luckfox_Pico_Pi_W_EMMC_250313.zip](https://github.com/papercodeIN/Luckfox/releases/download/ubuntu-images/Ubuntu_Luckfox_Pico_Pi_W_EMMC_250313.zip) |
| Luckfox Pico Ultra | EMMC Image | 674 MB | [Ubuntu_Luckfox_Pico_Ultra_EMMC_250313.zip](https://github.com/papercodeIN/Luckfox/releases/download/ubuntu-images/Ubuntu_Luckfox_Pico_Ultra_EMMC_250313.zip) |
| Luckfox Pico Ultra | eMMC (7z) | 428 MB | [Luckfox_Pico_Ultra_Ubuntu_eMMC.7z](https://github.com/papercodeIN/Luckfox/releases/download/ubuntu-images/Luckfox_Pico_Ultra_Ubuntu_eMMC.7z) |
| Luckfox Pico Ultra W | EMMC Image | 664 MB | [Ubuntu_Luckfox_Pico_Ultra_W_EMMC_250313.zip](https://github.com/papercodeIN/Luckfox/releases/download/ubuntu-images/Ubuntu_Luckfox_Pico_Ultra_W_EMMC_250313.zip) |
| Luckfox Pico Ultra W | eMMC (7z) | 429 MB | [Luckfox_Pico_Ultra_W_Ubuntu_eMMC.7z](https://github.com/papercodeIN/Luckfox/releases/download/ubuntu-images/Luckfox_Pico_Ultra_W_Ubuntu_eMMC.7z) |
| Luckfox Pico WebBee | MicroSD Card | 658 MB | [Ubuntu_Luckfox_Pico_WebBee_MicroSD_250313.zip](https://github.com/papercodeIN/Luckfox/releases/download/ubuntu-images/Ubuntu_Luckfox_Pico_WebBee_MicroSD_250313.zip) |
| Luckfox Pico WebBee | MicroSD Card (no build date) | 597 MB | [Luckfox_Pico_WebBee_MicroSD.zip](https://github.com/papercodeIN/Luckfox/releases/download/ubuntu-images/Luckfox_Pico_WebBee_MicroSD.zip) |
| Luckfox Lyra | MicroSD Card | 551 MB | [Ubuntu_Luckfox_Lyra_MicroSD_250417.zip](https://github.com/papercodeIN/Luckfox/releases/download/ubuntu-images/Ubuntu_Luckfox_Lyra_MicroSD_250417.zip) |
| Luckfox Lyra Plus | MicroSD Card | 551 MB | [Ubuntu_Luckfox_Lyra_Plus_MicroSD_250417.zip](https://github.com/papercodeIN/Luckfox/releases/download/ubuntu-images/Ubuntu_Luckfox_Lyra_Plus_MicroSD_250417.zip) |
| Luckfox Lyra Ultra | eMMC Image | 551 MB | [Ubuntu_Luckfox_Lyra_Ultra_eMMC_250417.zip](https://github.com/papercodeIN/Luckfox/releases/download/ubuntu-images/Ubuntu_Luckfox_Lyra_Ultra_eMMC_250417.zip) |
| Luckfox Lyra Ultra W | eMMC Image | 553 MB | [Ubuntu_Luckfox_Lyra_Ultra_W_eMMC_250417.zip](https://github.com/papercodeIN/Luckfox/releases/download/ubuntu-images/Ubuntu_Luckfox_Lyra_Ultra_W_eMMC_250417.zip) |
| Luckfox Lyra Zero W | Generic Ubuntu Image | 276 MB | [Ubuntu_Luckfox_Lyra_Zero_W.zip](https://github.com/papercodeIN/Luckfox/releases/download/ubuntu-images/Ubuntu_Luckfox_Lyra_Zero_W.zip) |

> 📦 All builds, including older versions of the same board, are also listed on the
> [release page](https://github.com/papercodeIN/Luckfox/releases/tag/ubuntu-images).
> Rows marked ⏳ are still being uploaded — they will appear in the table as soon as the
> file finishes downloading from the supplier.

---

---

## 📞 Contact

| 📞 Method | 🔗 Details |
|-----------|-----------|
| Call / WhatsApp | [+91-9974477759](https://wa.me/919974477759) |
| Telegram | [@fusionautomate](https://t.me/fusionautomate) |
| Email | [eng.innovativ@gmail.com](mailto:eng.innovativ@gmail.com) |

## 💖 Support My Work

<p align="center">
  <a href="https://buymeacoffee.com/pylin" target="_blank">
    <img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" style="height: 50px; width: 180px;">
  </a>
</p>

<p align="center">
  ⭐ Star this repo if it helped you · 🔔 <a href="https://github.com/papercodeIN">Follow Fusion Automate</a>
</p>

---

<div align="center">

✨ **Enjoying these lessons? Support our work!** ✨

<a href="https://buymeacoffee.com/pylin" target="_blank">
  <img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" height="40">
</a>

<a href="https://www.youtube.com/channel/UCKKhdFV0q8CV5vWUDfiDfTw" target="_blank">
  <img src="assets/youtube-subscribe.png" alt="Subscribe on YouTube" height="40">
</a>

</div>
