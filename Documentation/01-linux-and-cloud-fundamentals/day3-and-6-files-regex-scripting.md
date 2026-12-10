# Module 1 (Days 3 & 6): Files, Search, Links, Regex & Shell Scripting

**Slide Deck:** [Module1_Days1_3_6_Consolidated_Master.pdf](./slides/Module1_Days1_3_6_Consolidated_Master.pdf)

---

## Part 1: Reading & Searching Files (`cat`, `head`, `tail`, `grep`, `find`)

```bash
# Create lab folder and sample log file
mkdir -p ~/day3-lab && cd ~/day3-lab

cat > server.log <<'EOF'
INFO Server started successfully
INFO Database connection established
INFO User priya logged in
WARN High memory usage detected
ERROR Database connection timeout
INFO Retry completed successfully
ERROR Payment service unavailable
INFO Server health check passed
EOF

# Inspecting files
cat server.log               # Print entire short file
head -n 3 server.log         # First 3 lines
tail -n 3 server.log         # Last 3 lines

# Searching text inside files (grep) vs. finding filenames (find)
grep "ERROR" server.log      # Exact uppercase match
grep -in "error" server.log  # Case-insensitive + line numbers
grep -c "INFO" server.log    # Count matching lines
find ~ -name "*.log"         # Find files ending in .log
```

---

## Part 2: Editing Files with `vim`

| Key / Command | Mode Transition | Action |
| :--- | :--- | :--- |
| `i` | Command -> Insert | Start typing text |
| `Esc` | Insert -> Command | Stop typing and return to Command Mode |
| `:wq` | Command -> Exit | Save changes and quit |
| `:q!` | Command -> Exit | Quit immediately **without** saving |

---

## Part 3: Redirection (`>` vs `>>`), Hard Links & Soft Links

```bash
# Redirection
cal > calendar.txt           # Overwrite (>) file
date >> calendar.txt         # Append (>>) to end of file

# Hard Link vs. Soft (Symbolic) Link
ln calendar.txt hardlink.txt        # Shares same Inode; survives if original is deleted
ln -s calendar.txt softlink.txt     # Separate Inode shortcut; breaks if original is deleted
ls -li calendar.txt hardlink.txt softlink.txt
```

---

## Part 4: Regex, `sed`, `awk` & Shell Scripting

```bash
# 3-Stage Pipeline
cat server.log | grep "ERROR" | wc -l

# Redact IPv4 addresses using Extended Regex (-E)
sed -E 's/[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+/[REDACTED]/g' server.log

# Extract columns with awk
df -h | awk '{print $1 " ---> " $5}'
```

### Automated Health Check Script (`health_check.sh`)
```bash
cat > health_check.sh <<'EOF'
#!/bin/bash
echo "===== SERVER HEALTH CHECK ====="
echo "Date: $(date)"
echo "Hostname: $(hostname)"
df -h / | awk 'NR==1 || NR==2 {print}'
if systemctl is-active --quiet nginx; then
    echo "Nginx: ACTIVE"
else
    echo "Nginx: NOT ACTIVE"
fi
EOF

chmod +x health_check.sh
./health_check.sh
```
