# Module 1 | Day 6: Linux Text Processing Lab (`grep`, `sed`, `awk`)

**Slide Deck:** [Module1_Days1_3_6_Consolidated_Master.pdf](./slides/Module1_Days1_3_6_Consolidated_Master.pdf)  
**Golden Rule:** `grep` finds lines • `sed` changes text • `awk` extracts columns & calculates.

---

## Step 0: Create Practice Data Files (Run in Ubuntu Terminal)

```bash
mkdir -p ~/text_lab && cd ~/text_lab

cat << 'EOF' > sales.txt
Item Price Status
Apple 50 Paid
Banana 20 Pending
Mango 100 Paid
Orange 40 Cancelled
Grapes 80 Pending
apple 55 Paid
EOF

cat << 'EOF' > app.conf
# EdgeX Application Configuration
app_name=EdgeX_Portal
environment=staging
db_host=10.0.1.15
db_port=5432
debug_mode=true
# Legacy backup setting
backup_env=staging
EOF

cat << 'EOF' > server.log
2026-12-09 10:01:12 INFO 192.168.1.10 User login success
2026-12-09 10:02:45 ERROR 10.0.0.55 Database connection failed
2026-12-09 10:03:10 WARN 192.168.1.12 Disk usage at 85%
2026-12-09 10:05:01 ERROR 45.33.22.11 Failed password for root
2026-12-09 10:06:30 INFO 192.168.1.10 File uploaded
2026-12-09 10:08:19 ERROR 45.33.22.11 Failed password for admin
EOF
```

---

## Part 1: 10 Progressive `grep` Examples (Finding & Filtering)

| Level | Goal | Linux Command | What It Does |
| :--- | :--- | :--- | :--- |
| **Beginner** | 1. Find exact word | `grep "Pending" sales.txt` | Prints rows containing `Pending`. |
| **Beginner** | 2. Ignore case (`-i`) | `grep -i "apple" sales.txt` | Matches both `Apple` and `apple`. |
| **Beginner** | 3. Line numbers (`-n`) | `grep -n "ERROR" server.log` | Shows line numbers (`2:`, `4:`, `6:`). |
| **Beginner** | 4. Count matches (`-c`) | `grep -c "ERROR" server.log` | Outputs total match count (`3`). |
| **Middle** | 5. Hide comments (`-v`) | `grep -v "^#" app.conf` | Inverts match; hides `#` comment lines. |
| **Middle** | 6. Start of line (`^`) | `grep "^db_" app.conf` | Finds lines beginning with `db_`. |
| **Middle** | 7. End of line (`$`) | `grep "staging$" app.conf` | Finds lines ending with `staging`. |
| **Middle** | 8. Multiple words (`-E`) | `grep -E "ERROR\|WARN" server.log` | Matches either `ERROR` or `WARN`. |
| **Advanced** | 9. Context lines (`-B`/`-A`) | `grep -B 1 -A 1 "Database" server.log` | Shows 1 line Before & 1 After match. |
| **Advanced** | 10. Recursive search (`-rn`) | `grep -rn "staging" ~/text_lab/` | Searches all files in folder with line #. |

---

## Part 2: 10 Progressive `sed` Examples (Editing & Transforming)

| Level | Goal | Linux Command | What It Does |
| :--- | :--- | :--- | :--- |
| **Beginner** | 1. Preview replace | `sed 's/Pending/Paid/' sales.txt` | Previews swap on screen (safe mode). |
| **Beginner** | 2. Global replace (`g`) | `sed 's/staging/production/g' app.conf` | Replaces all matches on every line. |
| **Beginner** | 3. Save to file (`-i`) | `sed -i 's/Cancelled/Refunded/g' sales.txt` | Modifies the file permanently (`-i`). |
| **Beginner** | 4. Edit + Backup (`-i.bak`) | `sed -i.bak 's/5432/5433/' app.conf` | Creates `app.conf.bak` before editing. |
| **Middle** | 5. Delete rows (`d`) | `sed '/Cancelled/d' sales.txt` | Deletes lines containing `Cancelled`. |
| **Middle** | 6. Strip comments/blanks | `sed -e '/^#/d' -e '/^$/d' app.conf` | Removes `#` comments and empty lines. |
| **Middle** | 7. Print line range (`-n`) | `sed -n '2,4p' server.log` | Prints only lines 2 through 4. |
| **Middle** | 8. Edit specific line # | `sed '3s/staging/prod/' app.conf` | Replaces `staging` ONLY on line 3. |
| **Advanced** | 9. Add prefix (`^`) | `sed 's/^/[PROD] /' app.conf` | Adds `[PROD]` to start of every line. |
| **Advanced** | 10. Mask IPs (`-E`) | `sed -E 's/[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+/[REDACTED]/g' server.log` | Redacts IPv4 addresses for security. |

---

## Part 3: 10 Progressive `awk` Examples (Columns, Math & Reports)

| Level | Goal | Linux Command | What It Does |
| :--- | :--- | :--- | :--- |
| **Beginner** | 1. Pick columns | `awk '{print $1, $2}' sales.txt` | Prints Column 1 (`Item`) & Col 2 (`Price`). |
| **Beginner** | 2. Add custom labels | `awk '{print $1 " costs Rs." $2}' sales.txt` | Formats output into readable text. |
| **Beginner** | 3. Last column (`$NF`) | `awk '{print $1, $NF}' sales.txt` | `$NF` always selects the final column. |
| **Beginner** | 4. Row numbers (`NR`) | `awk '{print NR, $1, $3}' sales.txt` | Adds row numbers automatically. |
| **Middle** | 5. Filter by text | `awk '$3 == "Pending" {print $1, $2}' sales.txt` | Prints Item & Price if Status is `Pending`. |
| **Middle** | 6. Filter by number | `awk 'NR>1 && $2 >= 50 {print $1, $2}' sales.txt` | Skips header; shows items `>= 50`. |
| **Middle** | 7. Custom delimiter (`-F`) | `awk -F'=' '/^[^#]/ {print $1, "->", $2}' app.conf` | Splits `key=value` pairs using `=`. |
| **Middle** | 8. Calculate sum (`END`) | `awk 'NR>1 {sum+=$2} END {print "Total:", sum}' sales.txt` | Sums Price column (`Total: 345`). |
| **Advanced** | 9. Filter + Extract log | `awk '$3=="ERROR" {print $2, $4}' server.log` | Prints Time & IP for `ERROR` rows only. |
| **Advanced** | 10. Count per IP | `awk '/Failed password/ {c[$4]++} END {for(i in c) print i, c[i]}' server.log` | Counts failed logins per attacker IP. |

---

## Part 4: Capstone Pipeline Challenge

Chain `grep`, `awk`, and `sed` together to extract unique attacker IPs and format them for blocking:

```bash
grep "Failed password" server.log | awk '{print $4}' | sort -u | sed 's/^/BLOCK_IP: /'
```
