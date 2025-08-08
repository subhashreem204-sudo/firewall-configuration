# Task 4 – Firewall Configuration

## Objective
Configure and test firewall rules to block and allow specific ports.

## Steps Performed
1. Checked current firewall rules.
2. Blocked Telnet port (23).
3. Tested block using telnet.
4. Allowed SSH port (22).
5. Removed test block.
6. Documented all steps.

## Tools Used
- UFW (Linux)

## Screenshots
![Blocking Port 23](screenshots/block23.png)
![Allowing SSH Port 22](screenshots/allow22.png)

## Outcome
Gained hands-on experience with firewall management.
## Steps Performed

### 1. Checked Current Firewall Rules
- **Linux (UFW)**:  
  ```bash
  sudo ufw status numbered
  sudo ufw deny 23/tcp
telnet localhost 23
sudo ufw allow 22/tcp
sudo ufw delete deny 23/tcp

