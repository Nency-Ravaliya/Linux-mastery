# Lab 3 — Access Control Lists (ACL)

By the end of this lab you will be able to:

- ✅ Explain why standard `rwx` permissions are not enough for per-user access rules
- ✅ View ACLs with `getfacl` and add per-user or per-group rules with `setfacl -m`
- ✅ Test real permissions by switching between `alice`, `bob`, and `charlie`
- ✅ Understand the **ACL Mask** (`mask::`) and `#effective:` permissions
- ✅ Configure **Default ACLs** on a directory so new files inherit rules automatically
- ✅ Remove specific, extended, and default ACL entries (`-x`, `-b`, `-k`)

---

## The Mental Model: A VIP Guest List on the Door

Standard Linux permissions only give you **three buckets**: Owner, Group, and Others.

```text
Standard permissions  =  1 Owner + 1 Group + Everyone Else
ACL (Access Control)  =  Standard permissions + a custom VIP list for specific users or groups
```

Think of an ACL like a security list on an office door:
- Even if two people are in the same department (`devops` group), an ACL lets you give **Alice** read+write access and **Bob** read-only access — without creating extra groups.

---

## 1. Lab Setup (If Users & Folder Don't Exist Yet)

First, check that you are logged in as `root`:

```bash
whoami
```

**Expected output:**
```text
root
```

If `alice`, `bob`, `charlie`, and `/opt/devops` are not set up yet from Lab 1, create them:

```bash
useradd -m alice
useradd -m bob
useradd -m charlie
passwd alice
passwd bob
passwd charlie

groupadd devops
usermod -aG devops alice
usermod -aG devops bob

mkdir -p /opt/devops
chown root:devops /opt/devops
chmod 2775 /opt/devops
```

*(If `getfacl` is not installed on Ubuntu/Debian, install it with: `apt update && apt install -y acl`.)*

---

## 2. Why Do We Need ACLs?

Suppose we have a file `/opt/devops/project.txt` and we need these exact rules:

| User | Required Permission |
|:--|:--|
| `root` | Full control |
| `alice` | Read + Write (`rw-`) |
| `bob` | Read only (`r--`) |
| `charlie` | Read only (`r--`) |

With standard `chmod`, `alice` and `bob` are both in the `devops` group, so they would have to share the same group permission. **ACL solves this** by letting us set individual rules for `alice`, `bob`, and `charlie`.

---

### 2.1 Create `/opt/devops/project.txt`

As `root`:

```bash
touch /opt/devops/project.txt
chown root:devops /opt/devops/project.txt
chmod 640 /opt/devops/project.txt
ls -l /opt/devops/project.txt
```

**Expected output:**
```text
-rw-r----- 1 root devops 0 Nov 30 10:00 /opt/devops/project.txt
```

---

### 2.2 View Current ACL with `getfacl`

```bash
getfacl /opt/devops/project.txt
```

**Expected output:**
```text
# file: opt/devops/project.txt
# owner: root
# group: devops
user::rw-
group::r--
other::---
```

**What each line means:**

| Entry | Meaning |
|:--|:--|
| `user::rw-` | Owner (`root`) permissions |
| `group::r--` | Owning group (`devops`) permissions |
| `other::---` | Everyone else has no access |

*(Notice the double colons `::` — that means the default owner, owning group, or others, with no named user/group yet.)*

---

### 2.3 Give Alice Read + Write Access (`setfacl -m`)

`-m` stands for **modify** (add or update an ACL rule):

```bash
setfacl -m u:alice:rw- /opt/devops/project.txt
getfacl /opt/devops/project.txt
```

**Expected output:**
```text
# file: opt/devops/project.txt
# owner: root
# group: devops
user::rw-
user:alice:rw-
group::r--
mask::rw-
other::---
```

Look at the new line `user:alice:rw-` — specifically `alice` now has read and write access!

---

### 2.4 Give Bob and Charlie Read-Only Access

```bash
setfacl -m u:bob:r-- /opt/devops/project.txt
setfacl -m u:charlie:r-- /opt/devops/project.txt
getfacl /opt/devops/project.txt
```

**Expected output:**
```text
# file: opt/devops/project.txt
# owner: root
# group: devops
user::rw-
user:alice:rw-
user:bob:r--
user:charlie:r--
group::r--
mask::rw-
other::---
```

Now run `ls -l /opt/devops/project.txt`:
- You will see a **`+`** sign at the end of the permission string (`-rw-rw----+`).
- That **`+`** tells you at a glance that an ACL is active on this file!

---

### 2.5 Test Permissions by Switching Users

**Test as Alice (should read AND write):**
```bash
su - alice
cat /opt/devops/project.txt
echo "Deployment configuration" >> /opt/devops/project.txt
cat /opt/devops/project.txt
exit
```
Both read and write succeed!

**Test as Bob (should read, NOT write):**
```bash
su - bob
cat /opt/devops/project.txt
echo "New deployment" >> /opt/devops/project.txt
```

**Expected output on write:**
```text
-bash: /opt/devops/project.txt: Permission denied
```

Return to `root`:
```bash
exit
```

**Test as Charlie (should read, NOT write):**
```bash
su - charlie
cat /opt/devops/project.txt
echo "Change configuration" >> /opt/devops/project.txt
```

**Expected output on write:**
```text
-bash: /opt/devops/project.txt: Permission denied
```

Return to `root`:
```bash
exit
```

> **Note:** To reach a file inside `/opt/devops`, users also need execute (`x`) permission on the parent folders (`/opt` and `/opt/devops`). Setting `2775` on `/opt/devops` already gives `x` to everyone.

---

## 3. The ACL Mask (`mask::`)

The **ACL mask** sets the **maximum effective permissions** allowed for:
- Named users (`user:alice:...`)
- Named groups (`group:team:...`)
- The owning group (`group::...`)

> **Important:** The ACL mask does **not** restrict the file owner (`user::`) or `other::`.

### 3.1 See the Mask in Action

Give Alice `rwx`, then restrict the mask to `r-x`:

```bash
setfacl -m u:alice:rwx /opt/devops/project.txt
setfacl -m m:r-x /opt/devops/project.txt
getfacl /opt/devops/project.txt
```

**Expected output:**
```text
user::rw-
user:alice:rwx          #effective:r-x
user:bob:r--
user:charlie:r--
group::r--              #effective:r--
mask::r-x
other::---
```

Notice `#effective:r-x` next to Alice's entry! Even though her rule says `rwx`, the `mask::r-x` **caps** her actual permission at `r-x` (so she cannot write).

**Restore the mask so Alice can write again:**
```bash
setfacl -m m:rw- /opt/devops/project.txt
```

---

## 4. Default ACL (Auto-Inherit on New Files)

> **Scenario:** Whenever Alice creates a new file inside `/opt/devops`, Charlie should **automatically** get read access — without anyone running `setfacl` on every new file.

### 4.1 Set a Default ACL on `/opt/devops`

Add `d:` (for **default**) in front of the ACL rule on the directory:

```bash
setfacl -m d:u:charlie:r-x /opt/devops
getfacl /opt/devops
```

**Example output:**
```text
# file: opt/devops
# owner: root
# group: devops
user::rwx
group::rwx
other::r-x
default:user::rwx
default:user:charlie:r-x
default:group::rwx
default:mask::rwx
default:other::r-x
```

---

### 4.2 Alice Creates a New File

```bash
su - alice
touch /opt/devops/new-report.txt
echo "Release v1.2 ready" > /opt/devops/new-report.txt
getfacl /opt/devops/new-report.txt
exit
```

**Example output:**
```text
# file: opt/devops/new-report.txt
# owner: alice
# group: devops
user::rw-
user:charlie:r--
group::rwx
mask::r--
other::r--
```

Charlie automatically inherited `user:charlie:r--`!

> **Important:** A Default ACL applies **only to newly created files and subfolders**. It does not retroactively change files that already existed before you set it.

---

### 4.3 Verify as Charlie

```bash
su - charlie
cat /opt/devops/new-report.txt
echo "Audit update" >> /opt/devops/new-report.txt
exit
```

Charlie can read `Release v1.2 ready`, but gets **`Permission denied`** when trying to write.

---

## 5. Removing ACL Permissions

As `root`, you can remove a single entry, all extended entries, or a directory's default ACL:

| Goal | Command |
|:--|:--|
| Remove **one specific** user's ACL entry | `setfacl -x u:charlie /opt/devops/project.txt` |
| Remove **all extended** ACL entries on a file | `setfacl -b /opt/devops/project.txt` |
| Remove **default** ACL entries from a directory | `setfacl -k /opt/devops` |

**Try it and verify:**
```bash
setfacl -x u:charlie /opt/devops/project.txt
getfacl /opt/devops/project.txt

setfacl -b /opt/devops/project.txt
setfacl -k /opt/devops
```

---

## Troubleshooting — Common Mistakes

| Problem | Likely Cause | Fix |
|:--|:--|:--|
| `getfacl: command not found` | The `acl` package is not installed | Run `sudo apt update && sudo apt install -y acl` |
| Alice has `user:alice:rwx` in `getfacl`, but still gets `Permission denied` on write | The `mask::` is restricting her (`#effective:r-x`), or she lacks `x` on a parent folder | Check `#effective:` in `getfacl` and update the mask with `setfacl -m m:rw- file` |
| Existing files did not get the Default ACL | Default ACLs only apply to **newly created** files | Apply `setfacl -m` to existing files manually |
| `ls -l` shows `+` after permissions (`-rw-rw----+`) | The file has extended ACL rules | Run `getfacl filename` to inspect them |

---

## All Commands — Quick Reference

| Command | What It Does | Simple Example |
|:--|:--|:--|
| `getfacl file` | View standard + ACL permissions | `getfacl /opt/devops/project.txt` |
| `setfacl -m u:user:perms file` | Give a specific user ACL permissions | `setfacl -m u:alice:rw- file` |
| `setfacl -m g:group:perms file` | Give a specific group ACL permissions | `setfacl -m g:devops:r-- file` |
| `setfacl -m m:perms file` | Set the ACL mask (max effective perms) | `setfacl -m m:r-x file` |
| `setfacl -m d:u:user:perms dir/` | Set a Default ACL on a directory | `setfacl -m d:u:charlie:r-x /opt/devops` |
| `setfacl -x u:user file` | Remove one user's ACL entry | `setfacl -x u:charlie file` |
| `setfacl -b file` | Remove all extended ACL entries | `setfacl -b file` |
| `setfacl -k dir/` | Remove Default ACLs from a directory | `setfacl -k /opt/devops` |

---

## Practice Walkthrough (Full Challenge)

Try building a shared Linux project environment from scratch without looking back at the commands above:

1. Create `alice`, `bob`, and `charlie`, and set passwords for all three.
2. Create a `devops` group and add `alice` and `bob` to it.
3. Create `/opt/company` and enable **SGID** so files created by Alice or Bob inherit `devops`.
4. Create `/shared` and enable **Sticky Bit** so Alice cannot delete Bob's files.
5. Create `/opt/company/release.txt`, give `alice` `rw-`, `bob` `r--`, and `charlie` `r--` using **ACL**.
6. Set a **Default ACL** on `/opt/company` so `charlie` automatically gets read access to future files.
7. Verify everything with `id`, `ls -l`, `getfacl`, and by switching between users with `su -`.

---

## Knowledge Check

Try answering these without looking back at the notes:

1. Why are standard Linux permissions (`rwx` for owner, group, others) sometimes not enough?
2. What does the `+` symbol at the end of `ls -l` permissions (`-rw-rw----+`) mean?
3. Which command displays all standard and ACL permissions on a file?
4. Why might Alice not be able to write to a file even when `getfacl` shows `user:alice:rwx`?
5. What is the purpose of the ACL `mask::`?
6. Does the ACL `mask::` restrict the file owner (`user::`)?
7. How do you change the ACL mask on a file?
8. What does a **Default ACL** (`d:`) on a directory do, and does it affect files that already exist?
9. What is the difference between `setfacl -x`, `setfacl -b`, and `setfacl -k`?

## Answer Key

1. Standard permissions only support one owner, one group, and everyone else. You cannot give two users in the same group different permissions without ACLs.
2. It means the file or directory has extended ACL rules attached to it.
3. `getfacl filename`
4. Because the **ACL mask** (`mask::`) may be capping her effective permissions (shown as `#effective:r-x` in `getfacl`).
5. The ACL mask sets the **maximum effective permissions** allowed for named users, named groups, and the owning group.
6. No. The mask does not restrict the file owner (`user::`) or `other::`.
7. `setfacl -m m:r-x filename` (or whichever permissions you want for the mask).
8. A Default ACL automatically applies ACL rules to **newly created** files and folders inside that directory. It does **not** retroactively change existing files.
9. `-x` removes one specific ACL entry; `-b` removes **all** extended ACL entries from a file; `-k` removes **default** ACL entries from a directory.

---

**A small reminder:**

Whenever you see `+` in `ls -l` or get an unexpected `Permission denied` even though `ls -l` looks right, run `getfacl` — it shows the full picture, including named user rules and the ACL mask.

### Happy Learning!
