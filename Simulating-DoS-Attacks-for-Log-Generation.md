Author: Vincent Kehl

# Simulating DoS Attacks for Log Generation

This article describes how a Denial-of-Service (DoS) attack was simulated in a controlled environment over IRF1401 to generate realistic audit log files. These logs are used for testing the incident detection functionality of the backend system.

## Purpose

The simulation aimed to:
- Generate log entries that mimic DoS and DDoS attack patterns.

This shows the traffic statistic going over the WAN interface
![4b9401e7-af76-45ea-8159-9b7e82769f35](https://github.com/user-attachments/assets/b4eef476-b629-4c9f-aa96-40a2bfbdacd5)

Here is the IP-Config for LAn and WAN in the Firewall
<img width="240" alt="IP_config" src="https://github.com/user-attachments/assets/8b6aa461-9ef9-4564-a2c0-09692f1707a2" />

Here comes the diagram of the whole setup
