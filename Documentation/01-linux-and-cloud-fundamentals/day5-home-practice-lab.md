# Module 1 (Day 5): Extended Home Practice Lab Workbook

**Slide Deck:** [Module1_Day5_Home_Practice_Lab.pdf](./slides/Module1_Day5_Home_Practice_Lab.pdf)

---

## Lab A: Custom Nginx Webpage & Outage Recovery

```bash
# 1. Back up default page and deploy custom HTML
cd /var/www/html
sudo cp index.nginx-debian.html index.nginx-debian.html.bak

printf '%s\n' \
  '<!DOCTYPE html>' \
  '<html><head><title>My Linux Lab</title></head>' \
  '<body style="font-family:Arial;text-align:center;">' \
  '<h1>Welcome to My Linux Server!</h1>' \
  '<p>My first custom Nginx webpage is working.</p>' \
  '</body></html>' | sudo tee /var/www/html/index.html

# 2. Simulate and diagnose a broken configuration
sudo cp /etc/nginx/nginx.conf /etc/nginx/nginx.conf.lab-backup
echo 'this_is_not_a_valid_directive;' | sudo tee -a /etc/nginx/nginx.conf
sudo systemctl restart nginx   # Will fail
sudo nginx -t                  # Diagnoses exact line of error

# 3. Restore backup and recover
sudo cp /etc/nginx/nginx.conf.lab-backup /etc/nginx/nginx.conf
sudo nginx -t && sudo systemctl restart nginx
```

---

## Lab B: Simulating & Cleaning a "Disk Full" Emergency

```bash
df -h /
mkdir -p ~/disk-test && cd ~/disk-test
fallocate -l 250M dummy1.bin
fallocate -l 250M dummy2.bin
fallocate -l 250M dummy3.bin

du -sh ~/disk-test/* | sort -h
find ~/disk-test -type f -size +80M -print

# Clean up practice folder only
rm -rf ~/disk-test
df -h /
```

---

## Lab C: Manual SSH Key Permissions (`700` & `600`)

```bash
sudo adduser jenkins-bot
sudo install -d -m 700 -o jenkins-bot -g jenkins-bot /home/jenkins-bot/.ssh
sudo touch /home/jenkins-bot/.ssh/authorized_keys
sudo chown jenkins-bot:jenkins-bot /home/jenkins-bot/.ssh/authorized_keys
sudo chmod 700 /home/jenkins-bot/.ssh
sudo chmod 600 /home/jenkins-bot/.ssh/authorized_keys
sudo ls -ld /home/jenkins-bot/.ssh && sudo ls -l /home/jenkins-bot/.ssh
```

---

## Lab D: Live Log Monitoring & Cleanup

```bash
# Watch live HTTP requests while refreshing your browser
sudo tail -f /var/log/nginx/access.log
# Press Ctrl + C to exit

# Mandatory Lab Cleanup
sudo deluser --remove-home devuser
sudo deluser --remove-home jenkins-bot
```
