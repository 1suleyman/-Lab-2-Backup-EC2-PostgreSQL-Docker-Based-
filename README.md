# 🐳 Lab 2 — Backup EC2 PostgreSQL (Docker-Based)

In this lab, I implemented a **safe and repeatable PostgreSQL backup workflow** for a database running inside a **Docker container on an EC2 instance**. The focus was on **verifying disk capacity**, **understanding Docker disk usage**, and **creating a compressed logical backup** that is stored **outside the container** on the EC2 host.

This backup will later serve as the **source data** for an EC2 → Aurora PostgreSQL migration.

---

## 📋 Lab Overview

**Goal:**

* Verify EC2 disk capacity before taking a database backup
* Inspect Docker disk usage (images, containers, volumes)
* Create a compressed PostgreSQL logical backup from a Docker container
* Store the backup safely on the EC2 host filesystem
* Validate the backup format and integrity

**Learning Outcomes:**

* Understand how `df -h` reflects EC2 disk usage
* Identify the EC2 **root volume** and interpret its capacity
* Inspect Docker disk consumption using `docker system df`
* Export PostgreSQL data from a running container using `pg_dump`
* Understand why backups must live **outside containers**
* Use `~` (home directory shortcut) correctly and safely

---

## 🛠 Step-by-Step Journey

### Step 1: Verify EC2 Disk Space

**Command:**

```bash
df -h
```

* Displays all mounted file systems and their usage

<img width="395" height="134" alt="Screenshot 2026-01-14 at 10 50 13" src="https://github.com/user-attachments/assets/7a00768c-af9f-4296-9fce-f105eee8e7be" />

* The **key line** to focus on is the root file system:

```
/dev/nvme0n1p1   30G   5.4G   25G   18%   /
```

**Interpretation:**

* **30 GB total** root disk
* **5.4 GB used**
* **25 GB free**
* Mounted at `/` (root file system)

📌 **Rule of thumb:**
Unless additional EBS volumes are attached, **only the root (`/`) filesystem matters** for available disk space.

---

### Step 2: Inspect Docker Disk Usage

**Command:**

```bash
docker system df
```

**What this shows:**

<img width="419" height="88" alt="Screenshot 2026-01-14 at 10 51 09" src="https://github.com/user-attachments/assets/d066e176-9354-4ae7-a3ec-e2011cb41e40" />

* Docker images
* Running containers
* Docker volumes
* Build cache

**Key Observations:**

* Images: ~762 MB total (only 1 image actively used)
* Containers: negligible disk usage
* Volumes: ~49 MB (PostgreSQL persistent data)
* Build cache: none

📌 **Important insight:**
Docker **volumes** hold persistent PostgreSQL data.
⚠️ Deleting volumes = **data loss**.

---

### Step 3: Create Backup Directory on EC2 Host

**Command:**

```bash
mkdir -p ~/db_backups
```

* Creates a dedicated backup directory
* `-p` ensures the command does not fail if the directory already exists
* Location is inside the EC2 user’s home directory

---

### Step 4: Create a Compressed Logical Backup

**Command:**

```bash
docker exec -t postgres_db pg_dump -U admin -d appdb -Fc > ~/db_backups/appdb.dump
```

**What this does:**

* `docker exec` runs a command **inside the running container**
* `pg_dump` exports the PostgreSQL database
* `-Fc` creates a **custom (compressed) PostgreSQL format**
* `>` redirects the output **to the EC2 host filesystem**

📌 **Critical concept:**
The database lives inside Docker, but the **backup lives outside Docker** — making it safe from container deletion.

---

### Step 5: Verify Backup File Creation

**Command:**

```bash
ls -lh ~/db_backups/appdb.dump
```

<img width="608" height="32" alt="Screenshot 2026-01-14 at 10 53 34" src="https://github.com/user-attachments/assets/b19620c6-b496-403d-ada2-3c88bd51c538" />

**Result:**

* Confirms the file exists
* Shows permissions, owner, timestamp, and size
* Non-trivial file size confirms data was actually dumped

---

### Step 6 (Optional): Validate Backup Format

**Command:**

```bash
file ~/db_backups/appdb.dump
```

**Output:**

```
PostgreSQL custom database dump - v1.14-0
```

<img width="559" height="34" alt="Screenshot 2026-01-14 at 10 53 58" src="https://github.com/user-attachments/assets/e5991694-3fac-4da4-86d9-9a7bd3217249" />

✅ Confirms the file is a valid PostgreSQL custom-format backup.

---

## 🧠 Key Concept: What Does `~` Mean?

The `~` (tilde) is a **shortcut for the current user’s home directory**.

On this EC2 instance:

```text
~  →  /home/ec2-user
```

So this:

```bash
~/db_backups/appdb.dump
```

Is exactly the same as:

```bash
/home/ec2-user/db_backups/appdb.dump
```

**Why this matters:**

* Home directory names vary (`ec2-user`, `ubuntu`, `root`)
* Scripts become **portable across systems**
* Paths are shorter and safer to type

To check your home directory:

```bash
echo $HOME
```

---

## ✅ Key Commands Summary

| Task                      | Command                   |
| ------------------------- | ------------------------- |
| Check EC2 disk usage      | `df -h`                   |
| Inspect Docker disk usage | `docker system df`        |
| Create backup directory   | `mkdir -p ~/db_backups`   |
| Dump PostgreSQL database  | `docker exec ... pg_dump` |
| Verify backup file        | `ls -lh`                  |
| Validate backup format    | `file appdb.dump`         |
| Check home directory      | `echo $HOME`              |

---

## 📌 Lab Summary

| Step                     | Status | Key Takeaway                          |
| ------------------------ | ------ | ------------------------------------- |
| Verify EC2 disk space    | ✅      | Root volume has sufficient free space |
| Inspect Docker usage     | ✅      | Images + volumes consume most disk    |
| Create backup directory  | ✅      | Dedicated, safe backup location       |
| Dump PostgreSQL database | ✅      | Logical backup exported from Docker   |
| Verify backup file       | ✅      | Backup exists and is non-trivial      |
| Validate backup format   | ✅      | Recognized as PostgreSQL custom dump  |

---

## ⚡ Takeaway

This lab demonstrates a **production-grade PostgreSQL backup pattern**:

* Always verify disk space before backups
* Understand Docker disk consumption
* Never store backups inside containers
* Use compressed logical dumps for portability
* Store backups on the host filesystem for safety

This backup now serves as a **clean migration source** for future Aurora PostgreSQL labs.
