متوجه شدم چی می‌خوای. این بار قرار نیست یک خلاصه از رودمپ یا یک نمای کلی از فازها داشته باشیم.

می‌خوای یک **Master Checklist برای کل مسیر Linux Engineering** داشته باشی؛ از اولین مفاهیم یونیکس و معماری سیستم‌عامل تا مباحث پیشرفته کرنل، امنیت، DevOps و تحلیل عملکرد.

چند اصل را رعایت می‌کنم:

1. تمام ۱۵ فاز رودمپ اصلی حفظ می‌شوند.
2. هیچ‌کدام از سرفصل‌ها و زیرسرفصل‌های نسخه مرجع حذف نمی‌شوند.
3. ترتیب یادگیری از ابتدا تا انتها ثابت می‌ماند.
4. هر موضوع به‌صورت مستقل قابل تیک‌زدن خواهد بود.
5. چیزی را بی‌سروصدا به رودمپ اصلی اضافه نمی‌کنم یا جایگزین نمی‌کنم.

# **🐧 Linux Engineering**

## **Master Learning Checklist**

## **فاز ۱: Linux Internals**

فاز فعلی ما

### **1. تاریخچه و فلسفه Linux**

- Unix
- GNU
- Linux Kernel
- GNU/Linux
- POSIX
- Everything is a File

### **2. معماری Linux**

- Operating System Architecture
- User Space
- Kernel Space
- System Call
- libc
- Shell
- Boot (مقدماتی)

### **3. Process**

- Program
- Process
- Thread
- PID
- PPID
- Process Tree
- `fork()`
- `exec()`
- `execve()`
- Wait
- `wait()`
- `waitpid()`
- Zombie Process
- Orphan Process

### **4. Memory Management**

- Physical Memory
- Virtual Memory
- MMU
- Address Space
- Virtual Address
- Physical Address
- Memory Page
- Page Table
- Stack
- Heap
- Data Segment
- BSS Segment
- Text Segment
- Segmentation Fault
- `mmap()`

### **5. File System**

- File System
- File System Structure
- Superblock
- Block
- Inode
- Directory
- Metadata
- Hard Link
- Symbolic Link
- File System Boundaries
- `mv` داخل یک File System
- `mv` بین دو File System

### **6. File I/O**

- File Descriptor
- File Descriptor Table
- stdin
- stdout
- stderr
- `open()`
- `read()`
- `write()`
- `close()`
- File Offset
- `dup()`
- `dup2()`
- Redirection
- Anonymous Pipe
- Pipe Buffer
- Blocking I/O
- `SIGPIPE`
- Named Pipe (FIFO)

### **7. Device Layer**

- Device Driver
- `/dev`
- `/dev/null`
- Character Device
- Block Device
- Major Number
- Minor Number
- Device Number
- `mknod`
- TTY
- PTY
- Pseudo Terminal

### **8. Virtual File System (VFS)**

- VFS
- VFS Architecture
- File Operations
- `struct file`
- `struct inode`
- `struct dentry`
- Dentry
- Path Lookup
- Mount
- Mount Point
- Bind Mount

### **9.&#x20;**`/proc`**&#x20;و&#x20;**`/sys`

- procfs
- sysfs
- udev
- Kernel Information
- Process Information

### **10. I/O Stack**

- I/O Architecture
- Page Cache
- Buffer Cache
- Block Layer
- I/O Scheduler

### **11. جمع‌بندی Linux Internals**

- نقشه ذهنی کل Kernel
- ارتباط User Space و Kernel Space
- ارتباط Process و Memory
- ارتباط File System و VFS
- ارتباط Device و Device Driver
- ارتباط File I/O و Kernel
- ارتباط I/O Stack با Storage
- آزمایشگاه جامع Linux Internals

## **فاز ۲: Boot Process**

### **1. Firmware**

- BIOS
- UEFI
- تفاوت BIOS و UEFI
- POST
- Boot Device
- Firmware Boot Order

### **2. Bootloader**

- Bootloader
- GRUB
- GRUB Configuration
- GRUB Menu
- Kernel Parameters
- Boot Entries

### **3. Kernel Loading**

- Linux Kernel Loading
- Kernel Image
- Kernel Parameters
- Kernel Initialization
- Hardware Initialization
- Driver Initialization

### **4. initramfs**

- initramfs
- initrd
- تفاوت initramfs و initrd
- Initial Root Filesystem
- Early Userspace
- Loading Kernel Modules
- Root Filesystem Discovery
- Root Filesystem Mounting
- Switch Root
- initramfs Troubleshooting

### **5. Init System**

- PID 1
- Init Process
- systemd Initialization
- System Initialization
- Userspace Startup

### **6. Startup**

- systemd Targets
- Default Target
- Service Startup
- Boot Sequence
- Boot Troubleshooting
- Boot Time Analysis

## **فاز ۳: Signals & Process Management**

### **1. Signals**

- Signal Concept
- Signal Generation
- Signal Delivery
- Signal Handling
- Default Signal Actions
- Signal Handler
- Signal Mask
- Pending Signals
- `SIGTERM`
- `SIGKILL`
- `SIGINT`
- `SIGHUP`
- `SIGSTOP`
- `SIGCONT`
- `SIGCHLD`
- `SIGPIPE`

### **2. Process Control**

- `kill`
- `pkill`
- `killall`
- `nohup`
- Process Termination
- Process Suspension
- Process Resumption

### **3. Job Control**

- Job
- Job Control
- Foreground Process
- Background Process
- `&`
- `jobs`
- `bg`
- `fg`
- `disown`
- Terminal Job Control

### **4. Process Scheduling**

- Scheduler
- CPU Scheduling
- Scheduling Classes
- Process Priority
- nice
- renice
- Context Switching
- CPU Time

## **فاز ۴: Users & Permissions**

### **1. User Management**

- User
- Group
- UID
- GID
- Root User
- System User
- Regular User
- `/etc/passwd`
- `/etc/shadow`
- `/etc/group`
- `/etc/gshadow`
- `/etc/skel`
- `useradd`
- `usermod`
- `userdel`
- `groupadd`
- `groupmod`
- `groupdel`
- `passwd`
- `id`
- `groups`
- `su`
- `sudo`

### **2. Permissions**

- File Permissions
- Read Permission
- Write Permission
- Execute Permission
- Owner
- Group
- Others
- Numeric Permissions
- Symbolic Permissions
- `chmod`
- `chown`
- `chgrp`
- `umask`
- Default Permissions

### **3. Advanced Permissions**

- ACL
- Access ACL
- Default ACL
- `getfacl`
- `setfacl`
- SUID
- SGID
- Sticky Bit
- Special Permissions

### **4. Authentication**

- Authentication
- Authorization
- PAM
- PAM Configuration
- PAM Modules
- Login Authentication

## **فاز ۵: Package Management**

### **1. Package Fundamentals**

- Package
- Package Format
- Package Metadata
- Package Repository
- Repository Configuration
- Package Dependency
- Dependency Resolution
- Package Installation
- Package Removal
- Package Upgrade
- Package Verification
- Package Signature
- Package Cache

### **2. Debian Package Management**

- DEB
- APT
- DPKG
- `/etc/apt/sources.list`
- APT Repository
- `apt update`
- `apt upgrade`
- `apt install`
- `apt remove`
- `apt purge`
- `apt autoremove`
- `dpkg -i`
- `dpkg -l`
- `dpkg -r`
- `apt-cache`

### **3. Arch Package Management**

- Pacman
- Pacman Configuration
- Repository Management
- Mirrorlist
- `pacman -S`
- `pacman -R`
- `pacman -U`
- `pacman -Q`
- `pacman -Syu`
- Package Cache
- Package Database
- AUR
- PKGBUILD
- Build Tools

### **4. Red Hat Package Management**

- RPM
- DNF
- RPM Package Format
- Repository Configuration
- `rpm`
- `dnf install`
- `dnf remove`
- `dnf update`
- `dnf search`
- `dnf info`

### **5. Build From Source**

- Source Code Distribution
- Build Dependencies
- Configure
- Make
- Make Install
- Compiler
- Build System
- Installation Prefix
- Uninstallation of Source Packages

## **فاز ۶: systemd**

### **1. systemd Fundamentals**

- systemd Architecture
- PID 1
- Unit
- Unit Types
- Unit Files
- Unit Configuration
- Unit Dependencies
- Unit Relationships

### **2. Services**

- Service Unit
- Service Lifecycle
- `systemctl`
- `start`
- `stop`
- `restart`
- `reload`
- `enable`
- `disable`
- `status`
- `mask`
- `unmask`

### **3. Other Units**

- Timer Unit
- Target Unit
- Socket Unit
- Mount Unit
- Automount Unit
- Path Unit
- Device Unit

### **4. Advanced systemd**

- Socket Activation
- Unit Dependencies
- Wants
- Requires
- After
- Before
- Drop-in Configuration
- Systemd Environment
- Systemd Journal
- `systemd-analyze`
- `systemd-analyze blame`
- `systemd-analyze critical-chain`

## **فاز ۷: Logging & Monitoring**

### **1. Logging**

- Logging Fundamentals
- System Logs
- `/var/log`
- Log Files
- Log Rotation
- logrotate
- rsyslog
- syslog
- Log Levels
- Kernel Logs
- `dmesg`
- Journal
- `journalctl`
- Persistent Journal
- Boot Logs
- Service Logs

### **2. System Monitoring**

- System Monitoring Fundamentals
- `top`
- `htop`
- `uptime`
- `free`
- `vmstat`
- `iostat`
- CPU Monitoring
- Memory Monitoring
- Disk Monitoring
- Load Average
- Resource Utilization

### **3. Troubleshooting**

- Log Analysis
- Process Analysis
- Memory Analysis
- CPU Analysis
- I/O Analysis
- System Bottlenecks

## **فاز ۸: Networking**

### **1. Networking Fundamentals**

- Computer Networking
- Network Architecture
- OSI Model
- Physical Layer
- Data Link Layer
- Network Layer
- Transport Layer
- Session Layer
- Presentation Layer
- Application Layer
- TCP/IP Model
- Encapsulation
- Decapsulation

### **2. IP Networking**

- IP Address
- IPv4
- IPv6
- Public IP
- Private IP
- Loopback
- Subnet Mask
- CIDR
- Network Address
- Broadcast Address
- Default Gateway
- MAC Address
- ARP
- Routing
- Routing Table
- Static Routing
- Default Route

### **3. Transport Layer**

- TCP
- UDP
- TCP Three-Way Handshake
- TCP Connection Termination
- TCP Ports
- UDP Ports
- Socket
- Socket Address
- Listening Socket
- Established Connection

### **4. Application Layer**

- DNS
- DNS Resolution
- DNS Records
- HTTP
- HTTPS
- SSH
- DHCP
- FTP
- SFTP

### **5. Linux Networking Tools**

- `ip`
- `ip addr`
- `ip link`
- `ip route`
- `ss`
- `ping`
- `traceroute`
- `tracepath`
- `netstat`
- `dig`
- `nslookup`
- `host`
- `curl`
- `wget`
- `tcpdump`

### **6. Network Administration**

- Network Interface
- Network Configuration
- NetworkManager
- Firewall
- Packet Filtering
- Port Management
- SSH Configuration
- SSH Key Authentication
- Network Troubleshooting

## **فاز ۹: Storage**

### **1. Storage Fundamentals**

- Storage Architecture
- HDD
- SSD
- SATA
- NVMe
- Block Device
- Sector
- Block
- Storage Controller
- Device Identification

### **2. Partitioning**

- Partition
- Partition Table
- MBR
- GPT
- Primary Partition
- Extended Partition
- Logical Partition
- EFI System Partition
- Partition Alignment
- `fdisk`
- `gdisk`
- `parted`
- `lsblk`
- `blkid`

### **3. Mounting**

- Mount
- Mount Point
- `mount`
- `umount`
- `/etc/fstab`
- UUID
- Filesystem Mount Options
- Automatic Mounting

### **4. Swap**

- Swap Space
- Swap Partition
- Swap File
- Swappiness
- `mkswap`
- `swapon`
- `swapoff`
- `/proc/swaps`

### **5. LVM**

- Logical Volume Management
- Physical Volume
- Volume Group
- Logical Volume
- PV
- VG
- LV
- `pvcreate`
- `vgcreate`
- `lvcreate`
- Volume Extension
- Volume Reduction
- LVM Snapshots

### **6. RAID**

- RAID Fundamentals
- RAID 0
- RAID 1
- RAID 5
- RAID 6
- RAID 10
- Software RAID
- `mdadm`
- RAID Recovery

### **7. Linux Filesystems**

- Filesystem Fundamentals
- ext4
- XFS
- Btrfs
- Filesystem Creation
- Filesystem Checking
- Filesystem Repair
- `mkfs`
- `fsck`
- Filesystem Features
- Filesystem Comparison

## **فاز ۱۰: Bash & Shell Scripting**

### **1. Shell Fundamentals**

- Shell
- Bash
- Bash Architecture
- Interactive Shell
- Non-Interactive Shell
- Login Shell
- Non-Login Shell
- Shell Configuration Files
- `.bashrc`
- `.bash_profile`
- `.profile`

### **2. Variables**

- Variables
- Environment Variables
- Local Variables
- Export
- `export`
- `env`
- `printenv`
- `$PATH`
- `$HOME`
- `$USER`
- `$SHELL`

### **3. Expansion**

- Parameter Expansion
- Command Substitution
- Arithmetic Expansion
- Brace Expansion
- Tilde Expansion
- Process Substitution

### **4. Quoting & Globbing**

- Single Quotes
- Double Quotes
- Escape Character
- Word Splitting
- Filename Expansion
- Globbing
- Wildcards
- `*`
- `?`
- `[]`

### **5. Bash Functions**

- Functions
- Function Arguments
- Positional Parameters
- `$1`
- `$2`
- `$@`
- `$*`
- `$#`
- `$?`
- `return`
- `exit`

### **6. Conditional Statements**

- Conditions
- `if`
- `elif`
- `else`
- `case`
- `test`
- `[ ]`
- `[[ ]]`
- String Comparison
- Numeric Comparison
- File Tests

### **7. Loops**

- `for`
- `while`
- `until`
- `break`
- `continue`
- Loop Control

### **8. Shell Scripting**

- Script Structure
- Shebang
- Script Permissions
- Script Execution
- Exit Status
- Error Handling
- Input Handling
- Output Handling
- Debugging
- ShellCheck

### **9. Automation**

- Cron
- Crontab
- Cron Jobs
- `crontab`
- Scheduled Tasks

## **فاز ۱۱: LPIC-1 Review**

### **1. Review**

- مرور Linux Architecture
- مرور Linux Internals
- مرور Boot Process
- مرور Process Management
- مرور Users & Permissions
- مرور Package Management
- مرور systemd
- مرور Logging
- مرور Networking
- مرور Storage
- مرور Bash

### **2. LPIC Examination Preparation**

- LPIC-1 Exam 101
- LPIC-1 Exam 102
- LPIC Practice Tests
- Command Review
- Configuration Review
- Troubleshooting Exercises

### **3. Practical Scenarios**

- User Management Scenarios
- Permission Scenarios
- Package Management Scenarios
- Boot Troubleshooting
- Process Management Scenarios
- Networking Scenarios
- Storage Scenarios
- Shell Scripting Scenarios

## **فاز ۱۲: Linux Administration**

### **1. System Administration**

- Linux Administration Fundamentals
- System Configuration
- User Administration
- Group Administration
- Service Administration
- Package Administration
- System Maintenance

### **2. Service Management**

- Service Configuration
- Service Startup
- Service Shutdown
- Service Dependencies
- Service Troubleshooting
- Custom systemd Services

### **3. Backup**

- Backup Fundamentals
- Full Backup
- Incremental Backup
- Differential Backup
- File Backup
- System Backup
- Backup Tools
- Backup Automation
- Backup Verification

### **4. Recovery**

- Recovery Fundamentals
- File Recovery
- Filesystem Recovery
- Boot Recovery
- System Recovery
- Disaster Recovery
- Recovery Testing

### **5. Troubleshooting**

- Troubleshooting Methodology
- Boot Troubleshooting
- Kernel Troubleshooting
- Process Troubleshooting
- Memory Troubleshooting
- Storage Troubleshooting
- Network Troubleshooting
- Service Troubleshooting
- Log Analysis

### **6. Performance Tuning**

- Performance Analysis
- CPU Performance
- Memory Performance
- Disk Performance
- I/O Performance
- Network Performance
- Resource Optimization
- Bottleneck Analysis

## **فاز ۱۳: DevOps Linux**

### **1. Linux Isolation Fundamentals**

- Process Isolation
- Resource Isolation
- Namespace Fundamentals
- cgroups Fundamentals
- Linux Namespaces
- PID Namespace
- Network Namespace
- Mount Namespace
- UTS Namespace
- IPC Namespace
- User Namespace
- cgroups v1
- cgroups v2
- Resource Limits
- CPU Limits
- Memory Limits
- I/O Limits

### **2. Containerization**

- Container Fundamentals
- Container Architecture
- Container Isolation
- Container Runtime
- OCI
- OCI Runtime Specification
- Container Images
- Container Layers
- Container Filesystems
- Container Networking
- Container Storage

### **3. Docker**

- Docker Architecture
- Docker Engine
- Docker Daemon
- Docker Client
- Docker Images
- Docker Containers
- Docker Registry
- Docker Hub
- Dockerfile
- Docker Build
- Docker Run
- Docker Exec
- Docker Logs
- Docker Inspect
- Docker Volumes
- Docker Bind Mounts
- Docker Networks
- Docker Bridge Network
- Docker Host Network
- Docker Port Mapping
- Docker Environment Variables
- Docker Resource Limits
- Docker Security

### **4. Docker Compose**

- Docker Compose
- Compose Architecture
- Compose YAML
- Services
- Networks
- Volumes
- Environment Configuration
- Service Dependencies
- Health Checks
- Multi-Container Applications
- Compose Lifecycle

### **5. Container Runtime**

- Containerd
- runc
- CRI
- OCI
- Container Runtime Architecture
- Runtime Lifecycle
- Container Runtime Security

### **6. Kubernetes Foundations**

- Kubernetes Fundamentals
- Kubernetes Architecture
- Control Plane
- Worker Node
- API Server
- Scheduler
- Controller Manager
- etcd
- Kubelet
- Kube-proxy
- Pod
- Deployment
- ReplicaSet
- Service
- ConfigMap
- Secret
- Namespace
- Persistent Volume
- Persistent Volume Claim
- Ingress
- Container Networking
- Kubernetes Networking
- Kubernetes Storage
- Kubernetes CLI (`kubectl`)

## **فاز ۱۴: Linux Security**

### **1. SSH Security**

- SSH Architecture
- SSH Authentication
- SSH Keys
- SSH Key Permissions
- SSH Configuration
- SSH Hardening
- SSH Access Control
- Root Login Restrictions
- Password Authentication Restrictions

### **2. Mandatory Access Control**

- MAC
- DAC
- SELinux
- SELinux Architecture
- SELinux Modes
- SELinux Contexts
- SELinux Policies
- SELinux Troubleshooting
- AppArmor
- AppArmor Profiles
- AppArmor Modes
- AppArmor Troubleshooting

### **3. Linux Capabilities**

- Linux Capabilities
- Capability Model
- Process Capabilities
- File Capabilities
- Effective Capabilities
- Permitted Capabilities
- Inheritable Capabilities
- Ambient Capabilities
- `getcap`
- `setcap`

### **4. Auditing**

- Linux Auditing
- Audit Framework
- auditd
- Audit Rules
- Audit Logs
- Security Event Monitoring
- System Activity Auditing

### **5. Firewall**

- Firewall Fundamentals
- Packet Filtering
- Stateful Firewall
- Stateless Firewall
- Netfilter
- iptables
- nftables
- Firewall Rules
- Firewall Chains
- Firewall Policies
- Firewall Troubleshooting

### **6. System Hardening**

- Linux Security Fundamentals
- Attack Surface
- Service Hardening
- Kernel Hardening
- User Security
- Permission Hardening
- Network Hardening
- Filesystem Security
- Secure Configuration
- Security Auditing

## **فاز ۱۵: Advanced Linux**

### **1. Kernel Modules**

- Kernel Module Fundamentals
- Kernel Module Architecture
- Loadable Kernel Modules
- Module Loading
- Module Unloading
- `lsmod`
- `modprobe`
- `insmod`
- `rmmod`
- `modinfo`
- Module Dependencies
- Module Parameters
- Module Configuration
- Kernel Module Troubleshooting

### **2. Kernel Compilation**

- Linux Kernel Source
- Kernel Configuration
- Kernel Build System
- Kconfig
- Make
- Kernel Compilation
- Kernel Installation
- Kernel Modules Installation
- Custom Kernel
- Kernel Boot Configuration
- Kernel Upgrade
- Kernel Rollback

### **3. eBPF**

- eBPF Fundamentals
- eBPF Architecture
- eBPF Virtual Machine
- eBPF Programs
- eBPF Maps
- eBPF Verifier
- eBPF Helpers
- eBPF Hooks
- XDP
- BPF Tools
- eBPF Observability
- eBPF Networking (مقدماتی)

### **4. Performance Analysis**

- Performance Analysis Fundamentals
- CPU Profiling
- Memory Profiling
- I/O Profiling
- Network Profiling
- System Bottleneck Analysis
- `perf`
- Flame Graphs
- System Tracing
- Kernel Tracing
- Performance Optimization

### **5. Advanced Debugging**

- Kernel Debugging
- Kernel Panic Analysis
- Oops Analysis
- Crash Dump
- Core Dump
- `gdb`
- `strace`
- `ltrace`
- `ftrace`
- `trace-cmd`
- `dmesg` Analysis
- Debug Symbols
- Advanced System Troubleshooting

# **پایان مسیر**

# **Linux Engineering**

**از User Space تا Kernel Space**

۱۵ فاز یادگیری، از مبانی تا مهندسی پیشرفته لینوکس

# **۱۵**

فاز اصلی

# **۵**

حوزه پایانی پیشرفته و عملیاتی

# **۱**

مسیر یکپارچه

## **یک نکته مهم درباره اعتبار این نسخه**

این فهرست، نسخه تفصیلی و یکپارچه‌شده برای مطالعه است. سرفصل‌های نسخه مرجع ۱۵ فازی حفظ شده‌اند و بعضی موارد برای اینکه به چک‌لیست قابل پیگیری تبدیل شوند، به زیرموضوع‌های کوچک‌تر شکسته شده‌اند.

مواردی که به‌صورت تفصیلی‌تر اضافه شده‌اند، لزوماً جزو متن اولیه رودمپ نبودند؛ بنابراین این نسخه را باید **نسخه تفصیلی پیشنهادی بر پایه رودمپ مرجع** در نظر گرفت، نه رونویسی کلمه‌به‌کلمه از فایل اصلی.

پیشنهادم این است که این نسخه را به‌عنوان چک‌لیست مادر نگه داریم و هنگام پیشرفت، فقط وضعیت آیتم‌ها را تغییر بدهیم. ترتیب ۱۵ فاز هم بدون توافق خودمان تغییر نکند.