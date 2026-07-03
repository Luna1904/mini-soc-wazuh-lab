# Incident Report: SSH Brute-Force Attempt

## Summary

Multiple failed SSH login attempts were generated from the Kali attacker machine against the Ubuntu victim machine. Wazuh detected the activity through authentication logs sent by the Wazuh agent.

## Lab Environment

- Hypervisor: Proxmox
- SIEM: Wazuh
- Victim: Ubuntu Server with Wazuh agent
- Attacker: Kali Linux

## Source IP

Attacker IP: 192.168.1.64

## Target IP

Victim IP: 192.168.1.178

## Detection

Wazuh detected SSH authentication activity from the victim machine. The events included failed login attempts and suspicious authentication behavior.

## File Integrity Monitoring

A test file was created at:

`/important/secret.txt`

After modification, Wazuh generated an alert:

`Integrity checksum changed`

## Response

The attacker IP was blocked using UFW on the victim machine.

## Recommendations

- Disable root SSH login
- Use SSH keys instead of passwords
- Use strong passwords
- Keep UFW enabled
- Monitor authentication logs
- Consider Fail2ban or Wazuh active response
