## ✅ Requirements
- Python 3.8+
- Scapy installed
- Admin/root permissions for packet sniffing

## ✅ Install Steps
### 1️⃣ Clone the repository
```bash
git clone https://github.com/YOUR-USERNAME/packet-sniffer.git
cd packet-sniffer
```
### 2️⃣ Install dependencies
```
pip install -r requirements.txt
```
### 3️⃣ Platform Requirements
#### ✅ Linux
Run with:
```
sudo python3 sniffer.py
```
No extra setup needed.

#### ✅ macOS
Install tcpdump permission:
```bash
sudo chmod +r /dev/bpf*
```
Run with:
```
sudo python3 sniffer.py
```
##### ✅ Windows
Run Command Prompt or PowerShell as Administrator.

Install Npcap (required by Scapy):

Download: https://npcap.com
