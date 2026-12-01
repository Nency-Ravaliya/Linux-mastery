# Lab 1 — Users, Groups, SUID & SGID

By the end of this lab you will be able to:

- ✅ Create Linux user accounts and groups, set passwords, and switch between users (`useradd`, `passwd`, `su`, `groupadd`, `usermod`)
- ✅ Explain the difference between **Real UID** and **Effective UID**
- ✅ Understand and test **SUID (`4000`)** — including why Linux ignores SUID on scripts and how `sudo` solves that safely
- ✅ Understand and test **SGID (`2000`)** so new files in a shared folder automatically inherit the team group
- ✅ Read `s` vs `S` in `ls -l` output

---

## The Mental Model: Temporary Badge Upgrades & Team Folders

Think of a Linux server like an office building with security badges:

```text
Normal command   =  You use your own badge the whole time
SUID (4000)      =  A special kiosk that temporarily uses the admin's badge ONLY while it runs
SGID (2000)      =  A team project room where any new file automatically gets stamped with the team's name
```

- **SUID** lets a regular user run a specific trusted program (like `passwd`) with the file owner's privileges — without giving them full administrator access.
- **SGID** on a shared directory makes sure everyone's new files belong to the same team group, instead of each person's private group.

---

## What We Are Building

In this lab we will set up a small DevOps team environment with three users and one shared group:

| Account | Role | What They Should Do |
|:--|:--|:--|
| `alice` | Developer | Creates deployment scripts and manages project files |
| `bob` | Developer | Collaborates with Alice in the shared `devops` folder |
| `charlie` | Auditor | Can inspect files, should not modify team files |
| `root` | Administrator | Sets up users, groups, and special permissions |

---

## 1. Lab Setup — Users, Passwords & Groups

First, check which account you are currently using:

```bash
whoami
```

**Expected output:**
```text
root
```

> **Note:** If you are logged in as `root`, you already have administrator privileges and do not need `sudo` before commands. If you are logged in as a regular user (like `student` or `ubuntu`), either switch to root with `sudo -i` or prefix administrative commands with `sudo`.

---

### 1.1 Create Three Practice Users

```bash
useradd -m alice
useradd -m bob
useradd -m charlie
```

**What each part means:**
- `useradd` creates a new user account on the system.
- `-m` creates a personal home folder for each user (`/home/alice`, `/home/bob`, `/home/charlie`).

**Verify the accounts were created:**
```bash
grep -E '^(alice|bob|charlie):' /etc/passwd
```

**Example output:**
```text
alice:x:1001:1001::/home/alice:/bin/bash
bob:x:1002:1002::/home/bob:/bin/bash
charlie:x:1003:1003::/home/charlie:/bin/bash
```

*(Exact UID and GID numbers may differ slightly on your machine.)*

---

### 1.2 Set Passwords for Each User

As `root`, set a password for each new account:

```bash
passwd alice
passwd bob
passwd charlie
```

**Example interaction:**
```text
New password:
Retype new password:
passwd: password updated successfully
```

> **Why doesn't it ask for the old password?** `root` can set or reset any user's password without knowing their current one.

---

### 1.3 Change Your Own Password as a Regular User

When a regular user runs `passwd` for themselves, Linux asks for their **current password** first:

```bash
su - alice
whoami
passwd
```

Type Alice's current password, then enter the new password twice.

When finished, return to `root`:
```bash
exit
```

---

### 1.4 Switching Between Users — Quick Reference

| Command | Purpose |
|:--|:--|
| `su alice` | Switch to `alice` (keeps your previous environment variables) |
| `su - alice` | Switch to `alice` with her full login environment (recommended) |
| `su - root` | Switch to `root` |
| `whoami` | Print the current active username |
| `id` | Print your UID, GID, and all groups |
| `exit` | Leave the switched shell and return to the previous user |

**Try it:**
```bash
su - alice
whoami
id
exit
```

**Example output:**
```text
alice
uid=1001(alice) gid=1001(alice) groups=1001(alice)
```

---

### 1.5 Create the `devops` Group & Add Team Members

Back as `root`, create a shared group called `devops` and add `alice` and `bob` to it:

```bash
groupadd devops
usermod -aG devops alice
usermod -aG devops bob
```

**Verify:**
```bash
id alice
id bob
```

**Example output:**
```text
uid=1001(alice) gid=1001(alice) groups=1001(alice),1004(devops)
uid=1002(bob) gid=1002(bob) groups=1002(bob),1004(devops)
```

> **Watch out:** Always use `-aG` together! `-a` means **append** (keep existing groups). If you forget `-a` and run `usermod -G`, Linux replaces the user's extra groups instead of adding to them.

---

## 2. SUID (Set User ID) — Numeric Value `4000`

### Why Do We Need SUID?

Every user needs to be able to change their own password. Passwords are stored in `/etc/shadow`, which only `root` can write to:

```bash
ls -l /etc/shadow
```

**Example output:**
```text
-rw-r----- 1 root shadow 1200 Nov 30 10:00 /etc/shadow
```

Alice cannot open `/etc/shadow` in an editor. Yet she *can* run `passwd` to update her password. Why? Because `/usr/bin/passwd` has **SUID** enabled.

---

### 2.1 Inspect a Real SUID Program (`/usr/bin/passwd`)

Switch to Alice and check the permissions on `/usr/bin/passwd`:

```bash
su - alice
whoami
ls -l /usr/bin/passwd
```

**Example output:**
```text
alice
-rwsr-xr-x 1 root root 68248 Nov 30 10:00 /usr/bin/passwd
```

Look at the owner's execute slot: `-rwsr-xr-x`. Instead of `x`, there is a lowercase **`s`**. That means **SUID is enabled**.

When Alice runs `passwd`:
- **Real UID (`uid`):** `alice` — the person who started the program
- **Effective UID (`euid`):** `root` — the identity whose permissions the program temporarily borrows
- Alice does **not** become `root` in her terminal — only that single program runs with `root` privileges.

Return to `root`:
```bash
exit
```

**Understanding `s` vs `S`:**
- **`s` (lowercase):** SUID is enabled **and** execute (`x`) permission is set (normal, working SUID).
- **`S` (uppercase):** SUID is enabled, **but** execute (`x`) permission is missing.

---

### 2.2 Test SUID on a Python Script (Important Linux Security Rule!)

Let's see what happens when you put SUID on an interpreted script (like Python or Bash) instead of a compiled binary.

As `root`, create `/opt/suid_demo.py`:

```bash
cat << 'EOF' > /opt/suid_demo.py
#!/usr/bin/env python3
import os
import pwd

print("Hello! I am executing a Python program.")
print("Real User:", pwd.getpwuid(os.getuid()).pw_name)
print("Effective User:", pwd.getpwuid(os.geteuid()).pw_name)
print("Real UID:", os.getuid())
print("Effective UID:", os.geteuid())
EOF
```

Set `root` as the owner, make it executable, and enable SUID (`4755`):

```bash
chown root:root /opt/suid_demo.py
chmod 4755 /opt/suid_demo.py
ls -l /opt/suid_demo.py
```

**Breakdown of `4755`:**
- `4` = SUID
- `7` = Owner (`rwx`)
- `5` = Group (`r-x`)
- `5` = Others (`r-x`)

**Expected output:**
```text
-rwsr-xr-x 1 root root 285 Nov 30 10:00 /opt/suid_demo.py
```

Now switch to Alice and run the script:

```bash
su - alice
/opt/suid_demo.py
```

**Actual output:**
```text
Hello! I am executing a Python program.
Real User: alice
Effective User: alice
Real UID: 1001
Effective UID: 1001
```

> **Key Linux Security Rule:** Even though `ls -l` shows `s`, **the Linux kernel ignores SUID on interpreted scripts** (`.py`, `.sh`, etc.) to prevent security vulnerabilities. SUID only works on compiled binary executables (like `/usr/bin/passwd`).

Return to `root`:
```bash
exit
```

---

### 2.3 The Safe Way to Run a Root-Owned Script: `sudo`

When a regular user needs to run a specific script as `root`, Linux administrators use **`sudo`** (configured via `visudo` or `/etc/sudoers.d/`) instead of SUID.

As `root`, create a `sudoers.d` rule allowing Alice to run only this script:

```bash
echo "alice ALL=(root) NOPASSWD: /usr/bin/python3 /opt/suid_demo.py" > /etc/sudoers.d/suid-demo
chmod 440 /etc/sudoers.d/suid-demo
```

Remove SUID from the script and keep it owned by `root` so Alice cannot edit it:

```bash
chown root:root /opt/suid_demo.py
chmod 755 /opt/suid_demo.py
```

Now switch to Alice and run it with `sudo`:

```bash
su - alice
sudo /usr/bin/python3 /opt/suid_demo.py
```

**Expected output:**
```text
Hello! I am executing a Python program.
Real User: alice
Effective User: root
Real UID: 1001
Effective UID: 0
```

Return to `root`:
```bash
exit
```

---

### 2.4 SUID Behavior Summary

| Scenario | Real UID | Effective UID |
|:--|:--|:--|
| Alice runs a normal Python script | `alice` (1001) | `alice` (1001) |
| Alice runs a Python script with `chmod 4755` | `alice` (1001) | `alice` (1001) *(kernel ignores SUID on scripts)* |
| Alice runs an allowed script with `sudo` | `alice` (1001) | `root` (0) |
| Alice runs a compiled SUID binary (`/usr/bin/passwd`) | `alice` (1001) | `root` (0) |

---

## 3. SGID (Set Group ID) — Numeric Value `2000`

### Why Do We Need SGID?

When Alice and Bob collaborate in a shared folder:
- **Without SGID:** Files Alice creates belong to group `alice`. Files Bob creates belong to group `bob`. They cannot easily share group access.
- **With SGID on a folder:** Every new file or subfolder created inside automatically **inherits the folder's group** (`devops`).

---

### 3.1 Create a Shared Folder & Enable SGID

As `root`:

```bash
mkdir -p /opt/devops
chown root:devops /opt/devops
chmod 2775 /opt/devops
```

**Breakdown of `2775`:**
- `2` = SGID
- `7` = Owner (`rwx`)
- `7` = Group (`rwx`)
- `5` = Others (`r-x`)

**Verify:**
```bash
ls -ld /opt/devops
```

**Example output:**
```text
drwxrwsr-x 2 root devops 4096 Nov 30 10:00 /opt/devops
```

Notice the **`s`** in the group's execute slot (`rws`).

---

### 3.2 Test Group Inheritance as Alice

```bash
su - alice
whoami
touch /opt/devops/alice.txt
ls -l /opt/devops/alice.txt
```

**Expected output:**
```text
-rw-r--r-- 1 alice devops 0 Nov 30 10:30 /opt/devops/alice.txt
```

- Owner = `alice`
- Group = `devops` *(inherited from `/opt/devops` instead of `alice`!)*

---

### 3.3 Test as Bob

```bash
exit
su - bob
touch /opt/devops/bob.txt
ls -l /opt/devops
```

**Expected output:**
```text
-rw-r--r-- 1 alice devops 0 Nov 30 10:30 alice.txt
-rw-r--r-- 1 bob   devops 0 Nov 30 10:31 bob.txt
```

Both files belong to the `devops` group automatically!

> **Important:** SGID only sets the **group owner** of new files. It does **not** automatically grant write permission to the group. Whether Bob can edit `alice.txt` still depends on the file's group permissions (`r--` vs `rw-`).

---

### 3.4 Remove SGID

Return to `root` and remove SGID from `/opt/devops`:

```bash
exit
chmod g-s /opt/devops
ls -ld /opt/devops
```

**Example output:**
```text
drwxrwxr-x 2 root devops 4096 Nov 30 10:35 /opt/devops
```

The `s` in the group position is gone.

---

## Troubleshooting — Common Mistakes

| Problem | Likely Cause | Fix |
|:--|:--|:--|
| `usermod -G` removed user from `sudo` or other groups | Forgot the `-a` (append) flag | Always use `usermod -aG groupname username` |
| Python or Bash script with `4755` still runs as the caller | Linux kernel ignores SUID on interpreted scripts | Use `sudo` via `/etc/sudoers.d/` instead |
| `ls -l` shows capital `S` (`-rwSr-xr-x`) | SUID/SGID is set without execute (`x`) permission | Add execute permission (`chmod u+x` or `chmod 4755`) |
| Bob can see `alice.txt` in `devops` folder, but cannot edit it | File group permissions are `r--` instead of `rw-` | Run `chmod g+w /opt/devops/alice.txt` as Alice or root |

---

## All Commands — Quick Reference

| Command | What It Does | Simple Example |
|:--|:--|:--|
| `useradd -m user` | Create a user with a home directory | `useradd -m alice` |
| `passwd user` | Set or reset a user's password | `passwd alice` |
| `su - user` | Switch to a user with full login environment | `su - alice` |
| `exit` | Return to the previous user shell | `exit` |
| `groupadd group` | Create a new group | `groupadd devops` |
| `usermod -aG group user` | Add user to a group without removing old groups | `usermod -aG devops alice` |
| `chmod 4755 file` | Enable SUID (`4000`) + `rwxr-xr-x` | `chmod 4755 /opt/app` |
| `chmod u+s file` | Enable SUID symbolically | `chmod u+s /opt/app` |
| `chmod 2775 dir` | Enable SGID (`2000`) + `rwxrwxr-x` on a folder | `chmod 2775 /opt/devops` |
| `chmod g+s dir` | Enable SGID symbolically on a folder | `chmod g+s /opt/devops` |
| `chmod g-s dir` | Remove SGID from a folder | `chmod g-s /opt/devops` |

---

## Knowledge Check

Try answering these without looking back at the notes:

1. Why can Alice run `passwd` to update `/etc/shadow` without becoming `root`?
2. What is the difference between **Real UID** and **Effective UID**?
3. What does `chmod 4755` set?
4. In `ls -l`, what is the difference between lowercase `s` (`rws`) and uppercase `S` (`rwS`)?
5. Why does `chmod 4755` not give `root` privileges to a Python (`.py`) script?
6. How should you safely allow a regular user to run a specific Python script as `root`?
7. Why did `/opt/devops/alice.txt` automatically get the `devops` group instead of `alice`?
8. What happens to newly created files after you run `chmod g-s /opt/devops`?
9. Can Bob automatically edit `alice.txt` just because both belong to the `devops` group?
10. What is the difference between SGID on a file vs SGID on a directory?

## Answer Key

1. `/usr/bin/passwd` has **SUID** enabled and is owned by `root`, so while `passwd` runs, it temporarily uses `root`'s permissions.
2. **Real UID** is the user who started the process; **Effective UID** is the user identity whose permissions the process actually uses while running.
3. `4` = SUID, `7` = `rwx` (owner), `5` = `r-x` (group), `5` = `r-x` (others).
4. Lowercase `s` means SUID/SGID is set **and** execute (`x`) is set. Uppercase `S` means SUID/SGID is set, **but** execute (`x`) is missing.
5. For security reasons, the Linux kernel ignores SUID on interpreted scripts (`.py`, `.sh`) and only honors it on compiled binaries.
6. Configure a specific `sudo` rule (using `visudo` or `/etc/sudoers.d/`) and keep the script owned by `root` with `755` permissions.
7. Because `/opt/devops` has **SGID (`2000`)** enabled, so any new file created inside inherits the directory's group (`devops`).
8. New files will go back to using the creator's primary group (e.g., `alice` or `bob`) instead of `devops`.
9. No. SGID only sets the group ownership. Bob still needs write (`w`) permission in the file's group permissions (`rw-`).
10. **SGID on a directory** makes new files inside inherit the directory's group. **SGID on a binary file** runs the program with the file's group permissions (Effective GID).

---

**A small reminder:**

SUID and SGID are powerful tools. Always remember the two golden rules:
- Use `sudo` instead of SUID for scripts.
- Use SGID on shared team folders so collaboration stays clean and consistent.

### Happy Learning!
