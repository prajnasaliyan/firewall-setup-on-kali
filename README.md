# firewall-setup-on-kali
# Task 4: Firewall Configuration and Testing

## Objective
Configure and test firewall rules using UFW in Linux.

## Tools Used
- Kali Linux
- UFW (Uncomplicated Firewall)

## Steps Performed

### 1. Enabled UFW
Command:
sudo ufw enable

### 2. Checked Existing Rules
sudo ufw status numbered

### 3. Blocked Telnet Port (23)
sudo ufw deny 23

### 4. Tested Port 23
telnet localhost 23
Result: Connection failed (port blocked)

### 5. Allowed SSH Port (22)
sudo ufw allow 22

### 6. Removed Block Rule
sudo ufw delete <rule number>

## Conclusion

Firewall filters traffic by allowing or denying network packets based on defined rules. It protects the system from unauthorized access and unwanted traffic.
