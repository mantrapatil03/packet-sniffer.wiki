## ✅ Basic Usage
#### Linux/macOS:
```
sudo python3 sniffer.py
```
#### Windows:
```
python sniffer.py
```
## ✅ Filter Examples
#### Filter by protocol:
```
sudo python3 sniffer.py --protocol tcp
```
#### Filter by IP:
```
sudo python3 sniffer.py --ip 192.168.1.10
```
#### Filter by port:
```
sudo python3 sniffer.py --port 80
```
## ✅ Output Files
Human-readable log:
```
logs/captured.log
```
PCAP file:
```
captures/capture.pcap
```
Open PCAP file using Wireshark.
