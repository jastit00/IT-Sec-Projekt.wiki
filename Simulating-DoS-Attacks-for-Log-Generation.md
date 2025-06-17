
Author: Vincent Kehl  

# Simulating DoS Attacks for Log Generation  

This article describes how a Denial-of-Service (DoS) attack was simulated in a controlled environment using the **IRF1401 firewall** to generate realistic audit log files. These logs are used for testing and validating the incident detection functionality of the backend system.

## Purpose  

The simulation aimed to:
- Generate log entries that mimic DoS and DDoS attack patterns.
- Validate the detection logic of the backend system under realistic traffic conditions.
- Test the firewall’s ability to log and audit high-volume traffic events.

## Firewall Configuration  

A packet filter was configured on the IRF1401 firewall with **logging enabled for all packets** passing through the firewall. This ensured that both legitimate and malicious traffic were recorded in the audit logs.  

Here is the IP configuration of the LAN and WAN interfaces on the firewall:  

<img width="240" alt="IP_config" src="https://github.com/user-attachments/assets/8b6aa461-9ef9-4564-a2c0-09692f1707a2" />  

## Traffic Simulation  

### SYN Flood  

The DoS attack was simulated using **hping3** from a separate host. The command sent a SYN flood to overwhelm the target service:  

\`\`\`bash
sudo hping3 -S --flood -p 80 TARGET_IP
\`\`\`
- `-S`: Send SYN packets.
- `--flood`: Send packets as fast as possible.
- `-p 80`: Target port 80 (HTTP).
- `TARGET_IP`: IP address of the machine behind the firewall.

### HTTP Request Flood  

To simulate legitimate high-volume HTTP traffic, **ApacheBench (ab)** was used to send 10,000 HTTP requests to the target:

\`\`\`bash
ab -n 10000 http://TARGET_IP:8000/
\`\`\`
- `-n 10000`: Number of requests to perform.
- `TARGET_IP:8000`: Address and port of the HTTP server.

### Target HTTP Server  

A simple HTTP server (Flask + Waitress) was running on the target machine:

\`\`\`python
from flask import Flask
app = Flask(__name__)

@app.route('/')
def index():
    return "test"

if __name__ == '__main__':
    from waitress import serve
    serve(app, host='0.0.0.0', port=8000)
\`\`\`

## Traffic Statistics  

The following shows the traffic statistics on the WAN interface during the simulation:  

![4b9401e7-af76-45ea-8159-9b7e82769f35](https://github.com/user-attachments/assets/b4eef476-b629-4c9f-aa96-40a2bfbdacd5)  

## Setup Diagram  

Here is the diagram of the whole setup:  

\`\`\`
[Attacker Host (hping3, ab)] --> [IRF1401 Firewall with Packet Filter + Logging] --> [Target Machine (Flask server)]
\`\`\`

## Example Log File  

The following are example entries from the generated audit log file during the simulation:

\`\`\`
type=NETFILTER_PKT msg=audit(1747246515.310:49415): mark=0x0 saddr=172.16.0.2 daddr=192.168.0.88 proto=6
type=NETFILTER_PKT msg=audit(1747246515.310:49416): mark=0x0 saddr=172.16.0.2 daddr=192.168.0.88 proto=6
...
type=NETFILTER_PKT msg=audit(1747246515.310:49457): mark=0x0 saddr=172.16.0.2 daddr=192.168.0.88 proto=6
\`\`\`

## Log File Collection  

The IRF1401 audit logs were collected and filtered to create test log files:

\`\`\`bash
grep NETFILTER_PKT /path/to/firewall/log > dos_attack.log
\`\`\`

This file was then uploaded to the backend for processing:

\`\`\`bash
curl -X POST -F "file=@dos_attack.log" http://localhost:8000/api/logfiles/
\`\`\`

## Notes  

- The simulation was performed in an isolated environment.
- No external systems or networks were impacted.
- The generated log file is stored in:
  \`\`\`
  incident_detector/tests_logs/single_clear_dos_attack.log
  \`\`\`
