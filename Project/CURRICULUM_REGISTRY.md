# CURRICULUM_REGISTRY.md

# Linux Engineering: Complete Study Series
## Curriculum Registry (قفل برنامه درسی)

- **تاریخ ایجاد:** 2026-11-30
- **منبع مرجع (Authoritative Source):** `MASTER_CHECKLIST.md` (SHA-256: `36dc59d9b92a2f592ceaeef1315530b7e3fb48ad8c95bf67eda70f44f662e5b4`)
- **منبع تاریخی:** `ORIGINAL_ROADMAP.md` (SHA-256: `b0120428358a85221f68e76a5edb24e42c6386093de495687ec14b59c04503e2`)
- **وضعیت رجیستری:** `DRAFT_PENDING_OWNER_APPROVAL`
- **هیچ محتوای آموزشی‌ای تولید نشده است.**

## ۱. قواعد شناسه‌گذاری (ID Scheme)

| سطح | قالب | مثال |
|---|---|---|
| فاز (Phase) | `Pxx` | `P01` |
| بخش (Section) | `Pxx-yy` | `P01-03` |
| موضوع (Topic) | `Pxx-yy-zz` | `P01-03-07` |
| Supplementary (پیشنهادی، خارج از چک‌لیست) | `Pxx-yy-Szz` | هنوز هیچ موردی ثبت نشده |

- شماره‌گذاری بر اساس **ترتیب دقیق** `MASTER_CHECKLIST.md` است و پس از تأیید **دائمی (permanent)** است.
- شناسه هرگز دوباره استفاده یا جابه‌جا نمی‌شود؛ در صورت حذف یا ادغام مصوب، شناسه با وضعیت `RETIRED` باقی می‌ماند.
- عبارت موضوع‌ها دقیقاً مطابق متن چک‌لیست (Original checklist wording) نگه داشته شده است.
- نام بخش ۱.۹ در فایل منبع شامل entity های HTML (`&#x20;`) بود؛ فقط در عنوان بخش پاک‌سازی شد و متن هیچ موضوعی تغییر نکرد.

## ۲. خلاصه آماری

| فاز | عنوان | Volume | بخش‌ها | موضوع‌ها |
|---|---|---|---|---|
| P01 | Linux Internals | V01 | 11 | 113 |
| P02 | Boot Process | V02 | 6 | 39 |
| P03 | Signals & Process Management | V03 | 4 | 41 |
| P04 | Users & Permissions | V04 | 4 | 52 |
| P05 | Package Management | V05 | 5 | 61 |
| P06 | systemd | V06 | 4 | 39 |
| P07 | Logging & Monitoring | V07 | 3 | 34 |
| P08 | Networking | V08 | 6 | 73 |
| P09 | Storage | V09 | 7 | 73 |
| P10 | Bash & Shell Scripting | V10 | 9 | 81 |
| P11 | LPIC-1 Review | V11 | 3 | 25 |
| P12 | Linux Administration | V12 | 6 | 46 |
| P13 | DevOps Linux | V13 | 6 | 93 |
| P14 | Linux Security | V14 | 6 | 59 |
| P15 | Advanced Linux | V15 | 5 | 62 |
| **جمع** | | | **85** | **891** |

- Supplementary Topics: **0**
- همه موضوع‌ها: `NOT_STARTED`

## ۳. وضعیت‌ها

`NOT_STARTED` · `PLANNED` · `IN_PROGRESS` · `WRITTEN` · `REVIEW_REQUIRED` · `AUDIT_PASSED` · `FINALIZED`

> پیشرفت قبلی ثبت‌شده در `ORIGINAL_ROADMAP.md` (علامت ✅) در این رجیستری **اعمال نشده** است؛ طبق قانون «بدون شواهد، وضعیت تکمیل ثبت نشود». این ادعاها در `PROJECT_STATE.md` به‌عنوان `LEGACY_CLAIM_UNVERIFIED` نگهداری می‌شوند.

## ۴. رجیستری کامل

### P01 — فاز ۱: Linux Internals

**Volume:** V01 — Linux Internals

#### P01-01 — تاریخچه و فلسفه Linux

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P01-01-01 | Unix | V01 | NOT_STARTED |
| P01-01-02 | GNU | V01 | NOT_STARTED |
| P01-01-03 | Linux Kernel | V01 | NOT_STARTED |
| P01-01-04 | GNU/Linux | V01 | NOT_STARTED |
| P01-01-05 | POSIX | V01 | NOT_STARTED |
| P01-01-06 | Everything is a File | V01 | NOT_STARTED |

#### P01-02 — معماری Linux

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P01-02-01 | Operating System Architecture | V01 | NOT_STARTED |
| P01-02-02 | User Space | V01 | NOT_STARTED |
| P01-02-03 | Kernel Space | V01 | NOT_STARTED |
| P01-02-04 | System Call | V01 | NOT_STARTED |
| P01-02-05 | libc | V01 | NOT_STARTED |
| P01-02-06 | Shell | V01 | NOT_STARTED |
| P01-02-07 | Boot (مقدماتی) | V01 | NOT_STARTED |

#### P01-03 — Process

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P01-03-01 | Program | V01 | NOT_STARTED |
| P01-03-02 | Process | V01 | NOT_STARTED |
| P01-03-03 | Thread | V01 | NOT_STARTED |
| P01-03-04 | PID | V01 | NOT_STARTED |
| P01-03-05 | PPID | V01 | NOT_STARTED |
| P01-03-06 | Process Tree | V01 | NOT_STARTED |
| P01-03-07 | `fork()` | V01 | NOT_STARTED |
| P01-03-08 | `exec()` | V01 | NOT_STARTED |
| P01-03-09 | `execve()` | V01 | NOT_STARTED |
| P01-03-10 | Wait | V01 | NOT_STARTED |
| P01-03-11 | `wait()` | V01 | NOT_STARTED |
| P01-03-12 | `waitpid()` | V01 | NOT_STARTED |
| P01-03-13 | Zombie Process | V01 | NOT_STARTED |
| P01-03-14 | Orphan Process | V01 | NOT_STARTED |

#### P01-04 — Memory Management

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P01-04-01 | Physical Memory | V01 | NOT_STARTED |
| P01-04-02 | Virtual Memory | V01 | NOT_STARTED |
| P01-04-03 | MMU | V01 | NOT_STARTED |
| P01-04-04 | Address Space | V01 | NOT_STARTED |
| P01-04-05 | Virtual Address | V01 | NOT_STARTED |
| P01-04-06 | Physical Address | V01 | NOT_STARTED |
| P01-04-07 | Memory Page | V01 | NOT_STARTED |
| P01-04-08 | Page Table | V01 | NOT_STARTED |
| P01-04-09 | Stack | V01 | NOT_STARTED |
| P01-04-10 | Heap | V01 | NOT_STARTED |
| P01-04-11 | Data Segment | V01 | NOT_STARTED |
| P01-04-12 | BSS Segment | V01 | NOT_STARTED |
| P01-04-13 | Text Segment | V01 | NOT_STARTED |
| P01-04-14 | Segmentation Fault | V01 | NOT_STARTED |
| P01-04-15 | `mmap()` | V01 | NOT_STARTED |

#### P01-05 — File System

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P01-05-01 | File System | V01 | NOT_STARTED |
| P01-05-02 | File System Structure | V01 | NOT_STARTED |
| P01-05-03 | Superblock | V01 | NOT_STARTED |
| P01-05-04 | Block | V01 | NOT_STARTED |
| P01-05-05 | Inode | V01 | NOT_STARTED |
| P01-05-06 | Directory | V01 | NOT_STARTED |
| P01-05-07 | Metadata | V01 | NOT_STARTED |
| P01-05-08 | Hard Link | V01 | NOT_STARTED |
| P01-05-09 | Symbolic Link | V01 | NOT_STARTED |
| P01-05-10 | File System Boundaries | V01 | NOT_STARTED |
| P01-05-11 | `mv` داخل یک File System | V01 | NOT_STARTED |
| P01-05-12 | `mv` بین دو File System | V01 | NOT_STARTED |

#### P01-06 — File I/O

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P01-06-01 | File Descriptor | V01 | NOT_STARTED |
| P01-06-02 | File Descriptor Table | V01 | NOT_STARTED |
| P01-06-03 | stdin | V01 | NOT_STARTED |
| P01-06-04 | stdout | V01 | NOT_STARTED |
| P01-06-05 | stderr | V01 | NOT_STARTED |
| P01-06-06 | `open()` | V01 | NOT_STARTED |
| P01-06-07 | `read()` | V01 | NOT_STARTED |
| P01-06-08 | `write()` | V01 | NOT_STARTED |
| P01-06-09 | `close()` | V01 | NOT_STARTED |
| P01-06-10 | File Offset | V01 | NOT_STARTED |
| P01-06-11 | `dup()` | V01 | NOT_STARTED |
| P01-06-12 | `dup2()` | V01 | NOT_STARTED |
| P01-06-13 | Redirection | V01 | NOT_STARTED |
| P01-06-14 | Anonymous Pipe | V01 | NOT_STARTED |
| P01-06-15 | Pipe Buffer | V01 | NOT_STARTED |
| P01-06-16 | Blocking I/O | V01 | NOT_STARTED |
| P01-06-17 | `SIGPIPE` | V01 | NOT_STARTED |
| P01-06-18 | Named Pipe (FIFO) | V01 | NOT_STARTED |

#### P01-07 — Device Layer

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P01-07-01 | Device Driver | V01 | NOT_STARTED |
| P01-07-02 | `/dev` | V01 | NOT_STARTED |
| P01-07-03 | `/dev/null` | V01 | NOT_STARTED |
| P01-07-04 | Character Device | V01 | NOT_STARTED |
| P01-07-05 | Block Device | V01 | NOT_STARTED |
| P01-07-06 | Major Number | V01 | NOT_STARTED |
| P01-07-07 | Minor Number | V01 | NOT_STARTED |
| P01-07-08 | Device Number | V01 | NOT_STARTED |
| P01-07-09 | `mknod` | V01 | NOT_STARTED |
| P01-07-10 | TTY | V01 | NOT_STARTED |
| P01-07-11 | PTY | V01 | NOT_STARTED |
| P01-07-12 | Pseudo Terminal | V01 | NOT_STARTED |

#### P01-08 — Virtual File System (VFS)

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P01-08-01 | VFS | V01 | NOT_STARTED |
| P01-08-02 | VFS Architecture | V01 | NOT_STARTED |
| P01-08-03 | File Operations | V01 | NOT_STARTED |
| P01-08-04 | `struct file` | V01 | NOT_STARTED |
| P01-08-05 | `struct inode` | V01 | NOT_STARTED |
| P01-08-06 | `struct dentry` | V01 | NOT_STARTED |
| P01-08-07 | Dentry | V01 | NOT_STARTED |
| P01-08-08 | Path Lookup | V01 | NOT_STARTED |
| P01-08-09 | Mount | V01 | NOT_STARTED |
| P01-08-10 | Mount Point | V01 | NOT_STARTED |
| P01-08-11 | Bind Mount | V01 | NOT_STARTED |

#### P01-09 — `/proc` و `/sys`

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P01-09-01 | procfs | V01 | NOT_STARTED |
| P01-09-02 | sysfs | V01 | NOT_STARTED |
| P01-09-03 | udev | V01 | NOT_STARTED |
| P01-09-04 | Kernel Information | V01 | NOT_STARTED |
| P01-09-05 | Process Information | V01 | NOT_STARTED |

#### P01-10 — I/O Stack

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P01-10-01 | I/O Architecture | V01 | NOT_STARTED |
| P01-10-02 | Page Cache | V01 | NOT_STARTED |
| P01-10-03 | Buffer Cache | V01 | NOT_STARTED |
| P01-10-04 | Block Layer | V01 | NOT_STARTED |
| P01-10-05 | I/O Scheduler | V01 | NOT_STARTED |

#### P01-11 — جمع‌بندی Linux Internals

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P01-11-01 | نقشه ذهنی کل Kernel | V01 | NOT_STARTED |
| P01-11-02 | ارتباط User Space و Kernel Space | V01 | NOT_STARTED |
| P01-11-03 | ارتباط Process و Memory | V01 | NOT_STARTED |
| P01-11-04 | ارتباط File System و VFS | V01 | NOT_STARTED |
| P01-11-05 | ارتباط Device و Device Driver | V01 | NOT_STARTED |
| P01-11-06 | ارتباط File I/O و Kernel | V01 | NOT_STARTED |
| P01-11-07 | ارتباط I/O Stack با Storage | V01 | NOT_STARTED |
| P01-11-08 | آزمایشگاه جامع Linux Internals | V01 | NOT_STARTED |

### P02 — فاز ۲: Boot Process

**Volume:** V02 — Boot Process

#### P02-01 — Firmware

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P02-01-01 | BIOS | V02 | NOT_STARTED |
| P02-01-02 | UEFI | V02 | NOT_STARTED |
| P02-01-03 | تفاوت BIOS و UEFI | V02 | NOT_STARTED |
| P02-01-04 | POST | V02 | NOT_STARTED |
| P02-01-05 | Boot Device | V02 | NOT_STARTED |
| P02-01-06 | Firmware Boot Order | V02 | NOT_STARTED |

#### P02-02 — Bootloader

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P02-02-01 | Bootloader | V02 | NOT_STARTED |
| P02-02-02 | GRUB | V02 | NOT_STARTED |
| P02-02-03 | GRUB Configuration | V02 | NOT_STARTED |
| P02-02-04 | GRUB Menu | V02 | NOT_STARTED |
| P02-02-05 | Kernel Parameters | V02 | NOT_STARTED |
| P02-02-06 | Boot Entries | V02 | NOT_STARTED |

#### P02-03 — Kernel Loading

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P02-03-01 | Linux Kernel Loading | V02 | NOT_STARTED |
| P02-03-02 | Kernel Image | V02 | NOT_STARTED |
| P02-03-03 | Kernel Parameters | V02 | NOT_STARTED |
| P02-03-04 | Kernel Initialization | V02 | NOT_STARTED |
| P02-03-05 | Hardware Initialization | V02 | NOT_STARTED |
| P02-03-06 | Driver Initialization | V02 | NOT_STARTED |

#### P02-04 — initramfs

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P02-04-01 | initramfs | V02 | NOT_STARTED |
| P02-04-02 | initrd | V02 | NOT_STARTED |
| P02-04-03 | تفاوت initramfs و initrd | V02 | NOT_STARTED |
| P02-04-04 | Initial Root Filesystem | V02 | NOT_STARTED |
| P02-04-05 | Early Userspace | V02 | NOT_STARTED |
| P02-04-06 | Loading Kernel Modules | V02 | NOT_STARTED |
| P02-04-07 | Root Filesystem Discovery | V02 | NOT_STARTED |
| P02-04-08 | Root Filesystem Mounting | V02 | NOT_STARTED |
| P02-04-09 | Switch Root | V02 | NOT_STARTED |
| P02-04-10 | initramfs Troubleshooting | V02 | NOT_STARTED |

#### P02-05 — Init System

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P02-05-01 | PID 1 | V02 | NOT_STARTED |
| P02-05-02 | Init Process | V02 | NOT_STARTED |
| P02-05-03 | systemd Initialization | V02 | NOT_STARTED |
| P02-05-04 | System Initialization | V02 | NOT_STARTED |
| P02-05-05 | Userspace Startup | V02 | NOT_STARTED |

#### P02-06 — Startup

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P02-06-01 | systemd Targets | V02 | NOT_STARTED |
| P02-06-02 | Default Target | V02 | NOT_STARTED |
| P02-06-03 | Service Startup | V02 | NOT_STARTED |
| P02-06-04 | Boot Sequence | V02 | NOT_STARTED |
| P02-06-05 | Boot Troubleshooting | V02 | NOT_STARTED |
| P02-06-06 | Boot Time Analysis | V02 | NOT_STARTED |

### P03 — فاز ۳: Signals & Process Management

**Volume:** V03 — Signals & Process Management

#### P03-01 — Signals

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P03-01-01 | Signal Concept | V03 | NOT_STARTED |
| P03-01-02 | Signal Generation | V03 | NOT_STARTED |
| P03-01-03 | Signal Delivery | V03 | NOT_STARTED |
| P03-01-04 | Signal Handling | V03 | NOT_STARTED |
| P03-01-05 | Default Signal Actions | V03 | NOT_STARTED |
| P03-01-06 | Signal Handler | V03 | NOT_STARTED |
| P03-01-07 | Signal Mask | V03 | NOT_STARTED |
| P03-01-08 | Pending Signals | V03 | NOT_STARTED |
| P03-01-09 | `SIGTERM` | V03 | NOT_STARTED |
| P03-01-10 | `SIGKILL` | V03 | NOT_STARTED |
| P03-01-11 | `SIGINT` | V03 | NOT_STARTED |
| P03-01-12 | `SIGHUP` | V03 | NOT_STARTED |
| P03-01-13 | `SIGSTOP` | V03 | NOT_STARTED |
| P03-01-14 | `SIGCONT` | V03 | NOT_STARTED |
| P03-01-15 | `SIGCHLD` | V03 | NOT_STARTED |
| P03-01-16 | `SIGPIPE` | V03 | NOT_STARTED |

#### P03-02 — Process Control

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P03-02-01 | `kill` | V03 | NOT_STARTED |
| P03-02-02 | `pkill` | V03 | NOT_STARTED |
| P03-02-03 | `killall` | V03 | NOT_STARTED |
| P03-02-04 | `nohup` | V03 | NOT_STARTED |
| P03-02-05 | Process Termination | V03 | NOT_STARTED |
| P03-02-06 | Process Suspension | V03 | NOT_STARTED |
| P03-02-07 | Process Resumption | V03 | NOT_STARTED |

#### P03-03 — Job Control

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P03-03-01 | Job | V03 | NOT_STARTED |
| P03-03-02 | Job Control | V03 | NOT_STARTED |
| P03-03-03 | Foreground Process | V03 | NOT_STARTED |
| P03-03-04 | Background Process | V03 | NOT_STARTED |
| P03-03-05 | `&` | V03 | NOT_STARTED |
| P03-03-06 | `jobs` | V03 | NOT_STARTED |
| P03-03-07 | `bg` | V03 | NOT_STARTED |
| P03-03-08 | `fg` | V03 | NOT_STARTED |
| P03-03-09 | `disown` | V03 | NOT_STARTED |
| P03-03-10 | Terminal Job Control | V03 | NOT_STARTED |

#### P03-04 — Process Scheduling

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P03-04-01 | Scheduler | V03 | NOT_STARTED |
| P03-04-02 | CPU Scheduling | V03 | NOT_STARTED |
| P03-04-03 | Scheduling Classes | V03 | NOT_STARTED |
| P03-04-04 | Process Priority | V03 | NOT_STARTED |
| P03-04-05 | nice | V03 | NOT_STARTED |
| P03-04-06 | renice | V03 | NOT_STARTED |
| P03-04-07 | Context Switching | V03 | NOT_STARTED |
| P03-04-08 | CPU Time | V03 | NOT_STARTED |

### P04 — فاز ۴: Users & Permissions

**Volume:** V04 — Users & Permissions

#### P04-01 — User Management

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P04-01-01 | User | V04 | NOT_STARTED |
| P04-01-02 | Group | V04 | NOT_STARTED |
| P04-01-03 | UID | V04 | NOT_STARTED |
| P04-01-04 | GID | V04 | NOT_STARTED |
| P04-01-05 | Root User | V04 | NOT_STARTED |
| P04-01-06 | System User | V04 | NOT_STARTED |
| P04-01-07 | Regular User | V04 | NOT_STARTED |
| P04-01-08 | `/etc/passwd` | V04 | NOT_STARTED |
| P04-01-09 | `/etc/shadow` | V04 | NOT_STARTED |
| P04-01-10 | `/etc/group` | V04 | NOT_STARTED |
| P04-01-11 | `/etc/gshadow` | V04 | NOT_STARTED |
| P04-01-12 | `/etc/skel` | V04 | NOT_STARTED |
| P04-01-13 | `useradd` | V04 | NOT_STARTED |
| P04-01-14 | `usermod` | V04 | NOT_STARTED |
| P04-01-15 | `userdel` | V04 | NOT_STARTED |
| P04-01-16 | `groupadd` | V04 | NOT_STARTED |
| P04-01-17 | `groupmod` | V04 | NOT_STARTED |
| P04-01-18 | `groupdel` | V04 | NOT_STARTED |
| P04-01-19 | `passwd` | V04 | NOT_STARTED |
| P04-01-20 | `id` | V04 | NOT_STARTED |
| P04-01-21 | `groups` | V04 | NOT_STARTED |
| P04-01-22 | `su` | V04 | NOT_STARTED |
| P04-01-23 | `sudo` | V04 | NOT_STARTED |

#### P04-02 — Permissions

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P04-02-01 | File Permissions | V04 | NOT_STARTED |
| P04-02-02 | Read Permission | V04 | NOT_STARTED |
| P04-02-03 | Write Permission | V04 | NOT_STARTED |
| P04-02-04 | Execute Permission | V04 | NOT_STARTED |
| P04-02-05 | Owner | V04 | NOT_STARTED |
| P04-02-06 | Group | V04 | NOT_STARTED |
| P04-02-07 | Others | V04 | NOT_STARTED |
| P04-02-08 | Numeric Permissions | V04 | NOT_STARTED |
| P04-02-09 | Symbolic Permissions | V04 | NOT_STARTED |
| P04-02-10 | `chmod` | V04 | NOT_STARTED |
| P04-02-11 | `chown` | V04 | NOT_STARTED |
| P04-02-12 | `chgrp` | V04 | NOT_STARTED |
| P04-02-13 | `umask` | V04 | NOT_STARTED |
| P04-02-14 | Default Permissions | V04 | NOT_STARTED |

#### P04-03 — Advanced Permissions

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P04-03-01 | ACL | V04 | NOT_STARTED |
| P04-03-02 | Access ACL | V04 | NOT_STARTED |
| P04-03-03 | Default ACL | V04 | NOT_STARTED |
| P04-03-04 | `getfacl` | V04 | NOT_STARTED |
| P04-03-05 | `setfacl` | V04 | NOT_STARTED |
| P04-03-06 | SUID | V04 | NOT_STARTED |
| P04-03-07 | SGID | V04 | NOT_STARTED |
| P04-03-08 | Sticky Bit | V04 | NOT_STARTED |
| P04-03-09 | Special Permissions | V04 | NOT_STARTED |

#### P04-04 — Authentication

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P04-04-01 | Authentication | V04 | NOT_STARTED |
| P04-04-02 | Authorization | V04 | NOT_STARTED |
| P04-04-03 | PAM | V04 | NOT_STARTED |
| P04-04-04 | PAM Configuration | V04 | NOT_STARTED |
| P04-04-05 | PAM Modules | V04 | NOT_STARTED |
| P04-04-06 | Login Authentication | V04 | NOT_STARTED |

### P05 — فاز ۵: Package Management

**Volume:** V05 — Package Management

#### P05-01 — Package Fundamentals

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P05-01-01 | Package | V05 | NOT_STARTED |
| P05-01-02 | Package Format | V05 | NOT_STARTED |
| P05-01-03 | Package Metadata | V05 | NOT_STARTED |
| P05-01-04 | Package Repository | V05 | NOT_STARTED |
| P05-01-05 | Repository Configuration | V05 | NOT_STARTED |
| P05-01-06 | Package Dependency | V05 | NOT_STARTED |
| P05-01-07 | Dependency Resolution | V05 | NOT_STARTED |
| P05-01-08 | Package Installation | V05 | NOT_STARTED |
| P05-01-09 | Package Removal | V05 | NOT_STARTED |
| P05-01-10 | Package Upgrade | V05 | NOT_STARTED |
| P05-01-11 | Package Verification | V05 | NOT_STARTED |
| P05-01-12 | Package Signature | V05 | NOT_STARTED |
| P05-01-13 | Package Cache | V05 | NOT_STARTED |

#### P05-02 — Debian Package Management

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P05-02-01 | DEB | V05 | NOT_STARTED |
| P05-02-02 | APT | V05 | NOT_STARTED |
| P05-02-03 | DPKG | V05 | NOT_STARTED |
| P05-02-04 | `/etc/apt/sources.list` | V05 | NOT_STARTED |
| P05-02-05 | APT Repository | V05 | NOT_STARTED |
| P05-02-06 | `apt update` | V05 | NOT_STARTED |
| P05-02-07 | `apt upgrade` | V05 | NOT_STARTED |
| P05-02-08 | `apt install` | V05 | NOT_STARTED |
| P05-02-09 | `apt remove` | V05 | NOT_STARTED |
| P05-02-10 | `apt purge` | V05 | NOT_STARTED |
| P05-02-11 | `apt autoremove` | V05 | NOT_STARTED |
| P05-02-12 | `dpkg -i` | V05 | NOT_STARTED |
| P05-02-13 | `dpkg -l` | V05 | NOT_STARTED |
| P05-02-14 | `dpkg -r` | V05 | NOT_STARTED |
| P05-02-15 | `apt-cache` | V05 | NOT_STARTED |

#### P05-03 — Arch Package Management

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P05-03-01 | Pacman | V05 | NOT_STARTED |
| P05-03-02 | Pacman Configuration | V05 | NOT_STARTED |
| P05-03-03 | Repository Management | V05 | NOT_STARTED |
| P05-03-04 | Mirrorlist | V05 | NOT_STARTED |
| P05-03-05 | `pacman -S` | V05 | NOT_STARTED |
| P05-03-06 | `pacman -R` | V05 | NOT_STARTED |
| P05-03-07 | `pacman -U` | V05 | NOT_STARTED |
| P05-03-08 | `pacman -Q` | V05 | NOT_STARTED |
| P05-03-09 | `pacman -Syu` | V05 | NOT_STARTED |
| P05-03-10 | Package Cache | V05 | NOT_STARTED |
| P05-03-11 | Package Database | V05 | NOT_STARTED |
| P05-03-12 | AUR | V05 | NOT_STARTED |
| P05-03-13 | PKGBUILD | V05 | NOT_STARTED |
| P05-03-14 | Build Tools | V05 | NOT_STARTED |

#### P05-04 — Red Hat Package Management

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P05-04-01 | RPM | V05 | NOT_STARTED |
| P05-04-02 | DNF | V05 | NOT_STARTED |
| P05-04-03 | RPM Package Format | V05 | NOT_STARTED |
| P05-04-04 | Repository Configuration | V05 | NOT_STARTED |
| P05-04-05 | `rpm` | V05 | NOT_STARTED |
| P05-04-06 | `dnf install` | V05 | NOT_STARTED |
| P05-04-07 | `dnf remove` | V05 | NOT_STARTED |
| P05-04-08 | `dnf update` | V05 | NOT_STARTED |
| P05-04-09 | `dnf search` | V05 | NOT_STARTED |
| P05-04-10 | `dnf info` | V05 | NOT_STARTED |

#### P05-05 — Build From Source

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P05-05-01 | Source Code Distribution | V05 | NOT_STARTED |
| P05-05-02 | Build Dependencies | V05 | NOT_STARTED |
| P05-05-03 | Configure | V05 | NOT_STARTED |
| P05-05-04 | Make | V05 | NOT_STARTED |
| P05-05-05 | Make Install | V05 | NOT_STARTED |
| P05-05-06 | Compiler | V05 | NOT_STARTED |
| P05-05-07 | Build System | V05 | NOT_STARTED |
| P05-05-08 | Installation Prefix | V05 | NOT_STARTED |
| P05-05-09 | Uninstallation of Source Packages | V05 | NOT_STARTED |

### P06 — فاز ۶: systemd

**Volume:** V06 — systemd

#### P06-01 — systemd Fundamentals

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P06-01-01 | systemd Architecture | V06 | NOT_STARTED |
| P06-01-02 | PID 1 | V06 | NOT_STARTED |
| P06-01-03 | Unit | V06 | NOT_STARTED |
| P06-01-04 | Unit Types | V06 | NOT_STARTED |
| P06-01-05 | Unit Files | V06 | NOT_STARTED |
| P06-01-06 | Unit Configuration | V06 | NOT_STARTED |
| P06-01-07 | Unit Dependencies | V06 | NOT_STARTED |
| P06-01-08 | Unit Relationships | V06 | NOT_STARTED |

#### P06-02 — Services

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P06-02-01 | Service Unit | V06 | NOT_STARTED |
| P06-02-02 | Service Lifecycle | V06 | NOT_STARTED |
| P06-02-03 | `systemctl` | V06 | NOT_STARTED |
| P06-02-04 | `start` | V06 | NOT_STARTED |
| P06-02-05 | `stop` | V06 | NOT_STARTED |
| P06-02-06 | `restart` | V06 | NOT_STARTED |
| P06-02-07 | `reload` | V06 | NOT_STARTED |
| P06-02-08 | `enable` | V06 | NOT_STARTED |
| P06-02-09 | `disable` | V06 | NOT_STARTED |
| P06-02-10 | `status` | V06 | NOT_STARTED |
| P06-02-11 | `mask` | V06 | NOT_STARTED |
| P06-02-12 | `unmask` | V06 | NOT_STARTED |

#### P06-03 — Other Units

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P06-03-01 | Timer Unit | V06 | NOT_STARTED |
| P06-03-02 | Target Unit | V06 | NOT_STARTED |
| P06-03-03 | Socket Unit | V06 | NOT_STARTED |
| P06-03-04 | Mount Unit | V06 | NOT_STARTED |
| P06-03-05 | Automount Unit | V06 | NOT_STARTED |
| P06-03-06 | Path Unit | V06 | NOT_STARTED |
| P06-03-07 | Device Unit | V06 | NOT_STARTED |

#### P06-04 — Advanced systemd

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P06-04-01 | Socket Activation | V06 | NOT_STARTED |
| P06-04-02 | Unit Dependencies | V06 | NOT_STARTED |
| P06-04-03 | Wants | V06 | NOT_STARTED |
| P06-04-04 | Requires | V06 | NOT_STARTED |
| P06-04-05 | After | V06 | NOT_STARTED |
| P06-04-06 | Before | V06 | NOT_STARTED |
| P06-04-07 | Drop-in Configuration | V06 | NOT_STARTED |
| P06-04-08 | Systemd Environment | V06 | NOT_STARTED |
| P06-04-09 | Systemd Journal | V06 | NOT_STARTED |
| P06-04-10 | `systemd-analyze` | V06 | NOT_STARTED |
| P06-04-11 | `systemd-analyze blame` | V06 | NOT_STARTED |
| P06-04-12 | `systemd-analyze critical-chain` | V06 | NOT_STARTED |

### P07 — فاز ۷: Logging & Monitoring

**Volume:** V07 — Logging & Monitoring

#### P07-01 — Logging

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P07-01-01 | Logging Fundamentals | V07 | NOT_STARTED |
| P07-01-02 | System Logs | V07 | NOT_STARTED |
| P07-01-03 | `/var/log` | V07 | NOT_STARTED |
| P07-01-04 | Log Files | V07 | NOT_STARTED |
| P07-01-05 | Log Rotation | V07 | NOT_STARTED |
| P07-01-06 | logrotate | V07 | NOT_STARTED |
| P07-01-07 | rsyslog | V07 | NOT_STARTED |
| P07-01-08 | syslog | V07 | NOT_STARTED |
| P07-01-09 | Log Levels | V07 | NOT_STARTED |
| P07-01-10 | Kernel Logs | V07 | NOT_STARTED |
| P07-01-11 | `dmesg` | V07 | NOT_STARTED |
| P07-01-12 | Journal | V07 | NOT_STARTED |
| P07-01-13 | `journalctl` | V07 | NOT_STARTED |
| P07-01-14 | Persistent Journal | V07 | NOT_STARTED |
| P07-01-15 | Boot Logs | V07 | NOT_STARTED |
| P07-01-16 | Service Logs | V07 | NOT_STARTED |

#### P07-02 — System Monitoring

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P07-02-01 | System Monitoring Fundamentals | V07 | NOT_STARTED |
| P07-02-02 | `top` | V07 | NOT_STARTED |
| P07-02-03 | `htop` | V07 | NOT_STARTED |
| P07-02-04 | `uptime` | V07 | NOT_STARTED |
| P07-02-05 | `free` | V07 | NOT_STARTED |
| P07-02-06 | `vmstat` | V07 | NOT_STARTED |
| P07-02-07 | `iostat` | V07 | NOT_STARTED |
| P07-02-08 | CPU Monitoring | V07 | NOT_STARTED |
| P07-02-09 | Memory Monitoring | V07 | NOT_STARTED |
| P07-02-10 | Disk Monitoring | V07 | NOT_STARTED |
| P07-02-11 | Load Average | V07 | NOT_STARTED |
| P07-02-12 | Resource Utilization | V07 | NOT_STARTED |

#### P07-03 — Troubleshooting

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P07-03-01 | Log Analysis | V07 | NOT_STARTED |
| P07-03-02 | Process Analysis | V07 | NOT_STARTED |
| P07-03-03 | Memory Analysis | V07 | NOT_STARTED |
| P07-03-04 | CPU Analysis | V07 | NOT_STARTED |
| P07-03-05 | I/O Analysis | V07 | NOT_STARTED |
| P07-03-06 | System Bottlenecks | V07 | NOT_STARTED |

### P08 — فاز ۸: Networking

**Volume:** V08 — Networking

#### P08-01 — Networking Fundamentals

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P08-01-01 | Computer Networking | V08 | NOT_STARTED |
| P08-01-02 | Network Architecture | V08 | NOT_STARTED |
| P08-01-03 | OSI Model | V08 | NOT_STARTED |
| P08-01-04 | Physical Layer | V08 | NOT_STARTED |
| P08-01-05 | Data Link Layer | V08 | NOT_STARTED |
| P08-01-06 | Network Layer | V08 | NOT_STARTED |
| P08-01-07 | Transport Layer | V08 | NOT_STARTED |
| P08-01-08 | Session Layer | V08 | NOT_STARTED |
| P08-01-09 | Presentation Layer | V08 | NOT_STARTED |
| P08-01-10 | Application Layer | V08 | NOT_STARTED |
| P08-01-11 | TCP/IP Model | V08 | NOT_STARTED |
| P08-01-12 | Encapsulation | V08 | NOT_STARTED |
| P08-01-13 | Decapsulation | V08 | NOT_STARTED |

#### P08-02 — IP Networking

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P08-02-01 | IP Address | V08 | NOT_STARTED |
| P08-02-02 | IPv4 | V08 | NOT_STARTED |
| P08-02-03 | IPv6 | V08 | NOT_STARTED |
| P08-02-04 | Public IP | V08 | NOT_STARTED |
| P08-02-05 | Private IP | V08 | NOT_STARTED |
| P08-02-06 | Loopback | V08 | NOT_STARTED |
| P08-02-07 | Subnet Mask | V08 | NOT_STARTED |
| P08-02-08 | CIDR | V08 | NOT_STARTED |
| P08-02-09 | Network Address | V08 | NOT_STARTED |
| P08-02-10 | Broadcast Address | V08 | NOT_STARTED |
| P08-02-11 | Default Gateway | V08 | NOT_STARTED |
| P08-02-12 | MAC Address | V08 | NOT_STARTED |
| P08-02-13 | ARP | V08 | NOT_STARTED |
| P08-02-14 | Routing | V08 | NOT_STARTED |
| P08-02-15 | Routing Table | V08 | NOT_STARTED |
| P08-02-16 | Static Routing | V08 | NOT_STARTED |
| P08-02-17 | Default Route | V08 | NOT_STARTED |

#### P08-03 — Transport Layer

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P08-03-01 | TCP | V08 | NOT_STARTED |
| P08-03-02 | UDP | V08 | NOT_STARTED |
| P08-03-03 | TCP Three-Way Handshake | V08 | NOT_STARTED |
| P08-03-04 | TCP Connection Termination | V08 | NOT_STARTED |
| P08-03-05 | TCP Ports | V08 | NOT_STARTED |
| P08-03-06 | UDP Ports | V08 | NOT_STARTED |
| P08-03-07 | Socket | V08 | NOT_STARTED |
| P08-03-08 | Socket Address | V08 | NOT_STARTED |
| P08-03-09 | Listening Socket | V08 | NOT_STARTED |
| P08-03-10 | Established Connection | V08 | NOT_STARTED |

#### P08-04 — Application Layer

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P08-04-01 | DNS | V08 | NOT_STARTED |
| P08-04-02 | DNS Resolution | V08 | NOT_STARTED |
| P08-04-03 | DNS Records | V08 | NOT_STARTED |
| P08-04-04 | HTTP | V08 | NOT_STARTED |
| P08-04-05 | HTTPS | V08 | NOT_STARTED |
| P08-04-06 | SSH | V08 | NOT_STARTED |
| P08-04-07 | DHCP | V08 | NOT_STARTED |
| P08-04-08 | FTP | V08 | NOT_STARTED |
| P08-04-09 | SFTP | V08 | NOT_STARTED |

#### P08-05 — Linux Networking Tools

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P08-05-01 | `ip` | V08 | NOT_STARTED |
| P08-05-02 | `ip addr` | V08 | NOT_STARTED |
| P08-05-03 | `ip link` | V08 | NOT_STARTED |
| P08-05-04 | `ip route` | V08 | NOT_STARTED |
| P08-05-05 | `ss` | V08 | NOT_STARTED |
| P08-05-06 | `ping` | V08 | NOT_STARTED |
| P08-05-07 | `traceroute` | V08 | NOT_STARTED |
| P08-05-08 | `tracepath` | V08 | NOT_STARTED |
| P08-05-09 | `netstat` | V08 | NOT_STARTED |
| P08-05-10 | `dig` | V08 | NOT_STARTED |
| P08-05-11 | `nslookup` | V08 | NOT_STARTED |
| P08-05-12 | `host` | V08 | NOT_STARTED |
| P08-05-13 | `curl` | V08 | NOT_STARTED |
| P08-05-14 | `wget` | V08 | NOT_STARTED |
| P08-05-15 | `tcpdump` | V08 | NOT_STARTED |

#### P08-06 — Network Administration

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P08-06-01 | Network Interface | V08 | NOT_STARTED |
| P08-06-02 | Network Configuration | V08 | NOT_STARTED |
| P08-06-03 | NetworkManager | V08 | NOT_STARTED |
| P08-06-04 | Firewall | V08 | NOT_STARTED |
| P08-06-05 | Packet Filtering | V08 | NOT_STARTED |
| P08-06-06 | Port Management | V08 | NOT_STARTED |
| P08-06-07 | SSH Configuration | V08 | NOT_STARTED |
| P08-06-08 | SSH Key Authentication | V08 | NOT_STARTED |
| P08-06-09 | Network Troubleshooting | V08 | NOT_STARTED |

### P09 — فاز ۹: Storage

**Volume:** V09 — Storage

#### P09-01 — Storage Fundamentals

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P09-01-01 | Storage Architecture | V09 | NOT_STARTED |
| P09-01-02 | HDD | V09 | NOT_STARTED |
| P09-01-03 | SSD | V09 | NOT_STARTED |
| P09-01-04 | SATA | V09 | NOT_STARTED |
| P09-01-05 | NVMe | V09 | NOT_STARTED |
| P09-01-06 | Block Device | V09 | NOT_STARTED |
| P09-01-07 | Sector | V09 | NOT_STARTED |
| P09-01-08 | Block | V09 | NOT_STARTED |
| P09-01-09 | Storage Controller | V09 | NOT_STARTED |
| P09-01-10 | Device Identification | V09 | NOT_STARTED |

#### P09-02 — Partitioning

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P09-02-01 | Partition | V09 | NOT_STARTED |
| P09-02-02 | Partition Table | V09 | NOT_STARTED |
| P09-02-03 | MBR | V09 | NOT_STARTED |
| P09-02-04 | GPT | V09 | NOT_STARTED |
| P09-02-05 | Primary Partition | V09 | NOT_STARTED |
| P09-02-06 | Extended Partition | V09 | NOT_STARTED |
| P09-02-07 | Logical Partition | V09 | NOT_STARTED |
| P09-02-08 | EFI System Partition | V09 | NOT_STARTED |
| P09-02-09 | Partition Alignment | V09 | NOT_STARTED |
| P09-02-10 | `fdisk` | V09 | NOT_STARTED |
| P09-02-11 | `gdisk` | V09 | NOT_STARTED |
| P09-02-12 | `parted` | V09 | NOT_STARTED |
| P09-02-13 | `lsblk` | V09 | NOT_STARTED |
| P09-02-14 | `blkid` | V09 | NOT_STARTED |

#### P09-03 — Mounting

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P09-03-01 | Mount | V09 | NOT_STARTED |
| P09-03-02 | Mount Point | V09 | NOT_STARTED |
| P09-03-03 | `mount` | V09 | NOT_STARTED |
| P09-03-04 | `umount` | V09 | NOT_STARTED |
| P09-03-05 | `/etc/fstab` | V09 | NOT_STARTED |
| P09-03-06 | UUID | V09 | NOT_STARTED |
| P09-03-07 | Filesystem Mount Options | V09 | NOT_STARTED |
| P09-03-08 | Automatic Mounting | V09 | NOT_STARTED |

#### P09-04 — Swap

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P09-04-01 | Swap Space | V09 | NOT_STARTED |
| P09-04-02 | Swap Partition | V09 | NOT_STARTED |
| P09-04-03 | Swap File | V09 | NOT_STARTED |
| P09-04-04 | Swappiness | V09 | NOT_STARTED |
| P09-04-05 | `mkswap` | V09 | NOT_STARTED |
| P09-04-06 | `swapon` | V09 | NOT_STARTED |
| P09-04-07 | `swapoff` | V09 | NOT_STARTED |
| P09-04-08 | `/proc/swaps` | V09 | NOT_STARTED |

#### P09-05 — LVM

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P09-05-01 | Logical Volume Management | V09 | NOT_STARTED |
| P09-05-02 | Physical Volume | V09 | NOT_STARTED |
| P09-05-03 | Volume Group | V09 | NOT_STARTED |
| P09-05-04 | Logical Volume | V09 | NOT_STARTED |
| P09-05-05 | PV | V09 | NOT_STARTED |
| P09-05-06 | VG | V09 | NOT_STARTED |
| P09-05-07 | LV | V09 | NOT_STARTED |
| P09-05-08 | `pvcreate` | V09 | NOT_STARTED |
| P09-05-09 | `vgcreate` | V09 | NOT_STARTED |
| P09-05-10 | `lvcreate` | V09 | NOT_STARTED |
| P09-05-11 | Volume Extension | V09 | NOT_STARTED |
| P09-05-12 | Volume Reduction | V09 | NOT_STARTED |
| P09-05-13 | LVM Snapshots | V09 | NOT_STARTED |

#### P09-06 — RAID

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P09-06-01 | RAID Fundamentals | V09 | NOT_STARTED |
| P09-06-02 | RAID 0 | V09 | NOT_STARTED |
| P09-06-03 | RAID 1 | V09 | NOT_STARTED |
| P09-06-04 | RAID 5 | V09 | NOT_STARTED |
| P09-06-05 | RAID 6 | V09 | NOT_STARTED |
| P09-06-06 | RAID 10 | V09 | NOT_STARTED |
| P09-06-07 | Software RAID | V09 | NOT_STARTED |
| P09-06-08 | `mdadm` | V09 | NOT_STARTED |
| P09-06-09 | RAID Recovery | V09 | NOT_STARTED |

#### P09-07 — Linux Filesystems

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P09-07-01 | Filesystem Fundamentals | V09 | NOT_STARTED |
| P09-07-02 | ext4 | V09 | NOT_STARTED |
| P09-07-03 | XFS | V09 | NOT_STARTED |
| P09-07-04 | Btrfs | V09 | NOT_STARTED |
| P09-07-05 | Filesystem Creation | V09 | NOT_STARTED |
| P09-07-06 | Filesystem Checking | V09 | NOT_STARTED |
| P09-07-07 | Filesystem Repair | V09 | NOT_STARTED |
| P09-07-08 | `mkfs` | V09 | NOT_STARTED |
| P09-07-09 | `fsck` | V09 | NOT_STARTED |
| P09-07-10 | Filesystem Features | V09 | NOT_STARTED |
| P09-07-11 | Filesystem Comparison | V09 | NOT_STARTED |

### P10 — فاز ۱۰: Bash & Shell Scripting

**Volume:** V10 — Bash & Shell Scripting

#### P10-01 — Shell Fundamentals

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P10-01-01 | Shell | V10 | NOT_STARTED |
| P10-01-02 | Bash | V10 | NOT_STARTED |
| P10-01-03 | Bash Architecture | V10 | NOT_STARTED |
| P10-01-04 | Interactive Shell | V10 | NOT_STARTED |
| P10-01-05 | Non-Interactive Shell | V10 | NOT_STARTED |
| P10-01-06 | Login Shell | V10 | NOT_STARTED |
| P10-01-07 | Non-Login Shell | V10 | NOT_STARTED |
| P10-01-08 | Shell Configuration Files | V10 | NOT_STARTED |
| P10-01-09 | `.bashrc` | V10 | NOT_STARTED |
| P10-01-10 | `.bash_profile` | V10 | NOT_STARTED |
| P10-01-11 | `.profile` | V10 | NOT_STARTED |

#### P10-02 — Variables

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P10-02-01 | Variables | V10 | NOT_STARTED |
| P10-02-02 | Environment Variables | V10 | NOT_STARTED |
| P10-02-03 | Local Variables | V10 | NOT_STARTED |
| P10-02-04 | Export | V10 | NOT_STARTED |
| P10-02-05 | `export` | V10 | NOT_STARTED |
| P10-02-06 | `env` | V10 | NOT_STARTED |
| P10-02-07 | `printenv` | V10 | NOT_STARTED |
| P10-02-08 | `$PATH` | V10 | NOT_STARTED |
| P10-02-09 | `$HOME` | V10 | NOT_STARTED |
| P10-02-10 | `$USER` | V10 | NOT_STARTED |
| P10-02-11 | `$SHELL` | V10 | NOT_STARTED |

#### P10-03 — Expansion

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P10-03-01 | Parameter Expansion | V10 | NOT_STARTED |
| P10-03-02 | Command Substitution | V10 | NOT_STARTED |
| P10-03-03 | Arithmetic Expansion | V10 | NOT_STARTED |
| P10-03-04 | Brace Expansion | V10 | NOT_STARTED |
| P10-03-05 | Tilde Expansion | V10 | NOT_STARTED |
| P10-03-06 | Process Substitution | V10 | NOT_STARTED |

#### P10-04 — Quoting & Globbing

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P10-04-01 | Single Quotes | V10 | NOT_STARTED |
| P10-04-02 | Double Quotes | V10 | NOT_STARTED |
| P10-04-03 | Escape Character | V10 | NOT_STARTED |
| P10-04-04 | Word Splitting | V10 | NOT_STARTED |
| P10-04-05 | Filename Expansion | V10 | NOT_STARTED |
| P10-04-06 | Globbing | V10 | NOT_STARTED |
| P10-04-07 | Wildcards | V10 | NOT_STARTED |
| P10-04-08 | `*` | V10 | NOT_STARTED |
| P10-04-09 | `?` | V10 | NOT_STARTED |
| P10-04-10 | `[]` | V10 | NOT_STARTED |

#### P10-05 — Bash Functions

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P10-05-01 | Functions | V10 | NOT_STARTED |
| P10-05-02 | Function Arguments | V10 | NOT_STARTED |
| P10-05-03 | Positional Parameters | V10 | NOT_STARTED |
| P10-05-04 | `$1` | V10 | NOT_STARTED |
| P10-05-05 | `$2` | V10 | NOT_STARTED |
| P10-05-06 | `$@` | V10 | NOT_STARTED |
| P10-05-07 | `$*` | V10 | NOT_STARTED |
| P10-05-08 | `$#` | V10 | NOT_STARTED |
| P10-05-09 | `$?` | V10 | NOT_STARTED |
| P10-05-10 | `return` | V10 | NOT_STARTED |
| P10-05-11 | `exit` | V10 | NOT_STARTED |

#### P10-06 — Conditional Statements

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P10-06-01 | Conditions | V10 | NOT_STARTED |
| P10-06-02 | `if` | V10 | NOT_STARTED |
| P10-06-03 | `elif` | V10 | NOT_STARTED |
| P10-06-04 | `else` | V10 | NOT_STARTED |
| P10-06-05 | `case` | V10 | NOT_STARTED |
| P10-06-06 | `test` | V10 | NOT_STARTED |
| P10-06-07 | `[ ]` | V10 | NOT_STARTED |
| P10-06-08 | `[[ ]]` | V10 | NOT_STARTED |
| P10-06-09 | String Comparison | V10 | NOT_STARTED |
| P10-06-10 | Numeric Comparison | V10 | NOT_STARTED |
| P10-06-11 | File Tests | V10 | NOT_STARTED |

#### P10-07 — Loops

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P10-07-01 | `for` | V10 | NOT_STARTED |
| P10-07-02 | `while` | V10 | NOT_STARTED |
| P10-07-03 | `until` | V10 | NOT_STARTED |
| P10-07-04 | `break` | V10 | NOT_STARTED |
| P10-07-05 | `continue` | V10 | NOT_STARTED |
| P10-07-06 | Loop Control | V10 | NOT_STARTED |

#### P10-08 — Shell Scripting

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P10-08-01 | Script Structure | V10 | NOT_STARTED |
| P10-08-02 | Shebang | V10 | NOT_STARTED |
| P10-08-03 | Script Permissions | V10 | NOT_STARTED |
| P10-08-04 | Script Execution | V10 | NOT_STARTED |
| P10-08-05 | Exit Status | V10 | NOT_STARTED |
| P10-08-06 | Error Handling | V10 | NOT_STARTED |
| P10-08-07 | Input Handling | V10 | NOT_STARTED |
| P10-08-08 | Output Handling | V10 | NOT_STARTED |
| P10-08-09 | Debugging | V10 | NOT_STARTED |
| P10-08-10 | ShellCheck | V10 | NOT_STARTED |

#### P10-09 — Automation

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P10-09-01 | Cron | V10 | NOT_STARTED |
| P10-09-02 | Crontab | V10 | NOT_STARTED |
| P10-09-03 | Cron Jobs | V10 | NOT_STARTED |
| P10-09-04 | `crontab` | V10 | NOT_STARTED |
| P10-09-05 | Scheduled Tasks | V10 | NOT_STARTED |

### P11 — فاز ۱۱: LPIC-1 Review

**Volume:** V11 — LPIC-1 Review

#### P11-01 — Review

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P11-01-01 | مرور Linux Architecture | V11 | NOT_STARTED |
| P11-01-02 | مرور Linux Internals | V11 | NOT_STARTED |
| P11-01-03 | مرور Boot Process | V11 | NOT_STARTED |
| P11-01-04 | مرور Process Management | V11 | NOT_STARTED |
| P11-01-05 | مرور Users & Permissions | V11 | NOT_STARTED |
| P11-01-06 | مرور Package Management | V11 | NOT_STARTED |
| P11-01-07 | مرور systemd | V11 | NOT_STARTED |
| P11-01-08 | مرور Logging | V11 | NOT_STARTED |
| P11-01-09 | مرور Networking | V11 | NOT_STARTED |
| P11-01-10 | مرور Storage | V11 | NOT_STARTED |
| P11-01-11 | مرور Bash | V11 | NOT_STARTED |

#### P11-02 — LPIC Examination Preparation

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P11-02-01 | LPIC-1 Exam 101 | V11 | NOT_STARTED |
| P11-02-02 | LPIC-1 Exam 102 | V11 | NOT_STARTED |
| P11-02-03 | LPIC Practice Tests | V11 | NOT_STARTED |
| P11-02-04 | Command Review | V11 | NOT_STARTED |
| P11-02-05 | Configuration Review | V11 | NOT_STARTED |
| P11-02-06 | Troubleshooting Exercises | V11 | NOT_STARTED |

#### P11-03 — Practical Scenarios

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P11-03-01 | User Management Scenarios | V11 | NOT_STARTED |
| P11-03-02 | Permission Scenarios | V11 | NOT_STARTED |
| P11-03-03 | Package Management Scenarios | V11 | NOT_STARTED |
| P11-03-04 | Boot Troubleshooting | V11 | NOT_STARTED |
| P11-03-05 | Process Management Scenarios | V11 | NOT_STARTED |
| P11-03-06 | Networking Scenarios | V11 | NOT_STARTED |
| P11-03-07 | Storage Scenarios | V11 | NOT_STARTED |
| P11-03-08 | Shell Scripting Scenarios | V11 | NOT_STARTED |

### P12 — فاز ۱۲: Linux Administration

**Volume:** V12 — Linux Administration

#### P12-01 — System Administration

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P12-01-01 | Linux Administration Fundamentals | V12 | NOT_STARTED |
| P12-01-02 | System Configuration | V12 | NOT_STARTED |
| P12-01-03 | User Administration | V12 | NOT_STARTED |
| P12-01-04 | Group Administration | V12 | NOT_STARTED |
| P12-01-05 | Service Administration | V12 | NOT_STARTED |
| P12-01-06 | Package Administration | V12 | NOT_STARTED |
| P12-01-07 | System Maintenance | V12 | NOT_STARTED |

#### P12-02 — Service Management

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P12-02-01 | Service Configuration | V12 | NOT_STARTED |
| P12-02-02 | Service Startup | V12 | NOT_STARTED |
| P12-02-03 | Service Shutdown | V12 | NOT_STARTED |
| P12-02-04 | Service Dependencies | V12 | NOT_STARTED |
| P12-02-05 | Service Troubleshooting | V12 | NOT_STARTED |
| P12-02-06 | Custom systemd Services | V12 | NOT_STARTED |

#### P12-03 — Backup

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P12-03-01 | Backup Fundamentals | V12 | NOT_STARTED |
| P12-03-02 | Full Backup | V12 | NOT_STARTED |
| P12-03-03 | Incremental Backup | V12 | NOT_STARTED |
| P12-03-04 | Differential Backup | V12 | NOT_STARTED |
| P12-03-05 | File Backup | V12 | NOT_STARTED |
| P12-03-06 | System Backup | V12 | NOT_STARTED |
| P12-03-07 | Backup Tools | V12 | NOT_STARTED |
| P12-03-08 | Backup Automation | V12 | NOT_STARTED |
| P12-03-09 | Backup Verification | V12 | NOT_STARTED |

#### P12-04 — Recovery

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P12-04-01 | Recovery Fundamentals | V12 | NOT_STARTED |
| P12-04-02 | File Recovery | V12 | NOT_STARTED |
| P12-04-03 | Filesystem Recovery | V12 | NOT_STARTED |
| P12-04-04 | Boot Recovery | V12 | NOT_STARTED |
| P12-04-05 | System Recovery | V12 | NOT_STARTED |
| P12-04-06 | Disaster Recovery | V12 | NOT_STARTED |
| P12-04-07 | Recovery Testing | V12 | NOT_STARTED |

#### P12-05 — Troubleshooting

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P12-05-01 | Troubleshooting Methodology | V12 | NOT_STARTED |
| P12-05-02 | Boot Troubleshooting | V12 | NOT_STARTED |
| P12-05-03 | Kernel Troubleshooting | V12 | NOT_STARTED |
| P12-05-04 | Process Troubleshooting | V12 | NOT_STARTED |
| P12-05-05 | Memory Troubleshooting | V12 | NOT_STARTED |
| P12-05-06 | Storage Troubleshooting | V12 | NOT_STARTED |
| P12-05-07 | Network Troubleshooting | V12 | NOT_STARTED |
| P12-05-08 | Service Troubleshooting | V12 | NOT_STARTED |
| P12-05-09 | Log Analysis | V12 | NOT_STARTED |

#### P12-06 — Performance Tuning

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P12-06-01 | Performance Analysis | V12 | NOT_STARTED |
| P12-06-02 | CPU Performance | V12 | NOT_STARTED |
| P12-06-03 | Memory Performance | V12 | NOT_STARTED |
| P12-06-04 | Disk Performance | V12 | NOT_STARTED |
| P12-06-05 | I/O Performance | V12 | NOT_STARTED |
| P12-06-06 | Network Performance | V12 | NOT_STARTED |
| P12-06-07 | Resource Optimization | V12 | NOT_STARTED |
| P12-06-08 | Bottleneck Analysis | V12 | NOT_STARTED |

### P13 — فاز ۱۳: DevOps Linux

**Volume:** V13 — DevOps Linux

#### P13-01 — Linux Isolation Fundamentals

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P13-01-01 | Process Isolation | V13 | NOT_STARTED |
| P13-01-02 | Resource Isolation | V13 | NOT_STARTED |
| P13-01-03 | Namespace Fundamentals | V13 | NOT_STARTED |
| P13-01-04 | cgroups Fundamentals | V13 | NOT_STARTED |
| P13-01-05 | Linux Namespaces | V13 | NOT_STARTED |
| P13-01-06 | PID Namespace | V13 | NOT_STARTED |
| P13-01-07 | Network Namespace | V13 | NOT_STARTED |
| P13-01-08 | Mount Namespace | V13 | NOT_STARTED |
| P13-01-09 | UTS Namespace | V13 | NOT_STARTED |
| P13-01-10 | IPC Namespace | V13 | NOT_STARTED |
| P13-01-11 | User Namespace | V13 | NOT_STARTED |
| P13-01-12 | cgroups v1 | V13 | NOT_STARTED |
| P13-01-13 | cgroups v2 | V13 | NOT_STARTED |
| P13-01-14 | Resource Limits | V13 | NOT_STARTED |
| P13-01-15 | CPU Limits | V13 | NOT_STARTED |
| P13-01-16 | Memory Limits | V13 | NOT_STARTED |
| P13-01-17 | I/O Limits | V13 | NOT_STARTED |

#### P13-02 — Containerization

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P13-02-01 | Container Fundamentals | V13 | NOT_STARTED |
| P13-02-02 | Container Architecture | V13 | NOT_STARTED |
| P13-02-03 | Container Isolation | V13 | NOT_STARTED |
| P13-02-04 | Container Runtime | V13 | NOT_STARTED |
| P13-02-05 | OCI | V13 | NOT_STARTED |
| P13-02-06 | OCI Runtime Specification | V13 | NOT_STARTED |
| P13-02-07 | Container Images | V13 | NOT_STARTED |
| P13-02-08 | Container Layers | V13 | NOT_STARTED |
| P13-02-09 | Container Filesystems | V13 | NOT_STARTED |
| P13-02-10 | Container Networking | V13 | NOT_STARTED |
| P13-02-11 | Container Storage | V13 | NOT_STARTED |

#### P13-03 — Docker

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P13-03-01 | Docker Architecture | V13 | NOT_STARTED |
| P13-03-02 | Docker Engine | V13 | NOT_STARTED |
| P13-03-03 | Docker Daemon | V13 | NOT_STARTED |
| P13-03-04 | Docker Client | V13 | NOT_STARTED |
| P13-03-05 | Docker Images | V13 | NOT_STARTED |
| P13-03-06 | Docker Containers | V13 | NOT_STARTED |
| P13-03-07 | Docker Registry | V13 | NOT_STARTED |
| P13-03-08 | Docker Hub | V13 | NOT_STARTED |
| P13-03-09 | Dockerfile | V13 | NOT_STARTED |
| P13-03-10 | Docker Build | V13 | NOT_STARTED |
| P13-03-11 | Docker Run | V13 | NOT_STARTED |
| P13-03-12 | Docker Exec | V13 | NOT_STARTED |
| P13-03-13 | Docker Logs | V13 | NOT_STARTED |
| P13-03-14 | Docker Inspect | V13 | NOT_STARTED |
| P13-03-15 | Docker Volumes | V13 | NOT_STARTED |
| P13-03-16 | Docker Bind Mounts | V13 | NOT_STARTED |
| P13-03-17 | Docker Networks | V13 | NOT_STARTED |
| P13-03-18 | Docker Bridge Network | V13 | NOT_STARTED |
| P13-03-19 | Docker Host Network | V13 | NOT_STARTED |
| P13-03-20 | Docker Port Mapping | V13 | NOT_STARTED |
| P13-03-21 | Docker Environment Variables | V13 | NOT_STARTED |
| P13-03-22 | Docker Resource Limits | V13 | NOT_STARTED |
| P13-03-23 | Docker Security | V13 | NOT_STARTED |

#### P13-04 — Docker Compose

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P13-04-01 | Docker Compose | V13 | NOT_STARTED |
| P13-04-02 | Compose Architecture | V13 | NOT_STARTED |
| P13-04-03 | Compose YAML | V13 | NOT_STARTED |
| P13-04-04 | Services | V13 | NOT_STARTED |
| P13-04-05 | Networks | V13 | NOT_STARTED |
| P13-04-06 | Volumes | V13 | NOT_STARTED |
| P13-04-07 | Environment Configuration | V13 | NOT_STARTED |
| P13-04-08 | Service Dependencies | V13 | NOT_STARTED |
| P13-04-09 | Health Checks | V13 | NOT_STARTED |
| P13-04-10 | Multi-Container Applications | V13 | NOT_STARTED |
| P13-04-11 | Compose Lifecycle | V13 | NOT_STARTED |

#### P13-05 — Container Runtime

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P13-05-01 | Containerd | V13 | NOT_STARTED |
| P13-05-02 | runc | V13 | NOT_STARTED |
| P13-05-03 | CRI | V13 | NOT_STARTED |
| P13-05-04 | OCI | V13 | NOT_STARTED |
| P13-05-05 | Container Runtime Architecture | V13 | NOT_STARTED |
| P13-05-06 | Runtime Lifecycle | V13 | NOT_STARTED |
| P13-05-07 | Container Runtime Security | V13 | NOT_STARTED |

#### P13-06 — Kubernetes Foundations

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P13-06-01 | Kubernetes Fundamentals | V13 | NOT_STARTED |
| P13-06-02 | Kubernetes Architecture | V13 | NOT_STARTED |
| P13-06-03 | Control Plane | V13 | NOT_STARTED |
| P13-06-04 | Worker Node | V13 | NOT_STARTED |
| P13-06-05 | API Server | V13 | NOT_STARTED |
| P13-06-06 | Scheduler | V13 | NOT_STARTED |
| P13-06-07 | Controller Manager | V13 | NOT_STARTED |
| P13-06-08 | etcd | V13 | NOT_STARTED |
| P13-06-09 | Kubelet | V13 | NOT_STARTED |
| P13-06-10 | Kube-proxy | V13 | NOT_STARTED |
| P13-06-11 | Pod | V13 | NOT_STARTED |
| P13-06-12 | Deployment | V13 | NOT_STARTED |
| P13-06-13 | ReplicaSet | V13 | NOT_STARTED |
| P13-06-14 | Service | V13 | NOT_STARTED |
| P13-06-15 | ConfigMap | V13 | NOT_STARTED |
| P13-06-16 | Secret | V13 | NOT_STARTED |
| P13-06-17 | Namespace | V13 | NOT_STARTED |
| P13-06-18 | Persistent Volume | V13 | NOT_STARTED |
| P13-06-19 | Persistent Volume Claim | V13 | NOT_STARTED |
| P13-06-20 | Ingress | V13 | NOT_STARTED |
| P13-06-21 | Container Networking | V13 | NOT_STARTED |
| P13-06-22 | Kubernetes Networking | V13 | NOT_STARTED |
| P13-06-23 | Kubernetes Storage | V13 | NOT_STARTED |
| P13-06-24 | Kubernetes CLI (`kubectl`) | V13 | NOT_STARTED |

### P14 — فاز ۱۴: Linux Security

**Volume:** V14 — Linux Security

#### P14-01 — SSH Security

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P14-01-01 | SSH Architecture | V14 | NOT_STARTED |
| P14-01-02 | SSH Authentication | V14 | NOT_STARTED |
| P14-01-03 | SSH Keys | V14 | NOT_STARTED |
| P14-01-04 | SSH Key Permissions | V14 | NOT_STARTED |
| P14-01-05 | SSH Configuration | V14 | NOT_STARTED |
| P14-01-06 | SSH Hardening | V14 | NOT_STARTED |
| P14-01-07 | SSH Access Control | V14 | NOT_STARTED |
| P14-01-08 | Root Login Restrictions | V14 | NOT_STARTED |
| P14-01-09 | Password Authentication Restrictions | V14 | NOT_STARTED |

#### P14-02 — Mandatory Access Control

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P14-02-01 | MAC | V14 | NOT_STARTED |
| P14-02-02 | DAC | V14 | NOT_STARTED |
| P14-02-03 | SELinux | V14 | NOT_STARTED |
| P14-02-04 | SELinux Architecture | V14 | NOT_STARTED |
| P14-02-05 | SELinux Modes | V14 | NOT_STARTED |
| P14-02-06 | SELinux Contexts | V14 | NOT_STARTED |
| P14-02-07 | SELinux Policies | V14 | NOT_STARTED |
| P14-02-08 | SELinux Troubleshooting | V14 | NOT_STARTED |
| P14-02-09 | AppArmor | V14 | NOT_STARTED |
| P14-02-10 | AppArmor Profiles | V14 | NOT_STARTED |
| P14-02-11 | AppArmor Modes | V14 | NOT_STARTED |
| P14-02-12 | AppArmor Troubleshooting | V14 | NOT_STARTED |

#### P14-03 — Linux Capabilities

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P14-03-01 | Linux Capabilities | V14 | NOT_STARTED |
| P14-03-02 | Capability Model | V14 | NOT_STARTED |
| P14-03-03 | Process Capabilities | V14 | NOT_STARTED |
| P14-03-04 | File Capabilities | V14 | NOT_STARTED |
| P14-03-05 | Effective Capabilities | V14 | NOT_STARTED |
| P14-03-06 | Permitted Capabilities | V14 | NOT_STARTED |
| P14-03-07 | Inheritable Capabilities | V14 | NOT_STARTED |
| P14-03-08 | Ambient Capabilities | V14 | NOT_STARTED |
| P14-03-09 | `getcap` | V14 | NOT_STARTED |
| P14-03-10 | `setcap` | V14 | NOT_STARTED |

#### P14-04 — Auditing

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P14-04-01 | Linux Auditing | V14 | NOT_STARTED |
| P14-04-02 | Audit Framework | V14 | NOT_STARTED |
| P14-04-03 | auditd | V14 | NOT_STARTED |
| P14-04-04 | Audit Rules | V14 | NOT_STARTED |
| P14-04-05 | Audit Logs | V14 | NOT_STARTED |
| P14-04-06 | Security Event Monitoring | V14 | NOT_STARTED |
| P14-04-07 | System Activity Auditing | V14 | NOT_STARTED |

#### P14-05 — Firewall

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P14-05-01 | Firewall Fundamentals | V14 | NOT_STARTED |
| P14-05-02 | Packet Filtering | V14 | NOT_STARTED |
| P14-05-03 | Stateful Firewall | V14 | NOT_STARTED |
| P14-05-04 | Stateless Firewall | V14 | NOT_STARTED |
| P14-05-05 | Netfilter | V14 | NOT_STARTED |
| P14-05-06 | iptables | V14 | NOT_STARTED |
| P14-05-07 | nftables | V14 | NOT_STARTED |
| P14-05-08 | Firewall Rules | V14 | NOT_STARTED |
| P14-05-09 | Firewall Chains | V14 | NOT_STARTED |
| P14-05-10 | Firewall Policies | V14 | NOT_STARTED |
| P14-05-11 | Firewall Troubleshooting | V14 | NOT_STARTED |

#### P14-06 — System Hardening

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P14-06-01 | Linux Security Fundamentals | V14 | NOT_STARTED |
| P14-06-02 | Attack Surface | V14 | NOT_STARTED |
| P14-06-03 | Service Hardening | V14 | NOT_STARTED |
| P14-06-04 | Kernel Hardening | V14 | NOT_STARTED |
| P14-06-05 | User Security | V14 | NOT_STARTED |
| P14-06-06 | Permission Hardening | V14 | NOT_STARTED |
| P14-06-07 | Network Hardening | V14 | NOT_STARTED |
| P14-06-08 | Filesystem Security | V14 | NOT_STARTED |
| P14-06-09 | Secure Configuration | V14 | NOT_STARTED |
| P14-06-10 | Security Auditing | V14 | NOT_STARTED |

### P15 — فاز ۱۵: Advanced Linux

**Volume:** V15 — Advanced Linux

#### P15-01 — Kernel Modules

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P15-01-01 | Kernel Module Fundamentals | V15 | NOT_STARTED |
| P15-01-02 | Kernel Module Architecture | V15 | NOT_STARTED |
| P15-01-03 | Loadable Kernel Modules | V15 | NOT_STARTED |
| P15-01-04 | Module Loading | V15 | NOT_STARTED |
| P15-01-05 | Module Unloading | V15 | NOT_STARTED |
| P15-01-06 | `lsmod` | V15 | NOT_STARTED |
| P15-01-07 | `modprobe` | V15 | NOT_STARTED |
| P15-01-08 | `insmod` | V15 | NOT_STARTED |
| P15-01-09 | `rmmod` | V15 | NOT_STARTED |
| P15-01-10 | `modinfo` | V15 | NOT_STARTED |
| P15-01-11 | Module Dependencies | V15 | NOT_STARTED |
| P15-01-12 | Module Parameters | V15 | NOT_STARTED |
| P15-01-13 | Module Configuration | V15 | NOT_STARTED |
| P15-01-14 | Kernel Module Troubleshooting | V15 | NOT_STARTED |

#### P15-02 — Kernel Compilation

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P15-02-01 | Linux Kernel Source | V15 | NOT_STARTED |
| P15-02-02 | Kernel Configuration | V15 | NOT_STARTED |
| P15-02-03 | Kernel Build System | V15 | NOT_STARTED |
| P15-02-04 | Kconfig | V15 | NOT_STARTED |
| P15-02-05 | Make | V15 | NOT_STARTED |
| P15-02-06 | Kernel Compilation | V15 | NOT_STARTED |
| P15-02-07 | Kernel Installation | V15 | NOT_STARTED |
| P15-02-08 | Kernel Modules Installation | V15 | NOT_STARTED |
| P15-02-09 | Custom Kernel | V15 | NOT_STARTED |
| P15-02-10 | Kernel Boot Configuration | V15 | NOT_STARTED |
| P15-02-11 | Kernel Upgrade | V15 | NOT_STARTED |
| P15-02-12 | Kernel Rollback | V15 | NOT_STARTED |

#### P15-03 — eBPF

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P15-03-01 | eBPF Fundamentals | V15 | NOT_STARTED |
| P15-03-02 | eBPF Architecture | V15 | NOT_STARTED |
| P15-03-03 | eBPF Virtual Machine | V15 | NOT_STARTED |
| P15-03-04 | eBPF Programs | V15 | NOT_STARTED |
| P15-03-05 | eBPF Maps | V15 | NOT_STARTED |
| P15-03-06 | eBPF Verifier | V15 | NOT_STARTED |
| P15-03-07 | eBPF Helpers | V15 | NOT_STARTED |
| P15-03-08 | eBPF Hooks | V15 | NOT_STARTED |
| P15-03-09 | XDP | V15 | NOT_STARTED |
| P15-03-10 | BPF Tools | V15 | NOT_STARTED |
| P15-03-11 | eBPF Observability | V15 | NOT_STARTED |
| P15-03-12 | eBPF Networking (مقدماتی) | V15 | NOT_STARTED |

#### P15-04 — Performance Analysis

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P15-04-01 | Performance Analysis Fundamentals | V15 | NOT_STARTED |
| P15-04-02 | CPU Profiling | V15 | NOT_STARTED |
| P15-04-03 | Memory Profiling | V15 | NOT_STARTED |
| P15-04-04 | I/O Profiling | V15 | NOT_STARTED |
| P15-04-05 | Network Profiling | V15 | NOT_STARTED |
| P15-04-06 | System Bottleneck Analysis | V15 | NOT_STARTED |
| P15-04-07 | `perf` | V15 | NOT_STARTED |
| P15-04-08 | Flame Graphs | V15 | NOT_STARTED |
| P15-04-09 | System Tracing | V15 | NOT_STARTED |
| P15-04-10 | Kernel Tracing | V15 | NOT_STARTED |
| P15-04-11 | Performance Optimization | V15 | NOT_STARTED |

#### P15-05 — Advanced Debugging

| ID | Topic (Original wording) | Volume | Status |
|---|---|---|---|
| P15-05-01 | Kernel Debugging | V15 | NOT_STARTED |
| P15-05-02 | Kernel Panic Analysis | V15 | NOT_STARTED |
| P15-05-03 | Oops Analysis | V15 | NOT_STARTED |
| P15-05-04 | Crash Dump | V15 | NOT_STARTED |
| P15-05-05 | Core Dump | V15 | NOT_STARTED |
| P15-05-06 | `gdb` | V15 | NOT_STARTED |
| P15-05-07 | `strace` | V15 | NOT_STARTED |
| P15-05-08 | `ltrace` | V15 | NOT_STARTED |
| P15-05-09 | `ftrace` | V15 | NOT_STARTED |
| P15-05-10 | `trace-cmd` | V15 | NOT_STARTED |
| P15-05-11 | `dmesg` Analysis | V15 | NOT_STARTED |
| P15-05-12 | Debug Symbols | V15 | NOT_STARTED |
| P15-05-13 | Advanced System Troubleshooting | V15 | NOT_STARTED |

## ضمیمه A — عبارت‌های تکراری بین بخش‌ها (برای تأیید مالک)

این موارد حذف یا ادغام **نشده‌اند**. هر کدام شناسه مستقل دارند و طبق قانون ۹ می‌توانند «معرفی مقدماتی» و «بررسی عمیق‌تر» باشند.

| عبارت | شناسه‌ها |
|---|---|
| Shell | P01-02-06, P10-01-01 |
| Block | P01-05-04, P09-01-08 |
| `SIGPIPE` | P01-06-17, P03-01-16 |
| Block Device | P01-07-05, P09-01-06 |
| Mount | P01-08-09, P09-03-01 |
| Mount Point | P01-08-10, P09-03-02 |
| Kernel Parameters | P02-02-05, P02-03-03 |
| PID 1 | P02-05-01, P06-01-02 |
| Service Startup | P02-06-03, P12-02-02 |
| Boot Troubleshooting | P02-06-05, P11-03-04, P12-05-02 |
| Scheduler | P03-04-01, P13-06-06 |
| Group | P04-01-02, P04-02-06 |
| Repository Configuration | P05-01-05, P05-04-04 |
| Package Cache | P05-01-13, P05-03-10 |
| Make | P05-05-04, P15-02-05 |
| Unit Dependencies | P06-01-07, P06-04-02 |
| Log Analysis | P07-03-01, P12-05-09 |
| Packet Filtering | P08-06-05, P14-05-02 |
| SSH Configuration | P08-06-07, P14-01-05 |
| Network Troubleshooting | P08-06-09, P12-05-07 |
| Service Dependencies | P12-02-04, P13-04-08 |
| Service Troubleshooting | P12-02-05, P12-05-08 |
| OCI | P13-02-05, P13-05-04 |
| Container Networking | P13-02-10, P13-06-21 |

## ضمیمه B — ردیابی موارد ORIGINAL_ROADMAP که در MASTER هم‌نام دقیق ندارند

| مورد در رودمپ اصلی | معادل پیشنهادی در MASTER | وضعیت |
|---|---|---|
| نقشه ذهنی کل کرنل | P01-11-01 | نیازمند تأیید مالک |
| Build From Source | P05-05 (بخش) | نیازمند تأیید مالک |
| مرور تمام مباحث | P11-01 (بخش) | نیازمند تأیید مالک |
| تست‌های LPIC | P11-02 (بخش) | نیازمند تأیید مالک |
| سناریوهای عملی | P11-03 (بخش) | نیازمند تأیید مالک |
| مدیریت کاربران | P12-01 (بخش) | نیازمند تأیید مالک |
| مدیریت سرویس‌ها | P12-02 (بخش) | نیازمند تأیید مالک |
| Performance Tuning | P12-06 (بخش) | نیازمند تأیید مالک |
| Kubernetes Foundations | P13-06 (بخش) | نیازمند تأیید مالک |
| Firewall پیشرفته | P14-05 (بخش) | نیازمند تأیید مالک |
| Kernel Compile | P15-02 (بخش «Kernel Compilation») | نیازمند تأیید مالک |
| eBPF (مقدماتی) | P15-03 (بخش) + `eBPF Networking (مقدماتی)` | نیازمند تأیید مالک |
| Advanced Debugging | P15-05 (بخش) | نیازمند تأیید مالک |