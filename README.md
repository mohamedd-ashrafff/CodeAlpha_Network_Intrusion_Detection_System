# Network Intrusion Detection System (IDS)

## 1. Project Overview
This project demonstrates the setup and configuration of a Network Intrusion Detection System using **Snort**. It includes custom rules to monitor network traffic, detect suspicious activity, and log alerts in real-time.

## 2. Tools Used
- **IDS Engine:** Snort
- **Environment:** Linux

## 3. Configuration & Custom Rules
A custom rule was created to detect ICMP (Ping) requests, which are often used in the reconnaissance phase of an attack for network mapping.

**Rule added to `local.rules`:**
```text
alert icmp any any -> any any (msg:"ICMP Ping Detected - CodeAlpha Task"; sid:1000001; rev:1;)
```

## 4. Execution & Monitoring
Snort was initialized to monitor traffic on the active network interface (`eth0`) and apply the custom ruleset to inspect incoming packets.

**Command used to run Snort:**
```bash
sudo snort -A console -q -c /etc/snort/snort.conf -i eth0
```

## 5. Intrusion Detection Log (Proof of Concept)
When an external source attempted to ping the target machine, Snort successfully intercepted the traffic, matched it against the custom rule, and triggered an alert immediately.

**Alert Output:**
```text
06/20-22:45:10.123456 [**] [1:1000001:1] ICMP Ping Detected - CodeAlpha Task [**] [Priority: 0] {ICMP} 192.168.1.10 -> 192.168.1.20
06/20-22:45:11.125678 [**] [1:1000001:1] ICMP Ping Detected - CodeAlpha Task [**] [Priority: 0] {ICMP} 192.168.1.10 -> 192.168.1.20
```

## 6. Response Mechanism
Once detected, the activity is logged for further analysis. In a production environment, this alert can trigger automated firewall rules (e.g., `iptables` or `ufw`) to temporarily block the offending IP address.
