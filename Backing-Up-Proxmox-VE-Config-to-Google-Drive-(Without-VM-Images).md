# ☁️ Backing Up Proxmox VE Config to Google Drive (Without VM Images)

This guide shows how to back up your **Proxmox Virtual Environment configuration** (without VM disk images) to **Google Drive**, using the powerful and flexible `rclone` tool. This is perfect for homelab users or admins who want to:

- Preserve system configurations
- Rebuild or clone nodes quickly
- Store off-site backups without heavy files

We’ll keep it clean and simple, and automate the process using a shell script.

---

## 🧠 What Are We Backing Up?

These files define your Proxmox environment — minus VM disk data.

| What                          | Path                               |
|-------------------------------|------------------------------------|
| Cluster/Node Config           | `/etc/pve/`                        |
| Network Interfaces            | `/etc/network/interfaces`         |
| Storage Configuration         | `/etc/pve/storage.cfg`            |
| LXC and VM Metadata           | `/etc/pve/lxc/`, `/etc/pve/qemu-server/` |
| Base System Files             | `/etc/fstab`, `/etc/hosts`        |

---

## 🛠️ Step 1: Install `rclone` (with `nala`)

We’ll use `nala` — a modern, user-friendly front-end for `apt`.

```bash
nala update && nala install rclone -y
```

---

## 📦 Step 2: Create a Config Backup Script

Let’s package the system config into a timestamped `.tar.gz` archive.

### 📁 Create backup directory

```bash
mkdir -p /root/proxmox-backup
```

### 📝 Create the script

```bash
nano /root/proxmox-backup/backup-env.sh
```

Paste:

```bash
#!/usr/bin/env bash
DATE=$(date +%Y-%m-%d)
BACKUP_DIR="/root/proxmox-backup"
ARCHIVE_NAME="pve-env-$DATE.tar.gz"

echo "🔄 Creating backup archive..."
tar -czf "$BACKUP_DIR/$ARCHIVE_NAME" \
  /etc/pve \
  /etc/network/interfaces \
  /etc/fstab \
  /etc/hosts

echo "✅ Archive created: $ARCHIVE_NAME"
```

Make it executable:

```bash
chmod +x /root/proxmox-backup/backup-env.sh
```

Run it:

```bash
/root/proxmox-backup/backup-env.sh
```

---

## ☁️ Step 3: Connect Google Drive with `rclone`

### 🔧 Start configuration:

```bash
rclone config
```

Follow the prompts:

1. **n** → New remote
2. Name: `gdrive`
3. Storage type → `18` (Google Drive)
4. Client ID → Press Enter
5. Client Secret → Press Enter
6. Scope → `1` (Full access)
7. Root Folder ID → Press Enter
8. Service Account → Press Enter
9. Advanced config → `n`
10. Auto config → `n` (we’re on Proxmox with no browser)

---

### 💻 On Your Local PC

On your Windows/Mac/Linux machine, run:

```bash
rclone authorize "drive"
```

This will:
- Open your browser
- Let you log in and authorize rclone
- Show a JSON token like:

```json
{"access_token":"ya29.a0AR...", ...}
```

Copy this entire token and paste it back into your Proxmox terminal when it prompts:

```
config_token> [paste here]
```

Then:

- Shared Drive? → `n`
- Confirm remote setup? → `y`
- Quit? → `q`

✅ Done! Your `gdrive` remote is now linked.

---

## 🚀 Step 4: Upload the Backup

Let’s push your backup archive to Google Drive.

Example:

```bash
rclone copy /root/proxmox-backup/pve-env-2025-03-16.tar.gz gdrive:proxmox-backups --progress
```

> This assumes you have a folder called `proxmox-backups` on Google Drive. If not, it will create one.

---

## 🔁 Optional: Automate Daily Uploads

Add a cronjob:

```bash
crontab -e
```

Add:

```cron
0 3 * * * /root/proxmox-backup/backup-env.sh && rclone copy /root/proxmox-backup/pve-env-$(date +\%F).tar.gz gdrive:proxmox-backups
```

This will:
- Run every day at 3AM
- Archive current config
- Upload it to Google Drive

---

## ✅ Summary

You’ve now:

- Archived your complete Proxmox environment config
- Connected `rclone` to Google Drive securely
- Uploaded backups off-site (without VM images)
- Optional: scheduled it for peace of mind

This lightweight cloud backup is the perfect foundation before moving on to:
- Full VM backups
- Backup server integration
- Cloning or migrating Proxmox nodes

---

> Next: Use `rclone` to sync full VM backups or connect OneDrive as a secondary cloud target.