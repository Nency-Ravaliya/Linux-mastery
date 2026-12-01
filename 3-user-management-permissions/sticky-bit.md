# Lab 2 — Sticky Bit (`1000`)

By the end of this lab you will be able to:

- ✅ Explain why shared writable directories need deletion protection
- ✅ Enable, verify, and remove the **Sticky Bit (`1000` / `+t`)**
- ✅ Test Sticky Bit behavior by switching between `alice` and `bob`
- ✅ Identify who *can* and *cannot* delete files inside a Sticky Bit directory
- ✅ Tell the difference between lowercase `t` (`rwt`) and uppercase `T` (`rwT`)

---

## The Mental Model: A Shared Notice Board

Think of a shared folder like a corkboard in a break room:

```text
Without Sticky Bit  =  Anyone can pin notes AND tear down anyone else's notes
With Sticky Bit     =  Anyone can pin notes, but you can ONLY remove your own notes
```

On Linux, deleting a file does **not** depend on the file's permissions — it depends on write (`w`) permission on the **parent directory**. That means in a shared `777` folder, any user could delete another user's files unless you add the **Sticky Bit**.

---

## 1. Lab Setup (If Users Don't Exist Yet)

First, check that you are logged in as `root`:

```bash
whoami
```

**Expected output:**
```text
root
```

If you haven't created `alice` and `bob` yet (from Lab 1), create them and set their passwords:

```bash
useradd -m alice
useradd -m bob
passwd alice
passwd bob
```

*(If `alice` and `bob` already exist from Lab 1, skip this step!)*

---

## 2. Why Do We Need the Sticky Bit?

Suppose `alice` and `bob` share a folder `/shared` where everyone can create files (`chmod 777 /shared`).

**The problem:** Because `777` gives everyone write (`w`) permission on `/shared`, Bob could accidentally (or intentionally) run `rm /shared/alice.txt` and delete Alice's work!

**The solution:** Enable the **Sticky Bit (`1000`)** on `/shared`. With the Sticky Bit set:
> Users can create files inside the folder, **but can only delete or rename files they own** (only `root` and the folder's owner can override this).

### Real-World Example: `/tmp`

Every Linux system has a `/tmp` folder that all users and apps use for temporary files. Check its permissions:

```bash
ls -ld /tmp
```

**Example output:**
```text
drwxrwxrwt 15 root root 4096 Nov 30 10:00 /tmp
```

Notice the **`t`** at the very end (`rwt`). That is the Sticky Bit protecting everyone's temporary files from each other.

---

## 3. Step-by-Step Practical

### 3.1 Create `/shared` with Open Permissions

As `root`, create `/shared` and give everyone read, write, and enter permissions:

```bash
mkdir -p /shared
chmod 777 /shared
ls -ld /shared
```

**Expected output:**
```text
drwxrwxrwx 2 root root 4096 Nov 30 10:00 /shared
```

Right now, anyone can delete anyone else's files inside `/shared`.

---

### 3.2 Enable the Sticky Bit

You can enable the Sticky Bit in either **symbolic** or **numeric** mode:

**Symbolic mode:**
```bash
chmod +t /shared
```

**Numeric mode (equivalent):**
```bash
chmod 1777 /shared
```

**Breakdown of `1777`:**
- `1` = Sticky Bit (`1000`)
- `7` = Owner (`rwx`)
- `7` = Group (`rwx`)
- `7` = Others (`rwx`)

**Verify:**
```bash
ls -ld /shared
```

**Expected output:**
```text
drwxrwxrwt 2 root root 4096 Nov 30 10:00 /shared
```

Notice the lowercase **`t`** at the end (`rwt`).

---

### 3.3 Alice Creates a File

Switch to `alice` and create `/shared/alice.txt`:

```bash
su - alice
touch /shared/alice.txt
ls -l /shared
```

**Expected output:**
```text
-rw-r--r-- 1 alice alice 0 Nov 30 10:30 alice.txt
```

Return to `root`:
```bash
exit
```

---

### 3.4 Bob Tries to Delete Alice's File (Blocked!)

Switch to `bob` and try deleting Alice's file:

```bash
su - bob
rm /shared/alice.txt
```

**Expected output:**
```text
rm: cannot remove '/shared/alice.txt': Operation not permitted
```

Bob is **blocked**! Even though `/shared` is `777`, the Sticky Bit prevents Bob from deleting a file he does not own.

---

### 3.5 Bob Creates and Deletes His Own File (Allowed!)

Still logged in as `bob`:

```bash
touch /shared/bob.txt
ls -l /shared
```

**Expected output:**
```text
-rw-r--r-- 1 alice alice 0 Nov 30 10:30 alice.txt
-rw-r--r-- 1 bob   bob   0 Nov 30 10:35 bob.txt
```

Bob can create and delete **his own** files (`rm /shared/bob.txt` works), just not Alice's.

Return to `root`:
```bash
exit
```

---

### 3.6 Who Can Delete `alice.txt`?

| User | Can delete `/shared/alice.txt`? | Why? |
|:--|:--|:--|
| `alice` | ✅ Yes | She is the owner of the file |
| `bob` | ❌ No | Not the file owner, not the folder owner, not `root` |
| `root` | ✅ Yes | Administrator overrides all restrictions |
| Owner of `/shared` | ✅ Yes | Folder owner can manage files inside their folder |

> **Important:** The Sticky Bit only protects against **deleting and renaming** files. It does **not** stop other users from reading or editing a file if the file's own permissions allow it (for example, if `alice.txt` has `666` permissions).

---

## 4. Remove the Sticky Bit

As `root`, remove the Sticky Bit using `-t` (or `0777`):

```bash
chmod -t /shared
```

*(Numeric alternative: `chmod 0777 /shared`)*

**Verify:**
```bash
ls -ld /shared
```

**Expected output:**
```text
drwxrwxrwx 2 root root 4096 Nov 30 10:40 /shared
```

The `t` is gone, and `/shared` is back to standard `777` permissions.

---

## Understanding `t` vs `T`

When you run `ls -ld`, you might see either lowercase `t` or uppercase `T` in the last position:

| Symbol | Meaning |
|:--|:--|
| `t` (lowercase, e.g., `rwxrwxrwt`) | Sticky Bit is set **and** others have execute (`x`) permission (normal for folders) |
| `T` (uppercase, e.g., `rwxrwxrwT`) | Sticky Bit is set, **but** others do NOT have execute (`x`) permission |

> **Tip:** On a directory, users need `x` to enter it (`cd`). So a working shared folder with Sticky Bit will always show lowercase `t` (`1777`).

---

## All Commands — Quick Reference

| Command | What It Does | Simple Example |
|:--|:--|:--|
| `chmod +t dir` | Enable Sticky Bit (symbolic) | `chmod +t /shared` |
| `chmod 1777 dir` | Enable Sticky Bit + `777` permissions (numeric) | `chmod 1777 /shared` |
| `ls -ld dir` | Check folder permissions (look for `t` at the end) | `ls -ld /shared` |
| `chmod -t dir` | Remove Sticky Bit (symbolic) | `chmod -t /shared` |
| `chmod 0777 dir` | Remove Sticky Bit (numeric) | `chmod 0777 /shared` |

---

## Knowledge Check

Try answering these without looking back at the notes:

1. Why does `/tmp` have `1777` permissions on every Linux system?
2. Without the Sticky Bit, why can Bob delete Alice's file inside a `777` folder even if `alice.txt` is `644`?
3. Can Bob **read** `alice.txt` inside `/shared` when the Sticky Bit is enabled?
4. Can Bob **modify** (write to) `alice.txt` if Alice runs `chmod 666 /shared/alice.txt`?
5. What does each digit in `chmod 1777` stand for?
6. What is the difference between lowercase `t` (`rwt`) and uppercase `T` (`rwT`)?
7. Who are the three users who *can* delete `/shared/alice.txt` when Sticky Bit is enabled?

## Answer Key

1. `/tmp` is shared by all users and services; `1777` lets everyone create temporary files there while preventing users from deleting each other's files.
2. Deleting a file depends on write (`w`) permission on the **parent directory** (`/shared`), not on the file itself.
3. Yes, if `alice.txt` has read permission for others (like `644`). Sticky Bit only restricts **deleting and renaming**, not reading.
4. Yes! Sticky Bit does not block editing if the file's own permissions (`666`) allow others to write to it.
5. `1` = Sticky Bit, `7` = Owner (`rwx`), `7` = Group (`rwx`), `7` = Others (`rwx`).
6. Lowercase `t` = Sticky Bit + others execute (`x`) are both set. Uppercase `T` = Sticky Bit is set, but others execute (`x`) is missing.
7. The file owner (`alice`), the directory owner (`/shared` owner), and `root`.

---

**A small reminder:**

Whenever you create a shared drop-box or temp folder where multiple users can write, think `chmod 1777` (or `chmod +t`) to keep everyone's files safe from accidental deletion.

### Happy Learning!
