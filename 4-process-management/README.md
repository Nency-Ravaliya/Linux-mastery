# Process & Service Management

By the end of this session you will be able to:

- ✅ Explain the difference between a **program** and a **process** (`PID`, `PPID`, `UID`)
- ✅ Inspect running processes and process trees (`ps aux`, `ps -u $USER`, `pgrep`, `ps auxf`)
- ✅ Understand process states (`R`, `S`, `D`, `T`, `Z`), including **Orphan** and **Zombie** processes
- ✅ Monitor live CPU, memory, and disk usage (`top`, `htop`, `free -h`, `df -h`, `du -sh`)
- ✅ Stop misbehaving processes safely using signals (`kill`, `kill -9`, `pkill`)
- ✅ Manage foreground and background jobs (`&`, `jobs`, `fg`, `bg`, `Ctrl+Z`, `nohup`)
- ✅ Control process CPU priority with `nice` and `renice`
- ✅ Manage 24/7 background services and read logs (`systemctl`, `systemd`, `journalctl`)
- ✅ Shut down or reboot a Linux server safely (`shutdown`, `reboot`, `poweroff`)

> **Practice environment note:** Almost every command in these notes works in any Linux terminal (including online terminals and Docker containers). Commands using `systemctl` and `journalctl` require a full Linux VM or server running `systemd` as PID 1.

---

## The Airport Analogy

Think of a Linux server as **St. Penguin's International Airport**. This mental picture helps explain everything in this session:

```text
Linux server         =   St. Penguin's International Airport
Linux kernel         =   Air Traffic Control (ATC) tower
running program      =   a flight in action
PID                  =   unique flight number
Parent Process       =   the dispatcher who launched the flight
UID                  =   which airline (user) owns the flight
Background service   =   24/7 airport systems (runway lights, baggage, display boards)
Shutdown / Reboot    =   closing the airport safely for overnight maintenance
```

## What We Are Building

Throughout this session we will use harmless `sleep` commands as practice processes ("test flights") and create a small practice folder:

```bash
mkdir -p class4_practice
cd class4_practice
```

> **What is `sleep`?** `sleep` is a simple built-in Linux timer program — it sits quietly for the number of seconds you give it (for example, `sleep 30` waits 30 seconds) and then exits. It does **not** put your computer to sleep! Every time you run `sleep 500 &`, Linux creates a real **process** with its own PID so you can safely practise monitoring, pausing, changing priority, and stopping it.

---

## 1. Process Basics

Before you can monitor or control what is running on a Linux machine, you need to understand what a process is and how Linux identifies it.

---

### 1.1 Program vs Process — What Is the Difference?

- A **Program** is a **recipe** sitting in a cookbook on your shelf (a file stored on your hard drive, doing nothing).
- A **Process** is **cooking that recipe** in the kitchen right now (it is active, using CPU, memory, and your attention).

You can have **one recipe** (program) and **three chefs** cooking it at the same time — that is **three separate processes** of the same program.

| Term | Airport Analogy | Real-Life Example |
|:--|:--|:--|
| **Program** | Aircraft parked in the hangar (file on disk) | `/usr/bin/python3` or Chrome app icon |
| **Process** | A live flight in the air with a flight number | Running `python3 app.py` right now |

---

### 1.2 Process Identity — `PID`, `PPID`, and `UID`

Whenever you run a command, Linux assigns it a tracking card with three key IDs:

| Attribute | Meaning | Airport Analogy |
|:--|:--|:--|
| **PID** (Process ID) | Unique number assigned to this running process | Flight number (e.g., Flight `1042`) |
| **PPID** (Parent Process ID) | The PID of the process that started it | The dispatcher who launched the flight |
| **UID** (User ID) | Which user account owns this process | Which airline owns the flight |

Check the IDs of your current terminal shell:

```bash
echo "My PID is: $$"
echo "My Parent PID is: $PPID"
```

**What each part means:**
- `echo` — prints text on your screen.
- `$$` — a built-in shortcut meaning **"the PID of my current terminal shell (`bash`)"**.
- `$PPID` — a built-in variable meaning **"the PID of the parent process that started my shell"**.

**Example output:**
```text
My PID is: 1042
My Parent PID is: 512
```

> Your numbers will be different — Linux assigns PIDs dynamically every time a process starts.

---

### 1.3 Viewing Running Processes — `ps` & `pgrep`

`ps` stands for **Process Status**. It takes a **snapshot photo** of all flights currently on the radar.

#### See Every Process on the Machine (`ps aux`)

```bash
ps aux
```

**What each letter in `aux` means:**

| Part | Meaning | Plain-English Explanation |
|:--|:--|:--|
| `ps` | Process Status | Take a snapshot of running processes |
| `a` | **All** users | Show processes started by *everyone*, not just you |
| `u` | **User**-oriented format | Display extra friendly columns like `USER`, `%CPU`, and `%MEM` |
| `x` | Include background tasks | Also show 24/7 background processes with no terminal window attached |

*(Note: `ps aux` uses a classic style that doesn't need a `-` dash before `aux`.)*

**Example output:**
```text
USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root         1  0.0  0.1 168940 11240 ?        Ss   09:00   0:02 /sbin/init
root       512  0.0  0.2  15420  8960 ?        Ss   09:00   0:00 /usr/sbin/sshd
student   1042  0.0  0.1  10240  5120 pts/0    Ss   21:00   0:00 bash
student   1089  0.0  0.0   9860  3240 pts/0    R+   21:02   0:00 ps aux
```

**What each column means:**

| Column | Meaning | Example From Above |
|:--|:--|:--|
| `USER` | Which user account owns the process | `student` owns `bash`; `root` owns `/sbin/init` |
| `PID` | Unique Process ID (flight number) | `1042` |
| `%CPU` | Percentage of CPU used right now | `0.0` (idle, waiting for you to type) |
| `%MEM` | Percentage of RAM used right now | `0.1` (tiny amount) |
| `VSZ` / `RSS` | Virtual memory / actual physical RAM used (in KB) | `5120` (~5 MB of real RAM) |
| `TTY` | Terminal attached (`pts/0` = terminal window; `?` = background service) | `pts/0` |
| `STAT` | Current state (`S` = Sleeping, `R` = Running, `s` = session leader, `+` = foreground) | `ps aux` is `R+` because it was running when captured |
| `START` / `TIME` | When it started / total CPU time used | Started at `21:00` |
| `COMMAND` | The exact command running | `bash` |

---

#### See Only Your Own Processes (`ps -u $USER`)

```bash
ps -u $USER
```

- `-u` filters by **User** (only shows processes belonging to one user).
- `$USER` automatically fills in your logged-in username.

**Example output:**
```text
    PID TTY          TIME CMD
   1042 pts/0    00:00:00 bash
   1095 pts/0    00:00:00 ps
```

---

#### Find a Process ID by Name (`pgrep`)

```bash
pgrep bash
```

**Example output:**
```text
1042
```

`pgrep` (**Process Grep**) searches running processes by name and prints **only** their PID numbers.

**Exercise:**
```bash
echo "Shell PID: $$ | Parent PID: $PPID"
ps -u $USER
pgrep bash
```
Check whether the number printed by `pgrep bash` matches `$$`.

---

### 1.4 Process States

Every process is always in one of these states:

| State | Code | Simple Meaning | Airport Equivalent |
|:--|:--:|:--|:--|
| **Running** | `R` | CPU is actively executing it right now | Actively on the runway |
| **Ready / Runnable** | `R` | Loaded in memory, waiting its turn for the CPU | Lined up on the taxiway waiting for takeoff |
| **Sleeping (Interruptible)** | `S` | Waiting for an event (like a keypress or network reply); uses 0% CPU | Circling in the air, waiting for clearance |
| **Sleeping (Uninterruptible)** | `D` | Waiting on hardware (e.g., disk write); cannot be interrupted | On final approach, committed to landing |
| **Stopped** | `T` | Paused manually (e.g., you pressed `Ctrl + Z`) | Holding position on the tarmac until resumed |
| **Zombie** | `Z` | Finished running, but its parent hasn't read its exit report yet | Flight landed, dispatcher hasn't signed the logbook |

> **Key takeaway:** When a process is in **Sleep (`S`)**, it is **not frozen or broken** — it is just politely waiting (for example, waiting for your next command) without wasting CPU power.

---

### 1.5 Process Lifecycle & State Transitions

Processes move between states as they work:

```text
                       Event occurs / Signal received
                   ┌───────────────────────────────────┐
                   ▼                                   │
  ┌─────────────────────────┐             ┌────────────┴────────────┐
  │   READY (R) / RUNNABLE  │             │  INTERRUPTIBLE SLEEP    │
  │  (Waiting for CPU turn) │             │          (S)            │
  └───────────┬─────────────┘             └────────────▲────────────┘
              │ Scheduled                              │ Waits for I/O
              ▼                                        │ or signal
  ┌─────────────────────────┐  Time slice expires      │
  │       RUNNING (R)       │──────────────────────────┘
  │  (CPU executing it now) │
  └───────┬─────────┬───────┘
          │         │  Receives SIGSTOP / Ctrl+Z
          │         └───────────────────────────► ┌─────────────────┐
          │                                       │   STOPPED (T)   │
          │         ◄───────────────────────────  │    (Paused)     │
          │            Receives SIGCONT           └─────────────────┘
          │ Process finishes (exit)
          ▼
  ┌─────────────────────────┐  Parent calls wait()  ┌───────────────┐
  │   ZOMBIE (Z) <defunct>  │──────────────────────►│    REAPED     │
  │ (Dead, logbook unsigned)│                       │   (Removed)   │
  └─────────────────────────┘                       └───────────────┘
```

---

### 1.6 Parent, Child, Orphan, and Zombie Processes

1. **Parent & Child:** When your terminal (`bash`) runs a command, `bash` is the **Parent** and the new command is the **Child**.
2. **Init Process (`systemd` / PID 1):** Every process has a parent — trace the family tree to the top and you reach **PID 1** (`systemd`), the first process started when Linux boots (the Airport Director).
3. **Orphan Process:** If the parent exits or crashes while the child is still running, the child becomes an **Orphan**. Linux immediately assigns **PID 1 (`systemd`)** to adopt it.
4. **Zombie Process (`<defunct>`):** If a child finishes, its parent must read its exit status (`wait()`). Until the parent does, the child sits as a **Zombie (`Z`)** in the process table (using almost zero memory/CPU) until it is reaped.

**See the parent-child tree with `ps auxf`:**

```bash
bash -c 'echo "Child PID: $$; Parent PID: $PPID"; sleep 30' &
ps auxf | grep sleep
```

**What each part means:**
- `bash -c '...'` — starts a new child `bash` process and runs the commands inside quotes.
- `;` — runs `echo` first, then `sleep 30`.
- `&` — runs it in the background so your prompt returns immediately.
- `ps auxf` — same as `ps aux`, plus **`f` = forest**, which draws a visual tree (`\_`) showing parents and children.

**Example output:**
```text
[1] 1120
Child PID: 1120; Parent PID: 1042
```
And from `ps auxf | grep sleep`:
```text
student   1120  0.0  0.0  10240  3100 pts/0    S    21:05   0:00 bash -c echo "Child PID: $$; Parent PID: $PPID"; sleep 30
student   1121  0.0  0.0   8420  1900 pts/0    S    21:05   0:00  \_ sleep 30
```

Look at `\_ sleep 30` (`1121`) — the indented branch shows `sleep 30` is a child of `bash` (`1120`), and both are in state **`S`** (sleeping peacefully).

---

### 1.7 Linux vs Windows: Process Model

| Aspect | Linux | Windows |
|:--|:--|:--|
| **Process creation** | `fork()` then `exec()` — child inherits from parent | `CreateProcess()` — new process built from scratch |
| **Viewing processes** | `ps`, `pgrep`, `top`, `htop` | Task Manager, `tasklist` |
| **Process hierarchy** | Strict family tree rooted at **PID 1** | Looser hierarchy, no single strict root |
| **Zombie handling** | Parent must call `wait()` to clean up | Windows handles cleanup automatically |
| **First / Init process** | `systemd` (PID 1) | `System` process |

---

## 2. Monitoring Processes, Memory & Disk

### 2.1 Live Process Monitoring — `ps` vs `top` vs `htop`

- `ps` is a **photograph** of the radar at one instant.
- `top` and `htop` are the **live radar screen**, refreshing continuously every few seconds so you can see who is using CPU or memory right now.

| Tool | What It Is | Best For |
|:--|:--|:--|
| `ps aux` | Static snapshot (text list) | Quick checks, scripting, searching with `grep` |
| `top` | Built-in live monitor (pre-installed everywhere) | Checking live CPU/RAM on any Linux server |
| `htop` | Upgraded live monitor with colors, bars & mouse support | Interactive troubleshooting (easier to read) |

#### Launch `top`

```bash
top
```

**Example output (updates live every ~3 seconds):**
```text
top - 21:12:04 up 2 days,  4:15,  1 user,  load average: 0.12, 0.08, 0.05
Tasks: 112 total,   1 running, 111 sleeping,   0 stopped,   0 zombie
%Cpu(s):  1.2 us,  0.5 sy,  0.0 ni, 98.3 id,  0.0 wa,  0.0 hi,  0.0 si
MiB Mem :   7884.0 total,   3276.8 free,   2150.4 used,   2456.8 buff/cache
MiB Swap:   2048.0 total,   2048.0 free,      0.0 used.   5222.4 avail Mem

    PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
   2427 www-data  20   0   54120   8420   6100 S   1.3   0.1   0:04.22 nginx
   1042 student   20   0   10240   5120   3400 S   0.0   0.1   0:00.15 bash
```

- **Tasks line:** Out of 112 total processes, 1 is running, 111 are sleeping, 0 are stopped, 0 are zombies.
- **`%Cpu(s)` line:** `98.3 id` means **98.3% idle** (`us` = user programs, `sy` = system/kernel).

**Keyboard shortcuts while `top` is running (no Enter needed):**

| Key | Action |
|:--|:--|
| `P` | Sort by **CPU** usage (find CPU hogs) |
| `M` | Sort by **Memory** usage (find RAM hogs) |
| `1` | Show individual CPU cores |
| `k` | **Kill** a process (prompts for PID) |
| `r` | **Renice** (change priority of) a process |
| `q` | **Quit** `top` and return to your terminal |

#### Install and Run `htop` (Optional)

```bash
sudo apt install htop -y
htop
```

(`-y` automatically answers Yes to install prompts. Press `q` or `F10` to quit `htop`.)

**Linux vs Windows: Monitoring**

| Task | Linux | Windows |
|:--|:--|:--|
| Live process monitor | `top`, `htop` | Task Manager |
| Memory usage | `free -h` | Task Manager → Performance tab |
| Disk I/O stats | `iostat` | Resource Monitor |
| Network stats | `ss`, `netstat` | `netstat`, Resource Monitor |

---

### 2.2 Memory Monitoring — `free -h`

**The Kitchen Analogy (RAM vs Disk):**
- **Disk (SSD/HDD)** is your **refrigerator & pantry** — stores data permanently, even when power is off.
- **Memory (RAM)** is your **kitchen countertop** — fast workspace where programs actively run.

```bash
free -h
```

(`-h` = **human-readable**: shows `G` and `M` instead of raw bytes.)

**Example output:**
```text
               total        used        free      shared  buff/cache   available
Mem:           7.7G        2.1G        3.2G        210M        2.4G        5.1G
Swap:          2.0G          0B        2.0G
```

**What each column means:**

| Column | Meaning | In This Example |
|:--|:--|:--|
| `total` | Total physical RAM installed | `7.7G` |
| `used` | RAM actively used by running programs | `2.1G` |
| `free` | Completely untouched, empty RAM | `3.2G` |
| `shared` | Memory shared between processes | `210M` |
| `buff/cache` | **Speed boost cache:** spare RAM Linux borrows for recently used files — handed back *instantly* when apps need RAM | `2.4G` |
| `available` | **The real number to watch!** RAM truly ready for new apps (`free` + reclaimable `buff/cache`) | **`5.1G` safely available** |
| `Swap` | Overflow space on the slow disk used when RAM is full | `0B` used (healthy!) |

> **Golden Rule:** Ignore `free` — watch **`available`**. If `available` is near zero **and** `Swap used` is climbing, your server is under real memory pressure.

---

### 2.3 Disk Usage Monitoring — `df` & `du`

**The Warehouse Analogy:**
- `df` (**disk free**) tells you **how much empty space is left in the whole warehouse**.
- `du` (**disk usage**) tells you **how heavy each box (folder) is**, so you can find what is taking up space.

#### Check Free Space Across Drives (`df -h`)

```bash
df -h
```

**Example output:**
```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda1        50G   14G   34G  30% /
tmpfs           3.9G     0  3.9G   0% /dev/shm
```

On `/`, total size is `50G`, `14G` is used (`30%`), and `34G` is available. *(Warning sign in production: `Use%` reaching `90%+`.)*

#### Check Total Size of Current Folder (`du -sh`)

```bash
du -sh
```

- `-s` = **summary** (one grand total instead of every file)
- `-h` = **human-readable**

**Example output:**
```text
42M     .
```

#### Find Which Subfolders Take the Most Space (`du -h --max-depth=1`)

```bash
du -h --max-depth=1
```

`--max-depth=1` goes only **1 folder level deep** so you can spot the largest folders quickly.

**Example output:**
```text
12M     ./logs
30M     ./backups
42M     .
```

**Linux vs Windows: Disk Monitoring**

| Task | Linux | Windows |
|:--|:--|:--|
| Check disk free space | `df -h` | File Explorer → This PC |
| Check folder size | `du -sh` | Right-click Folder → Properties |
| Find large directories | `du -h --max-depth=1` | Storage Settings |

---

## 3. Stopping Processes & Signals — `kill`, `kill -9`, `pkill`

Sometimes a program freezes or gets stuck. In Linux, you control processes by sending them **Signals** (short messages from the kernel).

| Signal | Number | What It Means | Airport Analogy |
|:--|:--:|:--|:--|
| `SIGTERM` | `15` | **Polite stop (Default)** — asks the process to save work and exit cleanly | *"Please wrap up and land."* |
| `SIGKILL` | `9` | **Forceful kill** — kernel terminates it immediately; cannot be ignored | *"Force it down now!"* |
| `SIGHUP` | `1` | **Hangup** — tells services to reload settings without stopping | *"Reload your flight plan."* |
| `SIGSTOP` | `19` | **Pause** the process | *"Hold position on the tarmac."* |
| `SIGCONT` | `18` | **Resume** a paused process | *"Cleared to continue."* |

> **Best practice:** Always try `kill <PID>` (`SIGTERM`) **first**. Only use `kill -9 <PID>` (`SIGKILL`) if the process is completely frozen and ignores the polite request, because `kill -9` doesn't let the app save files or close connections cleanly.

**Linux vs Windows: Stopping Processes**

| Action | Linux | Windows |
|:--|:--|:--|
| Graceful stop | `kill <PID>` (sends `SIGTERM`) | `taskkill /PID 1234` |
| Force kill | `kill -9 <PID>` (sends `SIGKILL`) | `taskkill /F /PID 1234` |
| Kill by name | `pkill firefox` | `taskkill /IM firefox.exe` |

---

### 3.1 Polite Stop vs Force Kill (`kill`, `kill -9`, `pkill`)

Start a dummy `sleep` process in the background and check its PID using `$!` (which holds the **PID of the last background job**):

```bash
sleep 500 &
echo "My dummy PID is: $!"
```

**Example output:**
```text
[1] 4523
My dummy PID is: 4523
```

Now stop it politely (`SIGTERM`) and verify it is gone (replace `4523` with your PID):

```bash
kill 4523
ps -p 4523
```

**Example output:**
```text
[1]+  Terminated              sleep 500
    PID TTY          TIME CMD
```

Now test **force kill (`-9`)** and **kill by name (`pkill`)**:

```bash
sleep 500 &
sleep 600 &

# Force kill the first one (replace 4530 with your actual PID)
kill -9 4530

# Kill ALL remaining processes named 'sleep'
pkill sleep

# Verify none remain (prints nothing when all are gone)
pgrep sleep
```

**Example output:**
```text
[1] 4530
[2] 4531
[1]-  Killed                  sleep 500
[2]+  Terminated              sleep 600
```

> Notice the difference: `kill -9` prints **`Killed`** (forced), while `pkill` sends default `SIGTERM` and prints **`Terminated`** (polite).

---

## 4. Background & Foreground Jobs — `&`, `jobs`, `fg`, `bg`, `nohup`

Normally, when you run a command, your terminal waits until it finishes — that is a **Foreground** job. Putting `&` at the end puts it in the **Background** (autopilot) so your prompt returns immediately.

When you run `sleep 100 &`, Linux prints:
```text
[1] 4523
```
- `[1]` is the **Job Number** (your terminal's local shortcut — refer to it with `%1`).
- `4523` is the **PID** (system-wide process ID).

---

### 4.1 Juggling Foreground & Background (`jobs`, `fg`, `bg`, `Ctrl + Z`)

```bash
# 1. Start a job in the background
sleep 100 &

# 2. List all background/paused jobs in this terminal
jobs

# 3. Bring job #1 back to the foreground
fg %1
```

**Example output:**
```text
[1] 4610
[1]+  Running                 sleep 100 &
sleep 100
```

*(Note the `%` in `fg %1` — `%1` means job number 1.)*

Press `Ctrl + C` to cancel `sleep 100`, then practise **pausing** a foreground job and resuming it in the background:

```bash
# 4. Start a foreground job (terminal waits)
sleep 300

# 5. Press Ctrl + Z on your keyboard (pauses it into state T)
# 6. Resume that paused job in the background
bg %1

# 7. Start another background job and check its PID
sleep 400 &
echo "Last background PID: $!"
```

**Example output:**
```text
^Z
[1]+  Stopped                 sleep 300
[1]+ sleep 300 &
[2] 4625
Last background PID: 4625
```

Clean up your test jobs afterward with `pkill sleep`.

---

### 4.2 Keeping Jobs Alive After Logout — `nohup`

**The problem:** If you connect to a remote server over SSH, start a long job with `&`, and then close your terminal or log out, Linux sends a **Hangup (`SIGHUP`)** signal and kills all jobs attached to that terminal.

**The solution:** **`nohup`** (**No Hangup**) tells the process to ignore `SIGHUP` and keep running after you log out.

```bash
# 1. Create a sample long-running script
cat > long_backup.sh << 'EOF'
#!/bin/bash
echo "Backup started..."
sleep 60
echo "Backup completed."
EOF

# 2. Give execute permission (+x)
chmod +x long_backup.sh

# 3. Run detached so it survives logout, saving output + errors to backup.log
nohup ./long_backup.sh > backup.log 2>&1 &

# 4. Verify it is running
ps aux | grep long_backup

# 5. After a minute, read the log file
cat backup.log
```

**Breaking down `nohup ./long_backup.sh > backup.log 2>&1 &`:**

| Part | Meaning | Plain-English Explanation |
|:--|:--|:--|
| `nohup` | **No Hangup** | Do not kill this process if the terminal closes or logs out |
| `./long_backup.sh` | Run the script | `./` means "in the current folder" |
| `> backup.log` | Redirect `stdout` | Save normal output to `backup.log` instead of the screen |
| `2>&1` | Redirect `stderr` | Send error messages (`2`) to the same place as normal output (`1`) |
| `&` | Background | Run in the background so your terminal stays free |

**Linux vs Windows: Background Jobs**

| Feature | Linux | Windows |
|:--|:--|:--|
| Run in background | `command &` | `start /B command` |
| List background jobs | `jobs` | No direct terminal equivalent |
| Bring to foreground | `fg %1` | No direct terminal equivalent |
| Detach from terminal | `nohup` | `start` or Task Scheduler |
| Last background PID | `$!` | Not available in CMD |

---

## 5. Process Priority — `nice` & `renice`

Not every task has the same urgency. Linux manages CPU priority using a **Nice Value** from **`-20` to `+19`** (default is **`0`**).

Think of "nice" as **"how polite is this process to others?"**
- **Higher nice (`+19`)** = very polite → yields CPU to everyone else (**Lowest priority**).
- **Lower nice (`-20`)** = not nice at all → grabs CPU aggressively (**Highest priority**).

| Nice Value | Priority | Behaviour |
|:--:|:--|:--|
| `-20` | **Highest** | Grabs CPU aggressively *(requires `sudo`)* |
| `0` | **Default** | Standard scheduling |
| `+19` | **Lowest** | Yields to everything else |

> **Rule:** Regular users can only make their own processes *nicer* (higher positive numbers). Only `root` (`sudo`) can set negative nice values or **lower** a nice number to boost priority.

**Set starting priority (`nice`) and change running priority (`renice`):**

```bash
# 1. Start a process at LOW priority (nice = +15)
nice -n 15 sleep 5000 &

# 2. Find its PID
ps aux | grep sleep

# 3. Raise priority of the running process (replace 5102 with YOUR PID)
sudo renice -n 10 -p 5102

# 4. Verify the new Nice (NI) column
ps -o pid,ni,comm -p 5102
```

- `-o pid,ni,comm` asks `ps` for custom columns: PID, Nice value (`ni`), and Command name (`comm`).
- `-p 5102` filters to that specific PID.

**Example output:**
```text
    PID  NI COMMAND
   5102  10 sleep
```

Clean up afterward with `pkill sleep`.

**Linux vs Windows: Priority**

| Feature | Linux | Windows |
|:--|:--|:--|
| Priority scale | Nice value (`-20` to `+19`) | Priority class (Idle to Realtime) |
| Set priority on launch | `nice -n 10 command` | `start /LOW command` |
| Change running process | `renice -n 5 -p <PID>` | Task Manager → Set Priority |
| Elevated priority | Requires `root` (`sudo`) | Requires Administrator |

---

## 6. Service Management & Logs — `systemctl`, `systemd`, `journalctl`

Some programs must run **24/7 in the background** (like web servers, databases, or SSH). In Linux, a background service is called a **Daemon** (names often end in `d`, like `sshd` or `systemd`).
- **`systemd`** is the master system manager (**PID 1**).
- **`systemctl`** (**System Control**) is the command you use to manage services.

---

### 6.1 Essential `systemctl` Commands

If practising on a Linux VM with `systemd`, you can install `nginx` first:
```bash
sudo apt update -y && sudo apt install nginx -y
```

```bash
# Start or stop nginx right now
sudo systemctl start nginx
sudo systemctl stop nginx

# Restart (stop + start) vs Reload (apply config changes with ZERO downtime)
sudo systemctl restart nginx
sudo systemctl reload nginx

# Check detailed health, PID, memory, and recent logs
systemctl status nginx

# Auto-start at boot / disable auto-start at boot
sudo systemctl enable nginx
sudo systemctl disable nginx

# Enable at boot AND start right now in one command
sudo systemctl enable --now nginx

# List all active services
systemctl list-units --type=service

# Quick one-word check: "active" or "inactive"
systemctl is-active nginx
```

**What each action does:**

| Action / Flag | Meaning | Simple Analogy |
|:--|:--|:--|
| `start` / `stop` | Turn the service ON or OFF right now | Turn airport display boards on/off now |
| `restart` | Full stop followed by fresh start (brief downtime) | Reboot the display board computer |
| `reload` | Re-read configuration **without** stopping | Update flight times without turning off the screen |
| `status` | Show running state, PID, memory, and latest logs | Check the health dashboard |
| `enable` / `disable` | Turn auto-start **on reboot** ON or OFF (does not start/stop now) | Add or remove from the morning Opening Checklist |
| `--now` | Used with `enable`/`disable`: also start or stop immediately | Put on Opening Checklist **and** flip the switch now |
| `list-units --type=service` | List only `.service` units | Show only 24/7 services |
| `is-active` | Prints `active` or `inactive` | Quick status check for scripts |

**Example output of `systemctl status nginx`:**
```text
● nginx.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled)
     Active: active (running) since Sun 2026-04-12 21:10:49 UTC
   Main PID: 2427 (nginx)
      Tasks: 2
     Memory: 1.8M
```

**Linux vs Windows: Service Management**

| Task | Linux (`systemd`) | Windows |
|:--|:--|:--|
| Start a service | `sudo systemctl start nginx` | `net start nginx` or Services GUI |
| Stop a service | `sudo systemctl stop nginx` | `net stop nginx` |
| Restart a service | `sudo systemctl restart nginx` | Stop then Start in Services GUI |
| Enable at boot | `sudo systemctl enable nginx` | Services → Startup Type: Automatic |
| Check status | `systemctl status nginx` | Services GUI, `sc query` |
| View logs | `journalctl -u nginx` | Event Viewer |

---

### 6.2 `systemd` Units, Targets, and `journalctl` Logs

`systemd` manages everything using **Units** — small configuration files describing a resource:

| Unit Type | File Extension | Purpose |
|:--|:--:|:--|
| **Service** | `.service` | A daemon or background program (e.g., `nginx.service`) |
| **Target** | `.target` | A group of units defining the system's operating mode |
| **Mount** | `.mount` | A filesystem/drive mount point |
| **Timer** | `.timer` | A scheduled task (modern alternative to `cron`) |
| **Socket** | `.socket` | A network or inter-process communication socket |

#### Targets (Replacing Old Runlevels)

| Old Runlevel | `systemd` Target | Meaning | Airport Mode |
|:--:|:--|:--|:--|
| `0` | `poweroff.target` | Shut down the machine | Airport closed |
| `1` | `rescue.target` | Single-user recovery mode | Skeleton crew (emergencies only) |
| `3` | `multi-user.target` | Full CLI server, no desktop GUI | Cargo & flight ops (no customer displays) |
| `5` | `graphical.target` | Full desktop environment (GUI) | Full ops + customer-facing displays |
| `6` | `reboot.target` | Restart the machine | Close & reopen |

**Inspect targets, unit files, and logs:**

```bash
# 1. Check default boot target
systemctl get-default

# 2. Switch operating mode live without rebooting
sudo systemctl isolate multi-user.target

# 3. Read the configuration blueprint (unit file) for nginx
systemctl cat nginx

# 4. View all recorded logs for nginx
journalctl -u nginx

# 5. Follow nginx logs live in real time (press Ctrl+C to stop)
journalctl -u nginx -f
```

- `journalctl` reads `systemd`'s unified logbook.
- `-u nginx` filters logs to **only** `nginx.service`.
- `-f` (**follow**) streams new log lines live as events happen.

---

## 7. Graceful Shutdown & Reboot

Never yank the power plug on a Linux server — sudden power loss can corrupt open files and databases. Always use a clean command so `systemd` stops every service first:

```bash
# Orderly reboot (all services stop cleanly, then server restarts)
sudo reboot
sudo systemctl reboot

# Shut down and power off immediately
sudo shutdown -h now

# Schedule a shutdown in 5 minutes with a warning to logged-in users
sudo shutdown -h +5 "Maintenance in 5 mins"

# Power off immediately
sudo poweroff
```

- `-h` = **halt / power off** (use `-r` instead if you want to reboot).
- `now` = immediately (or `+5` for 5 minutes, `23:00` for 11:00 PM).

---

## Troubleshooting Slow Servers — Step by Step

When a Linux server feels slow or stuck, always follow this order:

```text
1. Check live CPU & RAM hogs   →  top or htop
2. Check real free memory      →  free -h   (watch "available" and "Swap used")
3. Check full disks            →  df -h     (and du -h --max-depth=1 to find big folders)
4. Stop a misbehaving process  →  kill <PID> first, then kill -9 <PID> only if stuck
5. Check & inspect a service   →  systemctl status <service>  &  journalctl -u <service>
```

---

## All Commands — Quick Reference

| Command | What It Does | Simple Example |
|:--|:--|:--|
| `echo $$` / `echo $PPID` | Print current shell PID / parent PID | `echo $$` |
| `ps aux` | Snapshot of all running processes | `ps aux` |
| `ps -u $USER` | Show only your own processes | `ps -u $USER` |
| `ps auxf` | Show parent-child process tree | `ps auxf \| grep sleep` |
| `pgrep name` | Print PIDs matching a process name | `pgrep bash` |
| `sleep sec &` | Run a harmless dummy process in background | `sleep 500 &` |
| `top` / `htop` | Live real-time process monitor | `top` |
| `free -h` | Check RAM and Swap in human-readable units | `free -h` |
| `df -h` | Check free disk space across drives | `df -h` |
| `du -sh` | Total disk usage of current folder | `du -sh` |
| `du -h --max-depth=1` | Disk usage of immediate subfolders | `du -h --max-depth=1` |
| `kill PID` | Polite stop (`SIGTERM`, signal 15) | `kill 4523` |
| `kill -9 PID` | Force kill (`SIGKILL`, signal 9) | `kill -9 4523` |
| `pkill name` | Kill all processes matching name | `pkill sleep` |
| `ps -p PID` | Check status of one specific PID | `ps -p 4523` |
| `command &` | Run command in the background | `sleep 100 &` |
| `jobs` | List active/paused jobs in this shell | `jobs` |
| `fg %1` / `bg %1` | Move job `#1` to foreground / background | `fg %1` |
| `echo $!` | Print PID of the last background job | `echo $!` |
| `nohup cmd > log 2>&1 &` | Run detached so it survives logout | `nohup ./long_backup.sh > backup.log 2>&1 &` |
| `nice -n 15 cmd` | Launch process with custom nice value | `nice -n 15 sleep 5000 &` |
| `sudo renice -n 10 -p PID` | Change priority of a running process | `sudo renice -n 10 -p 5102` |
| `ps -o pid,ni,comm -p PID` | Show PID, Nice value, and command name | `ps -o pid,ni,comm -p 5102` |
| `sudo systemctl start/stop/restart/reload svc` | Manage a running service (`reload` = zero downtime) | `sudo systemctl reload nginx` |
| `systemctl status svc` | Show running state, PID, memory, and logs | `systemctl status nginx` |
| `sudo systemctl enable --now svc` | Enable auto-start at boot and start now | `sudo systemctl enable --now nginx` |
| `systemctl list-units --type=service` | List active `.service` units | `systemctl list-units --type=service` |
| `systemctl get-default` | Print default boot target | `systemctl get-default` |
| `sudo systemctl isolate target` | Switch operating target live | `sudo systemctl isolate multi-user.target` |
| `systemctl cat svc` | Print a service's unit configuration file | `systemctl cat nginx` |
| `journalctl -u svc -f` | Follow live logs for a service | `journalctl -u nginx -f` |
| `sudo shutdown -h now` | Cleanly stop services and power off | `sudo shutdown -h now` |

---

## Practice Exercises

Try these yourself. Don't just read them!

### Exercise 1: Check Your Identity & Process Tree

```bash
echo "Shell PID: $$ | Parent PID: $PPID"
ps -u $USER
bash -c 'echo "Child: $$, Parent: $PPID"; sleep 20' &
ps auxf | grep sleep
```

Trace which process launched `sleep 20`.

---

### Exercise 2: Monitor Memory & Disk

```bash
free -h
df -h
du -sh
du -h --max-depth=1
```

Find the `available` memory column in `free -h` and the `Use%` column in `df -h`.

---

### Exercise 3: Practise Signals (`kill`, `kill -9`, `pkill`)

```bash
sleep 500 &
echo "PID: $!"
kill $!
ps -p $!

sleep 500 &
sleep 600 &
pkill sleep
pgrep sleep
```

Confirm `pgrep sleep` prints nothing at the end.

---

### Exercise 4: Background, Pause & Resume (`jobs`, `fg`, `bg`)

```bash
sleep 200 &
jobs
fg %1
```

Press `Ctrl + Z` to pause it, then run:
```bash
bg %1
jobs
pkill sleep
```

---

### Exercise 5: Run a Detached Job with `nohup`

```bash
cat > mytask.sh << 'EOF'
#!/bin/bash
echo "Task started"
sleep 15
echo "Task completed"
EOF

chmod +x mytask.sh
nohup ./mytask.sh > mytask.log 2>&1 &
ps aux | grep mytask
```

Wait 15 seconds, then read `cat mytask.log`.

---

### Exercise 6: Process Priority (`nice` & `renice`)

```bash
nice -n 15 sleep 500 &
PID=$!
ps -o pid,ni,comm -p $PID

sudo renice -n 10 -p $PID
ps -o pid,ni,comm -p $PID

kill $PID
```

Observe how the `NI` column changes from `15` to `10`.

---

### Exercise 7: Inspect Services & Logs (On a `systemd` VM)

```bash
systemctl list-units --type=service | head -n 15
systemctl get-default
systemctl status ssh || systemctl status cron
journalctl -u ssh -n 10 || true
```

---

### Exercise 8: Full Walkthrough

Build and practise from scratch:

```bash
mkdir -p class4_practice
cd class4_practice

# 1. Inspect processes and resources
ps -u $USER
free -h
df -h

# 2. Launch a low-priority background job and verify its nice value
nice -n 12 sleep 300 &
PID=$!
ps -o pid,ni,comm -p $PID

# 3. Clean up the test process politely and verify
kill $PID
ps -p $PID
```

---

## Knowledge Check

Try answering these without looking at the notes.

1. What is the difference between a **program** and a **process**?
2. What do `PID`, `PPID`, `$$`, and `$!` stand for?
3. What does each letter in `ps aux` mean?
4. In `ps aux`, what do the process states `R`, `S`, `D`, `T`, and `Z` mean?
5. Is a process in state `S` (Sleep) broken or frozen?
6. What is the difference between an **Orphan** process and a **Zombie** process?
7. What is **PID 1** on modern Linux systems, and what does it do?
8. In `top`, which keys sort by **CPU**, sort by **Memory**, and **quit**?
9. In `free -h`, why should you watch **`available`** instead of `free`?
10. What is the difference between `df -h` and `du -sh`?
11. What does `du -h --max-depth=1` show?
12. What is the difference between `kill <PID>` (`SIGTERM`, 15) and `kill -9 <PID>` (`SIGKILL`, 9)?
13. What does `pkill sleep` do?
14. What is the difference between `Ctrl + C` and `Ctrl + Z`?
15. Why do normal background jobs (`&`) die when you close an SSH session, and how does `nohup` prevent that?
16. In `nohup ./script.sh > out.log 2>&1 &`, what does `2>&1` do?
17. On the `nice` scale (`-20` to `+19`), which value gives the **highest** CPU priority? Can a normal user lower a nice value?
18. What is the difference between `systemctl restart` and `systemctl reload`?
19. What does `sudo systemctl enable --now nginx` do?
20. Which command lets you watch live logs for `nginx` in real time?

## Answer Key

1. A **program** is an inactive file/recipe stored on disk; a **process** is a live running instance of that program in memory.
2. `PID` = Process ID; `PPID` = Parent Process ID; `$$` = PID of your current shell; `$!` = PID of the last background job you started.
3. `a` = all users, `u` = user-oriented columns (`USER`, `%CPU`, `%MEM`), `x` = include background processes without a terminal.
4. `R` = Running or Runnable, `S` = Interruptible Sleep, `D` = Uninterruptible Sleep (waiting on hardware/disk), `T` = Stopped/Paused, `Z` = Zombie.
5. No — `S` means it is politely waiting for an event (such as keyboard input or network data) while using 0% CPU.
6. An **Orphan** is a running child whose parent exited (adopted by PID 1 `systemd`). A **Zombie** is a finished process waiting for its parent to read its exit status.
7. `systemd` — the first process started at boot, responsible for managing services and adopting orphan processes.
8. `P` = sort by CPU, `M` = sort by Memory, `q` = quit `top`.
9. `free` only counts completely untouched RAM, while `available` includes `buff/cache` memory that Linux can immediately give back to new apps.
10. `df -h` shows free/used space across whole disks/filesystems; `du -sh` shows the total size of a specific directory.
11. The disk size of each immediate subfolder (1 level deep) inside the current directory.
12. `kill <PID>` sends `SIGTERM` (15), asking the program to save and exit cleanly. `kill -9 <PID>` sends `SIGKILL` (9), forcing immediate termination without cleanup.
13. Sends `SIGTERM` to all running processes named `sleep`.
14. `Ctrl + C` terminates the foreground process; `Ctrl + Z` pauses (suspends) it into state `T` so you can resume it with `bg` or `fg`.
15. Closing SSH sends `SIGHUP` to terminal jobs and kills them; `nohup` tells the process to ignore `SIGHUP`.
16. Redirects standard error (`2`) to the same destination as standard output (`1`), so both normal output and errors go into `out.log`.
17. **`-20`** is the highest priority (`+19` is lowest). Normal users can only increase nice values (lower priority); `sudo`/`root` is required to lower nice values.
18. `restart` stops and starts the service (brief downtime); `reload` re-reads configuration files without stopping the service (zero downtime).
19. Enables `nginx` to auto-start at boot **and** starts it immediately.
20. `journalctl -u nginx -f`

---

**A small reminder:**

You don't need to memorise every flag in one day.

Focus on `ps aux` and `top` to see what is running, `free -h` and `df -h` to check resources, `kill` to stop stuck processes, and `systemctl` to manage services. That is enough to handle 90% of real-world process issues.

Practise a few commands daily, understand what they do, and gradually build your confidence.

### Happy Learning!
