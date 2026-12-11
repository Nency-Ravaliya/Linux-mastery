# Session 6 — Scheduling and Advanced Text Processing

## Setup — Create the Practice Files

Run these once to create the files used in all examples below.

```bash
mkdir -p ~/teamwork
cd ~/teamwork
```

**employees.txt** (name, department, salary):

```bash
cat > employees.txt << 'EOF'
Alice Marketing 45000
Charlie Engineering 72000
Bob HR 38000
Diana Engineering 68000
Alice Marketing 45000
Eve Sales 52000
Bob HR 38000
Frank Engineering 85000
Grace Sales 52000
Hank HR 41000
EOF
```

**tasks.txt** (task list with duplicates):

```bash
cat > tasks.txt << 'EOF'
Complete report
Send email
Complete report
Attend meeting
Send email
Review document
Complete report
Attend meeting
Review document
Send email
EOF
```

**message.txt** (mixed case and spacing):

```bash
cat > message.txt << 'EOF'
hello world this is a test
PLEASE REPLY ASAP
the   quick   brown   fox
convert this line please
EOF
```

---

## 1. `cron` — Scheduled Recurring Tasks

`cron` runs a command automatically on a schedule you set. Once set, it runs forever without you doing anything — like a phone alarm.

### The 5-Field Syntax

```text
*  *  *  *  *   command
│  │  │  │  │
│  │  │  │  └── Day of week  (0–6, 0 = Sunday)
│  │  │  └───── Month        (1–12)
│  │  └──────── Day of month (1–31)
│  └──────────  Hour         (0–23)
└─────────────  Minute       (0–59)
```

A `*` means "every possible value" for that field.

**Common schedule patterns:**

| Expression | When it runs |
|:--|:--|
| `* * * * *` | Every minute |
| `0 * * * *` | Every hour (at :00) |
| `0 9 * * *` | Every day at 9:00 AM |
| `0 9 * * 1` | Every Monday at 9:00 AM |
| `0 0 1 * *` | Midnight on the 1st of every month |
| `*/15 * * * *` | Every 15 minutes |
| `30 18 * * 5` | Every Friday at 6:30 PM |

---

### `crontab -l` — List all cron jobs

`-l` lists every scheduled cron job in your crontab file.

```bash
crontab -l
```

**Output (if nothing scheduled):**
```
no crontab for root
```

---

### `crontab -e` — Add or edit a cron job

`-e` opens the crontab file in your default text editor. You type a new line, save, and exit. The job is now scheduled.

```bash
crontab -e
```

**Type this line in the editor, save and exit:**

```bash
* * * * * echo "cron ran at: $(date)" >> ~/teamwork/cron_log.txt
```

**Verify it was saved:**

```bash
crontab -l
```

**Output:**
```
* * * * * echo "cron ran at: $(date)" >> ~/teamwork/cron_log.txt
```

**Wait 2 minutes, then check the log:**

```bash
cat ~/teamwork/cron_log.txt
```

**Output:**
```
cron ran at: Thu Dec 11 21:16:01 UTC 2026
cron ran at: Thu Dec 11 21:17:01 UTC 2026
```

> The `>>` appends each new line to the file without deleting old lines.

---

### Verify cron ran — primary check

The simplest and most reliable check is reading the log file the cron job writes to:

```bash
cat ~/teamwork/cron_log.txt
```

**Output (after 2 minutes):**
```
cron ran at: Wed Jun 17 14:14:01 UTC 2026
cron ran at: Wed Jun 17 14:15:01 UTC 2026
```

If you see lines here, your cron job is working perfectly.

---

### Verify via system log — secondary check

On KillerCoda/Ubuntu, use `-a` flag or `journalctl`:

```bash
# Option 1 — add -a to handle binary syslog
grep -a CRON /var/log/syslog | tail -5

# Option 2 — journalctl (most reliable on modern Ubuntu)
journalctl -u cron | tail -5
```

**Output:**
```
Jun 17 14:14:01 vm2 CRON[1234]: (root) CMD (echo "cron ran at: $(date)" >> ~/teamwork/cron_log.txt)
Jun 17 14:15:01 vm2 CRON[1235]: (root) CMD (echo "cron ran at: $(date)" >> ~/teamwork/cron_log.txt)
```

> If you see `binary file matches` with plain `grep CRON`, that is normal on KillerCoda — use `grep -a CRON` or `journalctl -u cron` instead.

---

### `crontab -r` — Delete ALL cron jobs

> **Warning:** `-r` removes your entire crontab instantly, with no confirmation. All jobs are gone. Use `crontab -e` to remove one job at a time.

```bash
# Use with extreme caution — deletes everything
crontab -r
```

---

### cron Quick Reference

| Command | What it does |
|:--|:--|
| `crontab -l` | List all scheduled jobs |
| `crontab -e` | Add or remove jobs in the editor |
| `crontab -r` | Delete ALL jobs (no undo) |
| `grep CRON /var/log/syslog` | Confirm that cron jobs ran |
| `>> file` | Append output to a file (use in cron jobs for logs) |

---

## 2. `at` — One-Time Scheduled Task

`at` runs a command once at a time you specify. Unlike `cron`, it does not repeat.

### `at now + N minutes` — Schedule a task

```bash
at now + 2 minutes
```

**At the `at>` prompt, type your command. Press `Ctrl+D` to save:**

```bash
at> echo "One-time task ran" >> ~/teamwork/at_log.txt
at> 
```

**Output:**
```
job 1 at Thu Dec 11 21:47:00 2026
```

---

### `atq` — List pending at jobs

`atq` shows all jobs that are waiting to run — their job number, scheduled time, and owner.

```bash
atq
```

**Output:**
```
1       Thu Dec 11 21:47:00 2026 a root
```

---

### `atrm` — Cancel a pending at job

`atrm` followed by the job number cancels that job before it runs.

```bash
atrm 1
```

**Verify it is gone:**

```bash
atq
```

**Output:**
```
(empty — no jobs pending)
```

---

### `at` Quick Reference

| Command | What it does |
|:--|:--|
| `at now + 5 minutes` | Run once in 5 minutes |
| `at 9:00 AM` | Run once at 9:00 AM today |
| `at 9:00 AM tomorrow` | Run once at 9:00 AM tomorrow |
| `atq` | List all pending at jobs |
| `atrm [job_number]` | Cancel a pending at job |

> **cron vs at:** `cron` = repeating alarm. `at` = one-time reminder.

---

## 3. `sort` — Sort Lines

`sort` reads every line in a file and prints them in order. The original file is not changed.

### Default alphabetical sort

```bash
sort tasks.txt
```

**Output:**
```
Attend meeting
Attend meeting
Complete report
Complete report
Complete report
Review document
Review document
Send email
Send email
Send email
```

---

### `-r` — Reverse order (Z to A)

`-r` reverses the sort direction.

```bash
sort -r tasks.txt
```

**Output:**
```
Send email
Send email
Send email
Review document
Review document
Complete report
Complete report
Complete report
Attend meeting
Attend meeting
```

---

### `-n` — Numeric sort, `-k` — Sort by column

Without `-n`, numbers are sorted as text ("100" comes before "9"). Use `-n` to sort as actual numbers.  
`-k N` tells sort to sort by column N.

**Sort by salary (column 3), lowest first:**

```bash
sort -n -k 3 employees.txt
```

**Output:**
```
Bob HR 38000
Bob HR 38000
Hank HR 41000
Alice Marketing 45000
Alice Marketing 45000
Eve Sales 52000
Grace Sales 52000
Diana Engineering 68000
Charlie Engineering 72000
Frank Engineering 85000
```

**Sort by salary, highest first (`-r` reverses):**

```bash
sort -rn -k 3 employees.txt
```

**Output:**
```
Frank Engineering 85000
Charlie Engineering 72000
Diana Engineering 68000
Eve Sales 52000
Grace Sales 52000
Alice Marketing 45000
Alice Marketing 45000
Hank HR 41000
Bob HR 38000
Bob HR 38000
```

---

### `-u` — Sort and remove duplicate lines

`-u` keeps only one copy of any line that appears more than once.

```bash
sort -u employees.txt
```

**Output:**
```
Alice Marketing 45000
Bob HR 38000
Charlie Engineering 72000
Diana Engineering 68000
Eve Sales 52000
Frank Engineering 85000
Grace Sales 52000
Hank HR 41000
```

---

### `sort` Quick Reference

| Flag | What it does |
|:--|:--|
| `sort file` | Sort A to Z (alphabetical) |
| `sort -r file` | Sort Z to A (reverse) |
| `sort -n -k N file` | Sort by column N as a number |
| `sort -rn -k N file` | Sort by column N, largest first |
| `sort -u file` | Sort and remove duplicate lines |

---

## 4. `uniq` — Remove and Count Duplicates

`uniq` removes or counts consecutive duplicate lines.

> **Important:** `uniq` only removes lines that are **right next to each other**. Always `sort` first so duplicates are grouped together.

---

### `sort | uniq` — Remove all duplicates

```bash
sort tasks.txt | uniq
```

**Output:**
```
Attend meeting
Complete report
Review document
Send email
```

---

### `uniq -c` — Count how many times each line appears

`-c` adds a count number before each line.

```bash
sort tasks.txt | uniq -c
```

**Output:**
```
      2 Attend meeting
      3 Complete report
      2 Review document
      3 Send email
```

---

### `uniq -d` — Show only lines that appear more than once

`-d` shows only the lines that have duplicates.

```bash
sort tasks.txt | uniq -d
```

**Output:**
```
Attend meeting
Complete report
Review document
Send email
```

---

### `uniq -u` — Show only lines that appear exactly once

`-u` shows only lines that have no duplicates at all.

```bash
sort employees.txt | uniq -u
```

**Output:**
```
Charlie Engineering 72000
Diana Engineering 68000
Eve Sales 52000
Frank Engineering 85000
Grace Sales 52000
Hank HR 41000
```

> Alice and Bob each appeared twice — they are excluded. Only the employees who appear exactly once are shown.

---

### `uniq` Quick Reference

| Command | What it does |
|:--|:--|
| `sort file \| uniq` | Remove duplicate lines |
| `sort file \| uniq -c` | Count how many times each line appears |
| `sort file \| uniq -d` | Show only lines with duplicates |
| `sort file \| uniq -u` | Show only lines that appear exactly once |

---

## 5. `wc` — Count Lines, Words, and Characters

`wc` stands for "word count" and counts lines, words, and bytes in a file.

### `wc` with no flags — all three counts

```bash
wc employees.txt
```

**Output:**
```
 10  30 198 employees.txt
```

> Three numbers: **10 lines**, **30 words**, **198 bytes**. Left to right: lines, words, bytes.

---

### `wc -l` — Count lines only

```bash
wc -l employees.txt
```

**Output:**
```
10 employees.txt
```

---

### `wc -w` — Count words only

```bash
wc -w employees.txt
```

**Output:**
```
30 employees.txt
```

---

### `wc -c` — Count characters/bytes only

```bash
wc -c employees.txt
```

**Output:**
```
198 employees.txt
```

---

### Combine `wc` with `grep` — count matching lines

```bash
grep 'Engineering' employees.txt | wc -l
```

**Output:**
```
3
```

> 3 lines matched — 3 employees are in Engineering (including duplicates).

---

### `wc` Quick Reference

| Flag | What it does |
|:--|:--|
| `wc file` | Show lines, words, and bytes |
| `wc -l file` | Count lines only |
| `wc -w file` | Count words only |
| `wc -c file` | Count characters only |
| `grep 'x' file \| wc -l` | Count lines matching a pattern |

---

## 6. `tr` — Transform Characters

`tr` replaces or deletes individual characters. It reads from a pipe, not directly from a file.

**Basic syntax:** `echo "text" | tr 'from_chars' 'to_chars'`

---

### Convert lowercase to uppercase

`tr 'a-z' 'A-Z'` replaces every lowercase letter with its uppercase equivalent.

```bash
echo "hello world" | tr 'a-z' 'A-Z'
```

**Output:**
```
HELLO WORLD
```

---

### Convert uppercase to lowercase

```bash
echo "PLEASE REPLY ASAP" | tr 'A-Z' 'a-z'
```

**Output:**
```
please reply asap
```

---

### Convert a whole file

Use `cat` to send the file through the pipe:

```bash
cat message.txt | tr 'a-z' 'A-Z'
```

**Output:**
```
HELLO WORLD THIS IS A TEST
PLEASE REPLY ASAP
THE   QUICK   BROWN   FOX
CONVERT THIS LINE PLEASE
```

---

### `tr -d` — Delete specific characters

`-d` removes every occurrence of the specified character.

```bash
echo "hello world" | tr -d 'l'
```

**Output:**
```
heo word
```

**Delete all digits from a string:**

```bash
echo "Phone: 9876543210" | tr -d '0-9'
```

**Output:**
```
Phone: 
```

---

### `tr -s` — Squeeze repeated characters

`-s` collapses a sequence of the same character down to just one. Most useful for removing extra spaces.

```bash
echo "the   quick   brown   fox" | tr -s ' '
```

**Output:**
```
the quick brown fox
```

---

### `tr` Quick Reference

| Command | What it does |
|:--|:--|
| `echo "text" \| tr 'a-z' 'A-Z'` | Convert to uppercase |
| `echo "text" \| tr 'A-Z' 'a-z'` | Convert to lowercase |
| `echo "text" \| tr -d 'x'` | Delete the character x |
| `echo "text" \| tr -d '0-9'` | Delete all digits |
| `echo "text" \| tr -s ' '` | Squeeze multiple spaces into one |
| `cat file \| tr 'a-z' 'A-Z'` | Convert whole file to uppercase |

> **Note:** `tr` works on individual **characters**, not words. For replacing words use `sed`.

---

## 7. Pipelines — Combining All the Tools

Each tool does one job. The pipe `|` connects them so the output of one becomes the input of the next.

---

### Pipeline 1 — Find the most repeated task

```bash
sort tasks.txt | uniq -c | sort -rn
```

**Output:**
```
      3 Complete report
      3 Send email
      2 Attend meeting
      2 Review document
```

> `sort` groups identical lines → `uniq -c` counts each → `sort -rn` puts the highest count first.

---

### Pipeline 2 — Count employees per department

```bash
cut -d ' ' -f 2 employees.txt | sort | uniq -c | sort -rn
```

**Output:**
```
      3 Engineering
      3 HR
      2 Marketing
      2 Sales
```

---

### Pipeline 3 — List employees earning above 60000

```bash
awk '$3 > 60000 { print $1, $2, $3 }' employees.txt | sort -u
```

**Output:**
```
Charlie Engineering 72000
Diana Engineering 68000
Frank Engineering 85000
```

---

### Pipeline 4 — Convert a whole file to uppercase and count the words

```bash
cat message.txt | tr 'a-z' 'A-Z' | wc -w
```

**Output:**
```
18
```

---

### Pipeline 5 — Top 3 most repeated tasks

```bash
sort tasks.txt | uniq -c | sort -rn | head -3
```

**Output:**
```
      3 Complete report
      3 Send email
      2 Attend meeting
```

---

## 8. Practice Exercises

### Exercise 1 — cron

1. Add a cron job that writes the current date to `~/log.txt` every minute
2. Wait 2 minutes, then verify it ran: `cat ~/log.txt`
3. Remove the cron job using `crontab -e`

### Exercise 2 — sort

1. Sort `tasks.txt` alphabetically
2. Sort `employees.txt` by salary, lowest first
3. Sort `employees.txt` by salary, highest first
4. Sort `employees.txt` alphabetically, removing duplicates

### Exercise 3 — uniq

```bash
cat > attendance.txt << 'EOF'
Alice
Bob
Alice
Charlie
Bob
Diana
Alice
Bob
Charlie
Alice
EOF
```

1. How many times does each name appear? → `sort attendance.txt | uniq -c`
2. Which names appear more than once? → `sort attendance.txt | uniq -d`
3. Which names appear exactly once? → `sort attendance.txt | uniq -u`

### Exercise 4 — wc

1. Count lines in `employees.txt`
2. Count words in `message.txt`
3. Count how many employees are in the HR department

### Exercise 5 — tr

1. Convert "good morning" to uppercase
2. Remove all spaces from "hello world"
3. Fix extra spaces: `echo "the   quick   brown   fox" | tr -s ' '`

### Bonus Pipeline — Who are the top 3 most frequent attendees?

```bash
sort attendance.txt | uniq -c | sort -rn | head -3
```

**Expected output:**
```
      4 Alice
      3 Bob
      2 Charlie
```

---

## 9. Knowledge Check

**Q1.** What does `crontab -l` do?  
→ Lists all your currently scheduled cron jobs.

**Q2.** What is the cron expression for every day at 7:30 AM?  
→ `30 7 * * *`

**Q3.** What is the difference between `cron` and `at`?  
→ `cron` repeats on a schedule. `at` runs exactly once at a specified time.

**Q4.** What does `atq` do?  
→ Lists all pending at jobs waiting to run.

**Q5.** Why do you need to `sort` before `uniq`?  
→ `uniq` only removes consecutive (side-by-side) duplicates. Sorting ensures all identical lines are grouped together first.

**Q6.** What does `sort -rn -k 3 employees.txt` do?  
→ Sorts by column 3 (salary) as a number, with the highest value first.

**Q7.** What does `sort tasks.txt | uniq -c | sort -rn` show?  
→ Each unique line with a count of how many times it appears, sorted by count (highest first).

**Q8.** What is the difference between `wc -l` and `wc -w`?  
→ `-l` counts lines. `-w` counts words.

**Q9.** What does `tr -s ' '` do?  
→ Collapses multiple consecutive spaces into a single space.

**Q10.** What is the difference between `tr -d ' '` and `tr -s ' '`?  
→ `-d ' '` removes ALL spaces. `-s ' '` keeps one space and removes the extras.

---

## 10. All Commands — Full Reference

| Command | What it does |
|:--|:--|
| `crontab -l` | List all scheduled cron jobs |
| `crontab -e` | Add or edit cron jobs |
| `crontab -r` | Delete ALL cron jobs (use with caution) |
| `grep CRON /var/log/syslog` | Check if cron jobs ran |
| `at now + N minutes` | Run a task once in N minutes |
| `atq` | List pending at jobs |
| `atrm [job#]` | Cancel an at job |
| `sort file` | Sort lines A to Z |
| `sort -r file` | Sort Z to A |
| `sort -n -k N file` | Sort by column N as a number |
| `sort -rn -k N file` | Sort by column N, largest first |
| `sort -u file` | Sort and remove duplicate lines |
| `sort file \| uniq` | Remove duplicates (sort first!) |
| `sort file \| uniq -c` | Count how many times each line appears |
| `sort file \| uniq -d` | Show only lines with duplicates |
| `sort file \| uniq -u` | Show only lines that appear exactly once |
| `wc file` | Show line, word, and byte count |
| `wc -l file` | Count lines only |
| `wc -w file` | Count words only |
| `wc -c file` | Count characters only |
| `grep 'x' file \| wc -l` | Count lines matching a pattern |
| `echo "text" \| tr 'a-z' 'A-Z'` | Convert to uppercase |
| `echo "text" \| tr 'A-Z' 'a-z'` | Convert to lowercase |
| `echo "text" \| tr -d 'x'` | Delete character x |
| `echo "text" \| tr -s ' '` | Squeeze repeated spaces into one |
| `sort file \| uniq -c \| sort -rn` | Count + rank by frequency |
