# Module 1 (Day 7): Services, Disks, Logs, SSH Keys & Scripting

**Slide Deck:** [Module1_Day7_Services_Logs_SSH.pdf](./slides/Module1_Day7_Services_Logs_SSH.pdf)

---

## 1. Service Management with `systemctl`

```bash
sudo systemctl status nginx          # Check current state
sudo systemctl start nginx           # Start immediately
sudo systemctl stop nginx            # Stop immediately
sudo systemctl restart nginx         # Full restart
sudo systemctl reload nginx          # Zero-downtime config reload
sudo systemctl enable --now nginx    # Start now AND enable on boot
systemctl --failed                   # List any failed services
```

---

## 2. Disk Space & System Logs

```bash
df -h                                # Free space across all drives
sudo du -sh /var/*                   # Folder sizes inside /var
sudo tail -f /var/log/auth.log       # Live SSH & sudo security log
sudo journalctl -u nginx -n 20       # Last 20 logs for Nginx service
sudo journalctl -p err --since today # All critical errors since today
```

---

## 3. Passwordless SSH Keys (`ed25519`)

```bash
# Step 1: Generate key pair on your laptop (press Enter 3 times)
ssh-keygen -t ed25519

# Step 2: Copy Public Key (.pub) padlock to remote server
ssh-copy-id ubuntu@YOUR_SERVER_IP

# Step 3: Connect without a password
ssh ubuntu@YOUR_SERVER_IP
```

---

## 4. Hands-On Capstone Script (`check.sh`)

```bash
cat > check.sh <<'EOF'
#!/bin/bash
echo "=== SERVER REPORT: $(hostname) ==="
echo "Date: $(date)"
echo "Disk Used: $(df -h / | awk 'NR==2 {print $5}')"

for SVC in ssh nginx cron; do
    STATUS=$(systemctl is-active $SVC)
    if [ "$STATUS" == "active" ]; then
        echo "[OK] $SVC is running"
    else
        echo "[ALERT] $SVC is $STATUS!"
    fi
done
EOF

chmod +x check.sh
./check.sh
```
