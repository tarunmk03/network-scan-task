# Task 1: Scan Local Network for Open Ports

## 🛠 Tools Used
- Nmap (pre-installed in Kali Linux)

## 🧾 Commands Run

```bash
ip a
sudo nmap -sS 192.168.29.0/24 -oN scan_results.txt
