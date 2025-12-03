## ✅ Supported Protocols
| Protocol | Supported | Details                    |
| -------- | --------- | -------------------------- |
| TCP      | ✅         | Ports, flags, payload size |
| UDP      | ✅         | Ports, payload size        |
| ICMP     | ✅         | Type, code                 |
| ARP      | ✅         | Who-has, is-at             |
| DNS      | ✅         | Query name, type           |

## ✅ Available Filters
#### Protocol Filter:
```css
--protocol tcp
--protocol udp
--protocol icmp
--protocol arp
--protocol dns
```

##### IP Filter:
```css
--ip <target_ip>
```
#### Port Filter:
```css
--port <port_number>
```
Filters can be combined.
