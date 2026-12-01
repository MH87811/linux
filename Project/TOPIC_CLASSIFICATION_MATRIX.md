# TOPIC_CLASSIFICATION_MATRIX.md

# ماتریس طبقه‌بندی ۸۹۱ موضوع (پیش‌نویس — منتظر تأیید مالک)

- تاریخ: 2026-11-30
- منبع: `MASTER_CHECKLIST.md` در مقابل `ORIGINAL_ROADMAP.md`
- شناسه‌ها همان شناسه‌های `CURRICULUM_REGISTRY.md` هستند و **هیچ شناسه‌ای تغییر نکرده است**.
- وضعیت همهٔ موضوع‌ها همچنان `NOT_STARTED` است.
- طبقه‌ها: `CORE` (در رودمپ اصلی مستقیماً هست)، `EXPANDED` (تفکیک/زیرموضوع/عمق‌دهی یک موضوع اصلی)، `SUPPLEMENTARY` (موضوع واقعاً جدید).
- اطمینان: `H` بالا، `M` متوسط (قضاوت مرزی؛ در گزارش اصلی فهرست شده است).
- ستون «مبنا» برای `CORE` نوع تطبیق (`MATCH` هم‌نام، `LIGHT` نام کامل‌تر/اندکی متفاوت، `SPLIT` تفکیک یک مورد ترکیبی، `SEMANTIC` هم‌معنایی) و برای بقیه دلیل طبقه‌بندی است.

| ID | Topic | Class | Anchor (رودمپ اصلی) | مبنا | اطمینان |
|---|---|---|---|---|---|
| P01-01-01 | Unix | CORE | O01-01 (Unix) | MATCH | H |
| P01-01-02 | GNU | CORE | O01-02 (GNU) | MATCH | H |
| P01-01-03 | Linux Kernel | CORE | O01-03 (Linux Kernel) | MATCH | H |
| P01-01-04 | GNU/Linux | CORE | O01-04 (GNU/Linux) | MATCH | H |
| P01-01-05 | POSIX | CORE | O01-05 (POSIX) | MATCH | H |
| P01-01-06 | Everything is a File | CORE | O01-06 (Everything is a File) | MATCH | H |
| P01-02-01 | Operating System Architecture | EXPANDED | §O01-s2 «معماری لینوکس» | چارچوب کلی معماری؛ هم‌ردیف عنوان بخش اصلی | M |
| P01-02-02 | User Space | CORE | O01-07 (User Space) | MATCH | H |
| P01-02-03 | Kernel Space | CORE | O01-08 (Kernel Space) | MATCH | H |
| P01-02-04 | System Call | CORE | O01-09 (System Call) | MATCH | H |
| P01-02-05 | libc | CORE | O01-10 (libc) | MATCH | H |
| P01-02-06 | Shell | CORE | O01-11 (Shell) | MATCH | H |
| P01-02-07 | Boot (مقدماتی) | CORE | O01-12 (Boot (مقدماتی)) | MATCH | H |
| P01-03-01 | Program | CORE | O01-13 (Program) | MATCH | H |
| P01-03-02 | Process | CORE | O01-14 (Process) | MATCH | H |
| P01-03-03 | Thread | CORE | O01-15 (Thread) | MATCH | H |
| P01-03-04 | PID | CORE | O01-16 (PID / PPID) | SPLIT | H |
| P01-03-05 | PPID | CORE | O01-16 (PID / PPID) | SPLIT | H |
| P01-03-06 | Process Tree | CORE | O01-17 (Process Tree) | MATCH | H |
| P01-03-07 | `fork()` | CORE | O01-18 (`fork()`) | MATCH | H |
| P01-03-08 | `exec()` | EXPANDED | O01-19 (`execve()`) | خانوادهٔ exec که execve() پیاده‌سازی/فراخوانی پایهٔ آن است | H |
| P01-03-09 | `execve()` | CORE | O01-19 (`execve()`) | MATCH | H |
| P01-03-10 | Wait | CORE | O01-20 (Wait) | MATCH | H |
| P01-03-11 | `wait()` | EXPANDED | O01-20 (Wait) | فراخوانی‌های مشخصِ خانوادهٔ Wait | H |
| P01-03-12 | `waitpid()` | EXPANDED | O01-20 (Wait) | فراخوانی‌های مشخصِ خانوادهٔ Wait | H |
| P01-03-13 | Zombie Process | CORE | O01-21 (Zombie) | LIGHT | H |
| P01-03-14 | Orphan Process | CORE | O01-22 (Orphan) | LIGHT | H |
| P01-04-01 | Physical Memory | EXPANDED | O01-23 (Virtual Memory) | پیش‌نیاز مقایسه با Virtual Memory | H |
| P01-04-02 | Virtual Memory | CORE | O01-23 (Virtual Memory) | MATCH | H |
| P01-04-03 | MMU | CORE | O01-24 (MMU) | MATCH | H |
| P01-04-04 | Address Space | CORE | O01-25 (Address Space) | MATCH | H |
| P01-04-05 | Virtual Address | EXPANDED | O01-23 (Virtual Memory)؛ O01-25 (Address Space) | دو نوع آدرس در Address Space / Virtual Memory | H |
| P01-04-06 | Physical Address | EXPANDED | O01-23 (Virtual Memory)؛ O01-25 (Address Space) | دو نوع آدرس در Address Space / Virtual Memory | H |
| P01-04-07 | Memory Page | CORE | O01-26 (Page) | LIGHT | H |
| P01-04-08 | Page Table | EXPANDED | O01-26 (Page)؛ O01-24 (MMU) | ساختار نگاشت Page توسط MMU | H |
| P01-04-09 | Stack | CORE | O01-27 (Stack) | MATCH | H |
| P01-04-10 | Heap | CORE | O01-28 (Heap) | MATCH | H |
| P01-04-11 | Data Segment | CORE | O01-29 (Data Segment) | MATCH | H |
| P01-04-12 | BSS Segment | EXPANDED | O01-29 (Data Segment) | زیربخش ناحیهٔ داده‌ای (BSS) در کنار Data Segment | H |
| P01-04-13 | Text Segment | CORE | O01-30 (Text Segment) | MATCH | H |
| P01-04-14 | Segmentation Fault | CORE | O01-31 (Segmentation Fault) | MATCH | H |
| P01-04-15 | `mmap()` | CORE | O01-32 (`mmap()`) | MATCH | H |
| P01-05-01 | File System | CORE | O01-33 (File System) | MATCH | H |
| P01-05-02 | File System Structure | EXPANDED | O01-33 (File System) | ساختار درونی File System | H |
| P01-05-03 | Superblock | CORE | O01-34 (Superblock) | MATCH | H |
| P01-05-04 | Block | CORE | O01-35 (Block) | MATCH | H |
| P01-05-05 | Inode | CORE | O01-36 (Inode) | MATCH | H |
| P01-05-06 | Directory | CORE | O01-37 (Directory) | MATCH | H |
| P01-05-07 | Metadata | CORE | O01-38 (Metadata) | MATCH | H |
| P01-05-08 | Hard Link | CORE | O01-39 (Hard Link) | MATCH | H |
| P01-05-09 | Symbolic Link | CORE | O01-40 (Symbolic Link) | MATCH | H |
| P01-05-10 | File System Boundaries | EXPANDED | O01-33 (File System)؛ O01-41 (`mv` داخل و بین File Systemها) | مفهوم زیربنایی تفاوت mv داخل/بین File System | M |
| P01-05-11 | `mv` داخل یک File System | CORE | O01-41 (`mv` داخل و بین File Systemها) | SPLIT | H |
| P01-05-12 | `mv` بین دو File System | CORE | O01-41 (`mv` داخل و بین File Systemها) | SPLIT | H |
| P01-06-01 | File Descriptor | CORE | O01-42 (File Descriptor) | MATCH | H |
| P01-06-02 | File Descriptor Table | EXPANDED | O01-42 (File Descriptor) | ساختار کرنل پشت File Descriptor | H |
| P01-06-03 | stdin | CORE | O01-43 (stdin / stdout / stderr) | SPLIT | H |
| P01-06-04 | stdout | CORE | O01-43 (stdin / stdout / stderr) | SPLIT | H |
| P01-06-05 | stderr | CORE | O01-43 (stdin / stdout / stderr) | SPLIT | H |
| P01-06-06 | `open()` | CORE | O01-44 (`open()`) | MATCH | H |
| P01-06-07 | `read()` | CORE | O01-45 (`read()`) | MATCH | H |
| P01-06-08 | `write()` | CORE | O01-46 (`write()`) | MATCH | H |
| P01-06-09 | `close()` | CORE | O01-47 (`close()`) | MATCH | H |
| P01-06-10 | File Offset | CORE | O01-48 (Offset) | LIGHT | H |
| P01-06-11 | `dup()` | CORE | O01-49 (`dup()`) | MATCH | H |
| P01-06-12 | `dup2()` | CORE | O01-50 (`dup2()`) | MATCH | H |
| P01-06-13 | Redirection | CORE | O01-51 (Redirection) | MATCH | H |
| P01-06-14 | Anonymous Pipe | CORE | O01-52 (Anonymous Pipe) | MATCH | H |
| P01-06-15 | Pipe Buffer | CORE | O01-53 (Pipe Buffer) | MATCH | H |
| P01-06-16 | Blocking I/O | CORE | O01-54 (Blocking) | LIGHT | H |
| P01-06-17 | `SIGPIPE` | CORE | O01-55 (`SIGPIPE`) | MATCH | H |
| P01-06-18 | Named Pipe (FIFO) | CORE | O01-56 (Named Pipe (FIFO)) | MATCH | H |
| P01-07-01 | Device Driver | CORE | O01-57 (Device Driver) | MATCH | H |
| P01-07-02 | `/dev` | CORE | O01-58 (`/dev`) | MATCH | H |
| P01-07-03 | `/dev/null` | CORE | O01-59 (`/dev/null`) | MATCH | H |
| P01-07-04 | Character Device | CORE | O01-60 (Character Device) | MATCH | H |
| P01-07-05 | Block Device | CORE | O01-61 (Block Device) | MATCH | H |
| P01-07-06 | Major Number | CORE | O01-62 (Major / Minor Number) | SPLIT | H |
| P01-07-07 | Minor Number | CORE | O01-62 (Major / Minor Number) | SPLIT | H |
| P01-07-08 | Device Number | EXPANDED | O01-62 (Major / Minor Number) | ترکیب Major/Minor در یک شناسهٔ دستگاه | H |
| P01-07-09 | `mknod` | CORE | O01-63 (`mknod`) | MATCH | H |
| P01-07-10 | TTY | CORE | O01-64 (TTY / PTY) | SPLIT | H |
| P01-07-11 | PTY | CORE | O01-64 (TTY / PTY) | SPLIT | H |
| P01-07-12 | Pseudo Terminal | CORE | O01-65 (Pseudo Terminal) | MATCH | H |
| P01-08-01 | VFS | CORE | O01-66 (VFS) | MATCH | H |
| P01-08-02 | VFS Architecture | EXPANDED | O01-66 (VFS) | معماری داخلی VFS | H |
| P01-08-03 | File Operations | CORE | O01-67 (File Operations) | MATCH | H |
| P01-08-04 | `struct file` | EXPANDED | O01-66 (VFS)؛ O01-67 (File Operations) | ساختار کرنلی که File Operations روی آن کار می‌کند | H |
| P01-08-05 | `struct inode` | EXPANDED | O01-66 (VFS)؛ O01-36 (Inode) | ساختار کرنلی Inode در لایهٔ VFS | H |
| P01-08-06 | `struct dentry` | EXPANDED | O01-68 (Dentry) | ساختار کرنلی Dentry | H |
| P01-08-07 | Dentry | CORE | O01-68 (Dentry) | MATCH | H |
| P01-08-08 | Path Lookup | CORE | O01-69 (Path Lookup) | MATCH | H |
| P01-08-09 | Mount | CORE | O01-70 (Mount) | MATCH | H |
| P01-08-10 | Mount Point | EXPANDED | O01-70 (Mount) | جزء جدایی‌ناپذیر مفهوم Mount | H |
| P01-08-11 | Bind Mount | CORE | O01-71 (Bind Mount) | MATCH | H |
| P01-09-01 | procfs | CORE | O01-72 (procfs) | MATCH | H |
| P01-09-02 | sysfs | CORE | O01-73 (sysfs) | MATCH | H |
| P01-09-03 | udev | CORE | O01-74 (udev) | MATCH | H |
| P01-09-04 | Kernel Information | CORE | O01-75 (Kernel Information) | MATCH | H |
| P01-09-05 | Process Information | CORE | O01-76 (Process Information) | MATCH | H |
| P01-10-01 | I/O Architecture | EXPANDED | §O01-s10 «I/O Stack» | معرفی کلی بخش؛ هم‌ردیف عنوان بخش اصلی | M |
| P01-10-02 | Page Cache | CORE | O01-77 (Page Cache) | MATCH | H |
| P01-10-03 | Buffer Cache | CORE | O01-78 (Buffer Cache) | MATCH | H |
| P01-10-04 | Block Layer | CORE | O01-79 (Block Layer) | MATCH | H |
| P01-10-05 | I/O Scheduler | CORE | O01-80 (I/O Scheduler) | MATCH | H |
| P01-11-01 | نقشه ذهنی کل Kernel | CORE | O01-81 (نقشه ذهنی کل کرنل) | SEMANTIC | H |
| P01-11-02 | ارتباط User Space و Kernel Space | EXPANDED | O01-81 (نقشه ذهنی کل کرنل) | تفکیک نقشهٔ ذهنی کرنل به روابط مشخص | H |
| P01-11-03 | ارتباط Process و Memory | EXPANDED | O01-81 (نقشه ذهنی کل کرنل) | تفکیک نقشهٔ ذهنی کرنل به روابط مشخص | H |
| P01-11-04 | ارتباط File System و VFS | EXPANDED | O01-81 (نقشه ذهنی کل کرنل) | تفکیک نقشهٔ ذهنی کرنل به روابط مشخص | H |
| P01-11-05 | ارتباط Device و Device Driver | EXPANDED | O01-81 (نقشه ذهنی کل کرنل) | تفکیک نقشهٔ ذهنی کرنل به روابط مشخص | H |
| P01-11-06 | ارتباط File I/O و Kernel | EXPANDED | O01-81 (نقشه ذهنی کل کرنل) | تفکیک نقشهٔ ذهنی کرنل به روابط مشخص | H |
| P01-11-07 | ارتباط I/O Stack با Storage | EXPANDED | O01-81 (نقشه ذهنی کل کرنل) | تفکیک نقشهٔ ذهنی کرنل به روابط مشخص | H |
| P01-11-08 | آزمایشگاه جامع Linux Internals | CORE | O01-82 (آزمایشگاه جامع) | LIGHT | H |
| P02-01-01 | BIOS | CORE | O02-01 (BIOS) | MATCH | H |
| P02-01-02 | UEFI | CORE | O02-02 (UEFI) | MATCH | H |
| P02-01-03 | تفاوت BIOS و UEFI | EXPANDED | O02-01 (BIOS)؛ O02-02 (UEFI) | جزئیات عملکرد Firmware | H |
| P02-01-04 | POST | EXPANDED | O02-01 (BIOS)؛ O02-02 (UEFI) | جزئیات عملکرد Firmware | H |
| P02-01-05 | Boot Device | EXPANDED | O02-01 (BIOS)؛ O02-02 (UEFI) | مفهوم مرتبط با انتخاب دستگاه بوت | M |
| P02-01-06 | Firmware Boot Order | EXPANDED | O02-01 (BIOS)؛ O02-02 (UEFI) | جزئیات عملکرد Firmware | H |
| P02-02-01 | Bootloader | EXPANDED | O02-03 (GRUB) | مفهوم عام که GRUB نمونه‌ای از آن است | H |
| P02-02-02 | GRUB | CORE | O02-03 (GRUB) | MATCH | H |
| P02-02-03 | GRUB Configuration | EXPANDED | O02-03 (GRUB) | جزئیات پیکربندی/رابط GRUB | H |
| P02-02-04 | GRUB Menu | EXPANDED | O02-03 (GRUB) | جزئیات پیکربندی/رابط GRUB | H |
| P02-02-05 | Kernel Parameters | EXPANDED | O02-03 (GRUB)؛ O02-04 (Linux Kernel Loading) | پارامترهای ارسالی از GRUB به کرنل | H |
| P02-02-06 | Boot Entries | EXPANDED | O02-03 (GRUB) | جزئیات پیکربندی/رابط GRUB | H |
| P02-03-01 | Linux Kernel Loading | CORE | O02-04 (Linux Kernel Loading) | MATCH | H |
| P02-03-02 | Kernel Image | EXPANDED | O02-04 (Linux Kernel Loading) | مراحل و اجزای بارگذاری/راه‌اندازی کرنل | H |
| P02-03-03 | Kernel Parameters | EXPANDED | O02-04 (Linux Kernel Loading) | مراحل و اجزای بارگذاری/راه‌اندازی کرنل | H |
| P02-03-04 | Kernel Initialization | EXPANDED | O02-04 (Linux Kernel Loading) | مراحل و اجزای بارگذاری/راه‌اندازی کرنل | H |
| P02-03-05 | Hardware Initialization | EXPANDED | O02-04 (Linux Kernel Loading) | مراحل و اجزای بارگذاری/راه‌اندازی کرنل | H |
| P02-03-06 | Driver Initialization | EXPANDED | O02-04 (Linux Kernel Loading) | مراحل و اجزای بارگذاری/راه‌اندازی کرنل | H |
| P02-04-01 | initramfs | CORE | O02-05 (initramfs) | MATCH | H |
| P02-04-02 | initrd | EXPANDED | O02-05 (initramfs) | اجزا و مراحل initramfs | H |
| P02-04-03 | تفاوت initramfs و initrd | EXPANDED | O02-05 (initramfs) | اجزا و مراحل initramfs | H |
| P02-04-04 | Initial Root Filesystem | EXPANDED | O02-05 (initramfs) | اجزا و مراحل initramfs | H |
| P02-04-05 | Early Userspace | EXPANDED | O02-05 (initramfs) | اجزا و مراحل initramfs | H |
| P02-04-06 | Loading Kernel Modules | EXPANDED | O02-05 (initramfs) | اجزا و مراحل initramfs | H |
| P02-04-07 | Root Filesystem Discovery | EXPANDED | O02-05 (initramfs) | اجزا و مراحل initramfs | H |
| P02-04-08 | Root Filesystem Mounting | EXPANDED | O02-05 (initramfs) | اجزا و مراحل initramfs | H |
| P02-04-09 | Switch Root | EXPANDED | O02-05 (initramfs) | اجزا و مراحل initramfs | H |
| P02-04-10 | initramfs Troubleshooting | EXPANDED | O02-05 (initramfs) | اجزا و مراحل initramfs | H |
| P02-05-01 | PID 1 | EXPANDED | O02-06 (systemd) | نقش PID 1 و مراحل راه‌اندازی که systemd انجام می‌دهد | M |
| P02-05-02 | Init Process | EXPANDED | O02-06 (systemd) | نقش PID 1 و مراحل راه‌اندازی که systemd انجام می‌دهد | M |
| P02-05-03 | systemd Initialization | CORE | O02-06 (systemd) | SEMANTIC | M |
| P02-05-04 | System Initialization | EXPANDED | O02-06 (systemd) | نقش PID 1 و مراحل راه‌اندازی که systemd انجام می‌دهد | M |
| P02-05-05 | Userspace Startup | EXPANDED | O02-06 (systemd) | نقش PID 1 و مراحل راه‌اندازی که systemd انجام می‌دهد | M |
| P02-06-01 | systemd Targets | CORE | O02-07 (Targets) | LIGHT | M |
| P02-06-02 | Default Target | EXPANDED | O02-07 (Targets) | جزء Targets | H |
| P02-06-03 | Service Startup | CORE | O02-08 (Service Startup) | MATCH | H |
| P02-06-04 | Boot Sequence | EXPANDED | O02-08 (Service Startup)؛ O02-06 (systemd) | ترتیب اجرای Serviceها هنگام بوت | M |
| P02-06-05 | Boot Troubleshooting | EXPANDED | O02-03 (GRUB)؛ O02-05 (initramfs)؛ O02-06 (systemd)؛ O02-08 (Service Startup) | کاربرد عیب‌یابی زنجیرهٔ بوت | M |
| P02-06-06 | Boot Time Analysis | SUPPLEMENTARY | — | تحلیل زمان بوت ابزار/مهارت جدید است و در رودمپ اصلی نیست | M |
| P03-01-01 | Signal Concept | CORE | O03-01 (Signalها) | SEMANTIC | M |
| P03-01-02 | Signal Generation | EXPANDED | O03-01 (Signalها) | جنبه‌های مکانیزم Signal | H |
| P03-01-03 | Signal Delivery | EXPANDED | O03-01 (Signalها) | جنبه‌های مکانیزم Signal | H |
| P03-01-04 | Signal Handling | EXPANDED | O03-02 (Signal Handler) | عمل اجرای Handler | H |
| P03-01-05 | Default Signal Actions | EXPANDED | O03-01 (Signalها) | جنبه‌های مکانیزم Signal | H |
| P03-01-06 | Signal Handler | CORE | O03-02 (Signal Handler) | MATCH | H |
| P03-01-07 | Signal Mask | EXPANDED | O03-01 (Signalها) | جنبه‌های مکانیزم Signal | H |
| P03-01-08 | Pending Signals | EXPANDED | O03-01 (Signalها) | جنبه‌های مکانیزم Signal | H |
| P03-01-09 | `SIGTERM` | EXPANDED | O03-01 (Signalها) | نمونه‌های مشخص Signal | H |
| P03-01-10 | `SIGKILL` | EXPANDED | O03-01 (Signalها) | نمونه‌های مشخص Signal | H |
| P03-01-11 | `SIGINT` | EXPANDED | O03-01 (Signalها) | نمونه‌های مشخص Signal | H |
| P03-01-12 | `SIGHUP` | EXPANDED | O03-01 (Signalها) | نمونه‌های مشخص Signal | H |
| P03-01-13 | `SIGSTOP` | EXPANDED | O03-01 (Signalها) | نمونه‌های مشخص Signal | H |
| P03-01-14 | `SIGCONT` | EXPANDED | O03-01 (Signalها) | نمونه‌های مشخص Signal | H |
| P03-01-15 | `SIGCHLD` | EXPANDED | O03-01 (Signalها) | نمونه‌های مشخص Signal | H |
| P03-01-16 | `SIGPIPE` | EXPANDED | O03-01 (Signalها) | نمونه‌های مشخص Signal | H |
| P03-02-01 | `kill` | CORE | O03-03 (`kill`) | MATCH | H |
| P03-02-02 | `pkill` | CORE | O03-04 (`pkill`) | MATCH | H |
| P03-02-03 | `killall` | CORE | O03-05 (`killall`) | MATCH | H |
| P03-02-04 | `nohup` | CORE | O03-06 (`nohup`) | MATCH | H |
| P03-02-05 | Process Termination | EXPANDED | O03-03 (`kill`) | اعمال حاصل از kill/Signal | M |
| P03-02-06 | Process Suspension | EXPANDED | O03-03 (`kill`) | اعمال حاصل از kill/Signal | M |
| P03-02-07 | Process Resumption | EXPANDED | O03-03 (`kill`) | اعمال حاصل از kill/Signal | M |
| P03-03-01 | Job | EXPANDED | O03-07 (Job Control) | مفهوم پایه Job | H |
| P03-03-02 | Job Control | CORE | O03-07 (Job Control) | MATCH | H |
| P03-03-03 | Foreground Process | CORE | O03-08 (Foreground / Background) | SPLIT | H |
| P03-03-04 | Background Process | CORE | O03-08 (Foreground / Background) | SPLIT | H |
| P03-03-05 | `&` | EXPANDED | O03-08 (Foreground / Background) | ابزار/نحو Foreground/Background | H |
| P03-03-06 | `jobs` | EXPANDED | O03-07 (Job Control) | ابزار و جنبه‌های Job Control | H |
| P03-03-07 | `bg` | EXPANDED | O03-08 (Foreground / Background) | ابزار/نحو Foreground/Background | H |
| P03-03-08 | `fg` | EXPANDED | O03-08 (Foreground / Background) | ابزار/نحو Foreground/Background | H |
| P03-03-09 | `disown` | EXPANDED | O03-07 (Job Control) | ابزار و جنبه‌های Job Control | H |
| P03-03-10 | Terminal Job Control | EXPANDED | O03-07 (Job Control) | ابزار و جنبه‌های Job Control | H |
| P03-04-01 | Scheduler | CORE | O03-09 (Scheduler) | MATCH | H |
| P03-04-02 | CPU Scheduling | CORE | O03-11 (CPU Scheduling) | MATCH | H |
| P03-04-03 | Scheduling Classes | EXPANDED | O03-09 (Scheduler) | ساختار Scheduler | H |
| P03-04-04 | Process Priority | EXPANDED | O03-10 (nice / renice) | مبنای nice/renice | H |
| P03-04-05 | nice | CORE | O03-10 (nice / renice) | SPLIT | H |
| P03-04-06 | renice | CORE | O03-10 (nice / renice) | SPLIT | H |
| P03-04-07 | Context Switching | EXPANDED | O03-11 (CPU Scheduling) | جزء CPU Scheduling | H |
| P03-04-08 | CPU Time | EXPANDED | O03-11 (CPU Scheduling) | جزء CPU Scheduling | H |
| P04-01-01 | User | CORE | O04-01 (User) | MATCH | H |
| P04-01-02 | Group | CORE | O04-02 (Group) | MATCH | H |
| P04-01-03 | UID | CORE | O04-03 (UID) | MATCH | H |
| P04-01-04 | GID | CORE | O04-04 (GID) | MATCH | H |
| P04-01-05 | Root User | EXPANDED | O04-01 (User)؛ O04-03 (UID) | انواع کاربر بر پایهٔ UID | H |
| P04-01-06 | System User | EXPANDED | O04-01 (User)؛ O04-03 (UID) | انواع کاربر بر پایهٔ UID | H |
| P04-01-07 | Regular User | EXPANDED | O04-01 (User)؛ O04-03 (UID) | انواع کاربر بر پایهٔ UID | H |
| P04-01-08 | `/etc/passwd` | EXPANDED | O04-01 (User) | فایل/دستور مدیریت User | H |
| P04-01-09 | `/etc/shadow` | EXPANDED | O04-01 (User) | فایل/دستور مدیریت User | H |
| P04-01-10 | `/etc/group` | EXPANDED | O04-02 (Group) | فایل/دستور مدیریت Group | H |
| P04-01-11 | `/etc/gshadow` | EXPANDED | O04-02 (Group) | فایل/دستور مدیریت Group | H |
| P04-01-12 | `/etc/skel` | EXPANDED | O04-01 (User) | فایل/دستور مدیریت User | H |
| P04-01-13 | `useradd` | EXPANDED | O04-01 (User) | فایل/دستور مدیریت User | H |
| P04-01-14 | `usermod` | EXPANDED | O04-01 (User) | فایل/دستور مدیریت User | H |
| P04-01-15 | `userdel` | EXPANDED | O04-01 (User) | فایل/دستور مدیریت User | H |
| P04-01-16 | `groupadd` | EXPANDED | O04-02 (Group) | فایل/دستور مدیریت Group | H |
| P04-01-17 | `groupmod` | EXPANDED | O04-02 (Group) | فایل/دستور مدیریت Group | H |
| P04-01-18 | `groupdel` | EXPANDED | O04-02 (Group) | فایل/دستور مدیریت Group | H |
| P04-01-19 | `passwd` | EXPANDED | O04-01 (User) | فایل/دستور مدیریت User | H |
| P04-01-20 | `id` | EXPANDED | O04-01 (User)؛ O04-02 (Group)؛ O04-03 (UID)؛ O04-04 (GID) | ابزار مشاهدهٔ هویت | H |
| P04-01-21 | `groups` | EXPANDED | O04-01 (User)؛ O04-02 (Group)؛ O04-03 (UID)؛ O04-04 (GID) | ابزار مشاهدهٔ هویت | H |
| P04-01-22 | `su` | EXPANDED | O04-01 (User) | ابزار تغییر هویت/ارتقای دسترسی | M |
| P04-01-23 | `sudo` | EXPANDED | O04-01 (User) | ابزار تغییر هویت/ارتقای دسترسی | M |
| P04-02-01 | File Permissions | EXPANDED | O04-05 (chmod) | مدل و نحو مجوزها که chmod تغییر می‌دهد | H |
| P04-02-02 | Read Permission | EXPANDED | O04-05 (chmod) | مدل و نحو مجوزها که chmod تغییر می‌دهد | H |
| P04-02-03 | Write Permission | EXPANDED | O04-05 (chmod) | مدل و نحو مجوزها که chmod تغییر می‌دهد | H |
| P04-02-04 | Execute Permission | EXPANDED | O04-05 (chmod) | مدل و نحو مجوزها که chmod تغییر می‌دهد | H |
| P04-02-05 | Owner | EXPANDED | O04-05 (chmod)؛ O04-06 (chown) | کلاس‌های مجوز Owner/Group/Others | H |
| P04-02-06 | Group | EXPANDED | O04-05 (chmod)؛ O04-06 (chown) | کلاس‌های مجوز Owner/Group/Others | H |
| P04-02-07 | Others | EXPANDED | O04-05 (chmod)؛ O04-06 (chown) | کلاس‌های مجوز Owner/Group/Others | H |
| P04-02-08 | Numeric Permissions | EXPANDED | O04-05 (chmod) | مدل و نحو مجوزها که chmod تغییر می‌دهد | H |
| P04-02-09 | Symbolic Permissions | EXPANDED | O04-05 (chmod) | مدل و نحو مجوزها که chmod تغییر می‌دهد | H |
| P04-02-10 | `chmod` | CORE | O04-05 (chmod) | MATCH | H |
| P04-02-11 | `chown` | CORE | O04-06 (chown) | MATCH | H |
| P04-02-12 | `chgrp` | EXPANDED | O04-06 (chown) | هم‌خانوادهٔ chown | H |
| P04-02-13 | `umask` | CORE | O04-07 (umask) | MATCH | H |
| P04-02-14 | Default Permissions | EXPANDED | O04-07 (umask) | نتیجهٔ umask | H |
| P04-03-01 | ACL | CORE | O04-08 (ACL) | MATCH | H |
| P04-03-02 | Access ACL | EXPANDED | O04-08 (ACL) | جزئیات ACL | H |
| P04-03-03 | Default ACL | EXPANDED | O04-08 (ACL) | جزئیات ACL | H |
| P04-03-04 | `getfacl` | EXPANDED | O04-08 (ACL) | جزئیات ACL | H |
| P04-03-05 | `setfacl` | EXPANDED | O04-08 (ACL) | جزئیات ACL | H |
| P04-03-06 | SUID | CORE | O04-09 (SUID) | MATCH | H |
| P04-03-07 | SGID | CORE | O04-10 (SGID) | MATCH | H |
| P04-03-08 | Sticky Bit | CORE | O04-11 (Sticky Bit) | MATCH | H |
| P04-03-09 | Special Permissions | EXPANDED | O04-09 (SUID)؛ O04-10 (SGID)؛ O04-11 (Sticky Bit) | مفهوم چتری برای SUID/SGID/Sticky | M |
| P04-04-01 | Authentication | EXPANDED | O04-12 (PAM) | مفاهیم و اجزای PAM/احراز هویت | M |
| P04-04-02 | Authorization | EXPANDED | O04-12 (PAM) | مفاهیم و اجزای PAM/احراز هویت | M |
| P04-04-03 | PAM | CORE | O04-12 (PAM) | MATCH | H |
| P04-04-04 | PAM Configuration | EXPANDED | O04-12 (PAM) | مفاهیم و اجزای PAM/احراز هویت | M |
| P04-04-05 | PAM Modules | EXPANDED | O04-12 (PAM) | مفاهیم و اجزای PAM/احراز هویت | M |
| P04-04-06 | Login Authentication | EXPANDED | O04-12 (PAM) | مفاهیم و اجزای PAM/احراز هویت | M |
| P05-01-01 | Package | CORE | O05-02 (Package) | MATCH | H |
| P05-01-02 | Package Format | EXPANDED | O05-02 (Package) | جنبه‌ها و چرخهٔ عمر Package | H |
| P05-01-03 | Package Metadata | EXPANDED | O05-02 (Package) | جنبه‌ها و چرخهٔ عمر Package | H |
| P05-01-04 | Package Repository | CORE | O05-01 (Repository) | LIGHT | M |
| P05-01-05 | Repository Configuration | EXPANDED | O05-01 (Repository) | پیکربندی Repository | H |
| P05-01-06 | Package Dependency | CORE | O05-03 (Dependency) | LIGHT | M |
| P05-01-07 | Dependency Resolution | EXPANDED | O05-03 (Dependency) | فرایند حل Dependency | H |
| P05-01-08 | Package Installation | EXPANDED | O05-02 (Package) | جنبه‌ها و چرخهٔ عمر Package | H |
| P05-01-09 | Package Removal | EXPANDED | O05-02 (Package) | جنبه‌ها و چرخهٔ عمر Package | H |
| P05-01-10 | Package Upgrade | EXPANDED | O05-02 (Package) | جنبه‌ها و چرخهٔ عمر Package | H |
| P05-01-11 | Package Verification | EXPANDED | O05-02 (Package) | جنبه‌ها و چرخهٔ عمر Package | H |
| P05-01-12 | Package Signature | EXPANDED | O05-02 (Package) | جنبه‌ها و چرخهٔ عمر Package | H |
| P05-01-13 | Package Cache | EXPANDED | O05-02 (Package)؛ O05-01 (Repository) | Cache بستهٔ دانلودشده | H |
| P05-02-01 | DEB | EXPANDED | O05-02 (Package)؛ O05-05 (DPKG) | فرمت بستهٔ Debian | H |
| P05-02-02 | APT | CORE | O05-04 (APT) | MATCH | H |
| P05-02-03 | DPKG | CORE | O05-05 (DPKG) | MATCH | H |
| P05-02-04 | `/etc/apt/sources.list` | EXPANDED | O05-01 (Repository)؛ O05-04 (APT) | Repository در APT | H |
| P05-02-05 | APT Repository | EXPANDED | O05-01 (Repository)؛ O05-04 (APT) | Repository در APT | H |
| P05-02-06 | `apt update` | EXPANDED | O05-04 (APT) | زیردستور/ابزار APT | H |
| P05-02-07 | `apt upgrade` | EXPANDED | O05-04 (APT) | زیردستور/ابزار APT | H |
| P05-02-08 | `apt install` | EXPANDED | O05-04 (APT) | زیردستور/ابزار APT | H |
| P05-02-09 | `apt remove` | EXPANDED | O05-04 (APT) | زیردستور/ابزار APT | H |
| P05-02-10 | `apt purge` | EXPANDED | O05-04 (APT) | زیردستور/ابزار APT | H |
| P05-02-11 | `apt autoremove` | EXPANDED | O05-04 (APT) | زیردستور/ابزار APT | H |
| P05-02-12 | `dpkg -i` | EXPANDED | O05-05 (DPKG) | زیردستور DPKG | H |
| P05-02-13 | `dpkg -l` | EXPANDED | O05-05 (DPKG) | زیردستور DPKG | H |
| P05-02-14 | `dpkg -r` | EXPANDED | O05-05 (DPKG) | زیردستور DPKG | H |
| P05-02-15 | `apt-cache` | EXPANDED | O05-04 (APT) | زیردستور/ابزار APT | H |
| P05-03-01 | Pacman | CORE | O05-06 (Pacman) | MATCH | H |
| P05-03-02 | Pacman Configuration | EXPANDED | O05-06 (Pacman) | پیکربندی/دستور/ساختار Pacman | H |
| P05-03-03 | Repository Management | EXPANDED | O05-06 (Pacman) | پیکربندی/دستور/ساختار Pacman | H |
| P05-03-04 | Mirrorlist | EXPANDED | O05-06 (Pacman) | پیکربندی/دستور/ساختار Pacman | H |
| P05-03-05 | `pacman -S` | EXPANDED | O05-06 (Pacman) | پیکربندی/دستور/ساختار Pacman | H |
| P05-03-06 | `pacman -R` | EXPANDED | O05-06 (Pacman) | پیکربندی/دستور/ساختار Pacman | H |
| P05-03-07 | `pacman -U` | EXPANDED | O05-06 (Pacman) | پیکربندی/دستور/ساختار Pacman | H |
| P05-03-08 | `pacman -Q` | EXPANDED | O05-06 (Pacman) | پیکربندی/دستور/ساختار Pacman | H |
| P05-03-09 | `pacman -Syu` | EXPANDED | O05-06 (Pacman) | پیکربندی/دستور/ساختار Pacman | H |
| P05-03-10 | Package Cache | EXPANDED | O05-06 (Pacman) | پیکربندی/دستور/ساختار Pacman | H |
| P05-03-11 | Package Database | EXPANDED | O05-06 (Pacman) | پیکربندی/دستور/ساختار Pacman | H |
| P05-03-12 | AUR | SUPPLEMENTARY | — | AUR/PKGBUILD اکوسیستم تألیف و توزیع بستهٔ جامعه‌ای است و فراتر از مصرف بسته در رودمپ اصلی | M |
| P05-03-13 | PKGBUILD | SUPPLEMENTARY | — | AUR/PKGBUILD اکوسیستم تألیف و توزیع بستهٔ جامعه‌ای است و فراتر از مصرف بسته در رودمپ اصلی | M |
| P05-03-14 | Build Tools | EXPANDED | O05-09 (Build From Source)؛ O05-06 (Pacman) | ابزار ساخت برای بسته‌سازی/Build From Source | M |
| P05-04-01 | RPM | CORE | O05-07 (RPM) | MATCH | H |
| P05-04-02 | DNF | CORE | O05-08 (DNF) | MATCH | H |
| P05-04-03 | RPM Package Format | EXPANDED | O05-07 (RPM) | فرمت و ابزار RPM | H |
| P05-04-04 | Repository Configuration | EXPANDED | O05-01 (Repository)؛ O05-08 (DNF) | Repository در RPM/DNF | H |
| P05-04-05 | `rpm` | EXPANDED | O05-07 (RPM) | فرمت و ابزار RPM | H |
| P05-04-06 | `dnf install` | EXPANDED | O05-08 (DNF) | زیردستور DNF | H |
| P05-04-07 | `dnf remove` | EXPANDED | O05-08 (DNF) | زیردستور DNF | H |
| P05-04-08 | `dnf update` | EXPANDED | O05-08 (DNF) | زیردستور DNF | H |
| P05-04-09 | `dnf search` | EXPANDED | O05-08 (DNF) | زیردستور DNF | H |
| P05-04-10 | `dnf info` | EXPANDED | O05-08 (DNF) | زیردستور DNF | H |
| P05-05-01 | Source Code Distribution | EXPANDED | O05-09 (Build From Source) | تفکیک Build From Source به اجزا | H |
| P05-05-02 | Build Dependencies | EXPANDED | O05-09 (Build From Source) | تفکیک Build From Source به اجزا | H |
| P05-05-03 | Configure | EXPANDED | O05-09 (Build From Source) | تفکیک Build From Source به اجزا | H |
| P05-05-04 | Make | EXPANDED | O05-09 (Build From Source) | تفکیک Build From Source به اجزا | H |
| P05-05-05 | Make Install | EXPANDED | O05-09 (Build From Source) | تفکیک Build From Source به اجزا | H |
| P05-05-06 | Compiler | EXPANDED | O05-09 (Build From Source) | تفکیک Build From Source به اجزا | H |
| P05-05-07 | Build System | EXPANDED | O05-09 (Build From Source) | تفکیک Build From Source به اجزا | H |
| P05-05-08 | Installation Prefix | EXPANDED | O05-09 (Build From Source) | تفکیک Build From Source به اجزا | H |
| P05-05-09 | Uninstallation of Source Packages | EXPANDED | O05-09 (Build From Source) | تفکیک Build From Source به اجزا | H |
| P06-01-01 | systemd Architecture | EXPANDED | PT | مفهوم چتری فاز systemd | M |
| P06-01-02 | PID 1 | EXPANDED | PT | مفهوم چتری فاز systemd | M |
| P06-01-03 | Unit | CORE | O06-01 (Unit) | MATCH | H |
| P06-01-04 | Unit Types | EXPANDED | O06-01 (Unit) | جنبه‌های Unit | H |
| P06-01-05 | Unit Files | EXPANDED | O06-01 (Unit) | جنبه‌های Unit | H |
| P06-01-06 | Unit Configuration | EXPANDED | O06-01 (Unit) | جنبه‌های Unit | H |
| P06-01-07 | Unit Dependencies | EXPANDED | O06-01 (Unit) | جنبه‌های Unit | H |
| P06-01-08 | Unit Relationships | EXPANDED | O06-01 (Unit) | جنبه‌های Unit | H |
| P06-02-01 | Service Unit | CORE | O06-02 (Service) | LIGHT | M |
| P06-02-02 | Service Lifecycle | EXPANDED | O06-02 (Service) | چرخهٔ عمر و ابزار مدیریت Service | H |
| P06-02-03 | `systemctl` | EXPANDED | O06-02 (Service) | چرخهٔ عمر و ابزار مدیریت Service | H |
| P06-02-04 | `start` | EXPANDED | O06-02 (Service) | چرخهٔ عمر و ابزار مدیریت Service | H |
| P06-02-05 | `stop` | EXPANDED | O06-02 (Service) | چرخهٔ عمر و ابزار مدیریت Service | H |
| P06-02-06 | `restart` | EXPANDED | O06-02 (Service) | چرخهٔ عمر و ابزار مدیریت Service | H |
| P06-02-07 | `reload` | EXPANDED | O06-02 (Service) | چرخهٔ عمر و ابزار مدیریت Service | H |
| P06-02-08 | `enable` | EXPANDED | O06-02 (Service) | چرخهٔ عمر و ابزار مدیریت Service | H |
| P06-02-09 | `disable` | EXPANDED | O06-02 (Service) | چرخهٔ عمر و ابزار مدیریت Service | H |
| P06-02-10 | `status` | EXPANDED | O06-02 (Service) | چرخهٔ عمر و ابزار مدیریت Service | H |
| P06-02-11 | `mask` | EXPANDED | O06-02 (Service) | چرخهٔ عمر و ابزار مدیریت Service | H |
| P06-02-12 | `unmask` | EXPANDED | O06-02 (Service) | چرخهٔ عمر و ابزار مدیریت Service | H |
| P06-03-01 | Timer Unit | CORE | O06-03 (Timer) | LIGHT | M |
| P06-03-02 | Target Unit | CORE | O06-04 (Target) | LIGHT | M |
| P06-03-03 | Socket Unit | EXPANDED | O06-05 (Socket Activation) | Unit مربوط به Socket Activation | H |
| P06-03-04 | Mount Unit | EXPANDED | O06-01 (Unit) | انواع دیگر Unit | H |
| P06-03-05 | Automount Unit | EXPANDED | O06-01 (Unit) | انواع دیگر Unit | H |
| P06-03-06 | Path Unit | EXPANDED | O06-01 (Unit) | انواع دیگر Unit | H |
| P06-03-07 | Device Unit | EXPANDED | O06-01 (Unit) | انواع دیگر Unit | H |
| P06-04-01 | Socket Activation | CORE | O06-05 (Socket Activation) | MATCH | H |
| P06-04-02 | Unit Dependencies | EXPANDED | O06-01 (Unit) | وابستگی/ترتیب/پیکربندی Unit | H |
| P06-04-03 | Wants | EXPANDED | O06-01 (Unit) | وابستگی/ترتیب/پیکربندی Unit | H |
| P06-04-04 | Requires | EXPANDED | O06-01 (Unit) | وابستگی/ترتیب/پیکربندی Unit | H |
| P06-04-05 | After | EXPANDED | O06-01 (Unit) | وابستگی/ترتیب/پیکربندی Unit | H |
| P06-04-06 | Before | EXPANDED | O06-01 (Unit) | وابستگی/ترتیب/پیکربندی Unit | H |
| P06-04-07 | Drop-in Configuration | EXPANDED | O06-01 (Unit) | وابستگی/ترتیب/پیکربندی Unit | H |
| P06-04-08 | Systemd Environment | EXPANDED | O06-01 (Unit) | محیط اجرای Unit | M |
| P06-04-09 | Systemd Journal | CORE | O06-06 (Journal) | LIGHT | M |
| P06-04-10 | `systemd-analyze` | SUPPLEMENTARY | — | systemd-analyze ابزار تحلیل عملکرد بوت است و در رودمپ اصلی نیامده | M |
| P06-04-11 | `systemd-analyze blame` | SUPPLEMENTARY | — | systemd-analyze ابزار تحلیل عملکرد بوت است و در رودمپ اصلی نیامده | M |
| P06-04-12 | `systemd-analyze critical-chain` | SUPPLEMENTARY | — | systemd-analyze ابزار تحلیل عملکرد بوت است و در رودمپ اصلی نیامده | M |
| P07-01-01 | Logging Fundamentals | EXPANDED | O07-01 (`/var/log`) | مفاهیم و ابزار پیرامون لاگ‌های /var/log | H |
| P07-01-02 | System Logs | EXPANDED | O07-01 (`/var/log`) | مفاهیم و ابزار پیرامون لاگ‌های /var/log | H |
| P07-01-03 | `/var/log` | CORE | O07-01 (`/var/log`) | MATCH | H |
| P07-01-04 | Log Files | EXPANDED | O07-01 (`/var/log`) | مفاهیم و ابزار پیرامون لاگ‌های /var/log | H |
| P07-01-05 | Log Rotation | EXPANDED | O07-01 (`/var/log`) | مفاهیم و ابزار پیرامون لاگ‌های /var/log | H |
| P07-01-06 | logrotate | EXPANDED | O07-01 (`/var/log`) | مفاهیم و ابزار پیرامون لاگ‌های /var/log | H |
| P07-01-07 | rsyslog | EXPANDED | O07-01 (`/var/log`) | سازوکار تولید لاگ‌های کلاسیک | M |
| P07-01-08 | syslog | EXPANDED | O07-01 (`/var/log`) | سازوکار تولید لاگ‌های کلاسیک | M |
| P07-01-09 | Log Levels | EXPANDED | O07-01 (`/var/log`) | مفاهیم و ابزار پیرامون لاگ‌های /var/log | H |
| P07-01-10 | Kernel Logs | EXPANDED | O07-03 (`dmesg`) | لاگ کرنل که dmesg نمایش می‌دهد | H |
| P07-01-11 | `dmesg` | CORE | O07-03 (`dmesg`) | MATCH | H |
| P07-01-12 | Journal | EXPANDED | O07-02 (`journalctl`) | Journal و جنبه‌های journalctl | H |
| P07-01-13 | `journalctl` | CORE | O07-02 (`journalctl`) | MATCH | H |
| P07-01-14 | Persistent Journal | EXPANDED | O07-02 (`journalctl`) | Journal و جنبه‌های journalctl | H |
| P07-01-15 | Boot Logs | EXPANDED | O07-02 (`journalctl`) | Journal و جنبه‌های journalctl | H |
| P07-01-16 | Service Logs | EXPANDED | O07-02 (`journalctl`) | Journal و جنبه‌های journalctl | H |
| P07-02-01 | System Monitoring Fundamentals | EXPANDED | PT | مفاهیم پایه پایش | M |
| P07-02-02 | `top` | CORE | O07-04 (`top`) | MATCH | H |
| P07-02-03 | `htop` | CORE | O07-05 (`htop`) | MATCH | H |
| P07-02-04 | `uptime` | CORE | O07-09 (`uptime`) | MATCH | H |
| P07-02-05 | `free` | CORE | O07-08 (`free`) | MATCH | H |
| P07-02-06 | `vmstat` | CORE | O07-06 (`vmstat`) | MATCH | H |
| P07-02-07 | `iostat` | CORE | O07-07 (`iostat`) | MATCH | H |
| P07-02-08 | CPU Monitoring | EXPANDED | O07-04 (`top`) | جنبهٔ CPU در top | H |
| P07-02-09 | Memory Monitoring | EXPANDED | O07-08 (`free`) | جنبهٔ Memory در free | H |
| P07-02-10 | Disk Monitoring | EXPANDED | O07-07 (`iostat`) | جنبهٔ Disk در iostat | H |
| P07-02-11 | Load Average | EXPANDED | O07-09 (`uptime`) | Load Average در uptime | H |
| P07-02-12 | Resource Utilization | EXPANDED | O07-04 (`top`)؛ O07-08 (`free`)؛ O07-06 (`vmstat`)؛ O07-07 (`iostat`) | جمع‌بندی منابع | M |
| P07-03-01 | Log Analysis | EXPANDED | O07-01 (`/var/log`)؛ O07-02 (`journalctl`) | کاربرد عملی لاگ‌ها | M |
| P07-03-02 | Process Analysis | EXPANDED | O07-04 (`top`)؛ O07-05 (`htop`) | کاربرد top/htop | M |
| P07-03-03 | Memory Analysis | EXPANDED | O07-08 (`free`)؛ O07-06 (`vmstat`) | کاربرد free/vmstat | M |
| P07-03-04 | CPU Analysis | EXPANDED | O07-04 (`top`)؛ O07-06 (`vmstat`) | کاربرد top/vmstat | M |
| P07-03-05 | I/O Analysis | EXPANDED | O07-07 (`iostat`)؛ O07-06 (`vmstat`) | کاربرد iostat/vmstat | M |
| P07-03-06 | System Bottlenecks | EXPANDED | O07-06 (`vmstat`)؛ O07-07 (`iostat`) | سنتز ابزارهای پایش | M |
| P08-01-01 | Computer Networking | EXPANDED | O08-01 (OSI)؛ O08-02 (TCP/IP) | چارچوب کلی معماری شبکه | M |
| P08-01-02 | Network Architecture | EXPANDED | O08-01 (OSI)؛ O08-02 (TCP/IP) | چارچوب کلی معماری شبکه | M |
| P08-01-03 | OSI Model | CORE | O08-01 (OSI) | LIGHT | M |
| P08-01-04 | Physical Layer | EXPANDED | O08-01 (OSI) | لایه‌های OSI | H |
| P08-01-05 | Data Link Layer | EXPANDED | O08-01 (OSI) | لایه‌های OSI | H |
| P08-01-06 | Network Layer | EXPANDED | O08-01 (OSI) | لایه‌های OSI | H |
| P08-01-07 | Transport Layer | EXPANDED | O08-01 (OSI) | لایه‌های OSI | H |
| P08-01-08 | Session Layer | EXPANDED | O08-01 (OSI) | لایه‌های OSI | H |
| P08-01-09 | Presentation Layer | EXPANDED | O08-01 (OSI) | لایه‌های OSI | H |
| P08-01-10 | Application Layer | EXPANDED | O08-01 (OSI) | لایه‌های OSI | H |
| P08-01-11 | TCP/IP Model | CORE | O08-02 (TCP/IP) | LIGHT | M |
| P08-01-12 | Encapsulation | EXPANDED | O08-01 (OSI)؛ O08-02 (TCP/IP) | سازوکار عبور داده در لایه‌ها | H |
| P08-01-13 | Decapsulation | EXPANDED | O08-01 (OSI)؛ O08-02 (TCP/IP) | سازوکار عبور داده در لایه‌ها | H |
| P08-02-01 | IP Address | CORE | O08-03 (IP Address) | MATCH | H |
| P08-02-02 | IPv4 | EXPANDED | O08-03 (IP Address) | انواع/نسخه‌های IP Address | H |
| P08-02-03 | IPv6 | EXPANDED | O08-03 (IP Address) | انواع/نسخه‌های IP Address | H |
| P08-02-04 | Public IP | EXPANDED | O08-03 (IP Address) | انواع/نسخه‌های IP Address | H |
| P08-02-05 | Private IP | EXPANDED | O08-03 (IP Address) | انواع/نسخه‌های IP Address | H |
| P08-02-06 | Loopback | EXPANDED | O08-03 (IP Address) | انواع/نسخه‌های IP Address | H |
| P08-02-07 | Subnet Mask | EXPANDED | O08-04 (CIDR) | اجزای آدرس‌دهی CIDR | H |
| P08-02-08 | CIDR | CORE | O08-04 (CIDR) | MATCH | H |
| P08-02-09 | Network Address | EXPANDED | O08-04 (CIDR) | اجزای آدرس‌دهی CIDR | H |
| P08-02-10 | Broadcast Address | EXPANDED | O08-04 (CIDR) | اجزای آدرس‌دهی CIDR | H |
| P08-02-11 | Default Gateway | EXPANDED | O08-05 (Routing) | اجزای Routing | H |
| P08-02-12 | MAC Address | EXPANDED | O08-06 (ARP) | آدرس لایه ۲ که ARP نگاشت می‌کند | H |
| P08-02-13 | ARP | CORE | O08-06 (ARP) | MATCH | H |
| P08-02-14 | Routing | CORE | O08-05 (Routing) | MATCH | H |
| P08-02-15 | Routing Table | EXPANDED | O08-05 (Routing) | اجزای Routing | H |
| P08-02-16 | Static Routing | EXPANDED | O08-05 (Routing) | اجزای Routing | H |
| P08-02-17 | Default Route | EXPANDED | O08-05 (Routing) | اجزای Routing | H |
| P08-03-01 | TCP | CORE | O08-09 (TCP) | MATCH | H |
| P08-03-02 | UDP | CORE | O08-10 (UDP) | MATCH | H |
| P08-03-03 | TCP Three-Way Handshake | EXPANDED | O08-09 (TCP) | جزئیات TCP | H |
| P08-03-04 | TCP Connection Termination | EXPANDED | O08-09 (TCP) | جزئیات TCP | H |
| P08-03-05 | TCP Ports | EXPANDED | O08-09 (TCP) | جزئیات TCP | H |
| P08-03-06 | UDP Ports | EXPANDED | O08-10 (UDP) | پورت UDP | H |
| P08-03-07 | Socket | CORE | O08-08 (Socket) | MATCH | H |
| P08-03-08 | Socket Address | EXPANDED | O08-08 (Socket) | جنبه‌های Socket | H |
| P08-03-09 | Listening Socket | EXPANDED | O08-08 (Socket) | جنبه‌های Socket | H |
| P08-03-10 | Established Connection | EXPANDED | O08-08 (Socket) | جنبه‌های Socket | H |
| P08-04-01 | DNS | CORE | O08-07 (DNS) | MATCH | H |
| P08-04-02 | DNS Resolution | EXPANDED | O08-07 (DNS) | جنبه‌های DNS | H |
| P08-04-03 | DNS Records | EXPANDED | O08-07 (DNS) | جنبه‌های DNS | H |
| P08-04-04 | HTTP | SUPPLEMENTARY | — | پروتکل لایه کاربرد جدید که در رودمپ اصلی نیست | H |
| P08-04-05 | HTTPS | SUPPLEMENTARY | — | HTTPS (HTTP+TLS) پروتکل/موضوع جدید است | M |
| P08-04-06 | SSH | CORE | O08-11 (SSH) | MATCH | H |
| P08-04-07 | DHCP | SUPPLEMENTARY | — | پروتکل لایه کاربرد جدید که در رودمپ اصلی نیست | H |
| P08-04-08 | FTP | SUPPLEMENTARY | — | پروتکل لایه کاربرد جدید که در رودمپ اصلی نیست | H |
| P08-04-09 | SFTP | EXPANDED | O08-11 (SSH) | SFTP روی SSH اجرا می‌شود | M |
| P08-05-01 | `ip` | CORE | O08-13 (`ip`) | MATCH | H |
| P08-05-02 | `ip addr` | EXPANDED | O08-13 (`ip`) | زیردستور ip | H |
| P08-05-03 | `ip link` | EXPANDED | O08-13 (`ip`) | زیردستور ip | H |
| P08-05-04 | `ip route` | EXPANDED | O08-13 (`ip`) | زیردستور ip | H |
| P08-05-05 | `ss` | CORE | O08-14 (`ss`) | MATCH | H |
| P08-05-06 | `ping` | CORE | O08-15 (`ping`) | MATCH | H |
| P08-05-07 | `traceroute` | EXPANDED | O08-15 (`ping`) | ابزار هم‌خانوادهٔ تشخیص مسیر/دسترسی ping | M |
| P08-05-08 | `tracepath` | EXPANDED | O08-15 (`ping`) | ابزار هم‌خانوادهٔ تشخیص مسیر/دسترسی ping | M |
| P08-05-09 | `netstat` | EXPANDED | O08-14 (`ss`) | ابزار قدیمی هم‌کارکرد ss | H |
| P08-05-10 | `dig` | EXPANDED | O08-07 (DNS) | ابزار پرس‌وجوی DNS | H |
| P08-05-11 | `nslookup` | EXPANDED | O08-07 (DNS) | ابزار پرس‌وجوی DNS | H |
| P08-05-12 | `host` | EXPANDED | O08-07 (DNS) | ابزار پرس‌وجوی DNS | H |
| P08-05-13 | `curl` | SUPPLEMENTARY | — | curl/wget ابزار جدید کلاینت HTTP برای دانلود/تست اند و در رودمپ اصلی نیستند | M |
| P08-05-14 | `wget` | SUPPLEMENTARY | — | curl/wget ابزار جدید کلاینت HTTP برای دانلود/تست اند و در رودمپ اصلی نیستند | M |
| P08-05-15 | `tcpdump` | CORE | O08-16 (`tcpdump`) | MATCH | H |
| P08-06-01 | Network Interface | EXPANDED | O08-13 (`ip`) | پیکربندی رابط شبکه با ip | M |
| P08-06-02 | Network Configuration | EXPANDED | O08-13 (`ip`) | پیکربندی رابط شبکه با ip | M |
| P08-06-03 | NetworkManager | SUPPLEMENTARY | — | NetworkManager ابزار/سرویس جدید مدیریت شبکه است | M |
| P08-06-04 | Firewall | CORE | O08-12 (Firewall) | MATCH | H |
| P08-06-05 | Packet Filtering | EXPANDED | O08-12 (Firewall) | عمل اصلی Firewall | H |
| P08-06-06 | Port Management | EXPANDED | O08-08 (Socket)؛ O08-14 (`ss`) | مدیریت پورت/Socket | M |
| P08-06-07 | SSH Configuration | EXPANDED | O08-11 (SSH) | پیکربندی و احراز هویت SSH | H |
| P08-06-08 | SSH Key Authentication | EXPANDED | O08-11 (SSH) | پیکربندی و احراز هویت SSH | H |
| P08-06-09 | Network Troubleshooting | EXPANDED | O08-15 (`ping`)؛ O08-13 (`ip`)؛ O08-14 (`ss`)؛ O08-16 (`tcpdump`) | کاربرد ابزارهای شبکه | M |
| P09-01-01 | Storage Architecture | EXPANDED | O09-01 (HDD / SSD) | چارچوب کلی ذخیره‌سازی | M |
| P09-01-02 | HDD | CORE | O09-01 (HDD / SSD) | SPLIT | H |
| P09-01-03 | SSD | CORE | O09-01 (HDD / SSD) | SPLIT | H |
| P09-01-04 | SATA | EXPANDED | O09-01 (HDD / SSD) | رابط/واحد/کنترلر دستگاه ذخیره‌سازی | H |
| P09-01-05 | NVMe | EXPANDED | O09-01 (HDD / SSD) | رابط/واحد/کنترلر دستگاه ذخیره‌سازی | H |
| P09-01-06 | Block Device | EXPANDED | O09-01 (HDD / SSD) | رابط/واحد/کنترلر دستگاه ذخیره‌سازی | H |
| P09-01-07 | Sector | EXPANDED | O09-01 (HDD / SSD) | رابط/واحد/کنترلر دستگاه ذخیره‌سازی | H |
| P09-01-08 | Block | EXPANDED | O09-01 (HDD / SSD) | رابط/واحد/کنترلر دستگاه ذخیره‌سازی | H |
| P09-01-09 | Storage Controller | EXPANDED | O09-01 (HDD / SSD) | رابط/واحد/کنترلر دستگاه ذخیره‌سازی | H |
| P09-01-10 | Device Identification | EXPANDED | O09-02 (Partition) | شناسایی دستگاه/پارتیشن | M |
| P09-02-01 | Partition | CORE | O09-02 (Partition) | MATCH | H |
| P09-02-02 | Partition Table | EXPANDED | O09-02 (Partition) | ساختار/ابزار پارتیشن‌بندی | H |
| P09-02-03 | MBR | CORE | O09-03 (GPT / MBR) | SPLIT | H |
| P09-02-04 | GPT | CORE | O09-03 (GPT / MBR) | SPLIT | H |
| P09-02-05 | Primary Partition | EXPANDED | O09-03 (GPT / MBR) | انواع پارتیشن در MBR | H |
| P09-02-06 | Extended Partition | EXPANDED | O09-03 (GPT / MBR) | انواع پارتیشن در MBR | H |
| P09-02-07 | Logical Partition | EXPANDED | O09-03 (GPT / MBR) | انواع پارتیشن در MBR | H |
| P09-02-08 | EFI System Partition | EXPANDED | O09-03 (GPT / MBR) | EFI System Partition در GPT/UEFI | H |
| P09-02-09 | Partition Alignment | EXPANDED | O09-02 (Partition) | ساختار/ابزار پارتیشن‌بندی | H |
| P09-02-10 | `fdisk` | EXPANDED | O09-02 (Partition) | ساختار/ابزار پارتیشن‌بندی | H |
| P09-02-11 | `gdisk` | EXPANDED | O09-02 (Partition) | ساختار/ابزار پارتیشن‌بندی | H |
| P09-02-12 | `parted` | EXPANDED | O09-02 (Partition) | ساختار/ابزار پارتیشن‌بندی | H |
| P09-02-13 | `lsblk` | EXPANDED | O09-02 (Partition) | ابزار مشاهده/شناسایی پارتیشن | M |
| P09-02-14 | `blkid` | EXPANDED | O09-02 (Partition) | ابزار مشاهده/شناسایی پارتیشن | M |
| P09-03-01 | Mount | CORE | O09-04 (Mount) | MATCH | H |
| P09-03-02 | Mount Point | EXPANDED | O09-04 (Mount) | جزئیات Mount | H |
| P09-03-03 | `mount` | EXPANDED | O09-04 (Mount) | جزئیات Mount | H |
| P09-03-04 | `umount` | EXPANDED | O09-04 (Mount) | جزئیات Mount | H |
| P09-03-05 | `/etc/fstab` | EXPANDED | O09-04 (Mount) | جزئیات Mount | H |
| P09-03-06 | UUID | EXPANDED | O09-04 (Mount) | جزئیات Mount | H |
| P09-03-07 | Filesystem Mount Options | EXPANDED | O09-04 (Mount) | جزئیات Mount | H |
| P09-03-08 | Automatic Mounting | EXPANDED | O09-04 (Mount) | جزئیات Mount | H |
| P09-04-01 | Swap Space | CORE | O09-05 (Swap) | LIGHT | M |
| P09-04-02 | Swap Partition | EXPANDED | O09-05 (Swap) | جزئیات Swap | H |
| P09-04-03 | Swap File | EXPANDED | O09-05 (Swap) | جزئیات Swap | H |
| P09-04-04 | Swappiness | EXPANDED | O09-05 (Swap) | جزئیات Swap | H |
| P09-04-05 | `mkswap` | EXPANDED | O09-05 (Swap) | جزئیات Swap | H |
| P09-04-06 | `swapon` | EXPANDED | O09-05 (Swap) | جزئیات Swap | H |
| P09-04-07 | `swapoff` | EXPANDED | O09-05 (Swap) | جزئیات Swap | H |
| P09-04-08 | `/proc/swaps` | EXPANDED | O09-05 (Swap) | جزئیات Swap | H |
| P09-05-01 | Logical Volume Management | CORE | O09-06 (LVM) | SEMANTIC | M |
| P09-05-02 | Physical Volume | EXPANDED | O09-06 (LVM) | اجزا و عملیات LVM | H |
| P09-05-03 | Volume Group | EXPANDED | O09-06 (LVM) | اجزا و عملیات LVM | H |
| P09-05-04 | Logical Volume | EXPANDED | O09-06 (LVM) | اجزا و عملیات LVM | H |
| P09-05-05 | PV | EXPANDED | O09-06 (LVM) | اجزا و عملیات LVM | H |
| P09-05-06 | VG | EXPANDED | O09-06 (LVM) | اجزا و عملیات LVM | H |
| P09-05-07 | LV | EXPANDED | O09-06 (LVM) | اجزا و عملیات LVM | H |
| P09-05-08 | `pvcreate` | EXPANDED | O09-06 (LVM) | اجزا و عملیات LVM | H |
| P09-05-09 | `vgcreate` | EXPANDED | O09-06 (LVM) | اجزا و عملیات LVM | H |
| P09-05-10 | `lvcreate` | EXPANDED | O09-06 (LVM) | اجزا و عملیات LVM | H |
| P09-05-11 | Volume Extension | EXPANDED | O09-06 (LVM) | اجزا و عملیات LVM | H |
| P09-05-12 | Volume Reduction | EXPANDED | O09-06 (LVM) | اجزا و عملیات LVM | H |
| P09-05-13 | LVM Snapshots | EXPANDED | O09-06 (LVM) | اجزا و عملیات LVM | H |
| P09-06-01 | RAID Fundamentals | CORE | O09-07 (RAID) | LIGHT | M |
| P09-06-02 | RAID 0 | EXPANDED | O09-07 (RAID) | سطوح و ابزار RAID | H |
| P09-06-03 | RAID 1 | EXPANDED | O09-07 (RAID) | سطوح و ابزار RAID | H |
| P09-06-04 | RAID 5 | EXPANDED | O09-07 (RAID) | سطوح و ابزار RAID | H |
| P09-06-05 | RAID 6 | EXPANDED | O09-07 (RAID) | سطوح و ابزار RAID | H |
| P09-06-06 | RAID 10 | EXPANDED | O09-07 (RAID) | سطوح و ابزار RAID | H |
| P09-06-07 | Software RAID | EXPANDED | O09-07 (RAID) | سطوح و ابزار RAID | H |
| P09-06-08 | `mdadm` | EXPANDED | O09-07 (RAID) | سطوح و ابزار RAID | H |
| P09-06-09 | RAID Recovery | EXPANDED | O09-07 (RAID) | سطوح و ابزار RAID | H |
| P09-07-01 | Filesystem Fundamentals | EXPANDED | O09-08 (ext4)؛ O09-09 (xfs)؛ O09-10 (btrfs) | مبانی مشترک Filesystemها | M |
| P09-07-02 | ext4 | CORE | O09-08 (ext4) | MATCH | H |
| P09-07-03 | XFS | CORE | O09-09 (xfs) | MATCH | H |
| P09-07-04 | Btrfs | CORE | O09-10 (btrfs) | MATCH | H |
| P09-07-05 | Filesystem Creation | EXPANDED | O09-08 (ext4)؛ O09-09 (xfs)؛ O09-10 (btrfs) | عملیات و مقایسهٔ Filesystemها | H |
| P09-07-06 | Filesystem Checking | EXPANDED | O09-08 (ext4)؛ O09-09 (xfs)؛ O09-10 (btrfs) | عملیات و مقایسهٔ Filesystemها | H |
| P09-07-07 | Filesystem Repair | EXPANDED | O09-08 (ext4)؛ O09-09 (xfs)؛ O09-10 (btrfs) | عملیات و مقایسهٔ Filesystemها | H |
| P09-07-08 | `mkfs` | EXPANDED | O09-08 (ext4)؛ O09-09 (xfs)؛ O09-10 (btrfs) | عملیات و مقایسهٔ Filesystemها | H |
| P09-07-09 | `fsck` | EXPANDED | O09-08 (ext4)؛ O09-09 (xfs)؛ O09-10 (btrfs) | عملیات و مقایسهٔ Filesystemها | H |
| P09-07-10 | Filesystem Features | EXPANDED | O09-08 (ext4)؛ O09-09 (xfs)؛ O09-10 (btrfs) | عملیات و مقایسهٔ Filesystemها | H |
| P09-07-11 | Filesystem Comparison | EXPANDED | O09-08 (ext4)؛ O09-09 (xfs)؛ O09-10 (btrfs) | عملیات و مقایسهٔ Filesystemها | H |
| P10-01-01 | Shell | EXPANDED | O10-01 (Bash) | مبانی Shell/Bash | H |
| P10-01-02 | Bash | CORE | O10-01 (Bash) | MATCH | H |
| P10-01-03 | Bash Architecture | EXPANDED | O10-01 (Bash) | مبانی Shell/Bash | H |
| P10-01-04 | Interactive Shell | EXPANDED | O10-01 (Bash) | مبانی Shell/Bash | H |
| P10-01-05 | Non-Interactive Shell | EXPANDED | O10-01 (Bash) | مبانی Shell/Bash | H |
| P10-01-06 | Login Shell | EXPANDED | O10-01 (Bash) | مبانی Shell/Bash | H |
| P10-01-07 | Non-Login Shell | EXPANDED | O10-01 (Bash) | مبانی Shell/Bash | H |
| P10-01-08 | Shell Configuration Files | EXPANDED | O10-01 (Bash) | مبانی Shell/Bash | H |
| P10-01-09 | `.bashrc` | EXPANDED | O10-01 (Bash) | مبانی Shell/Bash | H |
| P10-01-10 | `.bash_profile` | EXPANDED | O10-01 (Bash) | مبانی Shell/Bash | H |
| P10-01-11 | `.profile` | EXPANDED | O10-01 (Bash) | مبانی Shell/Bash | H |
| P10-02-01 | Variables | CORE | O10-02 (Variables) | MATCH | H |
| P10-02-02 | Environment Variables | EXPANDED | O10-02 (Variables) | انواع و ابزار Variables | H |
| P10-02-03 | Local Variables | EXPANDED | O10-02 (Variables) | انواع و ابزار Variables | H |
| P10-02-04 | Export | EXPANDED | O10-02 (Variables) | انواع و ابزار Variables | H |
| P10-02-05 | `export` | EXPANDED | O10-02 (Variables) | انواع و ابزار Variables | H |
| P10-02-06 | `env` | EXPANDED | O10-02 (Variables) | انواع و ابزار Variables | H |
| P10-02-07 | `printenv` | EXPANDED | O10-02 (Variables) | انواع و ابزار Variables | H |
| P10-02-08 | `$PATH` | EXPANDED | O10-02 (Variables) | انواع و ابزار Variables | H |
| P10-02-09 | `$HOME` | EXPANDED | O10-02 (Variables) | انواع و ابزار Variables | H |
| P10-02-10 | `$USER` | EXPANDED | O10-02 (Variables) | انواع و ابزار Variables | H |
| P10-02-11 | `$SHELL` | EXPANDED | O10-02 (Variables) | انواع و ابزار Variables | H |
| P10-03-01 | Parameter Expansion | EXPANDED | O10-03 (Expansion) | انواع Expansion | H |
| P10-03-02 | Command Substitution | EXPANDED | O10-03 (Expansion) | انواع Expansion | H |
| P10-03-03 | Arithmetic Expansion | EXPANDED | O10-03 (Expansion) | انواع Expansion | H |
| P10-03-04 | Brace Expansion | EXPANDED | O10-03 (Expansion) | انواع Expansion | H |
| P10-03-05 | Tilde Expansion | EXPANDED | O10-03 (Expansion) | انواع Expansion | H |
| P10-03-06 | Process Substitution | EXPANDED | O10-03 (Expansion) | انواع Expansion | H |
| P10-04-01 | Single Quotes | EXPANDED | O10-04 (Quoting) | سازوکارهای Quoting | H |
| P10-04-02 | Double Quotes | EXPANDED | O10-04 (Quoting) | سازوکارهای Quoting | H |
| P10-04-03 | Escape Character | EXPANDED | O10-04 (Quoting) | سازوکارهای Quoting | H |
| P10-04-04 | Word Splitting | EXPANDED | O10-04 (Quoting)؛ O10-03 (Expansion) | Word Splitting پس از Expansion | H |
| P10-04-05 | Filename Expansion | EXPANDED | O10-05 (Globbing)؛ O10-03 (Expansion) | Filename Expansion = Globbing | H |
| P10-04-06 | Globbing | CORE | O10-05 (Globbing) | MATCH | H |
| P10-04-07 | Wildcards | EXPANDED | O10-05 (Globbing) | الگوهای Globbing | H |
| P10-04-08 | `*` | EXPANDED | O10-05 (Globbing) | الگوهای Globbing | H |
| P10-04-09 | `?` | EXPANDED | O10-05 (Globbing) | الگوهای Globbing | H |
| P10-04-10 | `[]` | EXPANDED | O10-05 (Globbing) | الگوهای Globbing | H |
| P10-05-01 | Functions | CORE | O10-06 (Functions) | MATCH | H |
| P10-05-02 | Function Arguments | EXPANDED | O10-06 (Functions) | جزئیات Functions | H |
| P10-05-03 | Positional Parameters | EXPANDED | O10-06 (Functions) | جزئیات Functions | H |
| P10-05-04 | `$1` | EXPANDED | O10-06 (Functions) | جزئیات Functions | H |
| P10-05-05 | `$2` | EXPANDED | O10-06 (Functions) | جزئیات Functions | H |
| P10-05-06 | `$@` | EXPANDED | O10-06 (Functions) | جزئیات Functions | H |
| P10-05-07 | `$*` | EXPANDED | O10-06 (Functions) | جزئیات Functions | H |
| P10-05-08 | `$#` | EXPANDED | O10-06 (Functions) | جزئیات Functions | H |
| P10-05-09 | `$?` | EXPANDED | O10-06 (Functions) | جزئیات Functions | H |
| P10-05-10 | `return` | EXPANDED | O10-06 (Functions) | جزئیات Functions | H |
| P10-05-11 | `exit` | EXPANDED | O10-06 (Functions) | جزئیات Functions | H |
| P10-06-01 | Conditions | CORE | O10-07 (Condition) | LIGHT | M |
| P10-06-02 | `if` | EXPANDED | O10-07 (Condition) | ساختارها و آزمون‌های شرطی | H |
| P10-06-03 | `elif` | EXPANDED | O10-07 (Condition) | ساختارها و آزمون‌های شرطی | H |
| P10-06-04 | `else` | EXPANDED | O10-07 (Condition) | ساختارها و آزمون‌های شرطی | H |
| P10-06-05 | `case` | EXPANDED | O10-07 (Condition) | ساختارها و آزمون‌های شرطی | H |
| P10-06-06 | `test` | EXPANDED | O10-07 (Condition) | ساختارها و آزمون‌های شرطی | H |
| P10-06-07 | `[ ]` | EXPANDED | O10-07 (Condition) | ساختارها و آزمون‌های شرطی | H |
| P10-06-08 | `[[ ]]` | EXPANDED | O10-07 (Condition) | ساختارها و آزمون‌های شرطی | H |
| P10-06-09 | String Comparison | EXPANDED | O10-07 (Condition) | ساختارها و آزمون‌های شرطی | H |
| P10-06-10 | Numeric Comparison | EXPANDED | O10-07 (Condition) | ساختارها و آزمون‌های شرطی | H |
| P10-06-11 | File Tests | EXPANDED | O10-07 (Condition) | ساختارها و آزمون‌های شرطی | H |
| P10-07-01 | `for` | EXPANDED | O10-08 (Loop) | ساختار و کنترل Loop | H |
| P10-07-02 | `while` | EXPANDED | O10-08 (Loop) | ساختار و کنترل Loop | H |
| P10-07-03 | `until` | EXPANDED | O10-08 (Loop) | ساختار و کنترل Loop | H |
| P10-07-04 | `break` | EXPANDED | O10-08 (Loop) | ساختار و کنترل Loop | H |
| P10-07-05 | `continue` | EXPANDED | O10-08 (Loop) | ساختار و کنترل Loop | H |
| P10-07-06 | Loop Control | EXPANDED | O10-08 (Loop) | ساختار و کنترل Loop | H |
| P10-08-01 | Script Structure | EXPANDED | O10-09 (Script) | اجزای Script | H |
| P10-08-02 | Shebang | EXPANDED | O10-09 (Script) | اجزای Script | H |
| P10-08-03 | Script Permissions | EXPANDED | O10-09 (Script) | اجزای Script | H |
| P10-08-04 | Script Execution | EXPANDED | O10-09 (Script) | اجزای Script | H |
| P10-08-05 | Exit Status | EXPANDED | O10-09 (Script) | اجزای Script | H |
| P10-08-06 | Error Handling | EXPANDED | O10-09 (Script) | اجزای Script | H |
| P10-08-07 | Input Handling | EXPANDED | O10-09 (Script) | اجزای Script | H |
| P10-08-08 | Output Handling | EXPANDED | O10-09 (Script) | اجزای Script | H |
| P10-08-09 | Debugging | EXPANDED | O10-09 (Script) | اجزای Script | H |
| P10-08-10 | ShellCheck | EXPANDED | O10-09 (Script) | اجزای Script | H |
| P10-09-01 | Cron | CORE | O10-10 (Cron) | MATCH | H |
| P10-09-02 | Crontab | EXPANDED | O10-10 (Cron) | جنبه‌های Cron | H |
| P10-09-03 | Cron Jobs | EXPANDED | O10-10 (Cron) | جنبه‌های Cron | H |
| P10-09-04 | `crontab` | EXPANDED | O10-10 (Cron) | جنبه‌های Cron | H |
| P10-09-05 | Scheduled Tasks | EXPANDED | O10-10 (Cron) | جنبه‌های Cron | H |
| P11-01-01 | مرور Linux Architecture | EXPANDED | O11-01 (مرور تمام مباحث) | مرور تفکیکی هر حوزه | H |
| P11-01-02 | مرور Linux Internals | EXPANDED | O11-01 (مرور تمام مباحث) | مرور تفکیکی هر حوزه | H |
| P11-01-03 | مرور Boot Process | EXPANDED | O11-01 (مرور تمام مباحث) | مرور تفکیکی هر حوزه | H |
| P11-01-04 | مرور Process Management | EXPANDED | O11-01 (مرور تمام مباحث) | مرور تفکیکی هر حوزه | H |
| P11-01-05 | مرور Users & Permissions | EXPANDED | O11-01 (مرور تمام مباحث) | مرور تفکیکی هر حوزه | H |
| P11-01-06 | مرور Package Management | EXPANDED | O11-01 (مرور تمام مباحث) | مرور تفکیکی هر حوزه | H |
| P11-01-07 | مرور systemd | EXPANDED | O11-01 (مرور تمام مباحث) | مرور تفکیکی هر حوزه | H |
| P11-01-08 | مرور Logging | EXPANDED | O11-01 (مرور تمام مباحث) | مرور تفکیکی هر حوزه | H |
| P11-01-09 | مرور Networking | EXPANDED | O11-01 (مرور تمام مباحث) | مرور تفکیکی هر حوزه | H |
| P11-01-10 | مرور Storage | EXPANDED | O11-01 (مرور تمام مباحث) | مرور تفکیکی هر حوزه | H |
| P11-01-11 | مرور Bash | EXPANDED | O11-01 (مرور تمام مباحث) | مرور تفکیکی هر حوزه | H |
| P11-02-01 | LPIC-1 Exam 101 | EXPANDED | O11-02 (تست‌های LPIC) | ساختار آزمون LPIC-1 | H |
| P11-02-02 | LPIC-1 Exam 102 | EXPANDED | O11-02 (تست‌های LPIC) | ساختار آزمون LPIC-1 | H |
| P11-02-03 | LPIC Practice Tests | CORE | O11-02 (تست‌های LPIC) | SEMANTIC | H |
| P11-02-04 | Command Review | EXPANDED | O11-01 (مرور تمام مباحث)؛ O11-02 (تست‌های LPIC) | مرور عملی برای آزمون | M |
| P11-02-05 | Configuration Review | EXPANDED | O11-01 (مرور تمام مباحث)؛ O11-02 (تست‌های LPIC) | مرور عملی برای آزمون | M |
| P11-02-06 | Troubleshooting Exercises | EXPANDED | O11-02 (تست‌های LPIC)؛ O11-03 (سناریوهای عملی) | تمرین عیب‌یابی | M |
| P11-03-01 | User Management Scenarios | EXPANDED | O11-03 (سناریوهای عملی) | تفکیک سناریوها بر حوزه | H |
| P11-03-02 | Permission Scenarios | EXPANDED | O11-03 (سناریوهای عملی) | تفکیک سناریوها بر حوزه | H |
| P11-03-03 | Package Management Scenarios | EXPANDED | O11-03 (سناریوهای عملی) | تفکیک سناریوها بر حوزه | H |
| P11-03-04 | Boot Troubleshooting | EXPANDED | O11-03 (سناریوهای عملی) | تفکیک سناریوها بر حوزه | H |
| P11-03-05 | Process Management Scenarios | EXPANDED | O11-03 (سناریوهای عملی) | تفکیک سناریوها بر حوزه | H |
| P11-03-06 | Networking Scenarios | EXPANDED | O11-03 (سناریوهای عملی) | تفکیک سناریوها بر حوزه | H |
| P11-03-07 | Storage Scenarios | EXPANDED | O11-03 (سناریوهای عملی) | تفکیک سناریوها بر حوزه | H |
| P11-03-08 | Shell Scripting Scenarios | EXPANDED | O11-03 (سناریوهای عملی) | تفکیک سناریوها بر حوزه | H |
| P12-01-01 | Linux Administration Fundamentals | EXPANDED | PT | مقدمهٔ چتری فاز | M |
| P12-01-02 | System Configuration | SUPPLEMENTARY | — | موضوع عمومی مدیریت سیستم که در فهرست رودمپ اصلی فاز ۱۲ نیست (هم‌پوشانی با فازهای قبلی) | M |
| P12-01-03 | User Administration | CORE | O12-01 (مدیریت کاربران) | SEMANTIC | H |
| P12-01-04 | Group Administration | EXPANDED | O12-01 (مدیریت کاربران) | همخانوادهٔ مدیریت کاربران | H |
| P12-01-05 | Service Administration | CORE | O12-02 (مدیریت سرویس‌ها) | SEMANTIC | M |
| P12-01-06 | Package Administration | SUPPLEMENTARY | — | موضوع عمومی مدیریت سیستم که در فهرست رودمپ اصلی فاز ۱۲ نیست (هم‌پوشانی با فازهای قبلی) | M |
| P12-01-07 | System Maintenance | SUPPLEMENTARY | — | موضوع عمومی مدیریت سیستم که در فهرست رودمپ اصلی فاز ۱۲ نیست (هم‌پوشانی با فازهای قبلی) | M |
| P12-02-01 | Service Configuration | EXPANDED | O12-02 (مدیریت سرویس‌ها) | جنبه‌های مدیریت سرویس | M |
| P12-02-02 | Service Startup | EXPANDED | O12-02 (مدیریت سرویس‌ها) | جنبه‌های مدیریت سرویس | M |
| P12-02-03 | Service Shutdown | EXPANDED | O12-02 (مدیریت سرویس‌ها) | جنبه‌های مدیریت سرویس | M |
| P12-02-04 | Service Dependencies | EXPANDED | O12-02 (مدیریت سرویس‌ها) | جنبه‌های مدیریت سرویس | M |
| P12-02-05 | Service Troubleshooting | EXPANDED | O12-02 (مدیریت سرویس‌ها) | جنبه‌های مدیریت سرویس | M |
| P12-02-06 | Custom systemd Services | EXPANDED | O12-02 (مدیریت سرویس‌ها) | جنبه‌های مدیریت سرویس | M |
| P12-03-01 | Backup Fundamentals | CORE | O12-03 (Backup) | LIGHT | M |
| P12-03-02 | Full Backup | EXPANDED | O12-03 (Backup) | انواع/ابزار/اعتبارسنجی Backup | H |
| P12-03-03 | Incremental Backup | EXPANDED | O12-03 (Backup) | انواع/ابزار/اعتبارسنجی Backup | H |
| P12-03-04 | Differential Backup | EXPANDED | O12-03 (Backup) | انواع/ابزار/اعتبارسنجی Backup | H |
| P12-03-05 | File Backup | EXPANDED | O12-03 (Backup) | انواع/ابزار/اعتبارسنجی Backup | H |
| P12-03-06 | System Backup | EXPANDED | O12-03 (Backup) | انواع/ابزار/اعتبارسنجی Backup | H |
| P12-03-07 | Backup Tools | EXPANDED | O12-03 (Backup) | انواع/ابزار/اعتبارسنجی Backup | H |
| P12-03-08 | Backup Automation | EXPANDED | O12-03 (Backup) | انواع/ابزار/اعتبارسنجی Backup | H |
| P12-03-09 | Backup Verification | EXPANDED | O12-03 (Backup) | انواع/ابزار/اعتبارسنجی Backup | H |
| P12-04-01 | Recovery Fundamentals | CORE | O12-04 (Recovery) | LIGHT | M |
| P12-04-02 | File Recovery | EXPANDED | O12-04 (Recovery) | انواع Recovery | H |
| P12-04-03 | Filesystem Recovery | EXPANDED | O12-04 (Recovery) | انواع Recovery | H |
| P12-04-04 | Boot Recovery | EXPANDED | O12-04 (Recovery) | انواع Recovery | H |
| P12-04-05 | System Recovery | EXPANDED | O12-04 (Recovery) | انواع Recovery | H |
| P12-04-06 | Disaster Recovery | EXPANDED | O12-04 (Recovery) | انواع Recovery | H |
| P12-04-07 | Recovery Testing | EXPANDED | O12-04 (Recovery) | انواع Recovery | H |
| P12-05-01 | Troubleshooting Methodology | EXPANDED | O12-05 (Troubleshooting) | تفکیک Troubleshooting بر حوزه | H |
| P12-05-02 | Boot Troubleshooting | EXPANDED | O12-05 (Troubleshooting) | تفکیک Troubleshooting بر حوزه | H |
| P12-05-03 | Kernel Troubleshooting | EXPANDED | O12-05 (Troubleshooting) | تفکیک Troubleshooting بر حوزه | H |
| P12-05-04 | Process Troubleshooting | EXPANDED | O12-05 (Troubleshooting) | تفکیک Troubleshooting بر حوزه | H |
| P12-05-05 | Memory Troubleshooting | EXPANDED | O12-05 (Troubleshooting) | تفکیک Troubleshooting بر حوزه | H |
| P12-05-06 | Storage Troubleshooting | EXPANDED | O12-05 (Troubleshooting) | تفکیک Troubleshooting بر حوزه | H |
| P12-05-07 | Network Troubleshooting | EXPANDED | O12-05 (Troubleshooting) | تفکیک Troubleshooting بر حوزه | H |
| P12-05-08 | Service Troubleshooting | EXPANDED | O12-05 (Troubleshooting) | تفکیک Troubleshooting بر حوزه | H |
| P12-05-09 | Log Analysis | EXPANDED | O12-05 (Troubleshooting) | تفکیک Troubleshooting بر حوزه | H |
| P12-06-01 | Performance Analysis | EXPANDED | O12-06 (Performance Tuning) | تفکیک Performance Tuning بر منبع | H |
| P12-06-02 | CPU Performance | EXPANDED | O12-06 (Performance Tuning) | تفکیک Performance Tuning بر منبع | H |
| P12-06-03 | Memory Performance | EXPANDED | O12-06 (Performance Tuning) | تفکیک Performance Tuning بر منبع | H |
| P12-06-04 | Disk Performance | EXPANDED | O12-06 (Performance Tuning) | تفکیک Performance Tuning بر منبع | H |
| P12-06-05 | I/O Performance | EXPANDED | O12-06 (Performance Tuning) | تفکیک Performance Tuning بر منبع | H |
| P12-06-06 | Network Performance | EXPANDED | O12-06 (Performance Tuning) | تفکیک Performance Tuning بر منبع | H |
| P12-06-07 | Resource Optimization | EXPANDED | O12-06 (Performance Tuning) | تفکیک Performance Tuning بر منبع | H |
| P12-06-08 | Bottleneck Analysis | EXPANDED | O12-06 (Performance Tuning) | تفکیک Performance Tuning بر منبع | H |
| P13-01-01 | Process Isolation | EXPANDED | O13-02 (Namespaces) | مفاهیم و انواع Namespace | H |
| P13-01-02 | Resource Isolation | EXPANDED | O13-01 (cgroups) | مفاهیم و محدودیت‌های cgroups | H |
| P13-01-03 | Namespace Fundamentals | EXPANDED | O13-02 (Namespaces) | مفاهیم و انواع Namespace | H |
| P13-01-04 | cgroups Fundamentals | CORE | O13-01 (cgroups) | LIGHT | H |
| P13-01-05 | Linux Namespaces | CORE | O13-02 (Namespaces) | LIGHT | H |
| P13-01-06 | PID Namespace | EXPANDED | O13-02 (Namespaces) | مفاهیم و انواع Namespace | H |
| P13-01-07 | Network Namespace | EXPANDED | O13-02 (Namespaces) | مفاهیم و انواع Namespace | H |
| P13-01-08 | Mount Namespace | EXPANDED | O13-02 (Namespaces) | مفاهیم و انواع Namespace | H |
| P13-01-09 | UTS Namespace | EXPANDED | O13-02 (Namespaces) | مفاهیم و انواع Namespace | H |
| P13-01-10 | IPC Namespace | EXPANDED | O13-02 (Namespaces) | مفاهیم و انواع Namespace | H |
| P13-01-11 | User Namespace | EXPANDED | O13-02 (Namespaces) | مفاهیم و انواع Namespace | H |
| P13-01-12 | cgroups v1 | EXPANDED | O13-01 (cgroups) | مفاهیم و محدودیت‌های cgroups | H |
| P13-01-13 | cgroups v2 | EXPANDED | O13-01 (cgroups) | مفاهیم و محدودیت‌های cgroups | H |
| P13-01-14 | Resource Limits | EXPANDED | O13-01 (cgroups) | مفاهیم و محدودیت‌های cgroups | H |
| P13-01-15 | CPU Limits | EXPANDED | O13-01 (cgroups) | مفاهیم و محدودیت‌های cgroups | H |
| P13-01-16 | Memory Limits | EXPANDED | O13-01 (cgroups) | مفاهیم و محدودیت‌های cgroups | H |
| P13-01-17 | I/O Limits | EXPANDED | O13-01 (cgroups) | مفاهیم و محدودیت‌های cgroups | H |
| P13-02-01 | Container Fundamentals | EXPANDED | O13-03 (Docker)؛ O13-04 (Container Runtime) | مفاهیم عمومی کانتینر | M |
| P13-02-02 | Container Architecture | EXPANDED | O13-03 (Docker)؛ O13-04 (Container Runtime) | مفاهیم عمومی کانتینر | M |
| P13-02-03 | Container Isolation | EXPANDED | O13-03 (Docker)؛ O13-04 (Container Runtime) | مفاهیم عمومی کانتینر | M |
| P13-02-04 | Container Runtime | CORE | O13-04 (Container Runtime) | MATCH | H |
| P13-02-05 | OCI | EXPANDED | O13-04 (Container Runtime) | استاندارد OCI برای Runtime | H |
| P13-02-06 | OCI Runtime Specification | EXPANDED | O13-04 (Container Runtime) | استاندارد OCI برای Runtime | H |
| P13-02-07 | Container Images | EXPANDED | O13-03 (Docker) | مفاهیم کانتینر که Docker پیاده می‌کند | M |
| P13-02-08 | Container Layers | EXPANDED | O13-03 (Docker) | مفاهیم کانتینر که Docker پیاده می‌کند | M |
| P13-02-09 | Container Filesystems | EXPANDED | O13-03 (Docker) | مفاهیم کانتینر که Docker پیاده می‌کند | M |
| P13-02-10 | Container Networking | EXPANDED | O13-03 (Docker) | مفاهیم کانتینر که Docker پیاده می‌کند | M |
| P13-02-11 | Container Storage | EXPANDED | O13-03 (Docker) | مفاهیم کانتینر که Docker پیاده می‌کند | M |
| P13-03-01 | Docker Architecture | EXPANDED | O13-03 (Docker) | اجزا/دستور/ویژگی Docker | H |
| P13-03-02 | Docker Engine | EXPANDED | O13-03 (Docker) | اجزا/دستور/ویژگی Docker | H |
| P13-03-03 | Docker Daemon | EXPANDED | O13-03 (Docker) | اجزا/دستور/ویژگی Docker | H |
| P13-03-04 | Docker Client | EXPANDED | O13-03 (Docker) | اجزا/دستور/ویژگی Docker | H |
| P13-03-05 | Docker Images | EXPANDED | O13-03 (Docker) | اجزا/دستور/ویژگی Docker | H |
| P13-03-06 | Docker Containers | EXPANDED | O13-03 (Docker) | اجزا/دستور/ویژگی Docker | H |
| P13-03-07 | Docker Registry | EXPANDED | O13-03 (Docker) | اجزا/دستور/ویژگی Docker | H |
| P13-03-08 | Docker Hub | EXPANDED | O13-03 (Docker) | اجزا/دستور/ویژگی Docker | H |
| P13-03-09 | Dockerfile | EXPANDED | O13-03 (Docker) | اجزا/دستور/ویژگی Docker | H |
| P13-03-10 | Docker Build | EXPANDED | O13-03 (Docker) | اجزا/دستور/ویژگی Docker | H |
| P13-03-11 | Docker Run | EXPANDED | O13-03 (Docker) | اجزا/دستور/ویژگی Docker | H |
| P13-03-12 | Docker Exec | EXPANDED | O13-03 (Docker) | اجزا/دستور/ویژگی Docker | H |
| P13-03-13 | Docker Logs | EXPANDED | O13-03 (Docker) | اجزا/دستور/ویژگی Docker | H |
| P13-03-14 | Docker Inspect | EXPANDED | O13-03 (Docker) | اجزا/دستور/ویژگی Docker | H |
| P13-03-15 | Docker Volumes | EXPANDED | O13-03 (Docker) | اجزا/دستور/ویژگی Docker | H |
| P13-03-16 | Docker Bind Mounts | EXPANDED | O13-03 (Docker) | اجزا/دستور/ویژگی Docker | H |
| P13-03-17 | Docker Networks | EXPANDED | O13-03 (Docker) | اجزا/دستور/ویژگی Docker | H |
| P13-03-18 | Docker Bridge Network | EXPANDED | O13-03 (Docker) | اجزا/دستور/ویژگی Docker | H |
| P13-03-19 | Docker Host Network | EXPANDED | O13-03 (Docker) | اجزا/دستور/ویژگی Docker | H |
| P13-03-20 | Docker Port Mapping | EXPANDED | O13-03 (Docker) | اجزا/دستور/ویژگی Docker | H |
| P13-03-21 | Docker Environment Variables | EXPANDED | O13-03 (Docker) | اجزا/دستور/ویژگی Docker | H |
| P13-03-22 | Docker Resource Limits | EXPANDED | O13-03 (Docker) | اجزا/دستور/ویژگی Docker | H |
| P13-03-23 | Docker Security | EXPANDED | O13-03 (Docker) | اجزا/دستور/ویژگی Docker | H |
| P13-04-01 | Docker Compose | SUPPLEMENTARY | — | Docker Compose ابزار جداگانه (چندکانتینری/YAML) و در رودمپ اصلی نیست | M |
| P13-04-02 | Compose Architecture | SUPPLEMENTARY | — | Docker Compose ابزار جداگانه (چندکانتینری/YAML) و در رودمپ اصلی نیست | M |
| P13-04-03 | Compose YAML | SUPPLEMENTARY | — | Docker Compose ابزار جداگانه (چندکانتینری/YAML) و در رودمپ اصلی نیست | M |
| P13-04-04 | Services | SUPPLEMENTARY | — | Docker Compose ابزار جداگانه (چندکانتینری/YAML) و در رودمپ اصلی نیست | M |
| P13-04-05 | Networks | SUPPLEMENTARY | — | Docker Compose ابزار جداگانه (چندکانتینری/YAML) و در رودمپ اصلی نیست | M |
| P13-04-06 | Volumes | SUPPLEMENTARY | — | Docker Compose ابزار جداگانه (چندکانتینری/YAML) و در رودمپ اصلی نیست | M |
| P13-04-07 | Environment Configuration | SUPPLEMENTARY | — | Docker Compose ابزار جداگانه (چندکانتینری/YAML) و در رودمپ اصلی نیست | M |
| P13-04-08 | Service Dependencies | SUPPLEMENTARY | — | Docker Compose ابزار جداگانه (چندکانتینری/YAML) و در رودمپ اصلی نیست | M |
| P13-04-09 | Health Checks | SUPPLEMENTARY | — | Docker Compose ابزار جداگانه (چندکانتینری/YAML) و در رودمپ اصلی نیست | M |
| P13-04-10 | Multi-Container Applications | SUPPLEMENTARY | — | Docker Compose ابزار جداگانه (چندکانتینری/YAML) و در رودمپ اصلی نیست | M |
| P13-04-11 | Compose Lifecycle | SUPPLEMENTARY | — | Docker Compose ابزار جداگانه (چندکانتینری/YAML) و در رودمپ اصلی نیست | M |
| P13-05-01 | Containerd | EXPANDED | O13-04 (Container Runtime) | اجزای Container Runtime | H |
| P13-05-02 | runc | EXPANDED | O13-04 (Container Runtime) | اجزای Container Runtime | H |
| P13-05-03 | CRI | EXPANDED | O13-04 (Container Runtime) | اجزای Container Runtime | H |
| P13-05-04 | OCI | EXPANDED | O13-04 (Container Runtime) | اجزای Container Runtime | H |
| P13-05-05 | Container Runtime Architecture | EXPANDED | O13-04 (Container Runtime) | اجزای Container Runtime | H |
| P13-05-06 | Runtime Lifecycle | EXPANDED | O13-04 (Container Runtime) | اجزای Container Runtime | H |
| P13-05-07 | Container Runtime Security | EXPANDED | O13-04 (Container Runtime) | اجزای Container Runtime | H |
| P13-06-01 | Kubernetes Fundamentals | CORE | O13-05 (Kubernetes Foundations) | SEMANTIC | H |
| P13-06-02 | Kubernetes Architecture | EXPANDED | O13-05 (Kubernetes Foundations) | اجزا و اشیای پایه Kubernetes | H |
| P13-06-03 | Control Plane | EXPANDED | O13-05 (Kubernetes Foundations) | اجزا و اشیای پایه Kubernetes | H |
| P13-06-04 | Worker Node | EXPANDED | O13-05 (Kubernetes Foundations) | اجزا و اشیای پایه Kubernetes | H |
| P13-06-05 | API Server | EXPANDED | O13-05 (Kubernetes Foundations) | اجزا و اشیای پایه Kubernetes | H |
| P13-06-06 | Scheduler | EXPANDED | O13-05 (Kubernetes Foundations) | اجزا و اشیای پایه Kubernetes | H |
| P13-06-07 | Controller Manager | EXPANDED | O13-05 (Kubernetes Foundations) | اجزا و اشیای پایه Kubernetes | H |
| P13-06-08 | etcd | EXPANDED | O13-05 (Kubernetes Foundations) | اجزا و اشیای پایه Kubernetes | H |
| P13-06-09 | Kubelet | EXPANDED | O13-05 (Kubernetes Foundations) | اجزا و اشیای پایه Kubernetes | H |
| P13-06-10 | Kube-proxy | EXPANDED | O13-05 (Kubernetes Foundations) | اجزا و اشیای پایه Kubernetes | H |
| P13-06-11 | Pod | EXPANDED | O13-05 (Kubernetes Foundations) | اجزا و اشیای پایه Kubernetes | H |
| P13-06-12 | Deployment | EXPANDED | O13-05 (Kubernetes Foundations) | اجزا و اشیای پایه Kubernetes | H |
| P13-06-13 | ReplicaSet | EXPANDED | O13-05 (Kubernetes Foundations) | اجزا و اشیای پایه Kubernetes | H |
| P13-06-14 | Service | EXPANDED | O13-05 (Kubernetes Foundations) | اجزا و اشیای پایه Kubernetes | H |
| P13-06-15 | ConfigMap | EXPANDED | O13-05 (Kubernetes Foundations) | اجزا و اشیای پایه Kubernetes | H |
| P13-06-16 | Secret | EXPANDED | O13-05 (Kubernetes Foundations) | اجزا و اشیای پایه Kubernetes | H |
| P13-06-17 | Namespace | EXPANDED | O13-05 (Kubernetes Foundations) | اجزا و اشیای پایه Kubernetes | H |
| P13-06-18 | Persistent Volume | EXPANDED | O13-05 (Kubernetes Foundations) | اجزا و اشیای پایه Kubernetes | H |
| P13-06-19 | Persistent Volume Claim | EXPANDED | O13-05 (Kubernetes Foundations) | اجزا و اشیای پایه Kubernetes | H |
| P13-06-20 | Ingress | EXPANDED | O13-05 (Kubernetes Foundations) | اجزا و اشیای پایه Kubernetes | H |
| P13-06-21 | Container Networking | EXPANDED | O13-05 (Kubernetes Foundations) | اجزا و اشیای پایه Kubernetes | H |
| P13-06-22 | Kubernetes Networking | EXPANDED | O13-05 (Kubernetes Foundations) | اجزا و اشیای پایه Kubernetes | H |
| P13-06-23 | Kubernetes Storage | EXPANDED | O13-05 (Kubernetes Foundations) | اجزا و اشیای پایه Kubernetes | H |
| P13-06-24 | Kubernetes CLI (`kubectl`) | EXPANDED | O13-05 (Kubernetes Foundations) | اجزا و اشیای پایه Kubernetes | H |
| P14-01-01 | SSH Architecture | EXPANDED | O14-01 (SSH Hardening) | معماری SSH | M |
| P14-01-02 | SSH Authentication | EXPANDED | O14-01 (SSH Hardening) | اقدامات و اجزای SSH Security | H |
| P14-01-03 | SSH Keys | EXPANDED | O14-01 (SSH Hardening) | اقدامات و اجزای SSH Security | H |
| P14-01-04 | SSH Key Permissions | EXPANDED | O14-01 (SSH Hardening) | اقدامات و اجزای SSH Security | H |
| P14-01-05 | SSH Configuration | EXPANDED | O14-01 (SSH Hardening) | اقدامات و اجزای SSH Security | H |
| P14-01-06 | SSH Hardening | CORE | O14-01 (SSH Hardening) | MATCH | H |
| P14-01-07 | SSH Access Control | EXPANDED | O14-01 (SSH Hardening) | اقدامات و اجزای SSH Security | H |
| P14-01-08 | Root Login Restrictions | EXPANDED | O14-01 (SSH Hardening) | اقدامات و اجزای SSH Security | H |
| P14-01-09 | Password Authentication Restrictions | EXPANDED | O14-01 (SSH Hardening) | اقدامات و اجزای SSH Security | H |
| P14-02-01 | MAC | EXPANDED | O14-02 (SELinux / AppArmor) | مفاهیم MAC/DAC | M |
| P14-02-02 | DAC | EXPANDED | O14-02 (SELinux / AppArmor) | مفاهیم MAC/DAC | M |
| P14-02-03 | SELinux | CORE | O14-02 (SELinux / AppArmor) | SPLIT | H |
| P14-02-04 | SELinux Architecture | EXPANDED | O14-02 (SELinux / AppArmor) | جزئیات SELinux/AppArmor | H |
| P14-02-05 | SELinux Modes | EXPANDED | O14-02 (SELinux / AppArmor) | جزئیات SELinux/AppArmor | H |
| P14-02-06 | SELinux Contexts | EXPANDED | O14-02 (SELinux / AppArmor) | جزئیات SELinux/AppArmor | H |
| P14-02-07 | SELinux Policies | EXPANDED | O14-02 (SELinux / AppArmor) | جزئیات SELinux/AppArmor | H |
| P14-02-08 | SELinux Troubleshooting | EXPANDED | O14-02 (SELinux / AppArmor) | جزئیات SELinux/AppArmor | H |
| P14-02-09 | AppArmor | CORE | O14-02 (SELinux / AppArmor) | SPLIT | H |
| P14-02-10 | AppArmor Profiles | EXPANDED | O14-02 (SELinux / AppArmor) | جزئیات SELinux/AppArmor | H |
| P14-02-11 | AppArmor Modes | EXPANDED | O14-02 (SELinux / AppArmor) | جزئیات SELinux/AppArmor | H |
| P14-02-12 | AppArmor Troubleshooting | EXPANDED | O14-02 (SELinux / AppArmor) | جزئیات SELinux/AppArmor | H |
| P14-03-01 | Linux Capabilities | CORE | O14-04 (Capabilities) | LIGHT | H |
| P14-03-02 | Capability Model | EXPANDED | O14-04 (Capabilities) | جزئیات Capabilities | H |
| P14-03-03 | Process Capabilities | EXPANDED | O14-04 (Capabilities) | جزئیات Capabilities | H |
| P14-03-04 | File Capabilities | EXPANDED | O14-04 (Capabilities) | جزئیات Capabilities | H |
| P14-03-05 | Effective Capabilities | EXPANDED | O14-04 (Capabilities) | جزئیات Capabilities | H |
| P14-03-06 | Permitted Capabilities | EXPANDED | O14-04 (Capabilities) | جزئیات Capabilities | H |
| P14-03-07 | Inheritable Capabilities | EXPANDED | O14-04 (Capabilities) | جزئیات Capabilities | H |
| P14-03-08 | Ambient Capabilities | EXPANDED | O14-04 (Capabilities) | جزئیات Capabilities | H |
| P14-03-09 | `getcap` | EXPANDED | O14-04 (Capabilities) | جزئیات Capabilities | H |
| P14-03-10 | `setcap` | EXPANDED | O14-04 (Capabilities) | جزئیات Capabilities | H |
| P14-04-01 | Linux Auditing | CORE | O14-03 (Audit) | SEMANTIC | H |
| P14-04-02 | Audit Framework | EXPANDED | O14-03 (Audit) | جزئیات Audit | H |
| P14-04-03 | auditd | EXPANDED | O14-03 (Audit) | جزئیات Audit | H |
| P14-04-04 | Audit Rules | EXPANDED | O14-03 (Audit) | جزئیات Audit | H |
| P14-04-05 | Audit Logs | EXPANDED | O14-03 (Audit) | جزئیات Audit | H |
| P14-04-06 | Security Event Monitoring | EXPANDED | O14-03 (Audit) | جزئیات Audit | H |
| P14-04-07 | System Activity Auditing | EXPANDED | O14-03 (Audit) | جزئیات Audit | H |
| P14-05-01 | Firewall Fundamentals | EXPANDED | O14-05 (Firewall پیشرفته) | اجزای Firewall پیشرفته | H |
| P14-05-02 | Packet Filtering | EXPANDED | O14-05 (Firewall پیشرفته) | اجزای Firewall پیشرفته | H |
| P14-05-03 | Stateful Firewall | EXPANDED | O14-05 (Firewall پیشرفته) | اجزای Firewall پیشرفته | H |
| P14-05-04 | Stateless Firewall | EXPANDED | O14-05 (Firewall پیشرفته) | اجزای Firewall پیشرفته | H |
| P14-05-05 | Netfilter | EXPANDED | O14-05 (Firewall پیشرفته) | اجزای Firewall پیشرفته | H |
| P14-05-06 | iptables | EXPANDED | O14-05 (Firewall پیشرفته) | اجزای Firewall پیشرفته | H |
| P14-05-07 | nftables | EXPANDED | O14-05 (Firewall پیشرفته) | اجزای Firewall پیشرفته | H |
| P14-05-08 | Firewall Rules | EXPANDED | O14-05 (Firewall پیشرفته) | اجزای Firewall پیشرفته | H |
| P14-05-09 | Firewall Chains | EXPANDED | O14-05 (Firewall پیشرفته) | اجزای Firewall پیشرفته | H |
| P14-05-10 | Firewall Policies | EXPANDED | O14-05 (Firewall پیشرفته) | اجزای Firewall پیشرفته | H |
| P14-05-11 | Firewall Troubleshooting | EXPANDED | O14-05 (Firewall پیشرفته) | اجزای Firewall پیشرفته | H |
| P14-06-01 | Linux Security Fundamentals | EXPANDED | O14-06 (Hardening) | جنبه‌های Hardening | H |
| P14-06-02 | Attack Surface | EXPANDED | O14-06 (Hardening) | جنبه‌های Hardening | H |
| P14-06-03 | Service Hardening | EXPANDED | O14-06 (Hardening) | جنبه‌های Hardening | H |
| P14-06-04 | Kernel Hardening | EXPANDED | O14-06 (Hardening) | جنبه‌های Hardening | H |
| P14-06-05 | User Security | EXPANDED | O14-06 (Hardening) | جنبه‌های Hardening | H |
| P14-06-06 | Permission Hardening | EXPANDED | O14-06 (Hardening) | جنبه‌های Hardening | H |
| P14-06-07 | Network Hardening | EXPANDED | O14-06 (Hardening) | جنبه‌های Hardening | H |
| P14-06-08 | Filesystem Security | EXPANDED | O14-06 (Hardening) | جنبه‌های Hardening | H |
| P14-06-09 | Secure Configuration | EXPANDED | O14-06 (Hardening) | جنبه‌های Hardening | H |
| P14-06-10 | Security Auditing | EXPANDED | O14-06 (Hardening) | جنبه‌های Hardening | H |
| P15-01-01 | Kernel Module Fundamentals | CORE | O15-01 (Kernel Modules) | SEMANTIC | H |
| P15-01-02 | Kernel Module Architecture | EXPANDED | O15-01 (Kernel Modules) | جزئیات Kernel Modules | H |
| P15-01-03 | Loadable Kernel Modules | EXPANDED | O15-01 (Kernel Modules) | جزئیات Kernel Modules | H |
| P15-01-04 | Module Loading | EXPANDED | O15-01 (Kernel Modules) | جزئیات Kernel Modules | H |
| P15-01-05 | Module Unloading | EXPANDED | O15-01 (Kernel Modules) | جزئیات Kernel Modules | H |
| P15-01-06 | `lsmod` | EXPANDED | O15-01 (Kernel Modules) | جزئیات Kernel Modules | H |
| P15-01-07 | `modprobe` | EXPANDED | O15-01 (Kernel Modules) | جزئیات Kernel Modules | H |
| P15-01-08 | `insmod` | EXPANDED | O15-01 (Kernel Modules) | جزئیات Kernel Modules | H |
| P15-01-09 | `rmmod` | EXPANDED | O15-01 (Kernel Modules) | جزئیات Kernel Modules | H |
| P15-01-10 | `modinfo` | EXPANDED | O15-01 (Kernel Modules) | جزئیات Kernel Modules | H |
| P15-01-11 | Module Dependencies | EXPANDED | O15-01 (Kernel Modules) | جزئیات Kernel Modules | H |
| P15-01-12 | Module Parameters | EXPANDED | O15-01 (Kernel Modules) | جزئیات Kernel Modules | H |
| P15-01-13 | Module Configuration | EXPANDED | O15-01 (Kernel Modules) | جزئیات Kernel Modules | H |
| P15-01-14 | Kernel Module Troubleshooting | EXPANDED | O15-01 (Kernel Modules) | جزئیات Kernel Modules | H |
| P15-02-01 | Linux Kernel Source | EXPANDED | O15-02 (Kernel Compile) | مراحل و اجزای Kernel Compile | H |
| P15-02-02 | Kernel Configuration | EXPANDED | O15-02 (Kernel Compile) | مراحل و اجزای Kernel Compile | H |
| P15-02-03 | Kernel Build System | EXPANDED | O15-02 (Kernel Compile) | مراحل و اجزای Kernel Compile | H |
| P15-02-04 | Kconfig | EXPANDED | O15-02 (Kernel Compile) | مراحل و اجزای Kernel Compile | H |
| P15-02-05 | Make | EXPANDED | O15-02 (Kernel Compile) | مراحل و اجزای Kernel Compile | H |
| P15-02-06 | Kernel Compilation | CORE | O15-02 (Kernel Compile) | SEMANTIC | H |
| P15-02-07 | Kernel Installation | EXPANDED | O15-02 (Kernel Compile) | مراحل و اجزای Kernel Compile | H |
| P15-02-08 | Kernel Modules Installation | EXPANDED | O15-02 (Kernel Compile) | مراحل و اجزای Kernel Compile | H |
| P15-02-09 | Custom Kernel | EXPANDED | O15-02 (Kernel Compile) | مراحل و اجزای Kernel Compile | H |
| P15-02-10 | Kernel Boot Configuration | EXPANDED | O15-02 (Kernel Compile) | مراحل و اجزای Kernel Compile | H |
| P15-02-11 | Kernel Upgrade | EXPANDED | O15-02 (Kernel Compile) | مراحل و اجزای Kernel Compile | H |
| P15-02-12 | Kernel Rollback | EXPANDED | O15-02 (Kernel Compile) | مراحل و اجزای Kernel Compile | H |
| P15-03-01 | eBPF Fundamentals | CORE | O15-03 (eBPF (مقدماتی)) | SEMANTIC | H |
| P15-03-02 | eBPF Architecture | EXPANDED | O15-03 (eBPF (مقدماتی)) | اجزای eBPF | H |
| P15-03-03 | eBPF Virtual Machine | EXPANDED | O15-03 (eBPF (مقدماتی)) | اجزای eBPF | H |
| P15-03-04 | eBPF Programs | EXPANDED | O15-03 (eBPF (مقدماتی)) | اجزای eBPF | H |
| P15-03-05 | eBPF Maps | EXPANDED | O15-03 (eBPF (مقدماتی)) | اجزای eBPF | H |
| P15-03-06 | eBPF Verifier | EXPANDED | O15-03 (eBPF (مقدماتی)) | اجزای eBPF | H |
| P15-03-07 | eBPF Helpers | EXPANDED | O15-03 (eBPF (مقدماتی)) | اجزای eBPF | H |
| P15-03-08 | eBPF Hooks | EXPANDED | O15-03 (eBPF (مقدماتی)) | اجزای eBPF | H |
| P15-03-09 | XDP | EXPANDED | O15-03 (eBPF (مقدماتی)) | اجزای eBPF | H |
| P15-03-10 | BPF Tools | EXPANDED | O15-03 (eBPF (مقدماتی)) | اجزای eBPF | H |
| P15-03-11 | eBPF Observability | EXPANDED | O15-03 (eBPF (مقدماتی)) | اجزای eBPF | H |
| P15-03-12 | eBPF Networking (مقدماتی) | EXPANDED | O15-03 (eBPF (مقدماتی)) | اجزای eBPF | H |
| P15-04-01 | Performance Analysis Fundamentals | CORE | O15-04 (Performance Analysis) | LIGHT | M |
| P15-04-02 | CPU Profiling | EXPANDED | O15-04 (Performance Analysis) | تکنیک/ابزار Performance Analysis | H |
| P15-04-03 | Memory Profiling | EXPANDED | O15-04 (Performance Analysis) | تکنیک/ابزار Performance Analysis | H |
| P15-04-04 | I/O Profiling | EXPANDED | O15-04 (Performance Analysis) | تکنیک/ابزار Performance Analysis | H |
| P15-04-05 | Network Profiling | EXPANDED | O15-04 (Performance Analysis) | تکنیک/ابزار Performance Analysis | H |
| P15-04-06 | System Bottleneck Analysis | EXPANDED | O15-04 (Performance Analysis) | تکنیک/ابزار Performance Analysis | H |
| P15-04-07 | `perf` | EXPANDED | O15-04 (Performance Analysis) | تکنیک/ابزار Performance Analysis | H |
| P15-04-08 | Flame Graphs | EXPANDED | O15-04 (Performance Analysis) | تکنیک/ابزار Performance Analysis | H |
| P15-04-09 | System Tracing | EXPANDED | O15-04 (Performance Analysis) | تکنیک/ابزار Performance Analysis | H |
| P15-04-10 | Kernel Tracing | EXPANDED | O15-04 (Performance Analysis) | تکنیک/ابزار Performance Analysis | H |
| P15-04-11 | Performance Optimization | EXPANDED | O15-04 (Performance Analysis) | تکنیک/ابزار Performance Analysis | H |
| P15-05-01 | Kernel Debugging | EXPANDED | O15-05 (Advanced Debugging) | تکنیک/ابزار Advanced Debugging | H |
| P15-05-02 | Kernel Panic Analysis | EXPANDED | O15-05 (Advanced Debugging) | تکنیک/ابزار Advanced Debugging | H |
| P15-05-03 | Oops Analysis | EXPANDED | O15-05 (Advanced Debugging) | تکنیک/ابزار Advanced Debugging | H |
| P15-05-04 | Crash Dump | EXPANDED | O15-05 (Advanced Debugging) | تکنیک/ابزار Advanced Debugging | H |
| P15-05-05 | Core Dump | EXPANDED | O15-05 (Advanced Debugging) | تکنیک/ابزار Advanced Debugging | H |
| P15-05-06 | `gdb` | EXPANDED | O15-05 (Advanced Debugging) | تکنیک/ابزار Advanced Debugging | H |
| P15-05-07 | `strace` | EXPANDED | O15-05 (Advanced Debugging) | تکنیک/ابزار Advanced Debugging | H |
| P15-05-08 | `ltrace` | EXPANDED | O15-05 (Advanced Debugging) | تکنیک/ابزار Advanced Debugging | H |
| P15-05-09 | `ftrace` | EXPANDED | O15-05 (Advanced Debugging) | تکنیک/ابزار Advanced Debugging | H |
| P15-05-10 | `trace-cmd` | EXPANDED | O15-05 (Advanced Debugging) | تکنیک/ابزار Advanced Debugging | H |
| P15-05-11 | `dmesg` Analysis | EXPANDED | O15-05 (Advanced Debugging) | تکنیک/ابزار Advanced Debugging | H |
| P15-05-12 | Debug Symbols | EXPANDED | O15-05 (Advanced Debugging) | تکنیک/ابزار Advanced Debugging | H |
| P15-05-13 | Advanced System Troubleshooting | EXPANDED | O15-05 (Advanced Debugging) | تکنیک/ابزار Advanced Debugging | H |
