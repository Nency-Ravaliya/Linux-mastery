# Text Processing Fundamentals

Linux gives you five tools that together let you search, extract, edit, and calculate across any number of files — entirely from the terminal.

This session uses a single set of practice files throughout. All commands below run against those files so you can try every example yourself.

---

## Setup — Create the Practice Files

```bash
mkdir -p ~/investigation
cd ~/investigation
```

**financial.txt** — space-separated transaction records:

```bash
cat > financial.txt << 'EOF'
2024-03-01 Kovacs 15000 consulting
2024-03-15 Kovacs 8500 consulting
2024-04-01 Smith 3200 services
2024-04-10 Kovacs 22000 consulting
2024-04-20 Jones 5000 services
2024-05-01 Kovacs 9800 consulting
2024-05-15 Smith 4100 services
EOF
```

**financial.csv** — comma-separated version with headers:

```bash
cat > financial.csv << 'EOF'
date,source,account,amount,category
2024-03-01,Kovacs,ACC-001,15000,consulting
2024-03-15,Kovacs,ACC-001,8500,consulting
2024-04-01,Smith,ACC-002,3200,services
2024-04-10,Kovacs,ACC-001,22000,consulting
2024-04-20,Jones,ACC-003,5000,services
2024-05-01,Kovacs,ACC-001,9800,consulting
2024-05-15,Smith,ACC-002,4100,services
EOF
```

**memos.txt** — free-form text documents:

```bash
cat > memos.txt << 'EOF'
Meeting with Kovacs on March 1st regarding project scope.
Follow-up with Kovasc scheduled for next week. (note: typo in original)
Invoice from Kovacs cleared by accounts department.
Smith submitted quarterly report on April 1st.
Kovacs requested additional payment for phase 2.
Jones joined the project team in April.
Error in payment: amount field missing for Jones entry.
Error in routing: Kovacs payment sent to wrong account.
Phone: 9876543210 for Kovacs office contact.
Email: kovacs.consulting@mailbox.net for invoicing.
DRAFT VERSION - not for distribution
Real content of the final memo.
DRAFT FOOTER - remove before sending
EOF
```

---

## 1. `grep` — Search Files

`grep` searches through files and prints every line that matches a pattern.

**Basic syntax:**
```text
grep 'pattern' filename
```

---

### 1.1 Basic Flags

**Plain search — find lines containing a word:**

```bash
grep 'Kovacs' memos.txt
```

```text
Meeting with Kovacs on March 1st regarding project scope.
Invoice from Kovacs cleared by accounts department.
Kovacs requested additional payment for phase 2.
Error in routing: Kovacs payment sent to wrong account.
Phone: 9876543210 for Kovacs office contact.
```

---

**`-i` (case-insensitive) — ignore uppercase/lowercase differences:**

> `-i` treats `Kovacs`, `KOVACS`, and `kovacs` as the same word.

```bash
grep -i 'kovacs' memos.txt
```

```text
Meeting with Kovacs on March 1st regarding project scope.
Invoice from Kovacs cleared by accounts department.
Kovacs requested additional payment for phase 2.
Error in routing: Kovacs payment sent to wrong account.
Phone: 9876543210 for Kovacs office contact.
Email: kovacs.consulting@mailbox.net for invoicing.
```

> Without `-i`, the email line (which has lowercase `kovacs`) was missed. With `-i`, it is included.

---

**`-n` (line numbers) — show which line each match is on:**

> `-n` prints the line number before each matching line.

```bash
grep -n 'Error' memos.txt
```

```text
7:Error in payment: amount field missing for Jones entry.
8:Error in routing: Kovacs payment sent to wrong account.
```

---

**`-c` (count) — print the number of matching lines:**

> `-c` does not print the matching lines. It prints one number — how many lines matched.

```bash
grep -c 'Kovacs' memos.txt
```

```text
5
```

> `-c` counts **lines**, not occurrences. If one line contains "Kovacs" twice, it still counts as 1.

---

**`-v` (invert) — show lines that do NOT match:**

> `-v` flips the result. Every line that does NOT contain the pattern is printed.

```bash
grep -v 'Kovacs' memos.txt
```

```text
Follow-up with Kovasc scheduled for next week. (note: typo in original)
Smith submitted quarterly report on April 1st.
Jones joined the project team in April.
Error in payment: amount field missing for Jones entry.
Email: kovacs.consulting@mailbox.net for invoicing.
DRAFT VERSION - not for distribution
Real content of the final memo.
DRAFT FOOTER - remove before sending
```

---

### 1.2 Searching Multiple Files

**`-r` (recursive) — search all files in a folder:**

> `-r` opens every file in the folder (and sub-folders) and searches all of them. Each result is prefixed with the filename.

```bash
grep -r 'Kovacs' ~/investigation/
```

```text
/root/investigation/memos.txt:Meeting with Kovacs on March 1st regarding project scope.
/root/investigation/memos.txt:Invoice from Kovacs cleared by accounts department.
/root/investigation/memos.txt:Kovacs requested additional payment for phase 2.
/root/investigation/memos.txt:Error in routing: Kovacs payment sent to wrong account.
/root/investigation/memos.txt:Phone: 9876543210 for Kovacs office contact.
/root/investigation/financial.txt:2024-03-01 Kovacs 15000 consulting
/root/investigation/financial.txt:2024-03-15 Kovacs 8500 consulting
/root/investigation/financial.txt:2024-04-10 Kovacs 22000 consulting
/root/investigation/financial.txt:2024-05-01 Kovacs 9800 consulting
/root/investigation/financial.csv:2024-03-01,Kovacs,ACC-001,15000,consulting
/root/investigation/financial.csv:2024-03-15,Kovacs,ACC-001,8500,consulting
/root/investigation/financial.csv:2024-04-10,Kovacs,ACC-001,22000,consulting
/root/investigation/financial.csv:2024-05-01,Kovacs,ACC-001,9800,consulting
```

---

**`-rl` (recursive + filenames only) — list only which files matched:**

> `-l` combined with `-r` prints only the filenames, not the matching lines.

```bash
grep -rl 'Kovacs' ~/investigation/
```

```text
/root/investigation/memos.txt
/root/investigation/financial.txt
/root/investigation/financial.csv
```

---

**`--include` — limit recursive search to specific file types:**

> `--include='*.txt'` restricts `-r` to only files matching that pattern.

```bash
grep -r 'Kovacs' ~/investigation/ --include='*.txt'
```

```text
/root/investigation/memos.txt:Meeting with Kovacs on March 1st regarding project scope.
/root/investigation/memos.txt:Invoice from Kovacs cleared by accounts department.
...
/root/investigation/financial.txt:2024-03-01 Kovacs 15000 consulting
...
```

> The `.csv` file is skipped — only `.txt` files are searched.

---

### 1.3 Context Lines

**`-A n` — show n lines after each match:**

```bash
grep -A 2 'Error' memos.txt
```

```text
Error in payment: amount field missing for Jones entry.
Error in routing: Kovacs payment sent to wrong account.
Phone: 9876543210 for Kovacs office contact.
```

**`-B n` — show n lines before each match:**

```bash
grep -B 1 'Error' memos.txt
```

```text
Jones joined the project team in April.
Error in payment: amount field missing for Jones entry.
--
Error in payment: amount field missing for Jones entry.
Error in routing: Kovacs payment sent to wrong account.
```

> The `--` separator marks a gap between two separate matches.

**`-C n` — show n lines before AND after each match:**

```bash
grep -C 1 'Error' memos.txt
```

```text
Jones joined the project team in April.
Error in payment: amount field missing for Jones entry.
Error in routing: Kovacs payment sent to wrong account.
Phone: 9876543210 for Kovacs office contact.
```

---

### `grep` Quick Reference

| Flag | What it does |
|---|---|
| `-i` | Case-insensitive match |
| `-v` | Show lines that do NOT match |
| `-c` | Count matching lines |
| `-n` | Show line numbers |
| `-r` | Search all files in a folder recursively |
| `-l` | Show only filenames (use with `-r`) |
| `-A n` | Show n lines after each match |
| `-B n` | Show n lines before each match |
| `-C n` | Show n lines before and after each match |
| `-E` | Enable extended regex (`+`, `?`, `{n,m}`) |
| `-o` | Print only the matched portion of the line |

**Alternatives:**
- `fgrep 'Kovacs' file` — same as `grep -F`. Treats the pattern as plain text, not regex. Faster for exact text searches.
- `egrep 'pattern' file` — same as `grep -E`. Enables extended regex.

---

## 2. Regex — Describe a Pattern

`grep 'Kovacs'` finds an exact name. But what if you need to find any phone number in a file, or any email address? You cannot list every possibility.

Regex lets you describe the **shape** of what you are looking for instead of the exact value.

```text
Exact search  =  "Find the name Kovacs"
Regex         =  "Find any 10-digit number"
               =  "Find any email address"
```

---

### 2.1 Literal Characters — Exact Match

Normal letters match themselves exactly. No special meaning.

```bash
echo "Error in payment service" | grep "payment"
```

```text
Error in payment service
```

---

### 2.2 The Dot `.` — Any Single Character

`.` matches exactly one character — a letter, digit, space, or symbol. Any character at all.

> `-o` prints only the matched part, not the full line.

```bash
echo "cat bat mat rat hat" | grep -o "..t"
```

```text
cat
bat
mat
rat
hat
```

> `..t` = any character, any character, then the letter `t`.

---

### 2.3 Anchors — `^` and `$`

| Anchor | Meaning |
|---|---|
| `^` | Pattern must be at the START of the line |
| `$` | Pattern must be at the END of the line |

**`^Error` — lines where "Error" is at the start:**

```bash
grep "^Error" memos.txt
```

```text
Error in payment: amount field missing for Jones entry.
Error in routing: Kovacs payment sent to wrong account.
```

**`\.txt$` — lines ending with `.txt`:**

```bash
echo -e "report.txt\nreport.txt.backup" | grep "\.txt$"
```

```text
report.txt
```

> `\.` means a literal dot. Without the backslash, `.` would match any character.

---

### 2.4 Character Classes `[]` — Match One From a Set

`[abc]` means: match the letter `a`, or `b`, or `c` — exactly one of them.

```bash
echo "cat bat cot cut" | grep -o "c[aeiou]t"
```

```text
cat
cot
cut
```

**Negation `[^...]` — match anything NOT in the set:**

> When `^` is **inside** square brackets, it means NOT. Outside square brackets, `^` means start of line.

```bash
echo "log1.txt log2.txt logA.txt" | grep -o "log[^0-9].txt"
```

```text
logA.txt
```

**Ranges — shortcut for many characters:**

> `[0-9]` = any digit. `[a-z]` = any lowercase letter. `-E` enables extended regex so `+` works.

```bash
grep -oE "[0-9]+" financial.txt
```

```text
2024
03
01
15000
...
```

---

### 2.5 Quantifiers — How Many Times

| Quantifier | Meaning |
|---|---|
| `*` | Zero or more of the previous character |
| `+` | One or more (requires `-E`) |
| `{n,m}` | Between n and m times (requires `-E`) |

**`*` — zero or more:**

```bash
echo "color colour" | grep -o "colou*r"
```

```text
color
colour
```

> `u*` matches zero or more `u` characters. So it matches both spellings.

**`{n,m}` — exactly n to m times:**

```bash
echo "a aa aaa aaaa" | grep -oE "a{2,3}"
```

```text
aa
aaa
```

---

### 2.6 Practical Regex Patterns

**Find any phone number (exactly 10 digits):**

```bash
grep -oE "[0-9]{10}" memos.txt
```

```text
9876543210
```

**Find any email address:**

```bash
grep -oE "[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}" memos.txt
```

```text
kovacs.consulting@mailbox.net
```

Breaking down the email pattern:

| Part | Meaning |
|---|---|
| `[a-zA-Z0-9._%+-]+` | One or more valid characters before the `@` |
| `@` | The `@` symbol (literal) |
| `[a-zA-Z0-9.-]+` | The domain name |
| `\.` | A literal dot |
| `[a-zA-Z]{2,}` | The extension: `.net`, `.com`, `.in`, etc. |

---

## 3. `sed` — Find, Replace, and Edit

`sed` reads a file line by line, applies edits you specify, and prints the result. By default, the original file is **not changed** — `sed` only shows a preview unless you use `-i`.

**Basic syntax:**
```text
sed 's/find/replace/' filename
```

> `s` = substitute. The three `/` characters are dividers: command / what to find / what to replace with.

---

### 3.1 Substitution — Find and Replace

**Basic substitution (preview only — file is not saved):**

```bash
sed 's/Kovasc/Kovacs/' memos.txt
```

```text
Meeting with Kovacs on March 1st regarding project scope.
Follow-up with Kovacs scheduled for next week. (note: typo in original)
Invoice from Kovacs cleared by accounts department.
...
```

> Line 2 now shows "Kovacs" in the output — but the original file is still unchanged.

---

**Without `g` — only the first occurrence per line is replaced:**

```bash
echo "test test test" | sed 's/test/TEST/'
```

```text
TEST test test
```

---

**`g` (global) — replace ALL occurrences on each line:**

```bash
echo "test test test" | sed 's/test/TEST/g'
```

```text
TEST TEST TEST
```

---

**`gi` (global + case-insensitive):**

```bash
echo "Error ERROR error" | sed 's/error/FOUND/gi'
```

```text
FOUND FOUND FOUND
```

---

### 3.2 Deleting Lines

**`/word/d` — delete all lines containing a pattern:**

> `d` stands for delete.

```bash
sed '/DRAFT/d' memos.txt
```

```text
Meeting with Kovacs on March 1st regarding project scope.
Follow-up with Kovasc scheduled for next week. (note: typo in original)
Invoice from Kovacs cleared by accounts department.
Smith submitted quarterly report on April 1st.
Kovacs requested additional payment for phase 2.
Jones joined the project team in April.
Error in payment: amount field missing for Jones entry.
Error in routing: Kovacs payment sent to wrong account.
Phone: 9876543210 for Kovacs office contact.
Email: kovacs.consulting@mailbox.net for invoicing.
Real content of the final memo.
```

**Delete a specific line number:**

```bash
sed '1d' memos.txt
```

> Removes the first line. The rest of the file is unchanged.

**Delete a range of lines:**

```bash
sed '1,3d' memos.txt
```

> Removes lines 1 through 3.

---

### 3.3 Saving Changes to the File (`-i`)

By default, `sed` only displays the result. To write the changes back to the file, use `-i`.

> Always make a backup before using `-i` — there is no undo.

```bash
# Step 1: Back up the file
cp memos.txt memos_backup.txt

# Step 2: Fix the typo and save it
sed -i 's/Kovasc/Kovacs/' memos.txt
```

**Verify:**

```bash
grep 'Kovasc' memos.txt
```

```text
(no output — the typo is gone)
```

**Fix a typo across all `.txt` files at once:**

```bash
sed -i 's/Kovasc/Kovacs/g' ~/investigation/*.txt
```

---

### 3.4 Inserting and Appending Lines

**`1i\text` — insert a line BEFORE line 1:**

```bash
sed '1i\Published: 2024-06-01' memos.txt
```

```text
Published: 2024-06-01
Meeting with Kovacs on March 1st regarding project scope.
Follow-up with Kovacs scheduled for next week. (note: typo in original)
...
```

**`$a\text` — append a line AFTER the last line:**

> `$` in `sed` means the last line.

```bash
sed '$a\--- End of Document ---' memos.txt
```

```text
...
DRAFT FOOTER - remove before sending
--- End of Document ---
```

---

### `sed` Quick Reference

| Pattern | What it does |
|---|---|
| `s/old/new/` | Replace first match per line |
| `s/old/new/g` | Replace all matches on every line |
| `s/old/new/gi` | Case-insensitive, replace all |
| `/pattern/d` | Delete lines matching pattern |
| `Nd` | Delete line N |
| `N,Md` | Delete lines N through M |
| `Ni\text` | Insert text before line N |
| `$a\text` | Append text after last line |
| `-i` | Save changes to file (in-place) |

---

## 4. `cut` — Extract Specific Columns

`cut` slices out selected columns from each line of a file. It is fast and simple for structured files like CSV or TSV.

**Basic syntax:**
```text
cut -d 'delimiter' -f field_numbers filename
```

> `-d` → the character that separates columns  
> `-f` → which column numbers to extract

---

**Show the full CSV file:**

```bash
cat financial.csv
```

```text
date,source,account,amount,category
2024-03-01,Kovacs,ACC-001,15000,consulting
2024-03-15,Kovacs,ACC-001,8500,consulting
2024-04-01,Smith,ACC-002,3200,services
2024-04-10,Kovacs,ACC-001,22000,consulting
2024-04-20,Jones,ACC-003,5000,services
2024-05-01,Kovacs,ACC-001,9800,consulting
2024-05-15,Smith,ACC-002,4100,services
```

> Column 1 = date, Column 2 = source, Column 3 = account, Column 4 = amount, Column 5 = category.

---

### 4.1 Extract Specific Columns

**`-d ','` sets comma as delimiter, `-f 1,4` extracts columns 1 and 4:**

```bash
cut -d ',' -f 1,4 financial.csv
```

```text
date,amount
2024-03-01,15000
2024-03-15,8500
2024-04-01,3200
2024-04-10,22000
2024-04-20,5000
2024-05-01,9800
2024-05-15,4100
```

**`-f 2` — extract only one column:**

```bash
cut -d ',' -f 2 financial.csv
```

```text
source
Kovacs
Kovacs
Smith
Kovacs
Jones
Kovacs
Smith
```

**`-f 1-3` — extract a range of columns:**

```bash
cut -d ',' -f 1-3 financial.csv
```

```text
date,source,account
2024-03-01,Kovacs,ACC-001
2024-03-15,Kovacs,ACC-001
...
```

---

### 4.2 Combining `cut` and `sed` with a Pipe

The pipe `|` passes the output of one command as the input of the next.

```bash
cut -d ',' -f 1,4 financial.csv | sed 's/22000/CONFIDENTIAL/'
```

```text
date,amount
2024-03-01,15000
2024-03-15,8500
2024-04-01,3200
2024-04-10,CONFIDENTIAL
2024-04-20,5000
2024-05-01,9800
2024-05-15,4100
```

**Extract usernames from the system and add a prefix:**

```bash
cut -d ':' -f 1 /etc/passwd | sed 's/^/User: /' | head -n 5
```

```text
User: root
User: daemon
User: bin
User: sys
User: sync
```

---

### `cut` Quick Reference

| Flag | What it does |
|---|---|
| `-d 'X'` | Set the column separator character |
| `-f N` | Extract column N |
| `-f N,M` | Extract columns N and M |
| `-f N-M` | Extract columns N through M |
| `-c N-M` | Extract characters N through M (by position) |

**Alternative:** `awk -F ',' '{print $1, $4}' financial.csv` — `awk` extracts columns and can also filter and calculate.

---

## 5. `awk` — Process, Filter, and Calculate

`awk` reads a file and sees it as a table: each line is a row, and each word is a column. It can print columns, filter rows, and calculate totals — all in one command.

**How `awk` names columns:**

| Variable | Meaning |
|---|---|
| `$1`, `$2`, `$3`... | Column 1, 2, 3... |
| `$0` | The entire line |
| `$NF` | The last column (regardless of how many there are) |
| `NR` | The current line number |
| `NF` | The number of columns on the current line |

**Basic syntax:**
```text
awk 'pattern { action }' filename
```

> If you omit the pattern, the action runs on every line.

---

### 5.1 Printing Fields

**`{ print $2, $3 }` — print columns 2 and 3 from every line:**

```bash
awk '{ print $2, $3 }' financial.txt
```

```text
Kovacs 15000
Kovacs 8500
Smith 3200
Kovacs 22000
Jones 5000
Kovacs 9800
Smith 4100
```

**`$NF` — print the last column:**

```bash
awk '{ print $1, $NF }' financial.txt
```

```text
2024-03-01 consulting
2024-03-15 consulting
2024-04-01 services
...
```

---

### 5.2 Setting the Field Separator (`-F`)

By default, `awk` splits on whitespace. For comma-separated files, tell it to split on commas.

```bash
awk -F ',' '{ print $1, $4 }' financial.csv
```

```text
date amount
2024-03-01 15000
2024-03-15 8500
2024-04-01 3200
2024-04-10 22000
2024-04-20 5000
2024-05-01 9800
2024-05-15 4100
```

---

### 5.3 Pattern Matching — Filter Rows

**`$2 == "Kovacs"` — show only rows where column 2 equals "Kovacs":**

```bash
awk '$2 == "Kovacs" { print $0 }' financial.txt
```

```text
2024-03-01 Kovacs 15000 consulting
2024-03-15 Kovacs 8500 consulting
2024-04-10 Kovacs 22000 consulting
2024-05-01 Kovacs 9800 consulting
```

**`$3 > 10000` — show rows where the amount is over 10000:**

```bash
awk '$3 > 10000 { print $1, $2, $3 }' financial.txt
```

```text
2024-03-01 Kovacs 15000
2024-04-10 Kovacs 22000
```

**`/word/` — filter rows that contain a word:**

```bash
awk '/consulting/ { print $0 }' financial.txt
```

```text
2024-03-01 Kovacs 15000 consulting
2024-03-15 Kovacs 8500 consulting
2024-04-10 Kovacs 22000 consulting
2024-05-01 Kovacs 9800 consulting
```

---

### 5.4 Variables and Calculations

**`total += $3` — add up all values in a column:**

> `total += $3` adds column 3 to a running total on every line.  
> `END { ... }` runs once after the last line — this is where you print the result.

```bash
awk '$2 == "Kovacs" { total += $3 } END { print "Total paid to Kovacs:", total }' financial.txt
```

```text
Total paid to Kovacs: 55300
```

**`count++` — count how many rows matched:**

```bash
awk '{ count++ } END { print "Number of payments:", count }' financial.txt
```

```text
Number of payments: 7
```

**`NR > 1` — skip the header row of a CSV:**

```bash
awk -F ',' 'NR > 1 && $4 > 5000 { print $2, $4 }' financial.csv
```

```text
Kovacs 15000
Kovacs 8500
Kovacs 22000
Kovacs 9800
```

---

### `awk` Built-in Variables

| Variable | Meaning |
|---|---|
| `$0` | Entire current line |
| `$1`, `$2`... | Fields 1, 2... |
| `$NF` | Last field on the line |
| `NR` | Current line number |
| `NF` | Number of fields on this line |
| `FS` | Field separator (same as `-F`) |

**Alternatives:** `gawk` and `mawk` are both compatible with `awk`. On most Linux systems, `awk` is already `gawk`.

---

## 6. Complete Command Reference

| Command | What it does |
|---|---|
| `grep 'word' file` | Find lines containing the word |
| `grep -i 'word' file` | Case-insensitive match |
| `grep -n 'word' file` | Show line numbers |
| `grep -c 'word' file` | Count matching lines |
| `grep -v 'word' file` | Lines that do NOT match |
| `grep -r 'word' dir/` | Search all files in folder recursively |
| `grep -rl 'word' dir/` | Only show filenames (not matching lines) |
| `grep -A 2 'word' file` | Match + 2 lines after |
| `grep -B 1 'word' file` | 1 line before + match |
| `grep -C 1 'word' file` | 1 line before, match, 1 line after |
| `grep -oE '[0-9]{10}' file` | Print only the matched 10-digit number |
| `sed 's/old/new/' file` | Replace first match per line |
| `sed 's/old/new/g' file` | Replace all matches |
| `sed 's/old/new/gi' file` | Case-insensitive, replace all |
| `sed -i 's/old/new/g' file` | Save changes to file |
| `sed '/word/d' file` | Delete lines matching pattern |
| `sed '1d' file` | Delete line 1 |
| `sed '1,3d' file` | Delete lines 1 through 3 |
| `sed '1i\text' file` | Insert text before line 1 |
| `sed '$a\text' file` | Append text after last line |
| `cut -d',' -f 1,4 file` | Extract columns 1 and 4 (comma-separated) |
| `cut -d',' -f 1-3 file` | Extract columns 1 through 3 |
| `awk '{print $2}' file` | Print column 2 from each line |
| `awk -F',' '{print $2}' file` | Print column 2 from comma-separated file |
| `awk '$2=="Kovacs"{print}' file` | Filter rows where column 2 equals "Kovacs" |
| `awk '$3>10000{print}' file` | Filter rows where column 3 > 10000 |
| `awk '{total+=$3}END{print total}' file` | Sum all values in column 3 |
| `awk '{count++}END{print count}' file` | Count total number of rows |

---

## 7. Practice Exercises

Try these yourself. Don't just read them.

### Exercise 1: grep

```bash
# Find all lines containing "Error"
grep 'Error' memos.txt

# Count how many lines contain "Kovacs"
grep -c 'Kovacs' memos.txt

# Show line numbers for every "consulting" match
grep -n 'consulting' financial.txt

# Find lines that do NOT contain "consulting"
grep -v 'consulting' financial.txt

# Search both files at once
grep -r 'Smith' ~/investigation/
```

### Exercise 2: Regex

```bash
# Find the phone number in memos.txt
grep -oE '[0-9]{10}' memos.txt

# Find the email address
grep -oE '[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}' memos.txt

# Find lines starting with "2024-04"
grep '^2024-04' financial.txt

# Find lines that start with "Error"
grep '^Error' memos.txt
```

### Exercise 3: sed

```bash
# Preview: replace "consulting" with "CONSULTING" on every line
sed 's/consulting/CONSULTING/g' financial.txt

# Preview: delete all DRAFT lines
sed '/DRAFT/d' memos.txt

# Preview: add a header before line 1
sed '1i\=== Investigation Report ===' memos.txt

# Save: fix the typo (make a backup first!)
cp memos.txt memos_backup.txt
sed -i 's/Kovasc/Kovacs/' memos.txt
```

### Exercise 4: cut

```bash
# Extract only the source names from financial.csv
cut -d ',' -f 2 financial.csv

# Extract date and amount
cut -d ',' -f 1,4 financial.csv

# Extract first three columns
cut -d ',' -f 1-3 financial.csv

# Extract names, then remove the header word "source"
cut -d ',' -f 2 financial.csv | grep -v 'source'
```

### Exercise 5: awk

```bash
# Print name and amount from financial.txt
awk '{ print $2, $3 }' financial.txt

# Show only Smith's payments
awk '$2 == "Smith" { print $0 }' financial.txt

# Calculate total paid to Smith
awk '$2 == "Smith" { total += $3 } END { print "Smith total:", total }' financial.txt

# Show all payments over 5000 (CSV, skip header)
awk -F ',' 'NR > 1 && $4 > 5000 { print $2, $4 }' financial.csv
```

### Bonus Pipeline

```bash
# Extract Kovacs rows, get name and amount, sort by amount
grep 'Kovacs' financial.csv | cut -d ',' -f 2,4 | sort -t ',' -k 2 -n
```

---

## 8. Quick Knowledge Check

Try answering these without looking above.

1. Which flag makes `grep` case-insensitive?
2. What does `grep -v` do?
3. What does `grep -c` return?
4. What is the difference between `grep 'Error'` and `grep '^Error'`?
5. What does `^` mean inside square brackets like `[^0-9]`?
6. What does `.` mean in regex?
7. What does `{n,m}` mean in regex?
8. What does `sed 's/old/new/'` do by default (without `g`)?
9. What flag saves sed changes back to the original file?
10. Why should you always make a backup before using `sed -i`?
11. What does `-d` stand for in `cut`?
12. What does `-f 1-3` extract?
13. In `awk`, what is `$NF`?
14. What does `NR > 1` do when used as an `awk` pattern?
15. What is the difference between `{ }` and `END { }` in `awk`?
16. Which command can count rows? Which can sum a column?
17. What is the difference between `cut` and `awk` for column extraction?

### Answer Key

1. `-i`
2. Shows lines that do NOT match the pattern.
3. A single number — how many lines matched.
4. Without `^`: finds "Error" anywhere on the line. With `^Error`: only lines where "Error" is the very first word.
5. NOT — match any character that is not a digit.
6. Any single character (letter, digit, space, or symbol).
7. The previous character must appear between n and m times.
8. Only the first occurrence on each line is replaced.
9. `-i`
10. `sed -i` overwrites the file with no undo. A backup is the only recovery option if you make a mistake.
11. Delimiter — the character that separates columns.
12. Columns 1 through 3.
13. The last field on the current line, regardless of how many columns there are.
14. It skips the first line — useful for skipping CSV headers.
15. `{ }` runs for every line. `END { }` runs once after the last line is processed. Use `END` for totals and summaries.
16. `awk '{count++} END{print count}'` counts rows. `awk '{total+=$3} END{print total}'` sums column 3.
17. `cut` extracts fixed columns. `awk` can extract columns AND filter rows AND calculate — all in one command.

---

**A small reminder:**

The best way to remember these commands is to use them on real files.

Run the exercises, modify them, and try combining the tools. Each command becomes intuitive once you have typed it a few times yourself.

### Happy Learning!
