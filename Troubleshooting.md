## ✅ Permission Errors
#### Linux/macOS:
```nginx
Operation not permitted
```

#### ➡️ Run using `sudo`

#### Windows:
````kotlin
Scapy failed to open capture interface
````

#### ➡️ Install Npcap
#### ➡️ Run PowerShell as Administrator

## ✅ No Packets Captured
Try choosing a specific interface:
```bash
sudo python3 sniffer.py --iface eth0
```
List interfaces:
```bash
python3 - <<EOF
from scapy.all import get_if_list
print(get_if_list())
EOF
```
## ✅ PCAP not saving

Check permissions on:
```
captures/
```
Ensure folder exists (script auto-creates).
