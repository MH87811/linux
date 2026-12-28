# TOPIC_CLASSIFICATION_MATRIX.md

# ماتریس طبقه‌بندی ۸۹۱ موضوع (نسخهٔ اجرای تصمیم‌های مصوب)

- **تاریخ به‌روزرسانی:** 2026-12-03
- **وضعیت:** `FINALIZED_PENDING_G3_APPROVAL` (قفل نشده؛ `LOCK_STATE: UNLOCKED`)
- **منبع حقیقت برای:** طبقه‌بندی، Anchor و ارتباط موضوع‌ها (DC-01 گزینهٔ C، DC-07)
- **منابع:** `ORIGINAL_ROADMAP.md` و `MASTER_CHECKLIST.md` (بدون تغییر)
- **شناسه‌ها:** بدون تغییر؛ هر 891 شناسه همان شناسهٔ `CURRICULUM_REGISTRY.md` است
- **وضعیت یادگیری:** همهٔ موضوع‌ها `NOT_STARTED`؛ هیچ محتوای آموزشی تولید نشده

## ۱. خلاصه

| طبقه | تعداد |
|---|---|
| CORE | 186 |
| EXPANDED | 678 |
| SUPPLEMENTARY | 27 |
| **جمع** | **891** |

اطمینان: `H` = 777، `M` = 114.

تغییر نسبت به نسخهٔ قبل (196/668/27): 10 موضوع از CORE به EXPANDED تغییر یافتند (2 مورد بر پایهٔ DC-04 و 8 مورد از بازبینی تک‌به‌تک DC-03) و شناسه‌ها تغییر نکردند.

## ۲. راهنمای ستون‌ها و نشانه‌گذاری

| ستون | مقادیر | معنا |
|---|---|---|
| `Class` | `CORE`، `EXPANDED`، `SUPPLEMENTARY` | `CORE`: آیتم MASTER مستقیماً نمایندهٔ یکی از موضوع‌های رودمپ اصلی است (DC-03)؛ `EXPANDED`: تفکیک/زیرموضوع/عمق‌دهی یک موضوع اصلی؛ `SUPPLEMENTARY`: موضوع داخل MASTER که دامنهٔ رودمپ اصلی را گسترش می‌دهد |
| `Anchor` | `ORIG:`، `ORIGSEC:`، `PHASE:`، `MSEC:` | بند ۳ |
| `Basis` | برای CORE: `MATCH` (هم‌نام)، `LIGHT` (نام کامل‌تر)، `SEMANTIC` (هم‌معنا)، `SPLIT` (موضوع ترکیبی تفکیک‌شده)؛ برای بقیه دلیل طبقه‌بندی | |
| `Confidence` | `H`، `M` | M یعنی قضاوت مرزی؛ ارتقای خودکار انجام نشده |
| `Necessity` | `REQUIRED_SUPPORT`، `RECOMMENDED`، `OPTIONAL` | فقط برای 27 موضوع SUPPLEMENTARY؛ مستقل از `Class` (DC-06) |
| `Legacy Claim` | `CLAIMED_UNVERIFIED`، `NONE` | ادعای ✅ رودمپ اصلی؛ وضعیت یادگیری را تغییر نمی‌دهد (DC-12) |
| `RG` | `RG-xx` | گروه تکرار؛ جزئیات در ضمیمهٔ A رجیستری (DC-10) |

## ۳. نشانه‌گذاری Anchor (DC-08)

| قالب | معنا | مثال |
|---|---|---|
| `ORIG:Oxx-yy` | یک موضوع رودمپ اصلی | `ORIG:O01-19` |
| `ORIGSEC:O01-Syy` | بخش رودمپ اصلی؛ فقط فاز ۱ عنوان بخش دارد | `ORIGSEC:O01-S02` |
| `PHASE:Pxx` | عنوان فاز اصلی؛ ضعیف‌ترین Anchor و فقط برای مفهوم چتری فاز | `PHASE:P06` |
| `MSEC:Pxx-yy` | بخش MASTER به‌عنوان Anchor-of-record برای موضوع اصلی‌ای که آیتم هم‌نام مستقل ندارد (Umbrella؛ DC-05) | `MSEC:P05-05` |

چند Anchor با `;` جدا می‌شوند. شناسهٔ بخش‌ها (`Pxx-yy`) در رجیستری تعریف شده‌اند و هرگز به‌جای شناسهٔ موضوع به کار نمی‌روند.

**قرارداد EXPANDED زیر موضوع اصلیِ Umbrella:** آیتم‌هایی که در DC-03/DC-04 از CORE به EXPANDED تغییر کردند، طبق متن DC-04 Anchor = `MSEC:` دارند و موضوع اصلیِ مربوط در ستون «Note» آمده است. سایر فرزندان EXPANDED همان موضوع‌ها Anchor `ORIG:` قبلی را حفظ کرده‌اند؛ یکدست‌سازی آن‌ها مورد باز است (OI-04).

## ۴. بازبینی تک‌به‌تک 9 مورد Head-item (DC-03)

قاعدهٔ مصوب: `CORE` یعنی آیتم MASTER مستقیماً نمایندهٔ یکی از موضوع‌های رودمپ اصلی باشد؛ واژه‌هایی مثل `Fundamentals` یا `Concept` به‌تنهایی دلیل کافی نیستند. معیار به‌کاررفته: آیتم باید به‌تنهایی کل دامنهٔ موضوع اصلی را آن‌طور که رودمپ نام برده (با قیود آن مثل «مقدماتی») بپوشاند و آیتم‌های هم‌بخش تعمیق اختیاری باشند، نه اجزای همان دامنه.

| آیتم | موضوع اصلی | طبقهٔ قبلی | طبقهٔ نهایی | اطمینان نهایی | Anchor | دلیل |
|---|---|---|---|---|---|---|
| P03-01-01 Signal Concept | O03-01 Signalها | CORE (M) | EXPANDED | M | MSEC:P03-01 | موضوع اصلی «Signalها» عنوان کلی و جمع است. آیتم‌های هم‌بخش (Generation، Delivery، Handling، Default Actions، Mask، Pending و 8 Signal مشخص) جزء دامنهٔ همان عنوان‌اند، نه تعمیق اختیاری؛ `Signal Concept` فقط تعریف را می‌پوشاند. `Signal Handler` در رودمپ اصلی موضوع جدا (O03-02) دارد و CORE می‌ماند. |
| P09-06-01 RAID Fundamentals | O09-07 RAID | CORE (M) | EXPANDED | M | MSEC:P09-06 | موضوع اصلی «RAID» یک سرفصل کامل در کنار LVM و ext4 است. سطوح RAID (0/1/5/6/10)، Software RAID، `mdadm` و Recovery جزء همان دامنه‌اند؛ `RAID Fundamentals` فقط مفهوم و هدف را می‌پوشاند. |
| P12-03-01 Backup Fundamentals | O12-03 Backup | CORE (M) | EXPANDED | M | MSEC:P12-03 | «Backup» در رودمپ اصلی کل موضوع است. انواع Backup، ابزار، خودکارسازی و اعتبارسنجی جزء دامنهٔ آن‌اند؛ `Backup Fundamentals` فقط ورودی مفهومی است. |
| P12-04-01 Recovery Fundamentals | O12-04 Recovery | CORE (M) | EXPANDED | M | MSEC:P12-04 | «Recovery» کل موضوع بازیابی است. انواع Recovery و Recovery Testing جزء دامنهٔ آن‌اند؛ `Recovery Fundamentals` فقط مقدمه است. |
| P13-01-04 cgroups Fundamentals | O13-01 cgroups | CORE (H) | EXPANDED | M | MSEC:P13-01 | «cgroups» شامل نسخه‌های v1/v2 و محدودیت‌های CPU/Memory/I-O است که آیتم‌های جدا دارند و جزء دامنهٔ نام‌برده‌اند؛ `cgroups Fundamentals` فقط مفهوم را می‌پوشاند. بخش P13-01 با O13-02 (Namespaces) مشترک است؛ عضویت آیتم‌ها با Anchor `ORIG:` هر آیتم تعیین می‌شود. |
| P13-06-01 Kubernetes Fundamentals | O13-05 Kubernetes Foundations | CORE (H) | EXPANDED | M | MSEC:P13-06 | «Kubernetes Foundations» در رودمپ اصلی مجموعهٔ مفاهیم پایه را می‌گوید (Control Plane تا kubectl)، یعنی کل بخش P13-06؛ آیتم `Kubernetes Fundamentals` فقط مقدمه است. |
| P15-01-01 Kernel Module Fundamentals | O15-01 Kernel Modules | CORE (H) | EXPANDED | M | MSEC:P15-01 | «Kernel Modules» شامل بارگذاری/حذف، `lsmod`/`modprobe`/`insmod`/`rmmod`/`modinfo`، وابستگی و پارامتر است که جزء دامنهٔ نام‌برده‌اند؛ `Kernel Module Fundamentals` فقط مقدمه است. |
| P15-03-01 eBPF Fundamentals | O15-03 eBPF (مقدماتی) | CORE (H) | CORE | H | ORIG:O15-03 | قید «(مقدماتی)» در رودمپ اصلی دامنه را سطح مقدماتی تعریف می‌کند؛ `eBPF Fundamentals` همان پوشش مقدماتی است و به‌تنهایی نمایندهٔ موضوع اصلی است. 11 آیتم دیگر (Verifier، Maps، Helpers، Hooks، XDP و ...) EXPANDED با Anchor `ORIG:O15-03` می‌مانند و عمقشان از دامنه بیشتر است (`scope_flag = DEPTH_EXCEEDS_SCOPE`). |
| P15-04-01 Performance Analysis Fundamentals | O15-04 Performance Analysis | CORE (M) | EXPANDED | M | MSEC:P15-04 | «Performance Analysis» در فاز Advanced Linux کل موضوع (Profiling، `perf`، Flame Graphs، Tracing) است؛ `Performance Analysis Fundamentals` فقط مقدمه است. تصمیم DC-04 به DC-03 واگذار کرده بود. |

بازبینی DC-04: `P02-05-03` و `P12-01-05` طبق تصمیم مالک به `EXPANDED` با Anchor `MSEC:P02-05` و `MSEC:P12-02` تغییر کردند (اطمینان `H`).

**محدودیت بازبینی:** DC-03 فقط 9 مورد را شامل می‌شود. آیتم‌های مشابه دیگر (مثل `P09-04-01 Swap Space`، `P09-05-01 Logical Volume Management`، `P13-01-05 Linux Namespaces`، `P14-03-01 Linux Capabilities`، `P14-04-01 Linux Auditing`) بازبینی نشدند و CORE ماندند. این مورد باز OI-03 است.

## ۵. ماتریس

| ID | Topic | Class | Anchor | Basis | Confidence | Necessity | Legacy Claim | RG | Note |
|---|---|---|---|---|---|---|---|---|---|
| P01-01-01 | Unix | CORE | ORIG:O01-01 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-01-02 | GNU | CORE | ORIG:O01-02 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-01-03 | Linux Kernel | CORE | ORIG:O01-03 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-01-04 | GNU/Linux | CORE | ORIG:O01-04 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-01-05 | POSIX | CORE | ORIG:O01-05 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-01-06 | Everything is a File | CORE | ORIG:O01-06 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-02-01 | Operating System Architecture | EXPANDED | ORIGSEC:O01-S02 | چارچوب کلی معماری؛ هم‌ردیف عنوان بخش اصلی | M | — | NONE | — | — |
| P01-02-02 | User Space | CORE | ORIG:O01-07 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-02-03 | Kernel Space | CORE | ORIG:O01-08 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-02-04 | System Call | CORE | ORIG:O01-09 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-02-05 | libc | CORE | ORIG:O01-10 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-02-06 | Shell | CORE | ORIG:O01-11 | MATCH | H | — | CLAIMED_UNVERIFIED | RG-07 | — |
| P01-02-07 | Boot (مقدماتی) | CORE | ORIG:O01-12 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-03-01 | Program | CORE | ORIG:O01-13 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-03-02 | Process | CORE | ORIG:O01-14 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-03-03 | Thread | CORE | ORIG:O01-15 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-03-04 | PID | CORE | ORIG:O01-16 | SPLIT | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-03-05 | PPID | CORE | ORIG:O01-16 | SPLIT | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-03-06 | Process Tree | CORE | ORIG:O01-17 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-03-07 | `fork()` | CORE | ORIG:O01-18 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-03-08 | `exec()` | EXPANDED | ORIG:O01-19 | خانوادهٔ exec که execve() پیاده‌سازی/فراخوانی پایهٔ آن است | H | — | NONE | — | — |
| P01-03-09 | `execve()` | CORE | ORIG:O01-19 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-03-10 | Wait | CORE | ORIG:O01-20 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-03-11 | `wait()` | EXPANDED | ORIG:O01-20 | فراخوانی‌های مشخصِ خانوادهٔ Wait | H | — | NONE | — | — |
| P01-03-12 | `waitpid()` | EXPANDED | ORIG:O01-20 | فراخوانی‌های مشخصِ خانوادهٔ Wait | H | — | NONE | — | — |
| P01-03-13 | Zombie Process | CORE | ORIG:O01-21 | LIGHT | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-03-14 | Orphan Process | CORE | ORIG:O01-22 | LIGHT | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-04-01 | Physical Memory | EXPANDED | ORIG:O01-23 | پیش‌نیاز مقایسه با Virtual Memory | H | — | NONE | — | — |
| P01-04-02 | Virtual Memory | CORE | ORIG:O01-23 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-04-03 | MMU | CORE | ORIG:O01-24 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-04-04 | Address Space | CORE | ORIG:O01-25 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-04-05 | Virtual Address | EXPANDED | ORIG:O01-23 ; ORIG:O01-25 | دو نوع آدرس در Address Space / Virtual Memory | H | — | NONE | — | — |
| P01-04-06 | Physical Address | EXPANDED | ORIG:O01-23 ; ORIG:O01-25 | دو نوع آدرس در Address Space / Virtual Memory | H | — | NONE | — | — |
| P01-04-07 | Memory Page | CORE | ORIG:O01-26 | LIGHT | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-04-08 | Page Table | EXPANDED | ORIG:O01-26 ; ORIG:O01-24 | ساختار نگاشت Page توسط MMU | H | — | NONE | — | — |
| P01-04-09 | Stack | CORE | ORIG:O01-27 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-04-10 | Heap | CORE | ORIG:O01-28 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-04-11 | Data Segment | CORE | ORIG:O01-29 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-04-12 | BSS Segment | EXPANDED | ORIG:O01-29 | زیربخش ناحیهٔ داده‌ای (BSS) در کنار Data Segment | H | — | NONE | — | — |
| P01-04-13 | Text Segment | CORE | ORIG:O01-30 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-04-14 | Segmentation Fault | CORE | ORIG:O01-31 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-04-15 | `mmap()` | CORE | ORIG:O01-32 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-05-01 | File System | CORE | ORIG:O01-33 | MATCH | H | — | CLAIMED_UNVERIFIED | RG-43 | — |
| P01-05-02 | File System Structure | EXPANDED | ORIG:O01-33 | ساختار درونی File System | H | — | NONE | — | — |
| P01-05-03 | Superblock | CORE | ORIG:O01-34 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-05-04 | Block | CORE | ORIG:O01-35 | MATCH | H | — | CLAIMED_UNVERIFIED | RG-08 | — |
| P01-05-05 | Inode | CORE | ORIG:O01-36 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-05-06 | Directory | CORE | ORIG:O01-37 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-05-07 | Metadata | CORE | ORIG:O01-38 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-05-08 | Hard Link | CORE | ORIG:O01-39 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-05-09 | Symbolic Link | CORE | ORIG:O01-40 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-05-10 | File System Boundaries | EXPANDED | ORIG:O01-33 ; ORIG:O01-41 | مفهوم زیربنایی تفاوت mv داخل/بین File System | M | — | NONE | — | — |
| P01-05-11 | `mv` داخل یک File System | CORE | ORIG:O01-41 | SPLIT | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-05-12 | `mv` بین دو File System | CORE | ORIG:O01-41 | SPLIT | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-06-01 | File Descriptor | CORE | ORIG:O01-42 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-06-02 | File Descriptor Table | EXPANDED | ORIG:O01-42 | ساختار کرنل پشت File Descriptor | H | — | NONE | — | — |
| P01-06-03 | stdin | CORE | ORIG:O01-43 | SPLIT | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-06-04 | stdout | CORE | ORIG:O01-43 | SPLIT | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-06-05 | stderr | CORE | ORIG:O01-43 | SPLIT | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-06-06 | `open()` | CORE | ORIG:O01-44 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-06-07 | `read()` | CORE | ORIG:O01-45 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-06-08 | `write()` | CORE | ORIG:O01-46 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-06-09 | `close()` | CORE | ORIG:O01-47 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-06-10 | File Offset | CORE | ORIG:O01-48 | LIGHT | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-06-11 | `dup()` | CORE | ORIG:O01-49 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-06-12 | `dup2()` | CORE | ORIG:O01-50 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-06-13 | Redirection | CORE | ORIG:O01-51 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-06-14 | Anonymous Pipe | CORE | ORIG:O01-52 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-06-15 | Pipe Buffer | CORE | ORIG:O01-53 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-06-16 | Blocking I/O | CORE | ORIG:O01-54 | LIGHT | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-06-17 | `SIGPIPE` | CORE | ORIG:O01-55 | MATCH | H | — | CLAIMED_UNVERIFIED | RG-09 | — |
| P01-06-18 | Named Pipe (FIFO) | CORE | ORIG:O01-56 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-07-01 | Device Driver | CORE | ORIG:O01-57 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-07-02 | `/dev` | CORE | ORIG:O01-58 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-07-03 | `/dev/null` | CORE | ORIG:O01-59 | MATCH | H | — | CLAIMED_UNVERIFIED | — | — |
| P01-07-04 | Character Device | CORE | ORIG:O01-60 | MATCH | H | — | NONE | — | — |
| P01-07-05 | Block Device | CORE | ORIG:O01-61 | MATCH | H | — | NONE | RG-10 | — |
| P01-07-06 | Major Number | CORE | ORIG:O01-62 | SPLIT | H | — | NONE | — | — |
| P01-07-07 | Minor Number | CORE | ORIG:O01-62 | SPLIT | H | — | NONE | — | — |
| P01-07-08 | Device Number | EXPANDED | ORIG:O01-62 | ترکیب Major/Minor در یک شناسهٔ دستگاه | H | — | NONE | — | — |
| P01-07-09 | `mknod` | CORE | ORIG:O01-63 | MATCH | H | — | NONE | — | — |
| P01-07-10 | TTY | CORE | ORIG:O01-64 | SPLIT | H | — | NONE | — | — |
| P01-07-11 | PTY | CORE | ORIG:O01-64 | SPLIT | H | — | NONE | RG-04 | — |
| P01-07-12 | Pseudo Terminal | CORE | ORIG:O01-65 | MATCH | H | — | NONE | RG-04 | — |
| P01-08-01 | VFS | CORE | ORIG:O01-66 | MATCH | H | — | NONE | — | — |
| P01-08-02 | VFS Architecture | EXPANDED | ORIG:O01-66 | معماری داخلی VFS | H | — | NONE | — | — |
| P01-08-03 | File Operations | CORE | ORIG:O01-67 | MATCH | H | — | NONE | — | — |
| P01-08-04 | `struct file` | EXPANDED | ORIG:O01-66 ; ORIG:O01-67 | ساختار کرنلی که File Operations روی آن کار می‌کند | H | — | NONE | — | — |
| P01-08-05 | `struct inode` | EXPANDED | ORIG:O01-66 ; ORIG:O01-36 | ساختار کرنلی Inode در لایهٔ VFS | H | — | NONE | — | — |
| P01-08-06 | `struct dentry` | EXPANDED | ORIG:O01-68 | ساختار کرنلی Dentry | H | — | NONE | — | — |
| P01-08-07 | Dentry | CORE | ORIG:O01-68 | MATCH | H | — | NONE | — | — |
| P01-08-08 | Path Lookup | CORE | ORIG:O01-69 | MATCH | H | — | NONE | — | — |
| P01-08-09 | Mount | CORE | ORIG:O01-70 | MATCH | H | — | NONE | RG-11 | — |
| P01-08-10 | Mount Point | EXPANDED | ORIG:O01-70 | جزء جدایی‌ناپذیر مفهوم Mount | H | — | NONE | RG-12 | — |
| P01-08-11 | Bind Mount | CORE | ORIG:O01-71 | MATCH | H | — | NONE | — | — |
| P01-09-01 | procfs | CORE | ORIG:O01-72 | MATCH | H | — | NONE | — | — |
| P01-09-02 | sysfs | CORE | ORIG:O01-73 | MATCH | H | — | NONE | — | — |
| P01-09-03 | udev | CORE | ORIG:O01-74 | MATCH | H | — | NONE | — | — |
| P01-09-04 | Kernel Information | CORE | ORIG:O01-75 | MATCH | H | — | NONE | — | — |
| P01-09-05 | Process Information | CORE | ORIG:O01-76 | MATCH | H | — | NONE | — | — |
| P01-10-01 | I/O Architecture | EXPANDED | ORIGSEC:O01-S10 | معرفی کلی بخش؛ هم‌ردیف عنوان بخش اصلی | M | — | NONE | — | — |
| P01-10-02 | Page Cache | CORE | ORIG:O01-77 | MATCH | H | — | NONE | — | — |
| P01-10-03 | Buffer Cache | CORE | ORIG:O01-78 | MATCH | H | — | NONE | — | — |
| P01-10-04 | Block Layer | CORE | ORIG:O01-79 | MATCH | H | — | NONE | — | — |
| P01-10-05 | I/O Scheduler | CORE | ORIG:O01-80 | MATCH | H | — | NONE | — | — |
| P01-11-01 | نقشه ذهنی کل Kernel | CORE | ORIG:O01-81 | SEMANTIC | H | — | NONE | — | — |
| P01-11-02 | ارتباط User Space و Kernel Space | EXPANDED | ORIG:O01-81 | تفکیک نقشهٔ ذهنی کرنل به روابط مشخص | H | — | NONE | — | — |
| P01-11-03 | ارتباط Process و Memory | EXPANDED | ORIG:O01-81 | تفکیک نقشهٔ ذهنی کرنل به روابط مشخص | H | — | NONE | — | — |
| P01-11-04 | ارتباط File System و VFS | EXPANDED | ORIG:O01-81 | تفکیک نقشهٔ ذهنی کرنل به روابط مشخص | H | — | NONE | — | — |
| P01-11-05 | ارتباط Device و Device Driver | EXPANDED | ORIG:O01-81 | تفکیک نقشهٔ ذهنی کرنل به روابط مشخص | H | — | NONE | — | — |
| P01-11-06 | ارتباط File I/O و Kernel | EXPANDED | ORIG:O01-81 | تفکیک نقشهٔ ذهنی کرنل به روابط مشخص | H | — | NONE | — | — |
| P01-11-07 | ارتباط I/O Stack با Storage | EXPANDED | ORIG:O01-81 | تفکیک نقشهٔ ذهنی کرنل به روابط مشخص | H | — | NONE | — | — |
| P01-11-08 | آزمایشگاه جامع Linux Internals | CORE | ORIG:O01-82 | LIGHT | H | — | NONE | — | — |
| P02-01-01 | BIOS | CORE | ORIG:O02-01 | MATCH | H | — | NONE | — | — |
| P02-01-02 | UEFI | CORE | ORIG:O02-02 | MATCH | H | — | NONE | — | — |
| P02-01-03 | تفاوت BIOS و UEFI | EXPANDED | ORIG:O02-01 ; ORIG:O02-02 | جزئیات عملکرد Firmware | H | — | NONE | — | — |
| P02-01-04 | POST | EXPANDED | ORIG:O02-01 ; ORIG:O02-02 | جزئیات عملکرد Firmware | H | — | NONE | — | — |
| P02-01-05 | Boot Device | EXPANDED | ORIG:O02-01 ; ORIG:O02-02 | مفهوم مرتبط با انتخاب دستگاه بوت | M | — | NONE | — | — |
| P02-01-06 | Firmware Boot Order | EXPANDED | ORIG:O02-01 ; ORIG:O02-02 | جزئیات عملکرد Firmware | H | — | NONE | — | — |
| P02-02-01 | Bootloader | EXPANDED | ORIG:O02-03 | مفهوم عام که GRUB نمونه‌ای از آن است | H | — | NONE | — | — |
| P02-02-02 | GRUB | CORE | ORIG:O02-03 | MATCH | H | — | NONE | — | — |
| P02-02-03 | GRUB Configuration | EXPANDED | ORIG:O02-03 | جزئیات پیکربندی/رابط GRUB | H | — | NONE | — | — |
| P02-02-04 | GRUB Menu | EXPANDED | ORIG:O02-03 | جزئیات پیکربندی/رابط GRUB | H | — | NONE | — | — |
| P02-02-05 | Kernel Parameters | EXPANDED | ORIG:O02-03 ; ORIG:O02-04 | پارامترهای ارسالی از GRUB به کرنل | H | — | NONE | RG-13 | — |
| P02-02-06 | Boot Entries | EXPANDED | ORIG:O02-03 | جزئیات پیکربندی/رابط GRUB | H | — | NONE | — | — |
| P02-03-01 | Linux Kernel Loading | CORE | ORIG:O02-04 | MATCH | H | — | NONE | — | — |
| P02-03-02 | Kernel Image | EXPANDED | ORIG:O02-04 | مراحل و اجزای بارگذاری/راه‌اندازی کرنل | H | — | NONE | — | — |
| P02-03-03 | Kernel Parameters | EXPANDED | ORIG:O02-04 | مراحل و اجزای بارگذاری/راه‌اندازی کرنل | H | — | NONE | RG-13 | — |
| P02-03-04 | Kernel Initialization | EXPANDED | ORIG:O02-04 | مراحل و اجزای بارگذاری/راه‌اندازی کرنل | H | — | NONE | — | — |
| P02-03-05 | Hardware Initialization | EXPANDED | ORIG:O02-04 | مراحل و اجزای بارگذاری/راه‌اندازی کرنل | H | — | NONE | — | — |
| P02-03-06 | Driver Initialization | EXPANDED | ORIG:O02-04 | مراحل و اجزای بارگذاری/راه‌اندازی کرنل | H | — | NONE | — | — |
| P02-04-01 | initramfs | CORE | ORIG:O02-05 | MATCH | H | — | NONE | — | — |
| P02-04-02 | initrd | EXPANDED | ORIG:O02-05 | اجزا و مراحل initramfs | H | — | NONE | — | — |
| P02-04-03 | تفاوت initramfs و initrd | EXPANDED | ORIG:O02-05 | اجزا و مراحل initramfs | H | — | NONE | — | — |
| P02-04-04 | Initial Root Filesystem | EXPANDED | ORIG:O02-05 | اجزا و مراحل initramfs | H | — | NONE | — | — |
| P02-04-05 | Early Userspace | EXPANDED | ORIG:O02-05 | اجزا و مراحل initramfs | H | — | NONE | — | — |
| P02-04-06 | Loading Kernel Modules | EXPANDED | ORIG:O02-05 | اجزا و مراحل initramfs | H | — | NONE | — | — |
| P02-04-07 | Root Filesystem Discovery | EXPANDED | ORIG:O02-05 | اجزا و مراحل initramfs | H | — | NONE | — | — |
| P02-04-08 | Root Filesystem Mounting | EXPANDED | ORIG:O02-05 | اجزا و مراحل initramfs | H | — | NONE | — | — |
| P02-04-09 | Switch Root | EXPANDED | ORIG:O02-05 | اجزا و مراحل initramfs | H | — | NONE | — | — |
| P02-04-10 | initramfs Troubleshooting | EXPANDED | ORIG:O02-05 | اجزا و مراحل initramfs | H | — | NONE | RG-01 | — |
| P02-05-01 | PID 1 | EXPANDED | ORIG:O02-06 | نقش PID 1 و مراحل راه‌اندازی که systemd انجام می‌دهد | M | — | NONE | RG-14, RG-28 | — |
| P02-05-02 | Init Process | EXPANDED | ORIG:O02-06 | نقش PID 1 و مراحل راه‌اندازی که systemd انجام می‌دهد | M | — | NONE | RG-28 | — |
| P02-05-03 | systemd Initialization | EXPANDED | MSEC:P02-05 | DC-04 OWNER_DECISION | H | — | NONE | RG-28 | DC-04: Anchor = MSEC:P02-05؛ موضوع اصلی ORIG:O02-06 «systemd» Umbrella با Anchor-of-record = MSEC:P02-05 |
| P02-05-04 | System Initialization | EXPANDED | ORIG:O02-06 | نقش PID 1 و مراحل راه‌اندازی که systemd انجام می‌دهد | M | — | NONE | RG-28 | — |
| P02-05-05 | Userspace Startup | EXPANDED | ORIG:O02-06 | نقش PID 1 و مراحل راه‌اندازی که systemd انجام می‌دهد | M | — | NONE | — | — |
| P02-06-01 | systemd Targets | CORE | ORIG:O02-07 | LIGHT | M | — | NONE | — | — |
| P02-06-02 | Default Target | EXPANDED | ORIG:O02-07 | جزء Targets | H | — | NONE | — | — |
| P02-06-03 | Service Startup | CORE | ORIG:O02-08 | MATCH | H | — | NONE | RG-15 | — |
| P02-06-04 | Boot Sequence | EXPANDED | ORIG:O02-08 ; ORIG:O02-06 | ترتیب اجرای Serviceها هنگام بوت | M | — | NONE | — | — |
| P02-06-05 | Boot Troubleshooting | EXPANDED | ORIG:O02-03 ; ORIG:O02-05 ; ORIG:O02-06 ; ORIG:O02-08 | کاربرد عیب‌یابی زنجیرهٔ بوت | M | — | NONE | RG-01 | — |
| P02-06-06 | Boot Time Analysis | SUPPLEMENTARY | — | تحلیل زمان بوت ابزار/مهارت جدید است و در رودمپ اصلی نیست | M | RECOMMENDED | NONE | RG-06 | Necessity: G1 تحلیل بوت |
| P03-01-01 | Signal Concept | EXPANDED | MSEC:P03-01 | DC-03 REVIEW | M | — | NONE | — | DC-03: Anchor = MSEC:P03-01؛ موضوع اصلی ORIG:O03-01 Umbrella؛ دلیل: موضوع اصلی «Signalها» عنوان کلی و جمع است. آیتم‌های هم‌بخش (Generation، Delivery، Handling، Default Actions، Mask، Pending و 8 Signal مشخص) جزء دامنهٔ همان عنوان‌اند، نه تعمیق اختیاری؛ `Signal Concept` فقط تعریف را می‌پوشاند. `Signal Handler` در رودمپ اصلی موضوع جدا (O03-02) دارد و CORE می‌ماند. |
| P03-01-02 | Signal Generation | EXPANDED | ORIG:O03-01 | جنبه‌های مکانیزم Signal | H | — | NONE | — | — |
| P03-01-03 | Signal Delivery | EXPANDED | ORIG:O03-01 | جنبه‌های مکانیزم Signal | H | — | NONE | — | — |
| P03-01-04 | Signal Handling | EXPANDED | ORIG:O03-02 | عمل اجرای Handler | H | — | NONE | — | — |
| P03-01-05 | Default Signal Actions | EXPANDED | ORIG:O03-01 | جنبه‌های مکانیزم Signal | H | — | NONE | — | — |
| P03-01-06 | Signal Handler | CORE | ORIG:O03-02 | MATCH | H | — | NONE | — | — |
| P03-01-07 | Signal Mask | EXPANDED | ORIG:O03-01 | جنبه‌های مکانیزم Signal | H | — | NONE | — | — |
| P03-01-08 | Pending Signals | EXPANDED | ORIG:O03-01 | جنبه‌های مکانیزم Signal | H | — | NONE | — | — |
| P03-01-09 | `SIGTERM` | EXPANDED | ORIG:O03-01 | نمونه‌های مشخص Signal | H | — | NONE | RG-39 | — |
| P03-01-10 | `SIGKILL` | EXPANDED | ORIG:O03-01 | نمونه‌های مشخص Signal | H | — | NONE | — | — |
| P03-01-11 | `SIGINT` | EXPANDED | ORIG:O03-01 | نمونه‌های مشخص Signal | H | — | NONE | — | — |
| P03-01-12 | `SIGHUP` | EXPANDED | ORIG:O03-01 | نمونه‌های مشخص Signal | H | — | NONE | — | — |
| P03-01-13 | `SIGSTOP` | EXPANDED | ORIG:O03-01 | نمونه‌های مشخص Signal | H | — | NONE | RG-39 | — |
| P03-01-14 | `SIGCONT` | EXPANDED | ORIG:O03-01 | نمونه‌های مشخص Signal | H | — | NONE | RG-39 | — |
| P03-01-15 | `SIGCHLD` | EXPANDED | ORIG:O03-01 | نمونه‌های مشخص Signal | H | — | NONE | — | — |
| P03-01-16 | `SIGPIPE` | EXPANDED | ORIG:O03-01 | نمونه‌های مشخص Signal | H | — | NONE | RG-09 | — |
| P03-02-01 | `kill` | CORE | ORIG:O03-03 | MATCH | H | — | NONE | — | — |
| P03-02-02 | `pkill` | CORE | ORIG:O03-04 | MATCH | H | — | NONE | — | — |
| P03-02-03 | `killall` | CORE | ORIG:O03-05 | MATCH | H | — | NONE | — | — |
| P03-02-04 | `nohup` | CORE | ORIG:O03-06 | MATCH | H | — | NONE | — | — |
| P03-02-05 | Process Termination | EXPANDED | ORIG:O03-03 | اعمال حاصل از kill/Signal | M | — | NONE | RG-39 | — |
| P03-02-06 | Process Suspension | EXPANDED | ORIG:O03-03 | اعمال حاصل از kill/Signal | M | — | NONE | RG-39 | — |
| P03-02-07 | Process Resumption | EXPANDED | ORIG:O03-03 | اعمال حاصل از kill/Signal | M | — | NONE | RG-39 | — |
| P03-03-01 | Job | EXPANDED | ORIG:O03-07 | مفهوم پایه Job | H | — | NONE | — | — |
| P03-03-02 | Job Control | CORE | ORIG:O03-07 | MATCH | H | — | NONE | RG-40 | — |
| P03-03-03 | Foreground Process | CORE | ORIG:O03-08 | SPLIT | H | — | NONE | — | — |
| P03-03-04 | Background Process | CORE | ORIG:O03-08 | SPLIT | H | — | NONE | — | — |
| P03-03-05 | `&` | EXPANDED | ORIG:O03-08 | ابزار/نحو Foreground/Background | H | — | NONE | — | — |
| P03-03-06 | `jobs` | EXPANDED | ORIG:O03-07 | ابزار و جنبه‌های Job Control | H | — | NONE | — | — |
| P03-03-07 | `bg` | EXPANDED | ORIG:O03-08 | ابزار/نحو Foreground/Background | H | — | NONE | — | — |
| P03-03-08 | `fg` | EXPANDED | ORIG:O03-08 | ابزار/نحو Foreground/Background | H | — | NONE | — | — |
| P03-03-09 | `disown` | EXPANDED | ORIG:O03-07 | ابزار و جنبه‌های Job Control | H | — | NONE | — | — |
| P03-03-10 | Terminal Job Control | EXPANDED | ORIG:O03-07 | ابزار و جنبه‌های Job Control | H | — | NONE | RG-40 | — |
| P03-04-01 | Scheduler | CORE | ORIG:O03-09 | MATCH | H | — | NONE | RG-16 | — |
| P03-04-02 | CPU Scheduling | CORE | ORIG:O03-11 | MATCH | H | — | NONE | — | — |
| P03-04-03 | Scheduling Classes | EXPANDED | ORIG:O03-09 | ساختار Scheduler | H | — | NONE | — | — |
| P03-04-04 | Process Priority | EXPANDED | ORIG:O03-10 | مبنای nice/renice | H | — | NONE | — | — |
| P03-04-05 | nice | CORE | ORIG:O03-10 | SPLIT | H | — | NONE | — | — |
| P03-04-06 | renice | CORE | ORIG:O03-10 | SPLIT | H | — | NONE | — | — |
| P03-04-07 | Context Switching | EXPANDED | ORIG:O03-11 | جزء CPU Scheduling | H | — | NONE | — | — |
| P03-04-08 | CPU Time | EXPANDED | ORIG:O03-11 | جزء CPU Scheduling | H | — | NONE | — | — |
| P04-01-01 | User | CORE | ORIG:O04-01 | MATCH | H | — | NONE | — | — |
| P04-01-02 | Group | CORE | ORIG:O04-02 | MATCH | H | — | NONE | RG-17 | — |
| P04-01-03 | UID | CORE | ORIG:O04-03 | MATCH | H | — | NONE | — | — |
| P04-01-04 | GID | CORE | ORIG:O04-04 | MATCH | H | — | NONE | — | — |
| P04-01-05 | Root User | EXPANDED | ORIG:O04-01 ; ORIG:O04-03 | انواع کاربر بر پایهٔ UID | H | — | NONE | — | — |
| P04-01-06 | System User | EXPANDED | ORIG:O04-01 ; ORIG:O04-03 | انواع کاربر بر پایهٔ UID | H | — | NONE | — | — |
| P04-01-07 | Regular User | EXPANDED | ORIG:O04-01 ; ORIG:O04-03 | انواع کاربر بر پایهٔ UID | H | — | NONE | — | — |
| P04-01-08 | `/etc/passwd` | EXPANDED | ORIG:O04-01 | فایل/دستور مدیریت User | H | — | NONE | — | — |
| P04-01-09 | `/etc/shadow` | EXPANDED | ORIG:O04-01 | فایل/دستور مدیریت User | H | — | NONE | — | — |
| P04-01-10 | `/etc/group` | EXPANDED | ORIG:O04-02 | فایل/دستور مدیریت Group | H | — | NONE | — | — |
| P04-01-11 | `/etc/gshadow` | EXPANDED | ORIG:O04-02 | فایل/دستور مدیریت Group | H | — | NONE | — | — |
| P04-01-12 | `/etc/skel` | EXPANDED | ORIG:O04-01 | فایل/دستور مدیریت User | H | — | NONE | — | — |
| P04-01-13 | `useradd` | EXPANDED | ORIG:O04-01 | فایل/دستور مدیریت User | H | — | NONE | — | — |
| P04-01-14 | `usermod` | EXPANDED | ORIG:O04-01 | فایل/دستور مدیریت User | H | — | NONE | — | — |
| P04-01-15 | `userdel` | EXPANDED | ORIG:O04-01 | فایل/دستور مدیریت User | H | — | NONE | — | — |
| P04-01-16 | `groupadd` | EXPANDED | ORIG:O04-02 | فایل/دستور مدیریت Group | H | — | NONE | — | — |
| P04-01-17 | `groupmod` | EXPANDED | ORIG:O04-02 | فایل/دستور مدیریت Group | H | — | NONE | — | — |
| P04-01-18 | `groupdel` | EXPANDED | ORIG:O04-02 | فایل/دستور مدیریت Group | H | — | NONE | — | — |
| P04-01-19 | `passwd` | EXPANDED | ORIG:O04-01 | فایل/دستور مدیریت User | H | — | NONE | — | — |
| P04-01-20 | `id` | EXPANDED | ORIG:O04-01 ; ORIG:O04-02 ; ORIG:O04-03 ; ORIG:O04-04 | ابزار مشاهدهٔ هویت | H | — | NONE | — | — |
| P04-01-21 | `groups` | EXPANDED | ORIG:O04-01 ; ORIG:O04-02 ; ORIG:O04-03 ; ORIG:O04-04 | ابزار مشاهدهٔ هویت | H | — | NONE | — | — |
| P04-01-22 | `su` | EXPANDED | ORIG:O04-01 | ابزار تغییر هویت/ارتقای دسترسی | M | — | NONE | — | — |
| P04-01-23 | `sudo` | EXPANDED | ORIG:O04-01 | ابزار تغییر هویت/ارتقای دسترسی | M | — | NONE | — | — |
| P04-02-01 | File Permissions | EXPANDED | ORIG:O04-05 | مدل و نحو مجوزها که chmod تغییر می‌دهد | H | — | NONE | — | — |
| P04-02-02 | Read Permission | EXPANDED | ORIG:O04-05 | مدل و نحو مجوزها که chmod تغییر می‌دهد | H | — | NONE | — | — |
| P04-02-03 | Write Permission | EXPANDED | ORIG:O04-05 | مدل و نحو مجوزها که chmod تغییر می‌دهد | H | — | NONE | — | — |
| P04-02-04 | Execute Permission | EXPANDED | ORIG:O04-05 | مدل و نحو مجوزها که chmod تغییر می‌دهد | H | — | NONE | — | — |
| P04-02-05 | Owner | EXPANDED | ORIG:O04-05 ; ORIG:O04-06 | کلاس‌های مجوز Owner/Group/Others | H | — | NONE | — | — |
| P04-02-06 | Group | EXPANDED | ORIG:O04-05 ; ORIG:O04-06 | کلاس‌های مجوز Owner/Group/Others | H | — | NONE | RG-17 | — |
| P04-02-07 | Others | EXPANDED | ORIG:O04-05 ; ORIG:O04-06 | کلاس‌های مجوز Owner/Group/Others | H | — | NONE | — | — |
| P04-02-08 | Numeric Permissions | EXPANDED | ORIG:O04-05 | مدل و نحو مجوزها که chmod تغییر می‌دهد | H | — | NONE | — | — |
| P04-02-09 | Symbolic Permissions | EXPANDED | ORIG:O04-05 | مدل و نحو مجوزها که chmod تغییر می‌دهد | H | — | NONE | — | — |
| P04-02-10 | `chmod` | CORE | ORIG:O04-05 | MATCH | H | — | NONE | — | — |
| P04-02-11 | `chown` | CORE | ORIG:O04-06 | MATCH | H | — | NONE | — | — |
| P04-02-12 | `chgrp` | EXPANDED | ORIG:O04-06 | هم‌خانوادهٔ chown | H | — | NONE | — | — |
| P04-02-13 | `umask` | CORE | ORIG:O04-07 | MATCH | H | — | NONE | — | — |
| P04-02-14 | Default Permissions | EXPANDED | ORIG:O04-07 | نتیجهٔ umask | H | — | NONE | — | — |
| P04-03-01 | ACL | CORE | ORIG:O04-08 | MATCH | H | — | NONE | — | — |
| P04-03-02 | Access ACL | EXPANDED | ORIG:O04-08 | جزئیات ACL | H | — | NONE | — | — |
| P04-03-03 | Default ACL | EXPANDED | ORIG:O04-08 | جزئیات ACL | H | — | NONE | — | — |
| P04-03-04 | `getfacl` | EXPANDED | ORIG:O04-08 | جزئیات ACL | H | — | NONE | — | — |
| P04-03-05 | `setfacl` | EXPANDED | ORIG:O04-08 | جزئیات ACL | H | — | NONE | — | — |
| P04-03-06 | SUID | CORE | ORIG:O04-09 | MATCH | H | — | NONE | — | — |
| P04-03-07 | SGID | CORE | ORIG:O04-10 | MATCH | H | — | NONE | — | — |
| P04-03-08 | Sticky Bit | CORE | ORIG:O04-11 | MATCH | H | — | NONE | — | — |
| P04-03-09 | Special Permissions | EXPANDED | ORIG:O04-09 ; ORIG:O04-10 ; ORIG:O04-11 | مفهوم چتری برای SUID/SGID/Sticky | M | — | NONE | — | — |
| P04-04-01 | Authentication | EXPANDED | ORIG:O04-12 | مفاهیم و اجزای PAM/احراز هویت | M | — | NONE | — | — |
| P04-04-02 | Authorization | EXPANDED | ORIG:O04-12 | مفاهیم و اجزای PAM/احراز هویت | M | — | NONE | — | — |
| P04-04-03 | PAM | CORE | ORIG:O04-12 | MATCH | H | — | NONE | — | — |
| P04-04-04 | PAM Configuration | EXPANDED | ORIG:O04-12 | مفاهیم و اجزای PAM/احراز هویت | M | — | NONE | — | — |
| P04-04-05 | PAM Modules | EXPANDED | ORIG:O04-12 | مفاهیم و اجزای PAM/احراز هویت | M | — | NONE | — | — |
| P04-04-06 | Login Authentication | EXPANDED | ORIG:O04-12 | مفاهیم و اجزای PAM/احراز هویت | M | — | NONE | — | — |
| P05-01-01 | Package | CORE | ORIG:O05-02 | MATCH | H | — | NONE | — | — |
| P05-01-02 | Package Format | EXPANDED | ORIG:O05-02 | جنبه‌ها و چرخهٔ عمر Package | H | — | NONE | — | — |
| P05-01-03 | Package Metadata | EXPANDED | ORIG:O05-02 | جنبه‌ها و چرخهٔ عمر Package | H | — | NONE | — | — |
| P05-01-04 | Package Repository | CORE | ORIG:O05-01 | LIGHT | M | — | NONE | — | — |
| P05-01-05 | Repository Configuration | EXPANDED | ORIG:O05-01 | پیکربندی Repository | H | — | NONE | RG-18 | — |
| P05-01-06 | Package Dependency | CORE | ORIG:O05-03 | LIGHT | M | — | NONE | — | — |
| P05-01-07 | Dependency Resolution | EXPANDED | ORIG:O05-03 | فرایند حل Dependency | H | — | NONE | — | — |
| P05-01-08 | Package Installation | EXPANDED | ORIG:O05-02 | جنبه‌ها و چرخهٔ عمر Package | H | — | NONE | — | — |
| P05-01-09 | Package Removal | EXPANDED | ORIG:O05-02 | جنبه‌ها و چرخهٔ عمر Package | H | — | NONE | — | — |
| P05-01-10 | Package Upgrade | EXPANDED | ORIG:O05-02 | جنبه‌ها و چرخهٔ عمر Package | H | — | NONE | — | — |
| P05-01-11 | Package Verification | EXPANDED | ORIG:O05-02 | جنبه‌ها و چرخهٔ عمر Package | H | — | NONE | — | — |
| P05-01-12 | Package Signature | EXPANDED | ORIG:O05-02 | جنبه‌ها و چرخهٔ عمر Package | H | — | NONE | — | — |
| P05-01-13 | Package Cache | EXPANDED | ORIG:O05-02 ; ORIG:O05-01 | Cache بستهٔ دانلودشده | H | — | NONE | RG-19 | — |
| P05-02-01 | DEB | EXPANDED | ORIG:O05-02 ; ORIG:O05-05 | فرمت بستهٔ Debian | H | — | NONE | — | — |
| P05-02-02 | APT | CORE | ORIG:O05-04 | MATCH | H | — | NONE | — | — |
| P05-02-03 | DPKG | CORE | ORIG:O05-05 | MATCH | H | — | NONE | — | — |
| P05-02-04 | `/etc/apt/sources.list` | EXPANDED | ORIG:O05-01 ; ORIG:O05-04 | Repository در APT | H | — | NONE | — | — |
| P05-02-05 | APT Repository | EXPANDED | ORIG:O05-01 ; ORIG:O05-04 | Repository در APT | H | — | NONE | — | — |
| P05-02-06 | `apt update` | EXPANDED | ORIG:O05-04 | زیردستور/ابزار APT | H | — | NONE | — | — |
| P05-02-07 | `apt upgrade` | EXPANDED | ORIG:O05-04 | زیردستور/ابزار APT | H | — | NONE | — | — |
| P05-02-08 | `apt install` | EXPANDED | ORIG:O05-04 | زیردستور/ابزار APT | H | — | NONE | — | — |
| P05-02-09 | `apt remove` | EXPANDED | ORIG:O05-04 | زیردستور/ابزار APT | H | — | NONE | — | — |
| P05-02-10 | `apt purge` | EXPANDED | ORIG:O05-04 | زیردستور/ابزار APT | H | — | NONE | — | — |
| P05-02-11 | `apt autoremove` | EXPANDED | ORIG:O05-04 | زیردستور/ابزار APT | H | — | NONE | — | — |
| P05-02-12 | `dpkg -i` | EXPANDED | ORIG:O05-05 | زیردستور DPKG | H | — | NONE | — | — |
| P05-02-13 | `dpkg -l` | EXPANDED | ORIG:O05-05 | زیردستور DPKG | H | — | NONE | — | — |
| P05-02-14 | `dpkg -r` | EXPANDED | ORIG:O05-05 | زیردستور DPKG | H | — | NONE | — | — |
| P05-02-15 | `apt-cache` | EXPANDED | ORIG:O05-04 | زیردستور/ابزار APT | H | — | NONE | — | — |
| P05-03-01 | Pacman | CORE | ORIG:O05-06 | MATCH | H | — | NONE | — | — |
| P05-03-02 | Pacman Configuration | EXPANDED | ORIG:O05-06 | پیکربندی/دستور/ساختار Pacman | H | — | NONE | — | — |
| P05-03-03 | Repository Management | EXPANDED | ORIG:O05-06 | پیکربندی/دستور/ساختار Pacman | H | — | NONE | — | — |
| P05-03-04 | Mirrorlist | EXPANDED | ORIG:O05-06 | پیکربندی/دستور/ساختار Pacman | H | — | NONE | — | — |
| P05-03-05 | `pacman -S` | EXPANDED | ORIG:O05-06 | پیکربندی/دستور/ساختار Pacman | H | — | NONE | — | — |
| P05-03-06 | `pacman -R` | EXPANDED | ORIG:O05-06 | پیکربندی/دستور/ساختار Pacman | H | — | NONE | — | — |
| P05-03-07 | `pacman -U` | EXPANDED | ORIG:O05-06 | پیکربندی/دستور/ساختار Pacman | H | — | NONE | — | — |
| P05-03-08 | `pacman -Q` | EXPANDED | ORIG:O05-06 | پیکربندی/دستور/ساختار Pacman | H | — | NONE | — | — |
| P05-03-09 | `pacman -Syu` | EXPANDED | ORIG:O05-06 | پیکربندی/دستور/ساختار Pacman | H | — | NONE | — | — |
| P05-03-10 | Package Cache | EXPANDED | ORIG:O05-06 | پیکربندی/دستور/ساختار Pacman | H | — | NONE | RG-19 | — |
| P05-03-11 | Package Database | EXPANDED | ORIG:O05-06 | پیکربندی/دستور/ساختار Pacman | H | — | NONE | — | — |
| P05-03-12 | AUR | SUPPLEMENTARY | — | AUR/PKGBUILD اکوسیستم تألیف و توزیع بستهٔ جامعه‌ای است و فراتر از مصرف بسته در رودمپ اصلی | M | RECOMMENDED | NONE | — | Necessity: G2 مجموعهٔ AUR/PKGBUILD/Build Tools؛ مختص Arch |
| P05-03-13 | PKGBUILD | SUPPLEMENTARY | — | AUR/PKGBUILD اکوسیستم تألیف و توزیع بستهٔ جامعه‌ای است و فراتر از مصرف بسته در رودمپ اصلی | M | RECOMMENDED | NONE | — | Necessity: G2 مجموعهٔ AUR/PKGBUILD/Build Tools؛ مختص Arch |
| P05-03-14 | Build Tools | EXPANDED | ORIG:O05-09 ; ORIG:O05-06 | ابزار ساخت برای بسته‌سازی/Build From Source | M | — | NONE | — | — |
| P05-04-01 | RPM | CORE | ORIG:O05-07 | MATCH | H | — | NONE | — | — |
| P05-04-02 | DNF | CORE | ORIG:O05-08 | MATCH | H | — | NONE | — | — |
| P05-04-03 | RPM Package Format | EXPANDED | ORIG:O05-07 | فرمت و ابزار RPM | H | — | NONE | — | — |
| P05-04-04 | Repository Configuration | EXPANDED | ORIG:O05-01 ; ORIG:O05-08 | Repository در RPM/DNF | H | — | NONE | RG-18 | — |
| P05-04-05 | `rpm` | EXPANDED | ORIG:O05-07 | فرمت و ابزار RPM | H | — | NONE | — | — |
| P05-04-06 | `dnf install` | EXPANDED | ORIG:O05-08 | زیردستور DNF | H | — | NONE | — | — |
| P05-04-07 | `dnf remove` | EXPANDED | ORIG:O05-08 | زیردستور DNF | H | — | NONE | — | — |
| P05-04-08 | `dnf update` | EXPANDED | ORIG:O05-08 | زیردستور DNF | H | — | NONE | — | — |
| P05-04-09 | `dnf search` | EXPANDED | ORIG:O05-08 | زیردستور DNF | H | — | NONE | — | — |
| P05-04-10 | `dnf info` | EXPANDED | ORIG:O05-08 | زیردستور DNF | H | — | NONE | — | — |
| P05-05-01 | Source Code Distribution | EXPANDED | ORIG:O05-09 | تفکیک Build From Source به اجزا | H | — | NONE | — | — |
| P05-05-02 | Build Dependencies | EXPANDED | ORIG:O05-09 | تفکیک Build From Source به اجزا | H | — | NONE | — | — |
| P05-05-03 | Configure | EXPANDED | ORIG:O05-09 | تفکیک Build From Source به اجزا | H | — | NONE | — | — |
| P05-05-04 | Make | EXPANDED | ORIG:O05-09 | تفکیک Build From Source به اجزا | H | — | NONE | RG-20 | — |
| P05-05-05 | Make Install | EXPANDED | ORIG:O05-09 | تفکیک Build From Source به اجزا | H | — | NONE | — | — |
| P05-05-06 | Compiler | EXPANDED | ORIG:O05-09 | تفکیک Build From Source به اجزا | H | — | NONE | — | — |
| P05-05-07 | Build System | EXPANDED | ORIG:O05-09 | تفکیک Build From Source به اجزا | H | — | NONE | — | — |
| P05-05-08 | Installation Prefix | EXPANDED | ORIG:O05-09 | تفکیک Build From Source به اجزا | H | — | NONE | — | — |
| P05-05-09 | Uninstallation of Source Packages | EXPANDED | ORIG:O05-09 | تفکیک Build From Source به اجزا | H | — | NONE | — | — |
| P06-01-01 | systemd Architecture | EXPANDED | PHASE:P06 | مفهوم چتری فاز systemd | M | — | NONE | — | — |
| P06-01-02 | PID 1 | EXPANDED | PHASE:P06 | مفهوم چتری فاز systemd | M | — | NONE | RG-14 | — |
| P06-01-03 | Unit | CORE | ORIG:O06-01 | MATCH | H | — | NONE | — | — |
| P06-01-04 | Unit Types | EXPANDED | ORIG:O06-01 | جنبه‌های Unit | H | — | NONE | — | — |
| P06-01-05 | Unit Files | EXPANDED | ORIG:O06-01 | جنبه‌های Unit | H | — | NONE | — | — |
| P06-01-06 | Unit Configuration | EXPANDED | ORIG:O06-01 | جنبه‌های Unit | H | — | NONE | — | — |
| P06-01-07 | Unit Dependencies | EXPANDED | ORIG:O06-01 | جنبه‌های Unit | H | — | NONE | RG-02 | — |
| P06-01-08 | Unit Relationships | EXPANDED | ORIG:O06-01 | جنبه‌های Unit | H | — | NONE | RG-02 | — |
| P06-02-01 | Service Unit | CORE | ORIG:O06-02 | LIGHT | M | — | NONE | — | — |
| P06-02-02 | Service Lifecycle | EXPANDED | ORIG:O06-02 | چرخهٔ عمر و ابزار مدیریت Service | H | — | NONE | — | — |
| P06-02-03 | `systemctl` | EXPANDED | ORIG:O06-02 | چرخهٔ عمر و ابزار مدیریت Service | H | — | NONE | — | — |
| P06-02-04 | `start` | EXPANDED | ORIG:O06-02 | چرخهٔ عمر و ابزار مدیریت Service | H | — | NONE | — | — |
| P06-02-05 | `stop` | EXPANDED | ORIG:O06-02 | چرخهٔ عمر و ابزار مدیریت Service | H | — | NONE | — | — |
| P06-02-06 | `restart` | EXPANDED | ORIG:O06-02 | چرخهٔ عمر و ابزار مدیریت Service | H | — | NONE | — | — |
| P06-02-07 | `reload` | EXPANDED | ORIG:O06-02 | چرخهٔ عمر و ابزار مدیریت Service | H | — | NONE | — | — |
| P06-02-08 | `enable` | EXPANDED | ORIG:O06-02 | چرخهٔ عمر و ابزار مدیریت Service | H | — | NONE | — | — |
| P06-02-09 | `disable` | EXPANDED | ORIG:O06-02 | چرخهٔ عمر و ابزار مدیریت Service | H | — | NONE | — | — |
| P06-02-10 | `status` | EXPANDED | ORIG:O06-02 | چرخهٔ عمر و ابزار مدیریت Service | H | — | NONE | — | — |
| P06-02-11 | `mask` | EXPANDED | ORIG:O06-02 | چرخهٔ عمر و ابزار مدیریت Service | H | — | NONE | — | — |
| P06-02-12 | `unmask` | EXPANDED | ORIG:O06-02 | چرخهٔ عمر و ابزار مدیریت Service | H | — | NONE | — | — |
| P06-03-01 | Timer Unit | CORE | ORIG:O06-03 | LIGHT | M | — | NONE | — | — |
| P06-03-02 | Target Unit | CORE | ORIG:O06-04 | LIGHT | M | — | NONE | — | — |
| P06-03-03 | Socket Unit | EXPANDED | ORIG:O06-05 | Unit مربوط به Socket Activation | H | — | NONE | — | — |
| P06-03-04 | Mount Unit | EXPANDED | ORIG:O06-01 | انواع دیگر Unit | H | — | NONE | — | — |
| P06-03-05 | Automount Unit | EXPANDED | ORIG:O06-01 | انواع دیگر Unit | H | — | NONE | — | — |
| P06-03-06 | Path Unit | EXPANDED | ORIG:O06-01 | انواع دیگر Unit | H | — | NONE | — | — |
| P06-03-07 | Device Unit | EXPANDED | ORIG:O06-01 | انواع دیگر Unit | H | — | NONE | — | — |
| P06-04-01 | Socket Activation | CORE | ORIG:O06-05 | MATCH | H | — | NONE | — | — |
| P06-04-02 | Unit Dependencies | EXPANDED | ORIG:O06-01 | وابستگی/ترتیب/پیکربندی Unit | H | — | NONE | RG-02 | — |
| P06-04-03 | Wants | EXPANDED | ORIG:O06-01 | وابستگی/ترتیب/پیکربندی Unit | H | — | NONE | — | — |
| P06-04-04 | Requires | EXPANDED | ORIG:O06-01 | وابستگی/ترتیب/پیکربندی Unit | H | — | NONE | — | — |
| P06-04-05 | After | EXPANDED | ORIG:O06-01 | وابستگی/ترتیب/پیکربندی Unit | H | — | NONE | — | — |
| P06-04-06 | Before | EXPANDED | ORIG:O06-01 | وابستگی/ترتیب/پیکربندی Unit | H | — | NONE | — | — |
| P06-04-07 | Drop-in Configuration | EXPANDED | ORIG:O06-01 | وابستگی/ترتیب/پیکربندی Unit | H | — | NONE | — | — |
| P06-04-08 | Systemd Environment | EXPANDED | ORIG:O06-01 | محیط اجرای Unit | M | — | NONE | — | — |
| P06-04-09 | Systemd Journal | CORE | ORIG:O06-06 | LIGHT | M | — | NONE | RG-29 | — |
| P06-04-10 | `systemd-analyze` | SUPPLEMENTARY | — | systemd-analyze ابزار تحلیل عملکرد بوت است و در رودمپ اصلی نیامده | M | RECOMMENDED | NONE | RG-06 | Necessity: G1 تحلیل بوت |
| P06-04-11 | `systemd-analyze blame` | SUPPLEMENTARY | — | systemd-analyze ابزار تحلیل عملکرد بوت است و در رودمپ اصلی نیامده | M | RECOMMENDED | NONE | RG-06 | Necessity: G1 تحلیل بوت |
| P06-04-12 | `systemd-analyze critical-chain` | SUPPLEMENTARY | — | systemd-analyze ابزار تحلیل عملکرد بوت است و در رودمپ اصلی نیامده | M | RECOMMENDED | NONE | RG-06 | Necessity: G1 تحلیل بوت |
| P07-01-01 | Logging Fundamentals | EXPANDED | ORIG:O07-01 | مفاهیم و ابزار پیرامون لاگ‌های /var/log | H | — | NONE | — | — |
| P07-01-02 | System Logs | EXPANDED | ORIG:O07-01 | مفاهیم و ابزار پیرامون لاگ‌های /var/log | H | — | NONE | RG-30 | — |
| P07-01-03 | `/var/log` | CORE | ORIG:O07-01 | MATCH | H | — | NONE | RG-30 | — |
| P07-01-04 | Log Files | EXPANDED | ORIG:O07-01 | مفاهیم و ابزار پیرامون لاگ‌های /var/log | H | — | NONE | RG-30 | — |
| P07-01-05 | Log Rotation | EXPANDED | ORIG:O07-01 | مفاهیم و ابزار پیرامون لاگ‌های /var/log | H | — | NONE | — | — |
| P07-01-06 | logrotate | EXPANDED | ORIG:O07-01 | مفاهیم و ابزار پیرامون لاگ‌های /var/log | H | — | NONE | — | — |
| P07-01-07 | rsyslog | EXPANDED | ORIG:O07-01 | سازوکار تولید لاگ‌های کلاسیک | M | — | NONE | — | — |
| P07-01-08 | syslog | EXPANDED | ORIG:O07-01 | سازوکار تولید لاگ‌های کلاسیک | M | — | NONE | — | — |
| P07-01-09 | Log Levels | EXPANDED | ORIG:O07-01 | مفاهیم و ابزار پیرامون لاگ‌های /var/log | H | — | NONE | — | — |
| P07-01-10 | Kernel Logs | EXPANDED | ORIG:O07-03 | لاگ کرنل که dmesg نمایش می‌دهد | H | — | NONE | — | — |
| P07-01-11 | `dmesg` | CORE | ORIG:O07-03 | MATCH | H | — | NONE | RG-42 | — |
| P07-01-12 | Journal | EXPANDED | ORIG:O07-02 | Journal و جنبه‌های journalctl | H | — | NONE | RG-29 | — |
| P07-01-13 | `journalctl` | CORE | ORIG:O07-02 | MATCH | H | — | NONE | RG-29 | — |
| P07-01-14 | Persistent Journal | EXPANDED | ORIG:O07-02 | Journal و جنبه‌های journalctl | H | — | NONE | RG-29 | — |
| P07-01-15 | Boot Logs | EXPANDED | ORIG:O07-02 | Journal و جنبه‌های journalctl | H | — | NONE | — | — |
| P07-01-16 | Service Logs | EXPANDED | ORIG:O07-02 | Journal و جنبه‌های journalctl | H | — | NONE | — | — |
| P07-02-01 | System Monitoring Fundamentals | EXPANDED | PHASE:P07 | مفاهیم پایه پایش | M | — | NONE | — | — |
| P07-02-02 | `top` | CORE | ORIG:O07-04 | MATCH | H | — | NONE | — | — |
| P07-02-03 | `htop` | CORE | ORIG:O07-05 | MATCH | H | — | NONE | — | — |
| P07-02-04 | `uptime` | CORE | ORIG:O07-09 | MATCH | H | — | NONE | — | — |
| P07-02-05 | `free` | CORE | ORIG:O07-08 | MATCH | H | — | NONE | — | — |
| P07-02-06 | `vmstat` | CORE | ORIG:O07-06 | MATCH | H | — | NONE | — | — |
| P07-02-07 | `iostat` | CORE | ORIG:O07-07 | MATCH | H | — | NONE | — | — |
| P07-02-08 | CPU Monitoring | EXPANDED | ORIG:O07-04 | جنبهٔ CPU در top | H | — | NONE | — | — |
| P07-02-09 | Memory Monitoring | EXPANDED | ORIG:O07-08 | جنبهٔ Memory در free | H | — | NONE | — | — |
| P07-02-10 | Disk Monitoring | EXPANDED | ORIG:O07-07 | جنبهٔ Disk در iostat | H | — | NONE | — | — |
| P07-02-11 | Load Average | EXPANDED | ORIG:O07-09 | Load Average در uptime | H | — | NONE | — | — |
| P07-02-12 | Resource Utilization | EXPANDED | ORIG:O07-04 ; ORIG:O07-08 ; ORIG:O07-06 ; ORIG:O07-07 | جمع‌بندی منابع | M | — | NONE | — | — |
| P07-03-01 | Log Analysis | EXPANDED | ORIG:O07-01 ; ORIG:O07-02 | کاربرد عملی لاگ‌ها | M | — | NONE | RG-21 | — |
| P07-03-02 | Process Analysis | EXPANDED | ORIG:O07-04 ; ORIG:O07-05 | کاربرد top/htop | M | — | NONE | RG-36 | — |
| P07-03-03 | Memory Analysis | EXPANDED | ORIG:O07-08 ; ORIG:O07-06 | کاربرد free/vmstat | M | — | NONE | RG-32, RG-36 | — |
| P07-03-04 | CPU Analysis | EXPANDED | ORIG:O07-04 ; ORIG:O07-06 | کاربرد top/vmstat | M | — | NONE | RG-32 | — |
| P07-03-05 | I/O Analysis | EXPANDED | ORIG:O07-07 ; ORIG:O07-06 | کاربرد iostat/vmstat | M | — | NONE | RG-32 | — |
| P07-03-06 | System Bottlenecks | EXPANDED | ORIG:O07-06 ; ORIG:O07-07 | سنتز ابزارهای پایش | M | — | NONE | RG-31 | — |
| P08-01-01 | Computer Networking | EXPANDED | ORIG:O08-01 ; ORIG:O08-02 | چارچوب کلی معماری شبکه | M | — | NONE | — | — |
| P08-01-02 | Network Architecture | EXPANDED | ORIG:O08-01 ; ORIG:O08-02 | چارچوب کلی معماری شبکه | M | — | NONE | — | — |
| P08-01-03 | OSI Model | CORE | ORIG:O08-01 | LIGHT | M | — | NONE | — | — |
| P08-01-04 | Physical Layer | EXPANDED | ORIG:O08-01 | لایه‌های OSI | H | — | NONE | — | — |
| P08-01-05 | Data Link Layer | EXPANDED | ORIG:O08-01 | لایه‌های OSI | H | — | NONE | — | — |
| P08-01-06 | Network Layer | EXPANDED | ORIG:O08-01 | لایه‌های OSI | H | — | NONE | — | — |
| P08-01-07 | Transport Layer | EXPANDED | ORIG:O08-01 | لایه‌های OSI | H | — | NONE | — | — |
| P08-01-08 | Session Layer | EXPANDED | ORIG:O08-01 | لایه‌های OSI | H | — | NONE | — | — |
| P08-01-09 | Presentation Layer | EXPANDED | ORIG:O08-01 | لایه‌های OSI | H | — | NONE | — | — |
| P08-01-10 | Application Layer | EXPANDED | ORIG:O08-01 | لایه‌های OSI | H | — | NONE | — | — |
| P08-01-11 | TCP/IP Model | CORE | ORIG:O08-02 | LIGHT | M | — | NONE | — | — |
| P08-01-12 | Encapsulation | EXPANDED | ORIG:O08-01 ; ORIG:O08-02 | سازوکار عبور داده در لایه‌ها | H | — | NONE | — | — |
| P08-01-13 | Decapsulation | EXPANDED | ORIG:O08-01 ; ORIG:O08-02 | سازوکار عبور داده در لایه‌ها | H | — | NONE | — | — |
| P08-02-01 | IP Address | CORE | ORIG:O08-03 | MATCH | H | — | NONE | — | — |
| P08-02-02 | IPv4 | EXPANDED | ORIG:O08-03 | انواع/نسخه‌های IP Address | H | — | NONE | — | — |
| P08-02-03 | IPv6 | EXPANDED | ORIG:O08-03 | انواع/نسخه‌های IP Address | H | — | NONE | — | — |
| P08-02-04 | Public IP | EXPANDED | ORIG:O08-03 | انواع/نسخه‌های IP Address | H | — | NONE | — | — |
| P08-02-05 | Private IP | EXPANDED | ORIG:O08-03 | انواع/نسخه‌های IP Address | H | — | NONE | — | — |
| P08-02-06 | Loopback | EXPANDED | ORIG:O08-03 | انواع/نسخه‌های IP Address | H | — | NONE | — | — |
| P08-02-07 | Subnet Mask | EXPANDED | ORIG:O08-04 | اجزای آدرس‌دهی CIDR | H | — | NONE | — | — |
| P08-02-08 | CIDR | CORE | ORIG:O08-04 | MATCH | H | — | NONE | — | — |
| P08-02-09 | Network Address | EXPANDED | ORIG:O08-04 | اجزای آدرس‌دهی CIDR | H | — | NONE | — | — |
| P08-02-10 | Broadcast Address | EXPANDED | ORIG:O08-04 | اجزای آدرس‌دهی CIDR | H | — | NONE | — | — |
| P08-02-11 | Default Gateway | EXPANDED | ORIG:O08-05 | اجزای Routing | H | — | NONE | — | — |
| P08-02-12 | MAC Address | EXPANDED | ORIG:O08-06 | آدرس لایه ۲ که ARP نگاشت می‌کند | H | — | NONE | — | — |
| P08-02-13 | ARP | CORE | ORIG:O08-06 | MATCH | H | — | NONE | — | — |
| P08-02-14 | Routing | CORE | ORIG:O08-05 | MATCH | H | — | NONE | — | — |
| P08-02-15 | Routing Table | EXPANDED | ORIG:O08-05 | اجزای Routing | H | — | NONE | — | — |
| P08-02-16 | Static Routing | EXPANDED | ORIG:O08-05 | اجزای Routing | H | — | NONE | — | — |
| P08-02-17 | Default Route | EXPANDED | ORIG:O08-05 | اجزای Routing | H | — | NONE | — | — |
| P08-03-01 | TCP | CORE | ORIG:O08-09 | MATCH | H | — | NONE | — | — |
| P08-03-02 | UDP | CORE | ORIG:O08-10 | MATCH | H | — | NONE | — | — |
| P08-03-03 | TCP Three-Way Handshake | EXPANDED | ORIG:O08-09 | جزئیات TCP | H | — | NONE | — | — |
| P08-03-04 | TCP Connection Termination | EXPANDED | ORIG:O08-09 | جزئیات TCP | H | — | NONE | — | — |
| P08-03-05 | TCP Ports | EXPANDED | ORIG:O08-09 | جزئیات TCP | H | — | NONE | — | — |
| P08-03-06 | UDP Ports | EXPANDED | ORIG:O08-10 | پورت UDP | H | — | NONE | — | — |
| P08-03-07 | Socket | CORE | ORIG:O08-08 | MATCH | H | — | NONE | — | — |
| P08-03-08 | Socket Address | EXPANDED | ORIG:O08-08 | جنبه‌های Socket | H | — | NONE | — | — |
| P08-03-09 | Listening Socket | EXPANDED | ORIG:O08-08 | جنبه‌های Socket | H | — | NONE | — | — |
| P08-03-10 | Established Connection | EXPANDED | ORIG:O08-08 | جنبه‌های Socket | H | — | NONE | — | — |
| P08-04-01 | DNS | CORE | ORIG:O08-07 | MATCH | H | — | NONE | — | — |
| P08-04-02 | DNS Resolution | EXPANDED | ORIG:O08-07 | جنبه‌های DNS | H | — | NONE | — | — |
| P08-04-03 | DNS Records | EXPANDED | ORIG:O08-07 | جنبه‌های DNS | H | — | NONE | — | — |
| P08-04-04 | HTTP | SUPPLEMENTARY | — | پروتکل لایه کاربرد جدید که در رودمپ اصلی نیست | H | REQUIRED_SUPPORT | NONE | — | Necessity: G3 HTTP(S): تکیه‌گاه P13-03-07/08 و P13-06-05/20؛ HTTPS به TLS (PA-1) وابسته است |
| P08-04-05 | HTTPS | SUPPLEMENTARY | — | HTTPS (HTTP+TLS) پروتکل/موضوع جدید است | M | REQUIRED_SUPPORT | NONE | — | Necessity: G3 HTTP(S): تکیه‌گاه P13-03-07/08 و P13-06-05/20؛ HTTPS به TLS (PA-1) وابسته است |
| P08-04-06 | SSH | CORE | ORIG:O08-11 | MATCH | H | — | NONE | — | — |
| P08-04-07 | DHCP | SUPPLEMENTARY | — | پروتکل لایه کاربرد جدید که در رودمپ اصلی نیست | H | RECOMMENDED | NONE | — | Necessity: G3 DHCP |
| P08-04-08 | FTP | SUPPLEMENTARY | — | پروتکل لایه کاربرد جدید که در رودمپ اصلی نیست | H | OPTIONAL | NONE | — | Necessity: G3 FTP؛ همراه SFTP (P08-04-09) |
| P08-04-09 | SFTP | EXPANDED | ORIG:O08-11 | SFTP روی SSH اجرا می‌شود | M | — | NONE | — | — |
| P08-05-01 | `ip` | CORE | ORIG:O08-13 | MATCH | H | — | NONE | — | — |
| P08-05-02 | `ip addr` | EXPANDED | ORIG:O08-13 | زیردستور ip | H | — | NONE | — | — |
| P08-05-03 | `ip link` | EXPANDED | ORIG:O08-13 | زیردستور ip | H | — | NONE | — | — |
| P08-05-04 | `ip route` | EXPANDED | ORIG:O08-13 | زیردستور ip | H | — | NONE | — | — |
| P08-05-05 | `ss` | CORE | ORIG:O08-14 | MATCH | H | — | NONE | — | — |
| P08-05-06 | `ping` | CORE | ORIG:O08-15 | MATCH | H | — | NONE | — | — |
| P08-05-07 | `traceroute` | EXPANDED | ORIG:O08-15 | ابزار هم‌خانوادهٔ تشخیص مسیر/دسترسی ping | M | — | NONE | — | — |
| P08-05-08 | `tracepath` | EXPANDED | ORIG:O08-15 | ابزار هم‌خانوادهٔ تشخیص مسیر/دسترسی ping | M | — | NONE | — | — |
| P08-05-09 | `netstat` | EXPANDED | ORIG:O08-14 | ابزار قدیمی هم‌کارکرد ss | H | — | NONE | — | — |
| P08-05-10 | `dig` | EXPANDED | ORIG:O08-07 | ابزار پرس‌وجوی DNS | H | — | NONE | — | — |
| P08-05-11 | `nslookup` | EXPANDED | ORIG:O08-07 | ابزار پرس‌وجوی DNS | H | — | NONE | — | — |
| P08-05-12 | `host` | EXPANDED | ORIG:O08-07 | ابزار پرس‌وجوی DNS | H | — | NONE | — | — |
| P08-05-13 | `curl` | SUPPLEMENTARY | — | curl/wget ابزار جدید کلاینت HTTP برای دانلود/تست اند و در رودمپ اصلی نیستند | M | RECOMMENDED | NONE | — | Necessity: G3 curl/wget |
| P08-05-14 | `wget` | SUPPLEMENTARY | — | curl/wget ابزار جدید کلاینت HTTP برای دانلود/تست اند و در رودمپ اصلی نیستند | M | RECOMMENDED | NONE | — | Necessity: G3 curl/wget |
| P08-05-15 | `tcpdump` | CORE | ORIG:O08-16 | MATCH | H | — | NONE | — | — |
| P08-06-01 | Network Interface | EXPANDED | ORIG:O08-13 | پیکربندی رابط شبکه با ip | M | — | NONE | — | — |
| P08-06-02 | Network Configuration | EXPANDED | ORIG:O08-13 | پیکربندی رابط شبکه با ip | M | — | NONE | — | — |
| P08-06-03 | NetworkManager | SUPPLEMENTARY | — | NetworkManager ابزار/سرویس جدید مدیریت شبکه است | M | RECOMMENDED | NONE | — | Necessity: G3 NetworkManager؛ وابسته به توزیع |
| P08-06-04 | Firewall | CORE | ORIG:O08-12 | MATCH | H | — | NONE | RG-34 | — |
| P08-06-05 | Packet Filtering | EXPANDED | ORIG:O08-12 | عمل اصلی Firewall | H | — | NONE | RG-22 | — |
| P08-06-06 | Port Management | EXPANDED | ORIG:O08-08 ; ORIG:O08-14 | مدیریت پورت/Socket | M | — | NONE | — | — |
| P08-06-07 | SSH Configuration | EXPANDED | ORIG:O08-11 | پیکربندی و احراز هویت SSH | H | — | NONE | RG-23 | — |
| P08-06-08 | SSH Key Authentication | EXPANDED | ORIG:O08-11 | پیکربندی و احراز هویت SSH | H | — | NONE | RG-33 | — |
| P08-06-09 | Network Troubleshooting | EXPANDED | ORIG:O08-15 ; ORIG:O08-13 ; ORIG:O08-14 ; ORIG:O08-16 | کاربرد ابزارهای شبکه | M | — | NONE | RG-24 | — |
| P09-01-01 | Storage Architecture | EXPANDED | ORIG:O09-01 | چارچوب کلی ذخیره‌سازی | M | — | NONE | — | — |
| P09-01-02 | HDD | CORE | ORIG:O09-01 | SPLIT | H | — | NONE | — | — |
| P09-01-03 | SSD | CORE | ORIG:O09-01 | SPLIT | H | — | NONE | — | — |
| P09-01-04 | SATA | EXPANDED | ORIG:O09-01 | رابط/واحد/کنترلر دستگاه ذخیره‌سازی | H | — | NONE | — | — |
| P09-01-05 | NVMe | EXPANDED | ORIG:O09-01 | رابط/واحد/کنترلر دستگاه ذخیره‌سازی | H | — | NONE | — | — |
| P09-01-06 | Block Device | EXPANDED | ORIG:O09-01 | رابط/واحد/کنترلر دستگاه ذخیره‌سازی | H | — | NONE | RG-10 | — |
| P09-01-07 | Sector | EXPANDED | ORIG:O09-01 | رابط/واحد/کنترلر دستگاه ذخیره‌سازی | H | — | NONE | — | — |
| P09-01-08 | Block | EXPANDED | ORIG:O09-01 | رابط/واحد/کنترلر دستگاه ذخیره‌سازی | H | — | NONE | RG-08 | — |
| P09-01-09 | Storage Controller | EXPANDED | ORIG:O09-01 | رابط/واحد/کنترلر دستگاه ذخیره‌سازی | H | — | NONE | — | — |
| P09-01-10 | Device Identification | EXPANDED | ORIG:O09-02 | شناسایی دستگاه/پارتیشن | M | — | NONE | — | — |
| P09-02-01 | Partition | CORE | ORIG:O09-02 | MATCH | H | — | NONE | — | — |
| P09-02-02 | Partition Table | EXPANDED | ORIG:O09-02 | ساختار/ابزار پارتیشن‌بندی | H | — | NONE | — | — |
| P09-02-03 | MBR | CORE | ORIG:O09-03 | SPLIT | H | — | NONE | — | — |
| P09-02-04 | GPT | CORE | ORIG:O09-03 | SPLIT | H | — | NONE | — | — |
| P09-02-05 | Primary Partition | EXPANDED | ORIG:O09-03 | انواع پارتیشن در MBR | H | — | NONE | — | — |
| P09-02-06 | Extended Partition | EXPANDED | ORIG:O09-03 | انواع پارتیشن در MBR | H | — | NONE | — | — |
| P09-02-07 | Logical Partition | EXPANDED | ORIG:O09-03 | انواع پارتیشن در MBR | H | — | NONE | — | — |
| P09-02-08 | EFI System Partition | EXPANDED | ORIG:O09-03 | EFI System Partition در GPT/UEFI | H | — | NONE | — | — |
| P09-02-09 | Partition Alignment | EXPANDED | ORIG:O09-02 | ساختار/ابزار پارتیشن‌بندی | H | — | NONE | — | — |
| P09-02-10 | `fdisk` | EXPANDED | ORIG:O09-02 | ساختار/ابزار پارتیشن‌بندی | H | — | NONE | — | — |
| P09-02-11 | `gdisk` | EXPANDED | ORIG:O09-02 | ساختار/ابزار پارتیشن‌بندی | H | — | NONE | — | — |
| P09-02-12 | `parted` | EXPANDED | ORIG:O09-02 | ساختار/ابزار پارتیشن‌بندی | H | — | NONE | — | — |
| P09-02-13 | `lsblk` | EXPANDED | ORIG:O09-02 | ابزار مشاهده/شناسایی پارتیشن | M | — | NONE | — | — |
| P09-02-14 | `blkid` | EXPANDED | ORIG:O09-02 | ابزار مشاهده/شناسایی پارتیشن | M | — | NONE | — | — |
| P09-03-01 | Mount | CORE | ORIG:O09-04 | MATCH | H | — | NONE | RG-11 | — |
| P09-03-02 | Mount Point | EXPANDED | ORIG:O09-04 | جزئیات Mount | H | — | NONE | RG-12 | — |
| P09-03-03 | `mount` | EXPANDED | ORIG:O09-04 | جزئیات Mount | H | — | NONE | — | — |
| P09-03-04 | `umount` | EXPANDED | ORIG:O09-04 | جزئیات Mount | H | — | NONE | — | — |
| P09-03-05 | `/etc/fstab` | EXPANDED | ORIG:O09-04 | جزئیات Mount | H | — | NONE | — | — |
| P09-03-06 | UUID | EXPANDED | ORIG:O09-04 | جزئیات Mount | H | — | NONE | — | — |
| P09-03-07 | Filesystem Mount Options | EXPANDED | ORIG:O09-04 | جزئیات Mount | H | — | NONE | — | — |
| P09-03-08 | Automatic Mounting | EXPANDED | ORIG:O09-04 | جزئیات Mount | H | — | NONE | — | — |
| P09-04-01 | Swap Space | CORE | ORIG:O09-05 | LIGHT | M | — | NONE | — | — |
| P09-04-02 | Swap Partition | EXPANDED | ORIG:O09-05 | جزئیات Swap | H | — | NONE | — | — |
| P09-04-03 | Swap File | EXPANDED | ORIG:O09-05 | جزئیات Swap | H | — | NONE | — | — |
| P09-04-04 | Swappiness | EXPANDED | ORIG:O09-05 | جزئیات Swap | H | — | NONE | — | — |
| P09-04-05 | `mkswap` | EXPANDED | ORIG:O09-05 | جزئیات Swap | H | — | NONE | — | — |
| P09-04-06 | `swapon` | EXPANDED | ORIG:O09-05 | جزئیات Swap | H | — | NONE | — | — |
| P09-04-07 | `swapoff` | EXPANDED | ORIG:O09-05 | جزئیات Swap | H | — | NONE | — | — |
| P09-04-08 | `/proc/swaps` | EXPANDED | ORIG:O09-05 | جزئیات Swap | H | — | NONE | — | — |
| P09-05-01 | Logical Volume Management | CORE | ORIG:O09-06 | SEMANTIC | M | — | NONE | — | — |
| P09-05-02 | Physical Volume | EXPANDED | ORIG:O09-06 | اجزا و عملیات LVM | H | — | NONE | RG-05 | — |
| P09-05-03 | Volume Group | EXPANDED | ORIG:O09-06 | اجزا و عملیات LVM | H | — | NONE | RG-05 | — |
| P09-05-04 | Logical Volume | EXPANDED | ORIG:O09-06 | اجزا و عملیات LVM | H | — | NONE | RG-05 | — |
| P09-05-05 | PV | EXPANDED | ORIG:O09-06 | اجزا و عملیات LVM | H | — | NONE | RG-05 | — |
| P09-05-06 | VG | EXPANDED | ORIG:O09-06 | اجزا و عملیات LVM | H | — | NONE | RG-05 | — |
| P09-05-07 | LV | EXPANDED | ORIG:O09-06 | اجزا و عملیات LVM | H | — | NONE | RG-05 | — |
| P09-05-08 | `pvcreate` | EXPANDED | ORIG:O09-06 | اجزا و عملیات LVM | H | — | NONE | — | — |
| P09-05-09 | `vgcreate` | EXPANDED | ORIG:O09-06 | اجزا و عملیات LVM | H | — | NONE | — | — |
| P09-05-10 | `lvcreate` | EXPANDED | ORIG:O09-06 | اجزا و عملیات LVM | H | — | NONE | — | — |
| P09-05-11 | Volume Extension | EXPANDED | ORIG:O09-06 | اجزا و عملیات LVM | H | — | NONE | — | — |
| P09-05-12 | Volume Reduction | EXPANDED | ORIG:O09-06 | اجزا و عملیات LVM | H | — | NONE | — | — |
| P09-05-13 | LVM Snapshots | EXPANDED | ORIG:O09-06 | اجزا و عملیات LVM | H | — | NONE | — | — |
| P09-06-01 | RAID Fundamentals | EXPANDED | MSEC:P09-06 | DC-03 REVIEW | M | — | NONE | — | DC-03: Anchor = MSEC:P09-06؛ موضوع اصلی ORIG:O09-07 Umbrella؛ دلیل: موضوع اصلی «RAID» یک سرفصل کامل در کنار LVM و ext4 است. سطوح RAID (0/1/5/6/10)، Software RAID، `mdadm` و Recovery جزء همان دامنه‌اند؛ `RAID Fundamentals` فقط مفهوم و هدف را می‌پوشاند. |
| P09-06-02 | RAID 0 | EXPANDED | ORIG:O09-07 | سطوح و ابزار RAID | H | — | NONE | — | — |
| P09-06-03 | RAID 1 | EXPANDED | ORIG:O09-07 | سطوح و ابزار RAID | H | — | NONE | — | — |
| P09-06-04 | RAID 5 | EXPANDED | ORIG:O09-07 | سطوح و ابزار RAID | H | — | NONE | — | — |
| P09-06-05 | RAID 6 | EXPANDED | ORIG:O09-07 | سطوح و ابزار RAID | H | — | NONE | — | — |
| P09-06-06 | RAID 10 | EXPANDED | ORIG:O09-07 | سطوح و ابزار RAID | H | — | NONE | — | — |
| P09-06-07 | Software RAID | EXPANDED | ORIG:O09-07 | سطوح و ابزار RAID | H | — | NONE | — | — |
| P09-06-08 | `mdadm` | EXPANDED | ORIG:O09-07 | سطوح و ابزار RAID | H | — | NONE | — | — |
| P09-06-09 | RAID Recovery | EXPANDED | ORIG:O09-07 | سطوح و ابزار RAID | H | — | NONE | — | — |
| P09-07-01 | Filesystem Fundamentals | EXPANDED | ORIG:O09-08 ; ORIG:O09-09 ; ORIG:O09-10 | مبانی مشترک Filesystemها | M | — | NONE | RG-43 | — |
| P09-07-02 | ext4 | CORE | ORIG:O09-08 | MATCH | H | — | NONE | — | — |
| P09-07-03 | XFS | CORE | ORIG:O09-09 | MATCH | H | — | NONE | — | — |
| P09-07-04 | Btrfs | CORE | ORIG:O09-10 | MATCH | H | — | NONE | — | — |
| P09-07-05 | Filesystem Creation | EXPANDED | ORIG:O09-08 ; ORIG:O09-09 ; ORIG:O09-10 | عملیات و مقایسهٔ Filesystemها | H | — | NONE | — | — |
| P09-07-06 | Filesystem Checking | EXPANDED | ORIG:O09-08 ; ORIG:O09-09 ; ORIG:O09-10 | عملیات و مقایسهٔ Filesystemها | H | — | NONE | — | — |
| P09-07-07 | Filesystem Repair | EXPANDED | ORIG:O09-08 ; ORIG:O09-09 ; ORIG:O09-10 | عملیات و مقایسهٔ Filesystemها | H | — | NONE | — | — |
| P09-07-08 | `mkfs` | EXPANDED | ORIG:O09-08 ; ORIG:O09-09 ; ORIG:O09-10 | عملیات و مقایسهٔ Filesystemها | H | — | NONE | — | — |
| P09-07-09 | `fsck` | EXPANDED | ORIG:O09-08 ; ORIG:O09-09 ; ORIG:O09-10 | عملیات و مقایسهٔ Filesystemها | H | — | NONE | — | — |
| P09-07-10 | Filesystem Features | EXPANDED | ORIG:O09-08 ; ORIG:O09-09 ; ORIG:O09-10 | عملیات و مقایسهٔ Filesystemها | H | — | NONE | — | — |
| P09-07-11 | Filesystem Comparison | EXPANDED | ORIG:O09-08 ; ORIG:O09-09 ; ORIG:O09-10 | عملیات و مقایسهٔ Filesystemها | H | — | NONE | — | — |
| P10-01-01 | Shell | EXPANDED | ORIG:O10-01 | مبانی Shell/Bash | H | — | NONE | RG-07 | — |
| P10-01-02 | Bash | CORE | ORIG:O10-01 | MATCH | H | — | NONE | — | — |
| P10-01-03 | Bash Architecture | EXPANDED | ORIG:O10-01 | مبانی Shell/Bash | H | — | NONE | — | — |
| P10-01-04 | Interactive Shell | EXPANDED | ORIG:O10-01 | مبانی Shell/Bash | H | — | NONE | — | — |
| P10-01-05 | Non-Interactive Shell | EXPANDED | ORIG:O10-01 | مبانی Shell/Bash | H | — | NONE | — | — |
| P10-01-06 | Login Shell | EXPANDED | ORIG:O10-01 | مبانی Shell/Bash | H | — | NONE | — | — |
| P10-01-07 | Non-Login Shell | EXPANDED | ORIG:O10-01 | مبانی Shell/Bash | H | — | NONE | — | — |
| P10-01-08 | Shell Configuration Files | EXPANDED | ORIG:O10-01 | مبانی Shell/Bash | H | — | NONE | — | — |
| P10-01-09 | `.bashrc` | EXPANDED | ORIG:O10-01 | مبانی Shell/Bash | H | — | NONE | — | — |
| P10-01-10 | `.bash_profile` | EXPANDED | ORIG:O10-01 | مبانی Shell/Bash | H | — | NONE | — | — |
| P10-01-11 | `.profile` | EXPANDED | ORIG:O10-01 | مبانی Shell/Bash | H | — | NONE | — | — |
| P10-02-01 | Variables | CORE | ORIG:O10-02 | MATCH | H | — | NONE | — | — |
| P10-02-02 | Environment Variables | EXPANDED | ORIG:O10-02 | انواع و ابزار Variables | H | — | NONE | — | — |
| P10-02-03 | Local Variables | EXPANDED | ORIG:O10-02 | انواع و ابزار Variables | H | — | NONE | — | — |
| P10-02-04 | Export | EXPANDED | ORIG:O10-02 | انواع و ابزار Variables | H | — | NONE | — | — |
| P10-02-05 | `export` | EXPANDED | ORIG:O10-02 | انواع و ابزار Variables | H | — | NONE | — | — |
| P10-02-06 | `env` | EXPANDED | ORIG:O10-02 | انواع و ابزار Variables | H | — | NONE | — | — |
| P10-02-07 | `printenv` | EXPANDED | ORIG:O10-02 | انواع و ابزار Variables | H | — | NONE | — | — |
| P10-02-08 | `$PATH` | EXPANDED | ORIG:O10-02 | انواع و ابزار Variables | H | — | NONE | — | — |
| P10-02-09 | `$HOME` | EXPANDED | ORIG:O10-02 | انواع و ابزار Variables | H | — | NONE | — | — |
| P10-02-10 | `$USER` | EXPANDED | ORIG:O10-02 | انواع و ابزار Variables | H | — | NONE | — | — |
| P10-02-11 | `$SHELL` | EXPANDED | ORIG:O10-02 | انواع و ابزار Variables | H | — | NONE | — | — |
| P10-03-01 | Parameter Expansion | EXPANDED | ORIG:O10-03 | انواع Expansion | H | — | NONE | — | — |
| P10-03-02 | Command Substitution | EXPANDED | ORIG:O10-03 | انواع Expansion | H | — | NONE | — | — |
| P10-03-03 | Arithmetic Expansion | EXPANDED | ORIG:O10-03 | انواع Expansion | H | — | NONE | — | — |
| P10-03-04 | Brace Expansion | EXPANDED | ORIG:O10-03 | انواع Expansion | H | — | NONE | — | — |
| P10-03-05 | Tilde Expansion | EXPANDED | ORIG:O10-03 | انواع Expansion | H | — | NONE | — | — |
| P10-03-06 | Process Substitution | EXPANDED | ORIG:O10-03 | انواع Expansion | H | — | NONE | — | — |
| P10-04-01 | Single Quotes | EXPANDED | ORIG:O10-04 | سازوکارهای Quoting | H | — | NONE | — | — |
| P10-04-02 | Double Quotes | EXPANDED | ORIG:O10-04 | سازوکارهای Quoting | H | — | NONE | — | — |
| P10-04-03 | Escape Character | EXPANDED | ORIG:O10-04 | سازوکارهای Quoting | H | — | NONE | — | — |
| P10-04-04 | Word Splitting | EXPANDED | ORIG:O10-04 ; ORIG:O10-03 | Word Splitting پس از Expansion | H | — | NONE | — | — |
| P10-04-05 | Filename Expansion | EXPANDED | ORIG:O10-05 ; ORIG:O10-03 | Filename Expansion = Globbing | H | — | NONE | — | — |
| P10-04-06 | Globbing | CORE | ORIG:O10-05 | MATCH | H | — | NONE | — | — |
| P10-04-07 | Wildcards | EXPANDED | ORIG:O10-05 | الگوهای Globbing | H | — | NONE | — | — |
| P10-04-08 | `*` | EXPANDED | ORIG:O10-05 | الگوهای Globbing | H | — | NONE | — | — |
| P10-04-09 | `?` | EXPANDED | ORIG:O10-05 | الگوهای Globbing | H | — | NONE | — | — |
| P10-04-10 | `[]` | EXPANDED | ORIG:O10-05 | الگوهای Globbing | H | — | NONE | — | — |
| P10-05-01 | Functions | CORE | ORIG:O10-06 | MATCH | H | — | NONE | — | — |
| P10-05-02 | Function Arguments | EXPANDED | ORIG:O10-06 | جزئیات Functions | H | — | NONE | — | — |
| P10-05-03 | Positional Parameters | EXPANDED | ORIG:O10-06 | جزئیات Functions | H | — | NONE | — | — |
| P10-05-04 | `$1` | EXPANDED | ORIG:O10-06 | جزئیات Functions | H | — | NONE | — | — |
| P10-05-05 | `$2` | EXPANDED | ORIG:O10-06 | جزئیات Functions | H | — | NONE | — | — |
| P10-05-06 | `$@` | EXPANDED | ORIG:O10-06 | جزئیات Functions | H | — | NONE | — | — |
| P10-05-07 | `$*` | EXPANDED | ORIG:O10-06 | جزئیات Functions | H | — | NONE | — | — |
| P10-05-08 | `$#` | EXPANDED | ORIG:O10-06 | جزئیات Functions | H | — | NONE | — | — |
| P10-05-09 | `$?` | EXPANDED | ORIG:O10-06 | جزئیات Functions | H | — | NONE | — | — |
| P10-05-10 | `return` | EXPANDED | ORIG:O10-06 | جزئیات Functions | H | — | NONE | — | — |
| P10-05-11 | `exit` | EXPANDED | ORIG:O10-06 | جزئیات Functions | H | — | NONE | — | — |
| P10-06-01 | Conditions | CORE | ORIG:O10-07 | LIGHT | M | — | NONE | — | — |
| P10-06-02 | `if` | EXPANDED | ORIG:O10-07 | ساختارها و آزمون‌های شرطی | H | — | NONE | — | — |
| P10-06-03 | `elif` | EXPANDED | ORIG:O10-07 | ساختارها و آزمون‌های شرطی | H | — | NONE | — | — |
| P10-06-04 | `else` | EXPANDED | ORIG:O10-07 | ساختارها و آزمون‌های شرطی | H | — | NONE | — | — |
| P10-06-05 | `case` | EXPANDED | ORIG:O10-07 | ساختارها و آزمون‌های شرطی | H | — | NONE | — | — |
| P10-06-06 | `test` | EXPANDED | ORIG:O10-07 | ساختارها و آزمون‌های شرطی | H | — | NONE | — | — |
| P10-06-07 | `[ ]` | EXPANDED | ORIG:O10-07 | ساختارها و آزمون‌های شرطی | H | — | NONE | — | — |
| P10-06-08 | `[[ ]]` | EXPANDED | ORIG:O10-07 | ساختارها و آزمون‌های شرطی | H | — | NONE | — | — |
| P10-06-09 | String Comparison | EXPANDED | ORIG:O10-07 | ساختارها و آزمون‌های شرطی | H | — | NONE | — | — |
| P10-06-10 | Numeric Comparison | EXPANDED | ORIG:O10-07 | ساختارها و آزمون‌های شرطی | H | — | NONE | — | — |
| P10-06-11 | File Tests | EXPANDED | ORIG:O10-07 | ساختارها و آزمون‌های شرطی | H | — | NONE | — | — |
| P10-07-01 | `for` | EXPANDED | ORIG:O10-08 | ساختار و کنترل Loop | H | — | NONE | — | — |
| P10-07-02 | `while` | EXPANDED | ORIG:O10-08 | ساختار و کنترل Loop | H | — | NONE | — | — |
| P10-07-03 | `until` | EXPANDED | ORIG:O10-08 | ساختار و کنترل Loop | H | — | NONE | — | — |
| P10-07-04 | `break` | EXPANDED | ORIG:O10-08 | ساختار و کنترل Loop | H | — | NONE | — | — |
| P10-07-05 | `continue` | EXPANDED | ORIG:O10-08 | ساختار و کنترل Loop | H | — | NONE | — | — |
| P10-07-06 | Loop Control | EXPANDED | ORIG:O10-08 | ساختار و کنترل Loop | H | — | NONE | — | — |
| P10-08-01 | Script Structure | EXPANDED | ORIG:O10-09 | اجزای Script | H | — | NONE | — | — |
| P10-08-02 | Shebang | EXPANDED | ORIG:O10-09 | اجزای Script | H | — | NONE | — | — |
| P10-08-03 | Script Permissions | EXPANDED | ORIG:O10-09 | اجزای Script | H | — | NONE | — | — |
| P10-08-04 | Script Execution | EXPANDED | ORIG:O10-09 | اجزای Script | H | — | NONE | — | — |
| P10-08-05 | Exit Status | EXPANDED | ORIG:O10-09 | اجزای Script | H | — | NONE | — | — |
| P10-08-06 | Error Handling | EXPANDED | ORIG:O10-09 | اجزای Script | H | — | NONE | — | — |
| P10-08-07 | Input Handling | EXPANDED | ORIG:O10-09 | اجزای Script | H | — | NONE | — | — |
| P10-08-08 | Output Handling | EXPANDED | ORIG:O10-09 | اجزای Script | H | — | NONE | — | — |
| P10-08-09 | Debugging | EXPANDED | ORIG:O10-09 | اجزای Script | H | — | NONE | — | — |
| P10-08-10 | ShellCheck | EXPANDED | ORIG:O10-09 | اجزای Script | H | — | NONE | — | — |
| P10-09-01 | Cron | CORE | ORIG:O10-10 | MATCH | H | — | NONE | — | — |
| P10-09-02 | Crontab | EXPANDED | ORIG:O10-10 | جنبه‌های Cron | H | — | NONE | — | — |
| P10-09-03 | Cron Jobs | EXPANDED | ORIG:O10-10 | جنبه‌های Cron | H | — | NONE | — | — |
| P10-09-04 | `crontab` | EXPANDED | ORIG:O10-10 | جنبه‌های Cron | H | — | NONE | — | — |
| P10-09-05 | Scheduled Tasks | EXPANDED | ORIG:O10-10 | جنبه‌های Cron | H | — | NONE | — | — |
| P11-01-01 | مرور Linux Architecture | EXPANDED | ORIG:O11-01 | مرور تفکیکی هر حوزه | H | — | NONE | — | — |
| P11-01-02 | مرور Linux Internals | EXPANDED | ORIG:O11-01 | مرور تفکیکی هر حوزه | H | — | NONE | — | — |
| P11-01-03 | مرور Boot Process | EXPANDED | ORIG:O11-01 | مرور تفکیکی هر حوزه | H | — | NONE | — | — |
| P11-01-04 | مرور Process Management | EXPANDED | ORIG:O11-01 | مرور تفکیکی هر حوزه | H | — | NONE | — | — |
| P11-01-05 | مرور Users & Permissions | EXPANDED | ORIG:O11-01 | مرور تفکیکی هر حوزه | H | — | NONE | — | — |
| P11-01-06 | مرور Package Management | EXPANDED | ORIG:O11-01 | مرور تفکیکی هر حوزه | H | — | NONE | — | — |
| P11-01-07 | مرور systemd | EXPANDED | ORIG:O11-01 | مرور تفکیکی هر حوزه | H | — | NONE | — | — |
| P11-01-08 | مرور Logging | EXPANDED | ORIG:O11-01 | مرور تفکیکی هر حوزه | H | — | NONE | — | — |
| P11-01-09 | مرور Networking | EXPANDED | ORIG:O11-01 | مرور تفکیکی هر حوزه | H | — | NONE | — | — |
| P11-01-10 | مرور Storage | EXPANDED | ORIG:O11-01 | مرور تفکیکی هر حوزه | H | — | NONE | — | — |
| P11-01-11 | مرور Bash | EXPANDED | ORIG:O11-01 | مرور تفکیکی هر حوزه | H | — | NONE | — | — |
| P11-02-01 | LPIC-1 Exam 101 | EXPANDED | ORIG:O11-02 | ساختار آزمون LPIC-1 | H | — | NONE | — | — |
| P11-02-02 | LPIC-1 Exam 102 | EXPANDED | ORIG:O11-02 | ساختار آزمون LPIC-1 | H | — | NONE | — | — |
| P11-02-03 | LPIC Practice Tests | CORE | ORIG:O11-02 | SEMANTIC | H | — | NONE | — | — |
| P11-02-04 | Command Review | EXPANDED | ORIG:O11-01 ; ORIG:O11-02 | مرور عملی برای آزمون | M | — | NONE | — | — |
| P11-02-05 | Configuration Review | EXPANDED | ORIG:O11-01 ; ORIG:O11-02 | مرور عملی برای آزمون | M | — | NONE | — | — |
| P11-02-06 | Troubleshooting Exercises | EXPANDED | ORIG:O11-02 ; ORIG:O11-03 | تمرین عیب‌یابی | M | — | NONE | — | — |
| P11-03-01 | User Management Scenarios | EXPANDED | ORIG:O11-03 | تفکیک سناریوها بر حوزه | H | — | NONE | — | — |
| P11-03-02 | Permission Scenarios | EXPANDED | ORIG:O11-03 | تفکیک سناریوها بر حوزه | H | — | NONE | — | — |
| P11-03-03 | Package Management Scenarios | EXPANDED | ORIG:O11-03 | تفکیک سناریوها بر حوزه | H | — | NONE | — | — |
| P11-03-04 | Boot Troubleshooting | EXPANDED | ORIG:O11-03 | تفکیک سناریوها بر حوزه | H | — | NONE | RG-01 | — |
| P11-03-05 | Process Management Scenarios | EXPANDED | ORIG:O11-03 | تفکیک سناریوها بر حوزه | H | — | NONE | — | — |
| P11-03-06 | Networking Scenarios | EXPANDED | ORIG:O11-03 | تفکیک سناریوها بر حوزه | H | — | NONE | — | — |
| P11-03-07 | Storage Scenarios | EXPANDED | ORIG:O11-03 | تفکیک سناریوها بر حوزه | H | — | NONE | — | — |
| P11-03-08 | Shell Scripting Scenarios | EXPANDED | ORIG:O11-03 | تفکیک سناریوها بر حوزه | H | — | NONE | — | — |
| P12-01-01 | Linux Administration Fundamentals | EXPANDED | PHASE:P12 | مقدمهٔ چتری فاز | M | — | NONE | — | — |
| P12-01-02 | System Configuration | SUPPLEMENTARY | — | موضوع عمومی مدیریت سیستم که در فهرست رودمپ اصلی فاز ۱۲ نیست (هم‌پوشانی با فازهای قبلی) | M | OPTIONAL | NONE | — | Necessity: G5 مدیریت عمومی؛ دامنه تعریف‌نشده (OI) |
| P12-01-03 | User Administration | CORE | ORIG:O12-01 | SEMANTIC | H | — | NONE | RG-35 | — |
| P12-01-04 | Group Administration | EXPANDED | ORIG:O12-01 | همخانوادهٔ مدیریت کاربران | H | — | NONE | RG-35 | — |
| P12-01-05 | Service Administration | EXPANDED | MSEC:P12-02 | DC-04 OWNER_DECISION | H | — | NONE | RG-35 | DC-04: Anchor = MSEC:P12-02؛ موضوع اصلی ORIG:O12-02 «مدیریت سرویس‌ها» Umbrella با Anchor-of-record = MSEC:P12-02 |
| P12-01-06 | Package Administration | SUPPLEMENTARY | — | موضوع عمومی مدیریت سیستم که در فهرست رودمپ اصلی فاز ۱۲ نیست (هم‌پوشانی با فازهای قبلی) | M | OPTIONAL | NONE | RG-35 | Necessity: G5 مدیریت عمومی؛ دامنه تعریف‌نشده (OI)؛ فقط ارجاع |
| P12-01-07 | System Maintenance | SUPPLEMENTARY | — | موضوع عمومی مدیریت سیستم که در فهرست رودمپ اصلی فاز ۱۲ نیست (هم‌پوشانی با فازهای قبلی) | M | OPTIONAL | NONE | — | Necessity: G5 مدیریت عمومی؛ دامنه تعریف‌نشده (OI) |
| P12-02-01 | Service Configuration | EXPANDED | ORIG:O12-02 | جنبه‌های مدیریت سرویس | M | — | NONE | RG-35 | — |
| P12-02-02 | Service Startup | EXPANDED | ORIG:O12-02 | جنبه‌های مدیریت سرویس | M | — | NONE | RG-15 | — |
| P12-02-03 | Service Shutdown | EXPANDED | ORIG:O12-02 | جنبه‌های مدیریت سرویس | M | — | NONE | — | — |
| P12-02-04 | Service Dependencies | EXPANDED | ORIG:O12-02 | جنبه‌های مدیریت سرویس | M | — | NONE | RG-25 | — |
| P12-02-05 | Service Troubleshooting | EXPANDED | ORIG:O12-02 | جنبه‌های مدیریت سرویس | M | — | NONE | RG-03 | — |
| P12-02-06 | Custom systemd Services | EXPANDED | ORIG:O12-02 | جنبه‌های مدیریت سرویس | M | — | NONE | — | — |
| P12-03-01 | Backup Fundamentals | EXPANDED | MSEC:P12-03 | DC-03 REVIEW | M | — | NONE | — | DC-03: Anchor = MSEC:P12-03؛ موضوع اصلی ORIG:O12-03 Umbrella؛ دلیل: «Backup» در رودمپ اصلی کل موضوع است. انواع Backup، ابزار، خودکارسازی و اعتبارسنجی جزء دامنهٔ آن‌اند؛ `Backup Fundamentals` فقط ورودی مفهومی است. |
| P12-03-02 | Full Backup | EXPANDED | ORIG:O12-03 | انواع/ابزار/اعتبارسنجی Backup | H | — | NONE | — | — |
| P12-03-03 | Incremental Backup | EXPANDED | ORIG:O12-03 | انواع/ابزار/اعتبارسنجی Backup | H | — | NONE | — | — |
| P12-03-04 | Differential Backup | EXPANDED | ORIG:O12-03 | انواع/ابزار/اعتبارسنجی Backup | H | — | NONE | — | — |
| P12-03-05 | File Backup | EXPANDED | ORIG:O12-03 | انواع/ابزار/اعتبارسنجی Backup | H | — | NONE | — | — |
| P12-03-06 | System Backup | EXPANDED | ORIG:O12-03 | انواع/ابزار/اعتبارسنجی Backup | H | — | NONE | — | — |
| P12-03-07 | Backup Tools | EXPANDED | ORIG:O12-03 | انواع/ابزار/اعتبارسنجی Backup | H | — | NONE | — | — |
| P12-03-08 | Backup Automation | EXPANDED | ORIG:O12-03 | انواع/ابزار/اعتبارسنجی Backup | H | — | NONE | — | — |
| P12-03-09 | Backup Verification | EXPANDED | ORIG:O12-03 | انواع/ابزار/اعتبارسنجی Backup | H | — | NONE | — | — |
| P12-04-01 | Recovery Fundamentals | EXPANDED | MSEC:P12-04 | DC-03 REVIEW | M | — | NONE | — | DC-03: Anchor = MSEC:P12-04؛ موضوع اصلی ORIG:O12-04 Umbrella؛ دلیل: «Recovery» کل موضوع بازیابی است. انواع Recovery و Recovery Testing جزء دامنهٔ آن‌اند؛ `Recovery Fundamentals` فقط مقدمه است. |
| P12-04-02 | File Recovery | EXPANDED | ORIG:O12-04 | انواع Recovery | H | — | NONE | — | — |
| P12-04-03 | Filesystem Recovery | EXPANDED | ORIG:O12-04 | انواع Recovery | H | — | NONE | — | — |
| P12-04-04 | Boot Recovery | EXPANDED | ORIG:O12-04 | انواع Recovery | H | — | NONE | — | — |
| P12-04-05 | System Recovery | EXPANDED | ORIG:O12-04 | انواع Recovery | H | — | NONE | — | — |
| P12-04-06 | Disaster Recovery | EXPANDED | ORIG:O12-04 | انواع Recovery | H | — | NONE | — | — |
| P12-04-07 | Recovery Testing | EXPANDED | ORIG:O12-04 | انواع Recovery | H | — | NONE | — | — |
| P12-05-01 | Troubleshooting Methodology | EXPANDED | ORIG:O12-05 | تفکیک Troubleshooting بر حوزه | H | — | NONE | RG-42 | — |
| P12-05-02 | Boot Troubleshooting | EXPANDED | ORIG:O12-05 | تفکیک Troubleshooting بر حوزه | H | — | NONE | RG-01 | — |
| P12-05-03 | Kernel Troubleshooting | EXPANDED | ORIG:O12-05 | تفکیک Troubleshooting بر حوزه | H | — | NONE | — | — |
| P12-05-04 | Process Troubleshooting | EXPANDED | ORIG:O12-05 | تفکیک Troubleshooting بر حوزه | H | — | NONE | RG-36 | — |
| P12-05-05 | Memory Troubleshooting | EXPANDED | ORIG:O12-05 | تفکیک Troubleshooting بر حوزه | H | — | NONE | RG-36 | — |
| P12-05-06 | Storage Troubleshooting | EXPANDED | ORIG:O12-05 | تفکیک Troubleshooting بر حوزه | H | — | NONE | — | — |
| P12-05-07 | Network Troubleshooting | EXPANDED | ORIG:O12-05 | تفکیک Troubleshooting بر حوزه | H | — | NONE | RG-24 | — |
| P12-05-08 | Service Troubleshooting | EXPANDED | ORIG:O12-05 | تفکیک Troubleshooting بر حوزه | H | — | NONE | RG-03 | — |
| P12-05-09 | Log Analysis | EXPANDED | ORIG:O12-05 | تفکیک Troubleshooting بر حوزه | H | — | NONE | RG-21 | — |
| P12-06-01 | Performance Analysis | EXPANDED | ORIG:O12-06 | تفکیک Performance Tuning بر منبع | H | — | NONE | — | — |
| P12-06-02 | CPU Performance | EXPANDED | ORIG:O12-06 | تفکیک Performance Tuning بر منبع | H | — | NONE | RG-32 | — |
| P12-06-03 | Memory Performance | EXPANDED | ORIG:O12-06 | تفکیک Performance Tuning بر منبع | H | — | NONE | RG-32 | — |
| P12-06-04 | Disk Performance | EXPANDED | ORIG:O12-06 | تفکیک Performance Tuning بر منبع | H | — | NONE | — | — |
| P12-06-05 | I/O Performance | EXPANDED | ORIG:O12-06 | تفکیک Performance Tuning بر منبع | H | — | NONE | RG-32 | — |
| P12-06-06 | Network Performance | EXPANDED | ORIG:O12-06 | تفکیک Performance Tuning بر منبع | H | — | NONE | — | — |
| P12-06-07 | Resource Optimization | EXPANDED | ORIG:O12-06 | تفکیک Performance Tuning بر منبع | H | — | NONE | — | — |
| P12-06-08 | Bottleneck Analysis | EXPANDED | ORIG:O12-06 | تفکیک Performance Tuning بر منبع | H | — | NONE | RG-31 | — |
| P13-01-01 | Process Isolation | EXPANDED | ORIG:O13-02 | مفاهیم و انواع Namespace | H | — | NONE | RG-44 | — |
| P13-01-02 | Resource Isolation | EXPANDED | ORIG:O13-01 | مفاهیم و محدودیت‌های cgroups | H | — | NONE | RG-44 | — |
| P13-01-03 | Namespace Fundamentals | EXPANDED | ORIG:O13-02 | مفاهیم و انواع Namespace | H | — | NONE | — | — |
| P13-01-04 | cgroups Fundamentals | EXPANDED | MSEC:P13-01 | DC-03 REVIEW | M | — | NONE | — | DC-03: Anchor = MSEC:P13-01؛ موضوع اصلی ORIG:O13-01 Umbrella؛ دلیل: «cgroups» شامل نسخه‌های v1/v2 و محدودیت‌های CPU/Memory/I-O است که آیتم‌های جدا دارند و جزء دامنهٔ نام‌برده‌اند؛ `cgroups Fundamentals` فقط مفهوم را می‌پوشاند. بخش P13-01 با O13-02 (Namespaces) مشترک است؛ عضویت آیتم‌ها با Anchor `ORIG:` هر آیتم تعیین می‌شود. |
| P13-01-05 | Linux Namespaces | CORE | ORIG:O13-02 | LIGHT | H | — | NONE | — | — |
| P13-01-06 | PID Namespace | EXPANDED | ORIG:O13-02 | مفاهیم و انواع Namespace | H | — | NONE | — | — |
| P13-01-07 | Network Namespace | EXPANDED | ORIG:O13-02 | مفاهیم و انواع Namespace | H | — | NONE | — | — |
| P13-01-08 | Mount Namespace | EXPANDED | ORIG:O13-02 | مفاهیم و انواع Namespace | H | — | NONE | — | — |
| P13-01-09 | UTS Namespace | EXPANDED | ORIG:O13-02 | مفاهیم و انواع Namespace | H | — | NONE | — | — |
| P13-01-10 | IPC Namespace | EXPANDED | ORIG:O13-02 | مفاهیم و انواع Namespace | H | — | NONE | — | — |
| P13-01-11 | User Namespace | EXPANDED | ORIG:O13-02 | مفاهیم و انواع Namespace | H | — | NONE | — | — |
| P13-01-12 | cgroups v1 | EXPANDED | ORIG:O13-01 | مفاهیم و محدودیت‌های cgroups | H | — | NONE | — | — |
| P13-01-13 | cgroups v2 | EXPANDED | ORIG:O13-01 | مفاهیم و محدودیت‌های cgroups | H | — | NONE | — | — |
| P13-01-14 | Resource Limits | EXPANDED | ORIG:O13-01 | مفاهیم و محدودیت‌های cgroups | H | — | NONE | RG-38 | — |
| P13-01-15 | CPU Limits | EXPANDED | ORIG:O13-01 | مفاهیم و محدودیت‌های cgroups | H | — | NONE | — | — |
| P13-01-16 | Memory Limits | EXPANDED | ORIG:O13-01 | مفاهیم و محدودیت‌های cgroups | H | — | NONE | — | — |
| P13-01-17 | I/O Limits | EXPANDED | ORIG:O13-01 | مفاهیم و محدودیت‌های cgroups | H | — | NONE | — | — |
| P13-02-01 | Container Fundamentals | EXPANDED | ORIG:O13-03 ; ORIG:O13-04 | مفاهیم عمومی کانتینر | M | — | NONE | — | — |
| P13-02-02 | Container Architecture | EXPANDED | ORIG:O13-03 ; ORIG:O13-04 | مفاهیم عمومی کانتینر | M | — | NONE | — | — |
| P13-02-03 | Container Isolation | EXPANDED | ORIG:O13-03 ; ORIG:O13-04 | مفاهیم عمومی کانتینر | M | — | NONE | RG-44 | — |
| P13-02-04 | Container Runtime | CORE | ORIG:O13-04 | MATCH | H | — | NONE | — | — |
| P13-02-05 | OCI | EXPANDED | ORIG:O13-04 | استاندارد OCI برای Runtime | H | — | NONE | RG-26 | — |
| P13-02-06 | OCI Runtime Specification | EXPANDED | ORIG:O13-04 | استاندارد OCI برای Runtime | H | — | NONE | — | — |
| P13-02-07 | Container Images | EXPANDED | ORIG:O13-03 | مفاهیم کانتینر که Docker پیاده می‌کند | M | — | NONE | — | — |
| P13-02-08 | Container Layers | EXPANDED | ORIG:O13-03 | مفاهیم کانتینر که Docker پیاده می‌کند | M | — | NONE | — | — |
| P13-02-09 | Container Filesystems | EXPANDED | ORIG:O13-03 | مفاهیم کانتینر که Docker پیاده می‌کند | M | — | NONE | — | — |
| P13-02-10 | Container Networking | EXPANDED | ORIG:O13-03 | مفاهیم کانتینر که Docker پیاده می‌کند | M | — | NONE | RG-27, RG-37 | — |
| P13-02-11 | Container Storage | EXPANDED | ORIG:O13-03 | مفاهیم کانتینر که Docker پیاده می‌کند | M | — | NONE | — | — |
| P13-03-01 | Docker Architecture | EXPANDED | ORIG:O13-03 | اجزا/دستور/ویژگی Docker | H | — | NONE | — | — |
| P13-03-02 | Docker Engine | EXPANDED | ORIG:O13-03 | اجزا/دستور/ویژگی Docker | H | — | NONE | — | — |
| P13-03-03 | Docker Daemon | EXPANDED | ORIG:O13-03 | اجزا/دستور/ویژگی Docker | H | — | NONE | — | — |
| P13-03-04 | Docker Client | EXPANDED | ORIG:O13-03 | اجزا/دستور/ویژگی Docker | H | — | NONE | — | — |
| P13-03-05 | Docker Images | EXPANDED | ORIG:O13-03 | اجزا/دستور/ویژگی Docker | H | — | NONE | — | — |
| P13-03-06 | Docker Containers | EXPANDED | ORIG:O13-03 | اجزا/دستور/ویژگی Docker | H | — | NONE | — | — |
| P13-03-07 | Docker Registry | EXPANDED | ORIG:O13-03 | اجزا/دستور/ویژگی Docker | H | — | NONE | — | — |
| P13-03-08 | Docker Hub | EXPANDED | ORIG:O13-03 | اجزا/دستور/ویژگی Docker | H | — | NONE | — | — |
| P13-03-09 | Dockerfile | EXPANDED | ORIG:O13-03 | اجزا/دستور/ویژگی Docker | H | — | NONE | — | — |
| P13-03-10 | Docker Build | EXPANDED | ORIG:O13-03 | اجزا/دستور/ویژگی Docker | H | — | NONE | — | — |
| P13-03-11 | Docker Run | EXPANDED | ORIG:O13-03 | اجزا/دستور/ویژگی Docker | H | — | NONE | — | — |
| P13-03-12 | Docker Exec | EXPANDED | ORIG:O13-03 | اجزا/دستور/ویژگی Docker | H | — | NONE | — | — |
| P13-03-13 | Docker Logs | EXPANDED | ORIG:O13-03 | اجزا/دستور/ویژگی Docker | H | — | NONE | — | — |
| P13-03-14 | Docker Inspect | EXPANDED | ORIG:O13-03 | اجزا/دستور/ویژگی Docker | H | — | NONE | — | — |
| P13-03-15 | Docker Volumes | EXPANDED | ORIG:O13-03 | اجزا/دستور/ویژگی Docker | H | — | NONE | — | — |
| P13-03-16 | Docker Bind Mounts | EXPANDED | ORIG:O13-03 | اجزا/دستور/ویژگی Docker | H | — | NONE | — | — |
| P13-03-17 | Docker Networks | EXPANDED | ORIG:O13-03 | اجزا/دستور/ویژگی Docker | H | — | NONE | RG-37 | — |
| P13-03-18 | Docker Bridge Network | EXPANDED | ORIG:O13-03 | اجزا/دستور/ویژگی Docker | H | — | NONE | — | — |
| P13-03-19 | Docker Host Network | EXPANDED | ORIG:O13-03 | اجزا/دستور/ویژگی Docker | H | — | NONE | — | — |
| P13-03-20 | Docker Port Mapping | EXPANDED | ORIG:O13-03 | اجزا/دستور/ویژگی Docker | H | — | NONE | — | — |
| P13-03-21 | Docker Environment Variables | EXPANDED | ORIG:O13-03 | اجزا/دستور/ویژگی Docker | H | — | NONE | — | — |
| P13-03-22 | Docker Resource Limits | EXPANDED | ORIG:O13-03 | اجزا/دستور/ویژگی Docker | H | — | NONE | RG-38 | — |
| P13-03-23 | Docker Security | EXPANDED | ORIG:O13-03 | اجزا/دستور/ویژگی Docker | H | — | NONE | — | — |
| P13-04-01 | Docker Compose | SUPPLEMENTARY | — | Docker Compose ابزار جداگانه (چندکانتینری/YAML) و در رودمپ اصلی نیست | M | OPTIONAL | NONE | — | Necessity: G4 Compose |
| P13-04-02 | Compose Architecture | SUPPLEMENTARY | — | Docker Compose ابزار جداگانه (چندکانتینری/YAML) و در رودمپ اصلی نیست | M | OPTIONAL | NONE | — | Necessity: G4 Compose |
| P13-04-03 | Compose YAML | SUPPLEMENTARY | — | Docker Compose ابزار جداگانه (چندکانتینری/YAML) و در رودمپ اصلی نیست | M | OPTIONAL | NONE | — | Necessity: G4 Compose |
| P13-04-04 | Services | SUPPLEMENTARY | — | Docker Compose ابزار جداگانه (چندکانتینری/YAML) و در رودمپ اصلی نیست | M | OPTIONAL | NONE | — | Necessity: G4 Compose |
| P13-04-05 | Networks | SUPPLEMENTARY | — | Docker Compose ابزار جداگانه (چندکانتینری/YAML) و در رودمپ اصلی نیست | M | OPTIONAL | NONE | — | Necessity: G4 Compose |
| P13-04-06 | Volumes | SUPPLEMENTARY | — | Docker Compose ابزار جداگانه (چندکانتینری/YAML) و در رودمپ اصلی نیست | M | OPTIONAL | NONE | — | Necessity: G4 Compose |
| P13-04-07 | Environment Configuration | SUPPLEMENTARY | — | Docker Compose ابزار جداگانه (چندکانتینری/YAML) و در رودمپ اصلی نیست | M | OPTIONAL | NONE | — | Necessity: G4 Compose |
| P13-04-08 | Service Dependencies | SUPPLEMENTARY | — | Docker Compose ابزار جداگانه (چندکانتینری/YAML) و در رودمپ اصلی نیست | M | OPTIONAL | NONE | RG-25 | Necessity: G4 Compose |
| P13-04-09 | Health Checks | SUPPLEMENTARY | — | Docker Compose ابزار جداگانه (چندکانتینری/YAML) و در رودمپ اصلی نیست | M | OPTIONAL | NONE | — | Necessity: G4 Compose |
| P13-04-10 | Multi-Container Applications | SUPPLEMENTARY | — | Docker Compose ابزار جداگانه (چندکانتینری/YAML) و در رودمپ اصلی نیست | M | OPTIONAL | NONE | — | Necessity: G4 Compose |
| P13-04-11 | Compose Lifecycle | SUPPLEMENTARY | — | Docker Compose ابزار جداگانه (چندکانتینری/YAML) و در رودمپ اصلی نیست | M | OPTIONAL | NONE | — | Necessity: G4 Compose |
| P13-05-01 | Containerd | EXPANDED | ORIG:O13-04 | اجزای Container Runtime | H | — | NONE | — | — |
| P13-05-02 | runc | EXPANDED | ORIG:O13-04 | اجزای Container Runtime | H | — | NONE | — | — |
| P13-05-03 | CRI | EXPANDED | ORIG:O13-04 | اجزای Container Runtime | H | — | NONE | — | — |
| P13-05-04 | OCI | EXPANDED | ORIG:O13-04 | اجزای Container Runtime | H | — | NONE | RG-26 | — |
| P13-05-05 | Container Runtime Architecture | EXPANDED | ORIG:O13-04 | اجزای Container Runtime | H | — | NONE | — | — |
| P13-05-06 | Runtime Lifecycle | EXPANDED | ORIG:O13-04 | اجزای Container Runtime | H | — | NONE | — | — |
| P13-05-07 | Container Runtime Security | EXPANDED | ORIG:O13-04 | اجزای Container Runtime | H | — | NONE | — | — |
| P13-06-01 | Kubernetes Fundamentals | EXPANDED | MSEC:P13-06 | DC-03 REVIEW | M | — | NONE | — | DC-03: Anchor = MSEC:P13-06؛ موضوع اصلی ORIG:O13-05 Umbrella؛ دلیل: «Kubernetes Foundations» در رودمپ اصلی مجموعهٔ مفاهیم پایه را می‌گوید (Control Plane تا kubectl)، یعنی کل بخش P13-06؛ آیتم `Kubernetes Fundamentals` فقط مقدمه است. |
| P13-06-02 | Kubernetes Architecture | EXPANDED | ORIG:O13-05 | اجزا و اشیای پایه Kubernetes | H | — | NONE | — | — |
| P13-06-03 | Control Plane | EXPANDED | ORIG:O13-05 | اجزا و اشیای پایه Kubernetes | H | — | NONE | — | — |
| P13-06-04 | Worker Node | EXPANDED | ORIG:O13-05 | اجزا و اشیای پایه Kubernetes | H | — | NONE | — | — |
| P13-06-05 | API Server | EXPANDED | ORIG:O13-05 | اجزا و اشیای پایه Kubernetes | H | — | NONE | — | — |
| P13-06-06 | Scheduler | EXPANDED | ORIG:O13-05 | اجزا و اشیای پایه Kubernetes | H | — | NONE | RG-16 | — |
| P13-06-07 | Controller Manager | EXPANDED | ORIG:O13-05 | اجزا و اشیای پایه Kubernetes | H | — | NONE | — | — |
| P13-06-08 | etcd | EXPANDED | ORIG:O13-05 | اجزا و اشیای پایه Kubernetes | H | — | NONE | — | — |
| P13-06-09 | Kubelet | EXPANDED | ORIG:O13-05 | اجزا و اشیای پایه Kubernetes | H | — | NONE | — | — |
| P13-06-10 | Kube-proxy | EXPANDED | ORIG:O13-05 | اجزا و اشیای پایه Kubernetes | H | — | NONE | — | — |
| P13-06-11 | Pod | EXPANDED | ORIG:O13-05 | اجزا و اشیای پایه Kubernetes | H | — | NONE | — | — |
| P13-06-12 | Deployment | EXPANDED | ORIG:O13-05 | اجزا و اشیای پایه Kubernetes | H | — | NONE | — | — |
| P13-06-13 | ReplicaSet | EXPANDED | ORIG:O13-05 | اجزا و اشیای پایه Kubernetes | H | — | NONE | — | — |
| P13-06-14 | Service | EXPANDED | ORIG:O13-05 | اجزا و اشیای پایه Kubernetes | H | — | NONE | — | — |
| P13-06-15 | ConfigMap | EXPANDED | ORIG:O13-05 | اجزا و اشیای پایه Kubernetes | H | — | NONE | — | — |
| P13-06-16 | Secret | EXPANDED | ORIG:O13-05 | اجزا و اشیای پایه Kubernetes | H | — | NONE | — | — |
| P13-06-17 | Namespace | EXPANDED | ORIG:O13-05 | اجزا و اشیای پایه Kubernetes | H | — | NONE | — | — |
| P13-06-18 | Persistent Volume | EXPANDED | ORIG:O13-05 | اجزا و اشیای پایه Kubernetes | H | — | NONE | — | — |
| P13-06-19 | Persistent Volume Claim | EXPANDED | ORIG:O13-05 | اجزا و اشیای پایه Kubernetes | H | — | NONE | — | — |
| P13-06-20 | Ingress | EXPANDED | ORIG:O13-05 | اجزا و اشیای پایه Kubernetes | H | — | NONE | — | — |
| P13-06-21 | Container Networking | EXPANDED | ORIG:O13-05 | اجزا و اشیای پایه Kubernetes | H | — | NONE | RG-27, RG-37 | — |
| P13-06-22 | Kubernetes Networking | EXPANDED | ORIG:O13-05 | اجزا و اشیای پایه Kubernetes | H | — | NONE | RG-37 | — |
| P13-06-23 | Kubernetes Storage | EXPANDED | ORIG:O13-05 | اجزا و اشیای پایه Kubernetes | H | — | NONE | — | — |
| P13-06-24 | Kubernetes CLI (`kubectl`) | EXPANDED | ORIG:O13-05 | اجزا و اشیای پایه Kubernetes | H | — | NONE | — | — |
| P14-01-01 | SSH Architecture | EXPANDED | ORIG:O14-01 | معماری SSH | M | — | NONE | — | — |
| P14-01-02 | SSH Authentication | EXPANDED | ORIG:O14-01 | اقدامات و اجزای SSH Security | H | — | NONE | RG-33 | — |
| P14-01-03 | SSH Keys | EXPANDED | ORIG:O14-01 | اقدامات و اجزای SSH Security | H | — | NONE | RG-33 | — |
| P14-01-04 | SSH Key Permissions | EXPANDED | ORIG:O14-01 | اقدامات و اجزای SSH Security | H | — | NONE | — | — |
| P14-01-05 | SSH Configuration | EXPANDED | ORIG:O14-01 | اقدامات و اجزای SSH Security | H | — | NONE | RG-23 | — |
| P14-01-06 | SSH Hardening | CORE | ORIG:O14-01 | MATCH | H | — | NONE | — | — |
| P14-01-07 | SSH Access Control | EXPANDED | ORIG:O14-01 | اقدامات و اجزای SSH Security | H | — | NONE | — | — |
| P14-01-08 | Root Login Restrictions | EXPANDED | ORIG:O14-01 | اقدامات و اجزای SSH Security | H | — | NONE | — | — |
| P14-01-09 | Password Authentication Restrictions | EXPANDED | ORIG:O14-01 | اقدامات و اجزای SSH Security | H | — | NONE | — | — |
| P14-02-01 | MAC | EXPANDED | ORIG:O14-02 | مفاهیم MAC/DAC | M | — | NONE | — | — |
| P14-02-02 | DAC | EXPANDED | ORIG:O14-02 | مفاهیم MAC/DAC | M | — | NONE | — | — |
| P14-02-03 | SELinux | CORE | ORIG:O14-02 | SPLIT | H | — | NONE | — | — |
| P14-02-04 | SELinux Architecture | EXPANDED | ORIG:O14-02 | جزئیات SELinux/AppArmor | H | — | NONE | — | — |
| P14-02-05 | SELinux Modes | EXPANDED | ORIG:O14-02 | جزئیات SELinux/AppArmor | H | — | NONE | — | — |
| P14-02-06 | SELinux Contexts | EXPANDED | ORIG:O14-02 | جزئیات SELinux/AppArmor | H | — | NONE | — | — |
| P14-02-07 | SELinux Policies | EXPANDED | ORIG:O14-02 | جزئیات SELinux/AppArmor | H | — | NONE | — | — |
| P14-02-08 | SELinux Troubleshooting | EXPANDED | ORIG:O14-02 | جزئیات SELinux/AppArmor | H | — | NONE | — | — |
| P14-02-09 | AppArmor | CORE | ORIG:O14-02 | SPLIT | H | — | NONE | — | — |
| P14-02-10 | AppArmor Profiles | EXPANDED | ORIG:O14-02 | جزئیات SELinux/AppArmor | H | — | NONE | — | — |
| P14-02-11 | AppArmor Modes | EXPANDED | ORIG:O14-02 | جزئیات SELinux/AppArmor | H | — | NONE | — | — |
| P14-02-12 | AppArmor Troubleshooting | EXPANDED | ORIG:O14-02 | جزئیات SELinux/AppArmor | H | — | NONE | — | — |
| P14-03-01 | Linux Capabilities | CORE | ORIG:O14-04 | LIGHT | H | — | NONE | — | — |
| P14-03-02 | Capability Model | EXPANDED | ORIG:O14-04 | جزئیات Capabilities | H | — | NONE | — | — |
| P14-03-03 | Process Capabilities | EXPANDED | ORIG:O14-04 | جزئیات Capabilities | H | — | NONE | — | — |
| P14-03-04 | File Capabilities | EXPANDED | ORIG:O14-04 | جزئیات Capabilities | H | — | NONE | — | — |
| P14-03-05 | Effective Capabilities | EXPANDED | ORIG:O14-04 | جزئیات Capabilities | H | — | NONE | — | — |
| P14-03-06 | Permitted Capabilities | EXPANDED | ORIG:O14-04 | جزئیات Capabilities | H | — | NONE | — | — |
| P14-03-07 | Inheritable Capabilities | EXPANDED | ORIG:O14-04 | جزئیات Capabilities | H | — | NONE | — | — |
| P14-03-08 | Ambient Capabilities | EXPANDED | ORIG:O14-04 | جزئیات Capabilities | H | — | NONE | — | — |
| P14-03-09 | `getcap` | EXPANDED | ORIG:O14-04 | جزئیات Capabilities | H | — | NONE | — | — |
| P14-03-10 | `setcap` | EXPANDED | ORIG:O14-04 | جزئیات Capabilities | H | — | NONE | — | — |
| P14-04-01 | Linux Auditing | CORE | ORIG:O14-03 | SEMANTIC | H | — | NONE | RG-41 | — |
| P14-04-02 | Audit Framework | EXPANDED | ORIG:O14-03 | جزئیات Audit | H | — | NONE | — | — |
| P14-04-03 | auditd | EXPANDED | ORIG:O14-03 | جزئیات Audit | H | — | NONE | — | — |
| P14-04-04 | Audit Rules | EXPANDED | ORIG:O14-03 | جزئیات Audit | H | — | NONE | — | — |
| P14-04-05 | Audit Logs | EXPANDED | ORIG:O14-03 | جزئیات Audit | H | — | NONE | — | — |
| P14-04-06 | Security Event Monitoring | EXPANDED | ORIG:O14-03 | جزئیات Audit | H | — | NONE | — | — |
| P14-04-07 | System Activity Auditing | EXPANDED | ORIG:O14-03 | جزئیات Audit | H | — | NONE | RG-41 | — |
| P14-05-01 | Firewall Fundamentals | EXPANDED | ORIG:O14-05 | اجزای Firewall پیشرفته | H | — | NONE | RG-34 | — |
| P14-05-02 | Packet Filtering | EXPANDED | ORIG:O14-05 | اجزای Firewall پیشرفته | H | — | NONE | RG-22 | — |
| P14-05-03 | Stateful Firewall | EXPANDED | ORIG:O14-05 | اجزای Firewall پیشرفته | H | — | NONE | — | — |
| P14-05-04 | Stateless Firewall | EXPANDED | ORIG:O14-05 | اجزای Firewall پیشرفته | H | — | NONE | — | — |
| P14-05-05 | Netfilter | EXPANDED | ORIG:O14-05 | اجزای Firewall پیشرفته | H | — | NONE | — | — |
| P14-05-06 | iptables | EXPANDED | ORIG:O14-05 | اجزای Firewall پیشرفته | H | — | NONE | — | — |
| P14-05-07 | nftables | EXPANDED | ORIG:O14-05 | اجزای Firewall پیشرفته | H | — | NONE | — | — |
| P14-05-08 | Firewall Rules | EXPANDED | ORIG:O14-05 | اجزای Firewall پیشرفته | H | — | NONE | — | — |
| P14-05-09 | Firewall Chains | EXPANDED | ORIG:O14-05 | اجزای Firewall پیشرفته | H | — | NONE | — | — |
| P14-05-10 | Firewall Policies | EXPANDED | ORIG:O14-05 | اجزای Firewall پیشرفته | H | — | NONE | — | — |
| P14-05-11 | Firewall Troubleshooting | EXPANDED | ORIG:O14-05 | اجزای Firewall پیشرفته | H | — | NONE | — | — |
| P14-06-01 | Linux Security Fundamentals | EXPANDED | ORIG:O14-06 | جنبه‌های Hardening | H | — | NONE | — | — |
| P14-06-02 | Attack Surface | EXPANDED | ORIG:O14-06 | جنبه‌های Hardening | H | — | NONE | — | — |
| P14-06-03 | Service Hardening | EXPANDED | ORIG:O14-06 | جنبه‌های Hardening | H | — | NONE | — | — |
| P14-06-04 | Kernel Hardening | EXPANDED | ORIG:O14-06 | جنبه‌های Hardening | H | — | NONE | — | — |
| P14-06-05 | User Security | EXPANDED | ORIG:O14-06 | جنبه‌های Hardening | H | — | NONE | — | — |
| P14-06-06 | Permission Hardening | EXPANDED | ORIG:O14-06 | جنبه‌های Hardening | H | — | NONE | — | — |
| P14-06-07 | Network Hardening | EXPANDED | ORIG:O14-06 | جنبه‌های Hardening | H | — | NONE | — | — |
| P14-06-08 | Filesystem Security | EXPANDED | ORIG:O14-06 | جنبه‌های Hardening | H | — | NONE | — | — |
| P14-06-09 | Secure Configuration | EXPANDED | ORIG:O14-06 | جنبه‌های Hardening | H | — | NONE | — | — |
| P14-06-10 | Security Auditing | EXPANDED | ORIG:O14-06 | جنبه‌های Hardening | H | — | NONE | RG-41 | — |
| P15-01-01 | Kernel Module Fundamentals | EXPANDED | MSEC:P15-01 | DC-03 REVIEW | M | — | NONE | — | DC-03: Anchor = MSEC:P15-01؛ موضوع اصلی ORIG:O15-01 Umbrella؛ دلیل: «Kernel Modules» شامل بارگذاری/حذف، `lsmod`/`modprobe`/`insmod`/`rmmod`/`modinfo`، وابستگی و پارامتر است که جزء دامنهٔ نام‌برده‌اند؛ `Kernel Module Fundamentals` فقط مقدمه است. |
| P15-01-02 | Kernel Module Architecture | EXPANDED | ORIG:O15-01 | جزئیات Kernel Modules | H | — | NONE | — | — |
| P15-01-03 | Loadable Kernel Modules | EXPANDED | ORIG:O15-01 | جزئیات Kernel Modules | H | — | NONE | — | — |
| P15-01-04 | Module Loading | EXPANDED | ORIG:O15-01 | جزئیات Kernel Modules | H | — | NONE | — | — |
| P15-01-05 | Module Unloading | EXPANDED | ORIG:O15-01 | جزئیات Kernel Modules | H | — | NONE | — | — |
| P15-01-06 | `lsmod` | EXPANDED | ORIG:O15-01 | جزئیات Kernel Modules | H | — | NONE | — | — |
| P15-01-07 | `modprobe` | EXPANDED | ORIG:O15-01 | جزئیات Kernel Modules | H | — | NONE | — | — |
| P15-01-08 | `insmod` | EXPANDED | ORIG:O15-01 | جزئیات Kernel Modules | H | — | NONE | — | — |
| P15-01-09 | `rmmod` | EXPANDED | ORIG:O15-01 | جزئیات Kernel Modules | H | — | NONE | — | — |
| P15-01-10 | `modinfo` | EXPANDED | ORIG:O15-01 | جزئیات Kernel Modules | H | — | NONE | — | — |
| P15-01-11 | Module Dependencies | EXPANDED | ORIG:O15-01 | جزئیات Kernel Modules | H | — | NONE | — | — |
| P15-01-12 | Module Parameters | EXPANDED | ORIG:O15-01 | جزئیات Kernel Modules | H | — | NONE | — | — |
| P15-01-13 | Module Configuration | EXPANDED | ORIG:O15-01 | جزئیات Kernel Modules | H | — | NONE | — | — |
| P15-01-14 | Kernel Module Troubleshooting | EXPANDED | ORIG:O15-01 | جزئیات Kernel Modules | H | — | NONE | — | — |
| P15-02-01 | Linux Kernel Source | EXPANDED | ORIG:O15-02 | مراحل و اجزای Kernel Compile | H | — | NONE | — | — |
| P15-02-02 | Kernel Configuration | EXPANDED | ORIG:O15-02 | مراحل و اجزای Kernel Compile | H | — | NONE | — | — |
| P15-02-03 | Kernel Build System | EXPANDED | ORIG:O15-02 | مراحل و اجزای Kernel Compile | H | — | NONE | — | — |
| P15-02-04 | Kconfig | EXPANDED | ORIG:O15-02 | مراحل و اجزای Kernel Compile | H | — | NONE | — | — |
| P15-02-05 | Make | EXPANDED | ORIG:O15-02 | مراحل و اجزای Kernel Compile | H | — | NONE | RG-20 | — |
| P15-02-06 | Kernel Compilation | CORE | ORIG:O15-02 | SEMANTIC | H | — | NONE | — | — |
| P15-02-07 | Kernel Installation | EXPANDED | ORIG:O15-02 | مراحل و اجزای Kernel Compile | H | — | NONE | — | — |
| P15-02-08 | Kernel Modules Installation | EXPANDED | ORIG:O15-02 | مراحل و اجزای Kernel Compile | H | — | NONE | — | — |
| P15-02-09 | Custom Kernel | EXPANDED | ORIG:O15-02 | مراحل و اجزای Kernel Compile | H | — | NONE | — | — |
| P15-02-10 | Kernel Boot Configuration | EXPANDED | ORIG:O15-02 | مراحل و اجزای Kernel Compile | H | — | NONE | — | — |
| P15-02-11 | Kernel Upgrade | EXPANDED | ORIG:O15-02 | مراحل و اجزای Kernel Compile | H | — | NONE | — | — |
| P15-02-12 | Kernel Rollback | EXPANDED | ORIG:O15-02 | مراحل و اجزای Kernel Compile | H | — | NONE | — | — |
| P15-03-01 | eBPF Fundamentals | CORE | ORIG:O15-03 | SEMANTIC | H | — | NONE | — | DC-03: CORE حفظ شد؛ قید «(مقدماتی)» در رودمپ اصلی دامنه را سطح مقدماتی تعریف می‌کند؛ `eBPF Fundamentals` همان پوشش مقدماتی است و به‌تنهایی نمایندهٔ موضوع اصلی است. 11 آیتم دیگر (Verifier، Maps، Helpers، Hooks، XDP و ...) EXPANDED با Anchor `ORIG:O15-03` می‌مانند و عمقشان از دامنه بیشتر است (`scope_flag = DEPTH_EXCEEDS_SCOPE`). |
| P15-03-02 | eBPF Architecture | EXPANDED | ORIG:O15-03 | اجزای eBPF | H | — | NONE | — | — |
| P15-03-03 | eBPF Virtual Machine | EXPANDED | ORIG:O15-03 | اجزای eBPF | H | — | NONE | — | — |
| P15-03-04 | eBPF Programs | EXPANDED | ORIG:O15-03 | اجزای eBPF | H | — | NONE | — | — |
| P15-03-05 | eBPF Maps | EXPANDED | ORIG:O15-03 | اجزای eBPF | H | — | NONE | — | — |
| P15-03-06 | eBPF Verifier | EXPANDED | ORIG:O15-03 | اجزای eBPF | H | — | NONE | — | — |
| P15-03-07 | eBPF Helpers | EXPANDED | ORIG:O15-03 | اجزای eBPF | H | — | NONE | — | — |
| P15-03-08 | eBPF Hooks | EXPANDED | ORIG:O15-03 | اجزای eBPF | H | — | NONE | — | — |
| P15-03-09 | XDP | EXPANDED | ORIG:O15-03 | اجزای eBPF | H | — | NONE | — | — |
| P15-03-10 | BPF Tools | EXPANDED | ORIG:O15-03 | اجزای eBPF | H | — | NONE | — | — |
| P15-03-11 | eBPF Observability | EXPANDED | ORIG:O15-03 | اجزای eBPF | H | — | NONE | — | — |
| P15-03-12 | eBPF Networking (مقدماتی) | EXPANDED | ORIG:O15-03 | اجزای eBPF | H | — | NONE | — | — |
| P15-04-01 | Performance Analysis Fundamentals | EXPANDED | MSEC:P15-04 | DC-03 REVIEW | M | — | NONE | — | DC-03: Anchor = MSEC:P15-04؛ موضوع اصلی ORIG:O15-04 Umbrella؛ دلیل: «Performance Analysis» در فاز Advanced Linux کل موضوع (Profiling، `perf`، Flame Graphs، Tracing) است؛ `Performance Analysis Fundamentals` فقط مقدمه است. تصمیم DC-04 به DC-03 واگذار کرده بود. |
| P15-04-02 | CPU Profiling | EXPANDED | ORIG:O15-04 | تکنیک/ابزار Performance Analysis | H | — | NONE | RG-32 | — |
| P15-04-03 | Memory Profiling | EXPANDED | ORIG:O15-04 | تکنیک/ابزار Performance Analysis | H | — | NONE | RG-32 | — |
| P15-04-04 | I/O Profiling | EXPANDED | ORIG:O15-04 | تکنیک/ابزار Performance Analysis | H | — | NONE | RG-32 | — |
| P15-04-05 | Network Profiling | EXPANDED | ORIG:O15-04 | تکنیک/ابزار Performance Analysis | H | — | NONE | — | — |
| P15-04-06 | System Bottleneck Analysis | EXPANDED | ORIG:O15-04 | تکنیک/ابزار Performance Analysis | H | — | NONE | RG-31 | — |
| P15-04-07 | `perf` | EXPANDED | ORIG:O15-04 | تکنیک/ابزار Performance Analysis | H | — | NONE | — | — |
| P15-04-08 | Flame Graphs | EXPANDED | ORIG:O15-04 | تکنیک/ابزار Performance Analysis | H | — | NONE | — | — |
| P15-04-09 | System Tracing | EXPANDED | ORIG:O15-04 | تکنیک/ابزار Performance Analysis | H | — | NONE | — | — |
| P15-04-10 | Kernel Tracing | EXPANDED | ORIG:O15-04 | تکنیک/ابزار Performance Analysis | H | — | NONE | — | — |
| P15-04-11 | Performance Optimization | EXPANDED | ORIG:O15-04 | تکنیک/ابزار Performance Analysis | H | — | NONE | — | — |
| P15-05-01 | Kernel Debugging | EXPANDED | ORIG:O15-05 | تکنیک/ابزار Advanced Debugging | H | — | NONE | — | — |
| P15-05-02 | Kernel Panic Analysis | EXPANDED | ORIG:O15-05 | تکنیک/ابزار Advanced Debugging | H | — | NONE | — | — |
| P15-05-03 | Oops Analysis | EXPANDED | ORIG:O15-05 | تکنیک/ابزار Advanced Debugging | H | — | NONE | — | — |
| P15-05-04 | Crash Dump | EXPANDED | ORIG:O15-05 | تکنیک/ابزار Advanced Debugging | H | — | NONE | — | — |
| P15-05-05 | Core Dump | EXPANDED | ORIG:O15-05 | تکنیک/ابزار Advanced Debugging | H | — | NONE | — | — |
| P15-05-06 | `gdb` | EXPANDED | ORIG:O15-05 | تکنیک/ابزار Advanced Debugging | H | — | NONE | — | — |
| P15-05-07 | `strace` | EXPANDED | ORIG:O15-05 | تکنیک/ابزار Advanced Debugging | H | — | NONE | — | — |
| P15-05-08 | `ltrace` | EXPANDED | ORIG:O15-05 | تکنیک/ابزار Advanced Debugging | H | — | NONE | — | — |
| P15-05-09 | `ftrace` | EXPANDED | ORIG:O15-05 | تکنیک/ابزار Advanced Debugging | H | — | NONE | — | — |
| P15-05-10 | `trace-cmd` | EXPANDED | ORIG:O15-05 | تکنیک/ابزار Advanced Debugging | H | — | NONE | — | — |
| P15-05-11 | `dmesg` Analysis | EXPANDED | ORIG:O15-05 | تکنیک/ابزار Advanced Debugging | H | — | NONE | RG-42 | — |
| P15-05-12 | Debug Symbols | EXPANDED | ORIG:O15-05 | تکنیک/ابزار Advanced Debugging | H | — | NONE | — | — |
| P15-05-13 | Advanced System Troubleshooting | EXPANDED | ORIG:O15-05 | تکنیک/ابزار Advanced Debugging | H | — | NONE | RG-42 | — |
