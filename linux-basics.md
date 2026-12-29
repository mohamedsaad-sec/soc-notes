# Linux for SOC

## Investigating failed logins
- `grep "Failed password" /var/log/auth.log` - find failed login attempts
- `grep "Failed password" /var/log/auth.log | wc -l` - count them
- `grep "Failed password" /var/log/auth.log | tail -20` - last 20 attempts
- `last` - who logged in successfully
- `who` - who is logged in now
- `ps aux` - running processes
- `ss -tulpn` - open ports and listening services
- `history` - commands used in this session
