# Networking for SOC

## Ports I must know
- `22` SSH - remote login, brute force target
- `53` DNS - can be used for tunneling
- `80` HTTP - web traffic, not encrypted
- `443` HTTPS - web traffic, encrypted
- `3389` RDP - remote desktop, brute force target
- `445` SMB - file sharing, ransomware spreads here

## First checks
- `ip a` - my IP address
- `ping 8.8.8.8` - is the network working
- `ss -tulpn` - open ports on this machine
- `curl -I example.com` - check a website response
