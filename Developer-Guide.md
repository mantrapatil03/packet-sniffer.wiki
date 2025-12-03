## ✅ Project Structure
```
packet-sniffer/
│ sniffer.py
│ packet_parser.py
│ filters.py
│ logger.py
│ utils.py
│ requirements.txt
│ README.md
│ .gitignore
│ .gitattributes
│ LICENSE
│
├── logs/
└── captures/
```

## ✅ Main Components
`sniffer.py`
  - CLI arguments
  - Interface selection
  - Packet capture loop
`packet_parser.py`
  - Extracts protocol, ports, IPs, flags
`filters.py`
  - Protocol/IP/port filtering logic
`logger.py`
  - Writes logs + PCAP saving
`utils.py`
  - Helpers (timestamp, admin check, OS detection)

## ✅ Adding New Protocol Decoders
Example: adding HTTP

Modify `packet_parser.py`