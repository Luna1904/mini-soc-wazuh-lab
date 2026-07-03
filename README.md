# Mini SOC Lab with Wazuh

This project demonstrates the implementation of a small Security Operations Center lab using Proxmox, Wazuh, Ubuntu Server, and Kali Linux.

The objective was to simulate basic attacks in a controlled environment, collect logs from a monitored endpoint, analyze alerts in Wazuh, and perform basic incident response.

## Lab Architecture

- Proxmox: Virtualization platform
- Wazuh Server: SIEM and dashboard
- Ubuntu Server: Monitored victim machine with Wazuh agent
- Kali Linux: Attacker machine

## Network

- Wazuh Server: 192.168.1.175
- Ubuntu Victim: 192.168.1.178
- Kali Attacker: 192.168.1.64

## Detections Implemented

- Sudo activity detection
- SSH failed login detection
- File integrity monitoring
- Firewall-based attacker containment using UFW

## Tools Used

- Proxmox
- Wazuh
- Ubuntu Server
- Kali Linux
- OpenSSH
- UFW
- Nmap

## Screenshots

### Wazuh Dashboard

![Wazuh Dashboard](screenshots/02-wazuh-dashboard.png)

### Victim Agent Active

![Agent Active](screenshots/03-agent-active.png)

### Sudo Detection

![Sudo Detection](screenshots/04-sudo-detection.png)

### SSH Failed Login Detection

![SSH Alert](screenshots/06-wazuh-ssh-alert.png)

### File Integrity Monitoring Alert

![File Integrity Alert](screenshots/07-file-integrity-alert.png)

### UFW Containment

![UFW Block](screenshots/08-ufw-block-rule.png)

## Incident Response

After detecting suspicious SSH activity from the Kali attacker machine, the attacker IP was blocked using UFW on the Ubuntu victim machine.

## Skills Demonstrated

- SIEM deployment
- Linux administration
- Log analysis
- Wazuh agent configuration
- SSH attack detection
- File integrity monitoring
- Incident response
- Firewall rule management

## Conclusion

This project helped me understand how a basic SOC environment works, including endpoint monitoring, log collection, alert analysis, and response to suspicious activity.
