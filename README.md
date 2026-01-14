# security-ops
Security Operations Console built in Python to simulate monitoring of authentication logs, detect suspicious activity, and respond to potential threats. Includes real-time alerts, IP analysis, and system status reporting. Designed for ethical cybersecurity practice and skill-building.
import time
import datetime
import random
import sys

# ==============================
# SECURITY OPERATIONS CONSOLE
# Author: Security Analyst
# Mode: Defensive / Ethical
# ==============================

RED = "\033[91m"
GREEN = "\033[92m"
YELLOW = "\033[93m"
CYAN = "\033[96m"
MAGENTA = "\033[95m"
RESET = "\033[0m"

def slow_print(text, delay=0.02):
    for char in text:
        sys.stdout.write(char)
        sys.stdout.flush()
        time.sleep(delay)
    print()

# ASCII Banner
banner = f"""
{CYAN}
███████╗███████╗ ██████╗██╗   ██╗██████╗ ██╗████████╗██╗   ██╗
██╔════╝██╔════╝██╔════╝██║   ██║██╔══██╗██║╚══██╔══╝╚██╗ ██╔╝
███████╗█████╗  ██║     ██║   ██║██████╔╝██║   ██║    ╚████╔╝
╚════██║██╔══╝  ██║     ██║   ██║██╔══██╗██║   ██║     ╚██╔╝
███████║███████╗╚██████╗╚██████╔╝██║  ██║██║   ██║      ██║
╚══════╝╚══════╝ ╚═════╝ ╚═════╝ ╚═╝  ╚═╝╚═╝   ╚═╝      ╚═╝
{RESET}
"""

print(banner)
slow_print(f"{CYAN}[INFO]{RESET} Initializing security monitoring console...\n")
time.sleep(1)

# Sample authentication logs
logs = [
    {"ip": "185.221.45.12", "attempts": 12, "user": "admin"},
    {"ip": "102.89.33.7", "attempts": 2, "user": "guest"},
    {"ip": "41.77.198.4", "attempts": 9, "user": "root"},
    {"ip": "192.168.0.14", "attempts": 1, "user": "test"},
    {"ip": "54.32.11.78", "attempts": 7, "user": "backup"},
    {"ip": "88.99.77.66", "attempts": 15, "user": "unknown"},
    {"ip": "123.45.67.89", "attempts": 3, "user": "operator"},
]

suspicious = []

slow_print(f"{CYAN}[INFO]{RESET} Analyzing authentication logs...\n")
time.sleep(1)

# Simulate scanning logs
for log in logs:
    slow_print(f"Scanning IP: {log['ip']} | User: {log['user']} ...", 0.01)
    if log["attempts"] > 5:
        print(f"{RED}[THREAT]{RESET} Excessive login attempts detected: {log['attempts']} tries")
        suspicious.append(log["ip"])
    else:
        print(f"{GREEN}[OK]{RESET} Activity within normal range")
    time.sleep(0.3)

print("\n" + "-" * 60)

# Threat response simulation
if suspicious:
    slow_print(f"{YELLOW}[ALERT]{RESET} Threat response engaged\n", 0.02)
    for ip in suspicious:
        action = random.choice(["Blocking IP", "Alerting admin", "Logging suspicious activity"])
        slow_print(f"{RED}[ACTION]{RESET} {action}: {ip}", 0.02)
        time.sleep(0.2)
else:
    slow_print(f"{GREEN}[SECURE]{RESET} No active threats found\n", 0.02)

print("-" * 60)

# Simulate additional system checks
slow_print(f"{CYAN}[INFO]{RESET} Performing system integrity checks...\n")
services = ["Firewall", "Intrusion Detection", "VPN Tunnel", "Antivirus", "Backup Services"]
for service in services:
    status = random.choice(["OK", "Warning", "Error"])
    color = GREEN if status=="OK" else YELLOW if status=="Warning" else RED
    slow_print(f"{color}[SERVICE]{RESET} {service} status: {status}", 0.02)
    time.sleep(0.2)

print("\n" + "-" * 60)

# Random simulated alerts
slow_print(f"{MAGENTA}[MONITOR]{RESET} Monitoring real-time network traffic...\n")
for i in range(5):
    ip_scan = f"{random.randint(1,255)}.{random.randint(0,255)}.{random.randint(0,255)}.{random.randint(0,255)}"
    threat_level = random.choice(["Low", "Medium", "High"])
    color = GREEN if threat_level=="Low" else YELLOW if threat_level=="Medium" else RED
    slow_print(f"{color}[NETWORK]{RESET} Suspicious connection from {ip_scan} | Threat Level: {threat_level}", 0.02)
    time.sleep(0.3)

print("\n" + "-" * 60)

# Final system status
slow_print(f"{CYAN}[TIME]{RESET} {datetime.datetime.now()}", 0.01)
slow_print(f"{CYAN}[STATUS]{RESET} System monitoring active", 0.01)
slow_print(f"{CYAN}[MODE]{RESET} Ethical / Defensive Operations", 0.01)
slow_print(f"{CYAN}[LOGGED THREATS]{RESET} {len(suspicious)} IPs flagged for review\n", 0.01)

# Goodbye message
slow_print(f"{CYAN}[INFO]{RESET} Security operations cycle complete. Standing by for next scan.\n")
