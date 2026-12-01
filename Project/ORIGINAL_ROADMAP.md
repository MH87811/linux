حتماً. این هم **رودمپ مرجع** که از اول پروژه روی آن توافق کردیم و قرار نیست بدون دلیل تغییرش بدهیم. هر بار هم که خواستی وضعیت را چک کنیم، به همین برمی‌گردیم.

---

# 🐧 Linux Engineering Roadmap (مرجع)

## 🟢 فاز ۱: Linux Internals (در حال انجام)

### 1. تاریخچه و فلسفه
- ✅ Unix
- ✅ GNU
- ✅ Linux Kernel
- ✅ GNU/Linux
- ✅ POSIX
- ✅ Everything is a File

### 2. معماری لینوکس
- ✅ User Space
- ✅ Kernel Space
- ✅ System Call
- ✅ libc
- ✅ Shell
- ✅ Boot (مقدماتی)

### 3. Process
- ✅ Program
- ✅ Process
- ✅ Thread
- ✅ PID / PPID
- ✅ Process Tree
- ✅ `fork()`
- ✅ `execve()`
- ✅ Wait
- ✅ Zombie
- ✅ Orphan

### 4. Memory
- ✅ Virtual Memory
- ✅ MMU
- ✅ Address Space
- ✅ Page
- ✅ Stack
- ✅ Heap
- ✅ Data Segment
- ✅ Text Segment
- ✅ Segmentation Fault
- ✅ `mmap()`

### 5. File System
- ✅ File System
- ✅ Superblock
- ✅ Block
- ✅ Inode
- ✅ Directory
- ✅ Metadata
- ✅ Hard Link
- ✅ Symbolic Link
- ✅ `mv` داخل و بین File Systemها

### 6. File I/O
- ✅ File Descriptor
- ✅ stdin / stdout / stderr
- ✅ `open()`
- ✅ `read()`
- ✅ `write()`
- ✅ `close()`
- ✅ Offset
- ✅ `dup()`
- ✅ `dup2()`
- ✅ Redirection
- ✅ Anonymous Pipe
- ✅ Pipe Buffer
- ✅ Blocking
- ✅ `SIGPIPE`
- ✅ Named Pipe (FIFO)

### 7. Device Layer
- ✅ Device Driver
- ✅ `/dev`
- ✅ `/dev/null`
- ⏳ Character Device
- ⏳ Block Device
- ⏳ Major / Minor Number
- ⏳ `mknod`
- ⏳ TTY / PTY
- ⏳ Pseudo Terminal

### 8. Virtual File System (VFS)
- ⏳ VFS
- ⏳ File Operations
- ⏳ Dentry
- ⏳ Path Lookup
- ⏳ Mount
- ⏳ Bind Mount

### 9. `/proc` و `/sys`
- ⏳ procfs
- ⏳ sysfs
- ⏳ udev
- ⏳ Kernel Information
- ⏳ Process Information

### 10. I/O Stack
- ⏳ Page Cache
- ⏳ Buffer Cache
- ⏳ Block Layer
- ⏳ I/O Scheduler

### 11. جمع‌بندی Linux Internals
- ⏳ نقشه ذهنی کل کرنل
- ⏳ آزمایشگاه جامع

---

# 🟡 فاز ۲: Boot Process

- ⏳ BIOS
- ⏳ UEFI
- ⏳ GRUB
- ⏳ Linux Kernel Loading
- ⏳ initramfs
- ⏳ systemd
- ⏳ Targets
- ⏳ Service Startup

---

# 🟠 فاز ۳: Signals & Process Management

- ⏳ Signalها
- ⏳ Signal Handler
- ⏳ `kill`
- ⏳ `pkill`
- ⏳ `killall`
- ⏳ `nohup`
- ⏳ Job Control
- ⏳ Foreground / Background
- ⏳ Scheduler
- ⏳ nice / renice
- ⏳ CPU Scheduling

---

# 🔵 فاز ۴: Users & Permissions

- ⏳ User
- ⏳ Group
- ⏳ UID
- ⏳ GID
- ⏳ chmod
- ⏳ chown
- ⏳ umask
- ⏳ ACL
- ⏳ SUID
- ⏳ SGID
- ⏳ Sticky Bit
- ⏳ PAM

---

# 🟣 فاز ۵: Package Management

- ⏳ Repository
- ⏳ Package
- ⏳ Dependency
- ⏳ APT
- ⏳ DPKG
- ⏳ Pacman
- ⏳ RPM
- ⏳ DNF
- ⏳ Build From Source

---

# 🟤 فاز ۶: systemd

- ⏳ Unit
- ⏳ Service
- ⏳ Timer
- ⏳ Target
- ⏳ Socket Activation
- ⏳ Journal

---

# ⚪ فاز ۷: Logging & Monitoring

- ⏳ `/var/log`
- ⏳ `journalctl`
- ⏳ `dmesg`
- ⏳ `top`
- ⏳ `htop`
- ⏳ `vmstat`
- ⏳ `iostat`
- ⏳ `free`
- ⏳ `uptime`

---

# 🟢 فاز ۸: Networking

- ⏳ OSI
- ⏳ TCP/IP
- ⏳ IP Address
- ⏳ CIDR
- ⏳ Routing
- ⏳ ARP
- ⏳ DNS
- ⏳ Socket
- ⏳ TCP
- ⏳ UDP
- ⏳ SSH
- ⏳ Firewall
- ⏳ `ip`
- ⏳ `ss`
- ⏳ `ping`
- ⏳ `tcpdump`

---

# 🟡 فاز ۹: Storage

- ⏳ HDD / SSD
- ⏳ Partition
- ⏳ GPT / MBR
- ⏳ Mount
- ⏳ Swap
- ⏳ LVM
- ⏳ RAID
- ⏳ ext4
- ⏳ xfs
- ⏳ btrfs

---

# 🟠 فاز ۱۰: Bash & Shell Scripting

- ⏳ Bash
- ⏳ Variables
- ⏳ Expansion
- ⏳ Quoting
- ⏳ Globbing
- ⏳ Functions
- ⏳ Condition
- ⏳ Loop
- ⏳ Script
- ⏳ Cron

---

# 🔵 فاز ۱۱: LPIC-1 Review

- ⏳ مرور تمام مباحث
- ⏳ تست‌های LPIC
- ⏳ سناریوهای عملی

---

# 🟣 فاز ۱۲: Linux Administration

- ⏳ مدیریت کاربران
- ⏳ مدیریت سرویس‌ها
- ⏳ Backup
- ⏳ Recovery
- ⏳ Troubleshooting
- ⏳ Performance Tuning

---

# 🟤 فاز ۱۳: DevOps Linux

- ⏳ cgroups
- ⏳ Namespaces
- ⏳ Docker
- ⏳ Container Runtime
- ⏳ Kubernetes Foundations

---

# ⚫ فاز ۱۴: Linux Security

- ⏳ SSH Hardening
- ⏳ SELinux / AppArmor
- ⏳ Audit
- ⏳ Capabilities
- ⏳ Firewall پیشرفته
- ⏳ Hardening

---

# 🔴 فاز ۱۵: Advanced Linux

- ⏳ Kernel Modules
- ⏳ Kernel Compile
- ⏳ eBPF (مقدماتی)
- ⏳ Performance Analysis
- ⏳ Advanced Debugging

---

## 📍 وضعیت فعلی

- **فاز فعلی:** فاز ۱
- **بخش فعلی:** Device Layer
- **موضوع بعدی:** Character Device و Block Device

این همان **رودمپ مرجع** است و از این به بعد هر پیشرفتی را نسبت به همین نسخه می‌سنجیم تا ترتیب مباحث ثابت بماند و چیزی جا نماند.
