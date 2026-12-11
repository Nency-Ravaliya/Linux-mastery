# Session 6 Preview — Scheduling and Advanced Text Processing

**Batch:** Scaler Working Professionals  
**Duration:** 2 hours  
**Prerequisites:** Completion of Session 5 (Text Processing Fundamentals — grep, sed, cut, awk)

---

## What You Will Learn

### Part 1 — Scheduling Tasks Automatically

**`cron` — Set a task on a schedule**
- What cron is and how the cron syntax works (5 fields: minute, hour, day, month, weekday)
- How to add, list, and remove cron jobs using `crontab`
- How to verify that a cron job ran
- Real-life example: "run a task every Monday at 9am, automatically"

**`at` — Run a task once at a specific time**
- How to schedule a one-time task with `at`
- How to view and cancel pending tasks with `atq` and `atrm`
- Difference between `cron` (repeating) and `at` (one-time)

---

### Part 2 — Advanced Text Processing

**`sort` — Sort lines in a file**
- Sort alphabetically, in reverse, by a specific column, and numerically
- Remove duplicate lines while sorting

**`uniq` — Remove and count duplicate lines**
- Why you must sort before using `uniq`
- Count how many times each line appears
- Show only lines that have duplicates, or only lines that appear once

**`wc` — Count lines, words, and characters**
- Count lines (`-l`), words (`-w`), and characters (`-c`) in any file
- Combine with grep to count matching lines

**`tr` — Transform characters**
- Convert text to uppercase or lowercase
- Delete specific characters
- Squeeze repeated characters (like extra spaces)

---

### Part 3 — Putting It All Together

- Chain `sort | uniq -c | sort -rn` to find the most frequent entries in a list
- Build multi-step pipelines combining all tools from both sessions

---

## Prerequisites

Before Session 6, you should be comfortable with:
- Basic Linux terminal commands (Session 1–3)
- Pipe operator `|` — sending output of one command into another
- `grep` — filtering lines by pattern (Session 5)
- `awk` and `cut` — extracting columns from files (Session 5)

---

## Practice Files Used in Session

You will create and use these three files during the session:

| File | Contents | Used for |
|:--|:--|:--|
| `employees.txt` | Name, department, salary | sort, uniq, wc, awk |
| `tasks.txt` | Task names with duplicates | sort, uniq |
| `message.txt` | Mixed case and spacing | tr |

---

## Key Tools Summary

| Tool | What it does in one line |
|:--|:--|
| `cron` | Runs a task automatically on a schedule (daily, weekly, etc.) |
| `at` | Runs a task once at a specific future time |
| `sort` | Sorts lines alphabetically or numerically |
| `uniq` | Removes or counts duplicate lines (after sorting) |
| `wc` | Counts lines, words, or characters in a file |
| `tr` | Converts or deletes individual characters |
