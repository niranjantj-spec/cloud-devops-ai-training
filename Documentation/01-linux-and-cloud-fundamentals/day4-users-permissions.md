# Module 1 (Day 4): Users, Groups, `sudo` & File Permissions

**Slide Deck:** [Module1_Day4_Users_Permissions.pdf](./slides/Module1_Day4_Users_Permissions.pdf)

---

## 1. Permission Math Cheat Sheet (`r = 4`, `w = 2`, `x = 1`)

| Number | Letters | Meaning | Common DevOps Use |
| :--- | :--- | :--- | :--- |
| `7` | `rwx` | Read + Write + Execute | Owner of a script or folder |
| `6` | `rw-` | Read + Write | Private config or key file |
| `5` | `r-x` | Read + Execute | Group/Others running a public script |
| `4` | `r--` | Read only | View-only document |
| `0` | `---` | No access | Restricted file |

* **`chmod 755 script.sh`** -> `rwxr-xr-x` (Standard executable script)
* **`chmod 600 key.pem`** -> `rw-------` (Required for AWS SSH keys)

---

## 2. Hands-On Drill 1: Users & Groups

```bash
# Check current user
whoami

# Create a regular user and a team group
sudo adduser devuser
sudo groupadd devops-team

# Append (-a) user to the group without removing existing groups
sudo usermod -aG devops-team devuser

# Verify user ID and groups
id devuser
```

---

## 3. Hands-On Drill 2 & 3: `chmod` and `chown`

```bash
# Lock down a private file
echo "Confidential project notes" > secret.txt
chmod 600 secret.txt
ls -l secret.txt

# Make a script executable
printf '#!/bin/bash\necho Deploy started\n' > deploy.sh
chmod +x deploy.sh
./deploy.sh

# Transfer ownership to devuser and devops-team
sudo chown devuser:devops-team secret.txt
ls -l secret.txt
```
