# Module 1 — Day 2: Inside Linux — Architecture, File System & Navigation
**Slide Deck:** [Module1_Day2_Linux_Navigation.pdf](./slides/Module1_Day2_Linux_Navigation.pdf) | **Cheat Sheet:** [LinuxCommandLineCheatSheet_1.pdf](./slides/LinuxCommandLineCheatSheet_1.pdf)

---

## 1. The 4 Essential Linux Directories

| Directory | Analogy | Purpose |
| :--- | :--- | :--- |
| **`/`** | The Main Entrance | Starting point of the entire Linux directory tree. |
| **`/home/ubuntu`** | Your Personal Bedroom | Your user's personal working area for practice files. |
| **`/etc`** | The Fuse Box & Settings Room | System-wide configuration files (network, SSH, services). |
| **`/var/log`** | The CCTV & Security Logbook | System and application logs for troubleshooting errors. |

---

## 2. Essential Navigation Commands

```bash
pwd                  # Display current directory path
ls -la               # List all files (including hidden) and permissions
cd /etc              # Change directory to /etc
mkdir practice       # Create a new folder named practice
touch hello.txt      # Create an empty file
cp hello.txt bkp.txt # Copy a file
mv bkp.txt note.txt  # Move or rename a file
rm note.txt          # Delete a file (always check pwd first!)
```

---

## 3. Hands-On Lab: Connect via SSH & Navigate Linux
```bash
# 1. Restrict key permissions and connect to EC2 (replace <PUBLIC-IP>)
chmod 400 my-linux-key.pem
ssh -i my-linux-key.pem ubuntu@<PUBLIC-IP>

# 2. Explore directories and create practice files
pwd
ls -la
cd /etc && ls
cd /var/log && ls
cd ~ && mkdir practice && cd practice
touch hello.txt
```
