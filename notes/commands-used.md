# Commands Used

## Check IP addresses

```bash
ip a
```

## SSH failed login test

```bash
ssh fakeuser@192.168.1.178
ssh admin@192.168.1.178
ssh test@192.168.1.178
```

## Nmap scan

```bash
nmap 192.168.1.178
nmap -sV 192.168.1.178
```

## File integrity monitoring test

```bash
sudo mkdir -p /important
echo "This is a sensitive file" | sudo tee /important/secret.txt
echo "Modified by attacker" | sudo tee -a /important/secret.txt
```

## UFW containment

```bash
sudo ufw allow ssh
sudo ufw enable
sudo ufw insert 1 deny from 192.168.1.64
sudo ufw status numbered
```
