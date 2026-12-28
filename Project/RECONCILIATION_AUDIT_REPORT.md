# RECONCILIATION_AUDIT_REPORT.md

# گزارش ممیزی مرحلهٔ دوم: تطبیق برنامهٔ درسی (Curriculum Reconciliation Audit)
> **یادداشت (2026-12-03):** این گزارش به‌عنوان سابقهٔ ممیزی بدون تغییر متن حفظ شده است. طبق تصمیم‌های مصوب DC-03، DC-04، DC-09 و DC-10، بخش ۲.۳، جدول بخش ۳ (برچسب‌های `COVERED*`)، بخش ۵.۳ و بخش ۶ توسط `CURRICULUM_CORRECTION_AUDIT.md` اصلاح شده‌اند و برچسب‌های `COVERED*` منسوخ‌اند. مرجع جاری نگاشت 198 موضوع اصلی ضمیمهٔ B در `CURRICULUM_REGISTRY.md` و مرجع طبقه‌بندی `TOPIC_CLASSIFICATION_MATRIX.*` است.


- **تاریخ:** 2026-11-30
- **وضعیت:** `DRAFT_PENDING_OWNER_APPROVAL`
- **تغییرات اعمال‌شده بر `CURRICULUM_REGISTRY.md` و `PROJECT_STATE.md`:** هیچ (طبق دستور)
- **شناسه‌های موضوع:** بدون تغییر و بدون شمارش‌گذاری مجدد
- **فایل‌های همراه:** `TOPIC_CLASSIFICATION_MATRIX.md` و `TOPIC_CLASSIFICATION_MATRIX.csv` (طبقه‌بندی یک‌به‌یک ۸۹۱ موضوع)
- **محتوای آموزشی تولیدشده:** ندارد

## ۰. خلاصه اجرایی

1. هر ۸۹۱ موضوع `MASTER_CHECKLIST.md` دقیقاً یک طبقه گرفت: **CORE = 196** (22.0%)، **EXPANDED = 668** (75.0%)، **SUPPLEMENTARY = 27** (3.0%).
2. برآورد مرحلهٔ اول («حدود ۶۹۳ موضوع افزوده‌شده») بیش‌برآورد بود. بیشتر موضوع‌های افزوده تفکیک و زیرموضوعِ موضوع‌های رودمپ اصلی‌اند. فقط **27** موضوع واقعاً جدیدند.
3. هر ۱۹۸ موضوع رودمپ اصلی نگاشت شد: **۱۸۵** موضوع به شناسه(های) مشخص در MASTER و **۱۳** موضوع به یک بخش (Umbrella) که آیتم مستقل هم‌نام ندارد. **هیچ موضوعی MISSING نیست.** اما این فقط پوشش در سطح فهرست برنامهٔ درسی است، نه تکمیل محتوا.
4. **تصحیح مرحلهٔ اول:** تطبیق قبلی بر پایهٔ شباهت نام بود و سخت‌گیرانه نبود. فقط ۶ مورد از ۱۳ مورد ضمیمهٔ B واقعاً Umbrella ماندند (۷ مورد به آیتم مشخص رسیدند) و ۷ موضوع Umbrella دیگر هم پیدا شد (Expansion، Quoting، Loop، Script، Troubleshooting، Docker، Hardening). مجموع Umbrellaها اتفاقاً باز هم ۱۳ است.
5. از ۲۴ عبارت تکراری، ۱۶ مورد «همان مفهوم با عمق یا زاویهٔ متفاوت» (R1)، ۵ مورد «مفهوم یا بافت متفاوت» (R2) و ۳ مورد «هم‌پوشانی بالا» (R3) تشخیص داده شد. هیچ‌کدام حذف یا ادغام نشد. تکرارهای معنایی دیگری هم هست که مقایسهٔ رشته‌ای نمی‌گیرد (بخش ۵.۳).
6. ۵۹ ادعای ✅ رودمپ اصلی دست‌نخورده و `LEGACY_CLAIM_UNVERIFIED` ماندند و وضعیت هیچ موضوعی تغییر نکرد.
7. 113 طبقه‌بندی «اطمینان متوسط» است و بازبینی مالک را می‌خواهد (پیوست الف). ۱۴ تصمیم نیازمند تأیید صریح در بخش ۹ آمده است.

## ۱. روش و قواعد طبقه‌بندی

طبقه‌بندی بر پایهٔ معنا، هدف آموزشی و سلسله‌مراتب موضوع‌ها بود، نه شباهت رشته‌ها. قواعد:

| قاعده | توضیح |
|---|---|
| R-1 CORE | موضوع MASTER با موضوع رودمپ اصلی هم‌نام است، یا ترجمه/اختصار/جمع/مفرد/نسخهٔ کامل‌تر همان نام است، یا نمایندهٔ دقیق یکی از اجزای یک مورد ترکیبی است (مثل `PID / PPID`). این حالت‌ها در ماتریس به‌ترتیب `MATCH`، `LIGHT`، `SEMANTIC` و `SPLIT` نشان داده شده‌اند. |
| R-2 EXPANDED | موضوع جزء، زیرموضوع، دستور/ابزار، نمونهٔ مشخص یا عمق‌دهیِ یک موضوع اصلی مشخص است و هر موضوع EXPANDED باید Anchor (موضوع اصلی مرجع) داشته باشد. مفاهیم چتریِ مقدماتی فقط وقتی EXPANDED شدند که به عنوان بخش یا فاز در رودمپ اصلی وجود داشته باشد. |
| R-3 SUPPLEMENTARY | موضوعی که زیرموضوع هیچ موضوع اصلی نیست و ابزار، پروتکل یا مهارت تازه‌ای را وارد می‌کند. رودمپ اصلی را در دامنه گسترش می‌دهد. |
| R-4 تطبیق محلی در فاز | تطبیق در همان فاز انجام شد. رخداد دوم یک عبارت در فاز دیگر خودکار CORE نیست؛ مگر اینکه رودمپ اصلی هم آن را در آن فاز داشته باشد (مثل `Mount` که در رودمپ اصلی هم در فاز ۱ و هم ۹ بود). |
| R-5 عیب‌یابی/تحلیل | عیب‌یابی یا تحلیل مختص یک ابزار/مؤلفهٔ مشخص، EXPANDED شد (Level C همان موضوع). تحلیل با ابزار جدید که در رودمپ اصلی نیست، مثل `systemd-analyze`، SUPPLEMENTARY شد. |
| R-6 Umbrella | اگر موضوع اصلی هیچ آیتم هم‌نام مستقلی در MASTER ندارد، با شناسهٔ بخش (`Pxx-yy`) نگاشت شد و همهٔ آیتم‌های آن بخش EXPANDED ماندند. هیچ آیتمی به زور CORE نشد. |
| R-7 اطمینان | `H` برای تطبیق روشن و `M` برای قضاوت مرزی. همهٔ موارد `M` در پیوست الف فهرست شده‌اند. |

محدودیت: این ممیزی فقط فهرست‌ها را مقایسه می‌کند. محتوای آموزشی وجود ندارد، پس «پوشش» یعنی وجود موضوع معادل در فهرست، نه کیفیت یا کامل‌بودن توضیحات.

## ۲. آمار طبقه‌بندی

### ۲.۱ کل

| طبقه | تعداد | درصد |
|---|---|---|
| CORE | 196 | 22.0% |
| EXPANDED | 668 | 75.0% |
| SUPPLEMENTARY | 27 | 3.0% |
| **جمع** | **891** | 100% |

اطمینان: `H` = 778، `M` = 113.

### ۲.۲ به تفکیک فاز

| فاز | عنوان | CORE | EXPANDED | SUPPLEMENTARY | جمع | اطمینان M |
|---|---|---|---|---|---|---|
| P01 | Linux Internals | 88 | 25 | 0 | 113 | 3 |
| P02 | Boot Process | 8 | 30 | 1 | 39 | 10 |
| P03 | Signals & Process Management | 13 | 28 | 0 | 41 | 4 |
| P04 | Users & Permissions | 12 | 40 | 0 | 52 | 8 |
| P05 | Package Management | 8 | 51 | 2 | 61 | 5 |
| P06 | systemd | 6 | 30 | 3 | 39 | 10 |
| P07 | Logging & Monitoring | 9 | 25 | 0 | 34 | 10 |
| P08 | Networking | 16 | 50 | 7 | 73 | 15 |
| P09 | Storage | 12 | 61 | 0 | 73 | 8 |
| P10 | Bash & Shell Scripting | 6 | 75 | 0 | 81 | 1 |
| P11 | LPIC-1 Review | 1 | 24 | 0 | 25 | 3 |
| P12 | Linux Administration | 4 | 39 | 3 | 46 | 13 |
| P13 | DevOps Linux | 4 | 78 | 11 | 93 | 19 |
| P14 | Linux Security | 5 | 54 | 0 | 59 | 3 |
| P15 | Advanced Linux | 4 | 58 | 0 | 62 | 1 |
| **جمع** | | **196** | **668** | **27** | **891** | **113** |

### ۲.۳ نوع نگاشت ۱۹۸ موضوع رودمپ اصلی

| نوع | تعداد | معنا |
|---|---|---|
| MATCH | 139 | هم‌نام |
| LIGHT | 24 | نام کامل‌تر یا اندکی متفاوت (مثل `Zombie` ← `Zombie Process`) |
| SEMANTIC | 12 | هم‌معنا با نام متفاوت (توضیح در بخش ۳) |
| SPLIT | 10 | موضوع ترکیبی رودمپ اصلی که در MASTER جدا شده (مثل `PID / PPID`) |
| UMBRELLA | 13 | فقط معادل در سطح بخش؛ آیتم هم‌نام مستقل ندارد |
| **جمع** | **198** | |

تعداد موضوع CORE (196) از ۱۹۸ بیشتر است چون ۱۰ مورد ترکیبی در MASTER به چند آیتم شکسته شده‌اند و ۱۳ مورد Umbrella هیچ آیتم CORE ندارند.

### ۲.۴ فهرست کامل ۲۷ موضوع SUPPLEMENTARY

| ID | Topic | دلیل | اطمینان |
|---|---|---|---|
| P02-06-06 | Boot Time Analysis | تحلیل زمان بوت ابزار/مهارت جدید است و در رودمپ اصلی نیست | M |
| P05-03-12 | AUR | AUR/PKGBUILD اکوسیستم تألیف و توزیع بستهٔ جامعه‌ای است و فراتر از مصرف بسته در رودمپ اصلی | M |
| P05-03-13 | PKGBUILD | AUR/PKGBUILD اکوسیستم تألیف و توزیع بستهٔ جامعه‌ای است و فراتر از مصرف بسته در رودمپ اصلی | M |
| P06-04-10 | `systemd-analyze` | systemd-analyze ابزار تحلیل عملکرد بوت است و در رودمپ اصلی نیامده | M |
| P06-04-11 | `systemd-analyze blame` | systemd-analyze ابزار تحلیل عملکرد بوت است و در رودمپ اصلی نیامده | M |
| P06-04-12 | `systemd-analyze critical-chain` | systemd-analyze ابزار تحلیل عملکرد بوت است و در رودمپ اصلی نیامده | M |
| P08-04-04 | HTTP | پروتکل لایه کاربرد جدید که در رودمپ اصلی نیست | H |
| P08-04-07 | DHCP | پروتکل لایه کاربرد جدید که در رودمپ اصلی نیست | H |
| P08-04-08 | FTP | پروتکل لایه کاربرد جدید که در رودمپ اصلی نیست | H |
| P08-04-05 | HTTPS | HTTPS (HTTP+TLS) پروتکل/موضوع جدید است | M |
| P08-05-13 | `curl` | curl/wget ابزار جدید کلاینت HTTP برای دانلود/تست اند و در رودمپ اصلی نیستند | M |
| P08-05-14 | `wget` | curl/wget ابزار جدید کلاینت HTTP برای دانلود/تست اند و در رودمپ اصلی نیستند | M |
| P08-06-03 | NetworkManager | NetworkManager ابزار/سرویس جدید مدیریت شبکه است | M |
| P12-01-02 | System Configuration | موضوع عمومی مدیریت سیستم که در فهرست رودمپ اصلی فاز ۱۲ نیست (هم‌پوشانی با فازهای قبلی) | M |
| P12-01-06 | Package Administration | موضوع عمومی مدیریت سیستم که در فهرست رودمپ اصلی فاز ۱۲ نیست (هم‌پوشانی با فازهای قبلی) | M |
| P12-01-07 | System Maintenance | موضوع عمومی مدیریت سیستم که در فهرست رودمپ اصلی فاز ۱۲ نیست (هم‌پوشانی با فازهای قبلی) | M |
| P13-04-01 | Docker Compose | Docker Compose ابزار جداگانه (چندکانتینری/YAML) و در رودمپ اصلی نیست | M |
| P13-04-02 | Compose Architecture | Docker Compose ابزار جداگانه (چندکانتینری/YAML) و در رودمپ اصلی نیست | M |
| P13-04-03 | Compose YAML | Docker Compose ابزار جداگانه (چندکانتینری/YAML) و در رودمپ اصلی نیست | M |
| P13-04-04 | Services | Docker Compose ابزار جداگانه (چندکانتینری/YAML) و در رودمپ اصلی نیست | M |
| P13-04-05 | Networks | Docker Compose ابزار جداگانه (چندکانتینری/YAML) و در رودمپ اصلی نیست | M |
| P13-04-06 | Volumes | Docker Compose ابزار جداگانه (چندکانتینری/YAML) و در رودمپ اصلی نیست | M |
| P13-04-07 | Environment Configuration | Docker Compose ابزار جداگانه (چندکانتینری/YAML) و در رودمپ اصلی نیست | M |
| P13-04-08 | Service Dependencies | Docker Compose ابزار جداگانه (چندکانتینری/YAML) و در رودمپ اصلی نیست | M |
| P13-04-09 | Health Checks | Docker Compose ابزار جداگانه (چندکانتینری/YAML) و در رودمپ اصلی نیست | M |
| P13-04-10 | Multi-Container Applications | Docker Compose ابزار جداگانه (چندکانتینری/YAML) و در رودمپ اصلی نیست | M |
| P13-04-11 | Compose Lifecycle | Docker Compose ابزار جداگانه (چندکانتینری/YAML) و در رودمپ اصلی نیست | M |

درصد بالای EXPANDED با ماهیت MASTER جور است؛ خودش هم در پایان فایل اعلام کرده بود که بسیاری از موارد «شکستن موضوع‌ها به زیرموضوع» هستند.

## ۳. نگاشت کامل ۱۹۸ موضوع رودمپ اصلی

راهنما: ستون «ادعای قدیمی» از `ORIGINAL_ROADMAP.md` گرفته شده و **تأییدنشده** است (✅* یعنی ادعا شده و بدون شواهد، ⏳ یعنی ادعا نشده). «فرزندان EXPANDED» تعداد آیتم‌های MASTER است که به این موضوع Anchor شده‌اند. برای Umbrella، تعداد کل آیتم‌های بخش است.

### P01 — Linux Internals

| Orig ID | موضوع رودمپ اصلی | ادعای قدیمی | نوع | ID(های) MASTER | فرزندان EXPANDED | پوشش | توضیح |
|---|---|---|---|---|---|---|---|
| O01-01 | Unix | ✅* | MATCH | P01-01-01 | 0 | COVERED |  |
| O01-02 | GNU | ✅* | MATCH | P01-01-02 | 0 | COVERED |  |
| O01-03 | Linux Kernel | ✅* | MATCH | P01-01-03 | 0 | COVERED |  |
| O01-04 | GNU/Linux | ✅* | MATCH | P01-01-04 | 0 | COVERED |  |
| O01-05 | POSIX | ✅* | MATCH | P01-01-05 | 0 | COVERED |  |
| O01-06 | Everything is a File | ✅* | MATCH | P01-01-06 | 0 | COVERED |  |
| O01-07 | User Space | ✅* | MATCH | P01-02-02 | 0 | COVERED |  |
| O01-08 | Kernel Space | ✅* | MATCH | P01-02-03 | 0 | COVERED |  |
| O01-09 | System Call | ✅* | MATCH | P01-02-04 | 0 | COVERED |  |
| O01-10 | libc | ✅* | MATCH | P01-02-05 | 0 | COVERED |  |
| O01-11 | Shell | ✅* | MATCH | P01-02-06 | 0 | COVERED |  |
| O01-12 | Boot (مقدماتی) | ✅* | MATCH | P01-02-07 | 0 | COVERED |  |
| O01-13 | Program | ✅* | MATCH | P01-03-01 | 0 | COVERED |  |
| O01-14 | Process | ✅* | MATCH | P01-03-02 | 0 | COVERED |  |
| O01-15 | Thread | ✅* | MATCH | P01-03-03 | 0 | COVERED |  |
| O01-16 | PID / PPID | ✅* | SPLIT | P01-03-04، P01-03-05 | 0 | COVERED | موضوع ترکیبی در رودمپ اصلی؛ در MASTER به: «PID»، «PPID» |
| O01-17 | Process Tree | ✅* | MATCH | P01-03-06 | 0 | COVERED |  |
| O01-18 | `fork()` | ✅* | MATCH | P01-03-07 | 0 | COVERED |  |
| O01-19 | `execve()` | ✅* | MATCH | P01-03-09 | 1 | COVERED |  |
| O01-20 | Wait | ✅* | MATCH | P01-03-10 | 2 | COVERED |  |
| O01-21 | Zombie | ✅* | LIGHT | P01-03-13 | 0 | COVERED | نام کامل‌تر در MASTER: «Zombie Process» |
| O01-22 | Orphan | ✅* | LIGHT | P01-03-14 | 0 | COVERED | نام کامل‌تر در MASTER: «Orphan Process» |
| O01-23 | Virtual Memory | ✅* | MATCH | P01-04-02 | 3 | COVERED |  |
| O01-24 | MMU | ✅* | MATCH | P01-04-03 | 1 | COVERED |  |
| O01-25 | Address Space | ✅* | MATCH | P01-04-04 | 2 | COVERED |  |
| O01-26 | Page | ✅* | LIGHT | P01-04-07 | 1 | COVERED | نام کامل‌تر در MASTER: «Memory Page» |
| O01-27 | Stack | ✅* | MATCH | P01-04-09 | 0 | COVERED |  |
| O01-28 | Heap | ✅* | MATCH | P01-04-10 | 0 | COVERED |  |
| O01-29 | Data Segment | ✅* | MATCH | P01-04-11 | 1 | COVERED |  |
| O01-30 | Text Segment | ✅* | MATCH | P01-04-13 | 0 | COVERED |  |
| O01-31 | Segmentation Fault | ✅* | MATCH | P01-04-14 | 0 | COVERED |  |
| O01-32 | `mmap()` | ✅* | MATCH | P01-04-15 | 0 | COVERED |  |
| O01-33 | File System | ✅* | MATCH | P01-05-01 | 2 | COVERED |  |
| O01-34 | Superblock | ✅* | MATCH | P01-05-03 | 0 | COVERED |  |
| O01-35 | Block | ✅* | MATCH | P01-05-04 | 0 | COVERED |  |
| O01-36 | Inode | ✅* | MATCH | P01-05-05 | 1 | COVERED |  |
| O01-37 | Directory | ✅* | MATCH | P01-05-06 | 0 | COVERED |  |
| O01-38 | Metadata | ✅* | MATCH | P01-05-07 | 0 | COVERED |  |
| O01-39 | Hard Link | ✅* | MATCH | P01-05-08 | 0 | COVERED |  |
| O01-40 | Symbolic Link | ✅* | MATCH | P01-05-09 | 0 | COVERED |  |
| O01-41 | `mv` داخل و بین File Systemها | ✅* | SPLIT | P01-05-11، P01-05-12 | 1 | COVERED | موضوع ترکیبی در رودمپ اصلی؛ در MASTER به: «`mv` داخل یک File System»، «`mv` بین دو File System» |
| O01-42 | File Descriptor | ✅* | MATCH | P01-06-01 | 1 | COVERED |  |
| O01-43 | stdin / stdout / stderr | ✅* | SPLIT | P01-06-03، P01-06-04، P01-06-05 | 0 | COVERED | موضوع ترکیبی در رودمپ اصلی؛ در MASTER به: «stdin»، «stdout»، «stderr» |
| O01-44 | `open()` | ✅* | MATCH | P01-06-06 | 0 | COVERED |  |
| O01-45 | `read()` | ✅* | MATCH | P01-06-07 | 0 | COVERED |  |
| O01-46 | `write()` | ✅* | MATCH | P01-06-08 | 0 | COVERED |  |
| O01-47 | `close()` | ✅* | MATCH | P01-06-09 | 0 | COVERED |  |
| O01-48 | Offset | ✅* | LIGHT | P01-06-10 | 0 | COVERED | نام کامل‌تر در MASTER: «File Offset» |
| O01-49 | `dup()` | ✅* | MATCH | P01-06-11 | 0 | COVERED |  |
| O01-50 | `dup2()` | ✅* | MATCH | P01-06-12 | 0 | COVERED |  |
| O01-51 | Redirection | ✅* | MATCH | P01-06-13 | 0 | COVERED |  |
| O01-52 | Anonymous Pipe | ✅* | MATCH | P01-06-14 | 0 | COVERED |  |
| O01-53 | Pipe Buffer | ✅* | MATCH | P01-06-15 | 0 | COVERED |  |
| O01-54 | Blocking | ✅* | LIGHT | P01-06-16 | 0 | COVERED | نام کامل‌تر در MASTER: «Blocking I/O» |
| O01-55 | `SIGPIPE` | ✅* | MATCH | P01-06-17 | 0 | COVERED |  |
| O01-56 | Named Pipe (FIFO) | ✅* | MATCH | P01-06-18 | 0 | COVERED |  |
| O01-57 | Device Driver | ✅* | MATCH | P01-07-01 | 0 | COVERED |  |
| O01-58 | `/dev` | ✅* | MATCH | P01-07-02 | 0 | COVERED |  |
| O01-59 | `/dev/null` | ✅* | MATCH | P01-07-03 | 0 | COVERED |  |
| O01-60 | Character Device | ⏳ | MATCH | P01-07-04 | 0 | COVERED |  |
| O01-61 | Block Device | ⏳ | MATCH | P01-07-05 | 0 | COVERED |  |
| O01-62 | Major / Minor Number | ⏳ | SPLIT | P01-07-06، P01-07-07 | 1 | COVERED | موضوع ترکیبی در رودمپ اصلی؛ در MASTER به: «Major Number»، «Minor Number» |
| O01-63 | `mknod` | ⏳ | MATCH | P01-07-09 | 0 | COVERED |  |
| O01-64 | TTY / PTY | ⏳ | SPLIT | P01-07-10، P01-07-11 | 0 | COVERED | موضوع ترکیبی در رودمپ اصلی؛ در MASTER به: «TTY»، «PTY» |
| O01-65 | Pseudo Terminal | ⏳ | MATCH | P01-07-12 | 0 | COVERED |  |
| O01-66 | VFS | ⏳ | MATCH | P01-08-01 | 3 | COVERED |  |
| O01-67 | File Operations | ⏳ | MATCH | P01-08-03 | 1 | COVERED |  |
| O01-68 | Dentry | ⏳ | MATCH | P01-08-07 | 1 | COVERED |  |
| O01-69 | Path Lookup | ⏳ | MATCH | P01-08-08 | 0 | COVERED |  |
| O01-70 | Mount | ⏳ | MATCH | P01-08-09 | 1 | COVERED |  |
| O01-71 | Bind Mount | ⏳ | MATCH | P01-08-11 | 0 | COVERED |  |
| O01-72 | procfs | ⏳ | MATCH | P01-09-01 | 0 | COVERED |  |
| O01-73 | sysfs | ⏳ | MATCH | P01-09-02 | 0 | COVERED |  |
| O01-74 | udev | ⏳ | MATCH | P01-09-03 | 0 | COVERED |  |
| O01-75 | Kernel Information | ⏳ | MATCH | P01-09-04 | 0 | COVERED |  |
| O01-76 | Process Information | ⏳ | MATCH | P01-09-05 | 0 | COVERED |  |
| O01-77 | Page Cache | ⏳ | MATCH | P01-10-02 | 0 | COVERED |  |
| O01-78 | Buffer Cache | ⏳ | MATCH | P01-10-03 | 0 | COVERED |  |
| O01-79 | Block Layer | ⏳ | MATCH | P01-10-04 | 0 | COVERED |  |
| O01-80 | I/O Scheduler | ⏳ | MATCH | P01-10-05 | 0 | COVERED |  |
| O01-81 | نقشه ذهنی کل کرنل | ⏳ | SEMANTIC | P01-11-01 | 6 | COVERED_SEMANTIC | تفاوت صرفاً املایی «کرنل» و «Kernel»؛ همان «نقشه ذهنی کل Kernel». |
| O01-82 | آزمایشگاه جامع | ⏳ | LIGHT | P01-11-08 | 0 | COVERED | نام کامل‌تر در MASTER: «آزمایشگاه جامع Linux Internals» |

### P02 — Boot Process

| Orig ID | موضوع رودمپ اصلی | ادعای قدیمی | نوع | ID(های) MASTER | فرزندان EXPANDED | پوشش | توضیح |
|---|---|---|---|---|---|---|---|
| O02-01 | BIOS | ⏳ | MATCH | P02-01-01 | 4 | COVERED |  |
| O02-02 | UEFI | ⏳ | MATCH | P02-01-02 | 4 | COVERED |  |
| O02-03 | GRUB | ⏳ | MATCH | P02-02-02 | 6 | COVERED |  |
| O02-04 | Linux Kernel Loading | ⏳ | MATCH | P02-03-01 | 6 | COVERED |  |
| O02-05 | initramfs | ⏳ | MATCH | P02-04-01 | 10 | COVERED |  |
| O02-06 | systemd | ⏳ | SEMANTIC | P02-05-03 | 6 | COVERED_SEMANTIC | در فاز Boot عنوان «systemd» به نقش آن به‌عنوان Init System اشاره دارد؛ معادل مستقیم P02-05-03 است (PID 1، Init Process و ... زیرموضوع‌اند). |
| O02-07 | Targets | ⏳ | LIGHT | P02-06-01 | 1 | COVERED | نام کامل‌تر در MASTER: «systemd Targets» |
| O02-08 | Service Startup | ⏳ | MATCH | P02-06-03 | 2 | COVERED |  |

### P03 — Signals & Process Management

| Orig ID | موضوع رودمپ اصلی | ادعای قدیمی | نوع | ID(های) MASTER | فرزندان EXPANDED | پوشش | توضیح |
|---|---|---|---|---|---|---|---|
| O03-01 | Signalها | ⏳ | SEMANTIC | P03-01-01 | 13 | COVERED_SEMANTIC | «Signalها» جمع فارسی/کلی است؛ معادل مفهوم عمومی «Signal Concept». |
| O03-02 | Signal Handler | ⏳ | MATCH | P03-01-06 | 1 | COVERED |  |
| O03-03 | `kill` | ⏳ | MATCH | P03-02-01 | 3 | COVERED |  |
| O03-04 | `pkill` | ⏳ | MATCH | P03-02-02 | 0 | COVERED |  |
| O03-05 | `killall` | ⏳ | MATCH | P03-02-03 | 0 | COVERED |  |
| O03-06 | `nohup` | ⏳ | MATCH | P03-02-04 | 0 | COVERED |  |
| O03-07 | Job Control | ⏳ | MATCH | P03-03-02 | 4 | COVERED |  |
| O03-08 | Foreground / Background | ⏳ | SPLIT | P03-03-03، P03-03-04 | 3 | COVERED | موضوع ترکیبی در رودمپ اصلی؛ در MASTER به: «Foreground Process»، «Background Process» |
| O03-09 | Scheduler | ⏳ | MATCH | P03-04-01 | 1 | COVERED |  |
| O03-10 | nice / renice | ⏳ | SPLIT | P03-04-05، P03-04-06 | 1 | COVERED | موضوع ترکیبی در رودمپ اصلی؛ در MASTER به: «nice»، «renice» |
| O03-11 | CPU Scheduling | ⏳ | MATCH | P03-04-02 | 2 | COVERED |  |

### P04 — Users & Permissions

| Orig ID | موضوع رودمپ اصلی | ادعای قدیمی | نوع | ID(های) MASTER | فرزندان EXPANDED | پوشش | توضیح |
|---|---|---|---|---|---|---|---|
| O04-01 | User | ⏳ | MATCH | P04-01-01 | 14 | COVERED |  |
| O04-02 | Group | ⏳ | MATCH | P04-01-02 | 7 | COVERED |  |
| O04-03 | UID | ⏳ | MATCH | P04-01-03 | 5 | COVERED |  |
| O04-04 | GID | ⏳ | MATCH | P04-01-04 | 2 | COVERED |  |
| O04-05 | chmod | ⏳ | MATCH | P04-02-10 | 9 | COVERED |  |
| O04-06 | chown | ⏳ | MATCH | P04-02-11 | 4 | COVERED |  |
| O04-07 | umask | ⏳ | MATCH | P04-02-13 | 1 | COVERED |  |
| O04-08 | ACL | ⏳ | MATCH | P04-03-01 | 4 | COVERED |  |
| O04-09 | SUID | ⏳ | MATCH | P04-03-06 | 1 | COVERED |  |
| O04-10 | SGID | ⏳ | MATCH | P04-03-07 | 1 | COVERED |  |
| O04-11 | Sticky Bit | ⏳ | MATCH | P04-03-08 | 1 | COVERED |  |
| O04-12 | PAM | ⏳ | MATCH | P04-04-03 | 5 | COVERED |  |

### P05 — Package Management

| Orig ID | موضوع رودمپ اصلی | ادعای قدیمی | نوع | ID(های) MASTER | فرزندان EXPANDED | پوشش | توضیح |
|---|---|---|---|---|---|---|---|
| O05-01 | Repository | ⏳ | LIGHT | P05-01-04 | 5 | COVERED | نام کامل‌تر در MASTER: «Package Repository» |
| O05-02 | Package | ⏳ | MATCH | P05-01-01 | 9 | COVERED |  |
| O05-03 | Dependency | ⏳ | LIGHT | P05-01-06 | 1 | COVERED | نام کامل‌تر در MASTER: «Package Dependency» |
| O05-04 | APT | ⏳ | MATCH | P05-02-02 | 9 | COVERED |  |
| O05-05 | DPKG | ⏳ | MATCH | P05-02-03 | 4 | COVERED |  |
| O05-06 | Pacman | ⏳ | MATCH | P05-03-01 | 11 | COVERED |  |
| O05-07 | RPM | ⏳ | MATCH | P05-04-01 | 2 | COVERED |  |
| O05-08 | DNF | ⏳ | MATCH | P05-04-02 | 6 | COVERED |  |
| O05-09 | Build From Source | ⏳ | UMBRELLA | بخش P05-05 («Build From Source») | 9 | COVERED_BY_SECTION | کمبود محتوایی در سطح فهرست دیده نشد. نکتهٔ آموزشی: Uninstallation به وجود هدف uninstall در هر پروژه وابسته است. |

### P06 — systemd

| Orig ID | موضوع رودمپ اصلی | ادعای قدیمی | نوع | ID(های) MASTER | فرزندان EXPANDED | پوشش | توضیح |
|---|---|---|---|---|---|---|---|
| O06-01 | Unit | ⏳ | MATCH | P06-01-03 | 16 | COVERED |  |
| O06-02 | Service | ⏳ | LIGHT | P06-02-01 | 11 | COVERED | نام کامل‌تر در MASTER: «Service Unit» |
| O06-03 | Timer | ⏳ | LIGHT | P06-03-01 | 0 | COVERED | نام کامل‌تر در MASTER: «Timer Unit» |
| O06-04 | Target | ⏳ | LIGHT | P06-03-02 | 0 | COVERED | نام کامل‌تر در MASTER: «Target Unit» |
| O06-05 | Socket Activation | ⏳ | MATCH | P06-04-01 | 1 | COVERED |  |
| O06-06 | Journal | ⏳ | LIGHT | P06-04-09 | 0 | COVERED | نام کامل‌تر در MASTER: «Systemd Journal» |

### P07 — Logging & Monitoring

| Orig ID | موضوع رودمپ اصلی | ادعای قدیمی | نوع | ID(های) MASTER | فرزندان EXPANDED | پوشش | توضیح |
|---|---|---|---|---|---|---|---|
| O07-01 | `/var/log` | ⏳ | MATCH | P07-01-03 | 9 | COVERED |  |
| O07-02 | `journalctl` | ⏳ | MATCH | P07-01-13 | 5 | COVERED |  |
| O07-03 | `dmesg` | ⏳ | MATCH | P07-01-11 | 1 | COVERED |  |
| O07-04 | `top` | ⏳ | MATCH | P07-02-02 | 4 | COVERED |  |
| O07-05 | `htop` | ⏳ | MATCH | P07-02-03 | 1 | COVERED |  |
| O07-06 | `vmstat` | ⏳ | MATCH | P07-02-06 | 5 | COVERED |  |
| O07-07 | `iostat` | ⏳ | MATCH | P07-02-07 | 4 | COVERED |  |
| O07-08 | `free` | ⏳ | MATCH | P07-02-05 | 3 | COVERED |  |
| O07-09 | `uptime` | ⏳ | MATCH | P07-02-04 | 1 | COVERED |  |

### P08 — Networking

| Orig ID | موضوع رودمپ اصلی | ادعای قدیمی | نوع | ID(های) MASTER | فرزندان EXPANDED | پوشش | توضیح |
|---|---|---|---|---|---|---|---|
| O08-01 | OSI | ⏳ | LIGHT | P08-01-03 | 11 | COVERED | نام کامل‌تر در MASTER: «OSI Model» |
| O08-02 | TCP/IP | ⏳ | LIGHT | P08-01-11 | 4 | COVERED | نام کامل‌تر در MASTER: «TCP/IP Model» |
| O08-03 | IP Address | ⏳ | MATCH | P08-02-01 | 5 | COVERED |  |
| O08-04 | CIDR | ⏳ | MATCH | P08-02-08 | 3 | COVERED |  |
| O08-05 | Routing | ⏳ | MATCH | P08-02-14 | 4 | COVERED |  |
| O08-06 | ARP | ⏳ | MATCH | P08-02-13 | 1 | COVERED |  |
| O08-07 | DNS | ⏳ | MATCH | P08-04-01 | 5 | COVERED |  |
| O08-08 | Socket | ⏳ | MATCH | P08-03-07 | 4 | COVERED |  |
| O08-09 | TCP | ⏳ | MATCH | P08-03-01 | 3 | COVERED |  |
| O08-10 | UDP | ⏳ | MATCH | P08-03-02 | 1 | COVERED |  |
| O08-11 | SSH | ⏳ | MATCH | P08-04-06 | 3 | COVERED |  |
| O08-12 | Firewall | ⏳ | MATCH | P08-06-04 | 1 | COVERED |  |
| O08-13 | `ip` | ⏳ | MATCH | P08-05-01 | 6 | COVERED |  |
| O08-14 | `ss` | ⏳ | MATCH | P08-05-05 | 3 | COVERED |  |
| O08-15 | `ping` | ⏳ | MATCH | P08-05-06 | 3 | COVERED |  |
| O08-16 | `tcpdump` | ⏳ | MATCH | P08-05-15 | 1 | COVERED |  |

### P09 — Storage

| Orig ID | موضوع رودمپ اصلی | ادعای قدیمی | نوع | ID(های) MASTER | فرزندان EXPANDED | پوشش | توضیح |
|---|---|---|---|---|---|---|---|
| O09-01 | HDD / SSD | ⏳ | SPLIT | P09-01-02، P09-01-03 | 7 | COVERED | موضوع ترکیبی در رودمپ اصلی؛ در MASTER به: «HDD»، «SSD» |
| O09-02 | Partition | ⏳ | MATCH | P09-02-01 | 8 | COVERED |  |
| O09-03 | GPT / MBR | ⏳ | SPLIT | P09-02-03، P09-02-04 | 4 | COVERED | موضوع ترکیبی در رودمپ اصلی؛ در MASTER به: «MBR»، «GPT» |
| O09-04 | Mount | ⏳ | MATCH | P09-03-01 | 7 | COVERED |  |
| O09-05 | Swap | ⏳ | LIGHT | P09-04-01 | 7 | COVERED | نام کامل‌تر در MASTER: «Swap Space» |
| O09-06 | LVM | ⏳ | SEMANTIC | P09-05-01 | 12 | COVERED_SEMANTIC | LVM = گسترش اختصار «Logical Volume Management». |
| O09-07 | RAID | ⏳ | LIGHT | P09-06-01 | 8 | COVERED | نام کامل‌تر در MASTER: «RAID Fundamentals» |
| O09-08 | ext4 | ⏳ | MATCH | P09-07-02 | 8 | COVERED |  |
| O09-09 | xfs | ⏳ | MATCH | P09-07-03 | 8 | COVERED |  |
| O09-10 | btrfs | ⏳ | MATCH | P09-07-04 | 8 | COVERED |  |

### P10 — Bash & Shell Scripting

| Orig ID | موضوع رودمپ اصلی | ادعای قدیمی | نوع | ID(های) MASTER | فرزندان EXPANDED | پوشش | توضیح |
|---|---|---|---|---|---|---|---|
| O10-01 | Bash | ⏳ | MATCH | P10-01-02 | 10 | COVERED |  |
| O10-02 | Variables | ⏳ | MATCH | P10-02-01 | 10 | COVERED |  |
| O10-03 | Expansion | ⏳ | UMBRELLA | بخش P10-03 («Expansion») | 6 | COVERED_BY_SECTION | کامل. Filename Expansion در P10-04-05 است؛ ارجاع لازم. |
| O10-04 | Quoting | ⏳ | UMBRELLA | بخش P10-04 («Quoting & Globbing») | 10 | COVERED_BY_SECTION | کامل. |
| O10-05 | Globbing | ⏳ | MATCH | P10-04-06 | 5 | COVERED |  |
| O10-06 | Functions | ⏳ | MATCH | P10-05-01 | 10 | COVERED |  |
| O10-07 | Condition | ⏳ | LIGHT | P10-06-01 | 10 | COVERED | نام کامل‌تر در MASTER: «Conditions» |
| O10-08 | Loop | ⏳ | UMBRELLA | بخش P10-07 («Loops») | 6 | COVERED_BY_SECTION | کامل. |
| O10-09 | Script | ⏳ | UMBRELLA | بخش P10-08 («Shell Scripting») | 10 | COVERED_BY_SECTION | کامل. |
| O10-10 | Cron | ⏳ | MATCH | P10-09-01 | 4 | COVERED |  |

### P11 — LPIC-1 Review

| Orig ID | موضوع رودمپ اصلی | ادعای قدیمی | نوع | ID(های) MASTER | فرزندان EXPANDED | پوشش | توضیح |
|---|---|---|---|---|---|---|---|
| O11-01 | مرور تمام مباحث | ⏳ | UMBRELLA | بخش P11-01 («Review») | 11 | COVERED_BY_SECTION | همهٔ فازهای ۱ تا ۱۰ پوشش داده شده‌اند. دو ابهام نام‌گذاری: «مرور Logging» عبارت Monitoring از فاز ۷ را ندارد و «مرور Process Management» عبارت Signals از فاز ۳ را ندارد (جزئیات در بخش ۶). |
| O11-02 | تست‌های LPIC | ⏳ | SEMANTIC | P11-02-03 | 5 | COVERED_SEMANTIC | «تست‌های LPIC» ترجمهٔ فارسی «LPIC Practice Tests». |
| O11-03 | سناریوهای عملی | ⏳ | UMBRELLA | بخش P11-03 («Practical Scenarios») | 8 | COVERED_WITH_OBSERVATION | رودمپ اصلی فهرست سناریوها را مشخص نکرده، پس کمبودی نسبت به آن نیست؛ اما نسبت به P11-01 سناریو برای systemd، Logging & Monitoring و Internals وجود ندارد (تصمیم مالک). |

### P12 — Linux Administration

| Orig ID | موضوع رودمپ اصلی | ادعای قدیمی | نوع | ID(های) MASTER | فرزندان EXPANDED | پوشش | توضیح |
|---|---|---|---|---|---|---|---|
| O12-01 | مدیریت کاربران | ⏳ | SEMANTIC | P12-01-03 | 1 | COVERED_SEMANTIC | «مدیریت کاربران» ترجمهٔ فارسی «User Administration»؛ محتوای عملیاتی عمدتاً در P04-01 است (خطر هم‌پوشانی؛ بخش ۴). |
| O12-02 | مدیریت سرویس‌ها | ⏳ | SEMANTIC | P12-01-05 | 6 | COVERED_SEMANTIC | «مدیریت سرویس‌ها» ترجمهٔ «Service Administration»؛ عنوان بخش P12-02 («Service Management») تقریباً هم‌نام است (هم‌پوشانی نام‌ها؛ بخش ۴). |
| O12-03 | Backup | ⏳ | LIGHT | P12-03-01 | 8 | COVERED | نام کامل‌تر در MASTER: «Backup Fundamentals» |
| O12-04 | Recovery | ⏳ | LIGHT | P12-04-01 | 6 | COVERED | نام کامل‌تر در MASTER: «Recovery Fundamentals» |
| O12-05 | Troubleshooting | ⏳ | UMBRELLA | بخش P12-05 («Troubleshooting») | 9 | COVERED_BY_SECTION | کامل؛ هم‌پوشانی با P02-06-05، P07-03، P08-06-09 و P12-02-05 (بخش ۵). |
| O12-06 | Performance Tuning | ⏳ | UMBRELLA | بخش P12-06 («Performance Tuning») | 8 | COVERED_WITH_OBSERVATION | تنها P12-06-07 به‌صراحت «بهینه‌سازی/Tuning» است؛ بقیه تحلیل‌اند. خطر: حجم Tuning واقعی در Phase Planning کم‌نمایی شود. موضوع جدید پیشنهاد نمی‌شود؛ فقط ثبت عمق مورد انتظار. |

### P13 — DevOps Linux

| Orig ID | موضوع رودمپ اصلی | ادعای قدیمی | نوع | ID(های) MASTER | فرزندان EXPANDED | پوشش | توضیح |
|---|---|---|---|---|---|---|---|
| O13-01 | cgroups | ⏳ | LIGHT | P13-01-04 | 7 | COVERED | نام کامل‌تر در MASTER: «cgroups Fundamentals» |
| O13-02 | Namespaces | ⏳ | LIGHT | P13-01-05 | 8 | COVERED | نام کامل‌تر در MASTER: «Linux Namespaces» |
| O13-03 | Docker | ⏳ | UMBRELLA | بخش P13-03 («Docker») | 23 | COVERED_BY_SECTION | کامل؛ هم‌پوشانی مفهومی با P13-02 و P13-05. |
| O13-04 | Container Runtime | ⏳ | MATCH | P13-02-04 | 12 | COVERED |  |
| O13-05 | Kubernetes Foundations | ⏳ | SEMANTIC | P13-06-01 | 23 | COVERED_SEMANTIC | «Foundations» ≈ «Fundamentals»؛ عنوان بخش P13-06 «Kubernetes Foundations» عیناً با رودمپ اصلی یکی است. |

### P14 — Linux Security

| Orig ID | موضوع رودمپ اصلی | ادعای قدیمی | نوع | ID(های) MASTER | فرزندان EXPANDED | پوشش | توضیح |
|---|---|---|---|---|---|---|---|
| O14-01 | SSH Hardening | ⏳ | MATCH | P14-01-06 | 8 | COVERED |  |
| O14-02 | SELinux / AppArmor | ⏳ | SPLIT | P14-02-03، P14-02-09 | 10 | COVERED | موضوع ترکیبی در رودمپ اصلی؛ در MASTER به: «SELinux»، «AppArmor» |
| O14-03 | Audit | ⏳ | SEMANTIC | P14-04-01 | 6 | COVERED_SEMANTIC | «Audit» (مفهوم/سامانه) ≈ «Linux Auditing». |
| O14-04 | Capabilities | ⏳ | LIGHT | P14-03-01 | 9 | COVERED | نام کامل‌تر در MASTER: «Linux Capabilities» |
| O14-05 | Firewall پیشرفته | ⏳ | UMBRELLA | بخش P14-05 («Firewall») | 11 | COVERED_WITH_OBSERVATION | قید «پیشرفته» در رودمپ اصلی تعریف نشده است. مواردی مانند connection tracking/NAT و frontendهایی مثل firewalld/ufw در فهرست نیستند؛ این‌ها کمبود مستند نسبت به رودمپ اصلی نیستند، فقط پرسش دامنه برای مالک‌اند. |
| O14-06 | Hardening | ⏳ | UMBRELLA | بخش P14-06 («System Hardening») | 10 | COVERED_BY_SECTION | کامل؛ هم‌پوشانی P14-06-10 با P14-04 و P14-06-06 با P04. |

### P15 — Advanced Linux

| Orig ID | موضوع رودمپ اصلی | ادعای قدیمی | نوع | ID(های) MASTER | فرزندان EXPANDED | پوشش | توضیح |
|---|---|---|---|---|---|---|---|
| O15-01 | Kernel Modules | ⏳ | SEMANTIC | P15-01-01 | 13 | COVERED_SEMANTIC | «Kernel Modules» ≈ «Kernel Module Fundamentals» (مفرد/مقدمه)؛ بخش P15-01 هم‌نام است. |
| O15-02 | Kernel Compile | ⏳ | SEMANTIC | P15-02-06 | 11 | COVERED_SEMANTIC | «Compile» (فعل) ≈ «Compilation» (اسم)؛ عنوان بخش P15-02 «Kernel Compilation». |
| O15-03 | eBPF (مقدماتی) | ⏳ | SEMANTIC | P15-03-01 | 11 | COVERED_SEMANTIC | «eBPF (مقدماتی)» ≈ «eBPF Fundamentals»؛ قید «مقدماتی» در سطح موضوع حفظ نشده (بخش ۴: عمق). |
| O15-04 | Performance Analysis | ⏳ | LIGHT | P15-04-01 | 10 | COVERED | نام کامل‌تر در MASTER: «Performance Analysis Fundamentals» |
| O15-05 | Advanced Debugging | ⏳ | UMBRELLA | بخش P15-05 («Advanced Debugging») | 13 | COVERED_BY_SECTION | کامل. |

## ۴. موضوع‌های ناقص، ناروشن یا پرخطر

نتیجهٔ کلی: در سطح فهرست، **هیچ موضوعی از رودمپ اصلی MISSING نیست و هیچ‌کدام PARTIAL با کمبود مستند نیست.** موارد زیر پوشش مشروط یا ریسک‌اند، نه گم‌شدگی.

| # | شدت | شناسه‌ها | یافته | اقدام پیشنهادی (اعمال‌نشده) |
|---|---|---|---|---|
| F1 | متوسط | O05-09, O10-03, O10-04, O10-08, O10-09, O11-01, O11-03, O12-05, O12-06, O13-03, O14-05, O14-06, O15-05 | ۱۳ موضوع اصلی آیتم هم‌نام مستقل ندارند و فقط با بخش MASTER پوشش داده می‌شوند. هیچ آیتم CORE برایشان نیست. | D3: شناسهٔ بخش به‌عنوان Anchor-of-record ثبت شود؛ بدون آیتم یا ID جدید. |
| F2 | متوسط | O12-06 / P12-06 | Tuning فقط با P12-06-07 به‌صراحت دیده می‌شود. بقیهٔ بخش تحلیل است. P07-03 و P15-04 هم‌پوشانی دارند. | D10: عمق مورد انتظار در Phase Planning ثبت شود. |
| F3 | متوسط | O15-03 / P15-03 | رودمپ اصلی «eBPF (مقدماتی)» دارد، اما ۱۲ آیتم MASTER (Verifier، Helpers، Maps، XDP ...) عمق بیشتری القا می‌کنند. فقط P15-03-12 قید «مقدماتی» دارد. | D10: سقف عمق «مقدماتی» برای کل بخش ثبت شود. |
| F4 | پایین | O14-05 / P14-05 | «پیشرفته» در رودمپ اصلی تعریف نشده است. connection tracking/NAT و ابزارهای firewalld/ufw در فهرست نیستند. | D10: دامنهٔ «پیشرفته» توسط مالک روشن شود؛ هر افزودنی SUPPLEMENTARY خواهد بود. |
| F5 | پایین | O11-03 / P11-03 | ۸ سناریو دارد و برای systemd، Logging & Monitoring و Internals سناریو نیست، ولی P11-01 همه را مرور می‌کند. | D9: بدون تغییر یا افزودن SUPPLEMENTARY. |
| F6 | پایین | O11-01 / P11-01-05..08 | «مرور Process Management» عبارت Signals را ندارد (فاز ۳) و «مرور Logging» عبارت Monitoring را ندارد (فاز ۷). | D8: یادداشت دامنه، نه تغییر نام. |
| F7 | پایین | O12-01, O12-02 / P12-01 | P12-01-03 و P12-01-05 عنوان‌هایی بدون زیرموضوع‌اند و محتوا در P04-01 و P06-02 است. نام P12-01-05 با عنوان بخش P12-02 تقریباً یکی است. | D11: مرز محتوا و ارجاع تعریف شود. |
| F8 | پایین | P05-03-12, P05-03-13 | AUR و PKGBUILD مرز بین «مصرف بسته» و «بسته‌سازی» را جابه‌جا می‌کنند. | D2 (در فهرست SUPPLEMENTARY آمده). |
| F9 | اطلاعاتی | مقدمهٔ CURRICULUM_REGISTRY.md | جدول شناسه‌گذاری رجیستری برای موضوع جدید پیشوند `S` تعریف کرده است (`Pxx-yy-Szz`). اعمال آن روی ۲۷ موضوع موجود به تغییر شناسه می‌انجامد که ممنوع است. | D12: شناسه‌ها ثابت بمانند و SUPPLEMENTARY با ستون Class مشخص شود. پیشوند `S` فقط برای موضوع‌های جدید آینده. |
| F10 | اطلاعاتی | P01-07-12 | رودمپ اصلی هم هر دو مورد `TTY / PTY` و `Pseudo Terminal` را داشت و این هم‌پوشانی ارث رودمپ اصلی است. | D6 (بخش ۵.۳). |

## ۵. بازبینی معنایی تکرارها

برای هر عبارت تکراری (۲۴ عبارت، ۴۹ رخداد) سه پرسش بررسی شد: همان مفهوم است یا بافت متفاوت؟ مقدماتی است یا عمیق؟ چه هدف آموزشی‌ای نگه‌داشتنش را توجیه می‌کند؟ هیچ‌کدام خودکار حذف یا ادغام نشد.

### ۵.۱ کدهای حکم

| کد | معنا | توصیه |
|---|---|---|
| R1 | همان مفهوم، عمق یا زاویهٔ متفاوت | هر دو شناسه بماند؛ توضیح کامل فقط در «محل اصلی» و در رخداد دیگر خلاصه + ارجاع متقابل |
| R2 | مفهوم یا بافت متفاوت (هم‌نام) | هر دو بماند؛ یادداشت تمایز در Phase Planning |
| R3 | هم‌پوشانی بالا | تصمیم مالک لازم است (محل اصلی + ارجاع به جای تکرار) |

### ۵.۲ بازبینی هر عبارت

| # | عبارت | رخدادها (ID — طبقه — نقش) | حکم | محل اصلی پیشنهادی | توضیح و توجیه آموزشی |
|---|---|---|---|---|---|
| 1 | Shell | P01-02-06 — CORE — مقدماتی: جایگاه Shell در معماری (واسط کاربر با کرنل)<br>P10-01-01 — EXPANDED — عمیق: Shell به‌عنوان محیط و زبان کاری | R1 | P10-01-01 | هدف P01 فهم جایگاه، هدف P10 تسلط عملی. P10 نباید تعریف را از نو بنویسد. |
| 2 | Block | P01-05-04 — CORE — واحد تخصیص در File System<br>P09-01-08 — EXPANDED — واحد در لایهٔ دستگاه ذخیره‌سازی (کنار Sector) | R2 | — | دو معنای متفاوت (و یک معنای سوم در `Block Layer` در P01-10-04). یادداشت تمایز لازم است. |
| 3 | `SIGPIPE` | P01-06-17 — CORE — مقدماتی: در بافت Pipe و نوشتن روی Pipe بسته<br>P03-01-16 — EXPANDED — ورودی کاتالوگ Signal با رفتار پیش‌فرض | R1 | P01-06-17 | P03-01-16 فقط ورودی کوتاه و ارجاع باشد؛ تکرار توضیح مجاز نیست. |
| 4 | Block Device | P01-07-05 — CORE — مدل Device: Block در برابر Character (مقدماتی)<br>P09-01-06 — EXPANDED — کاربرد در ذخیره‌سازی: `/dev/sdX`، `lsblk` (عملی) | R1 | P01-07-05 | P09 به مدل P01 ارجاع می‌دهد و روی کاربرد ذخیره‌سازی تمرکز می‌کند. |
| 5 | Mount | P01-08-09 — CORE — سازوکار درونی VFS (کرنل)<br>P09-03-01 — CORE — مدیریتی: `mount`/`umount`/`fstab` | R1 | P01-08-09 (مکانیزم) و P09-03-01 (مدیریت) | محور تمایز مکانیزم/مدیریت است. رودمپ اصلی هم این تکرار را داشت (O01-70 و O09-04). |
| 6 | Mount Point | P01-08-10 — EXPANDED — مکانیزم در VFS<br>P09-03-02 — EXPANDED — استفاده در مدیریت | R1 | P01-08-10 | همانند `Mount`. |
| 7 | Kernel Parameters | P02-02-05 — EXPANDED — سمت Bootloader: تعریف و ویرایش<br>P02-03-03 — EXPANDED — سمت کرنل: پردازش و استفاده | R1 | هر دو (دو روی یک سکه) | دو جنبهٔ مکمل در بخش‌های مجاور. ارجاع متقابل کافی است. |
| 8 | PID 1 | P02-05-01 — EXPANDED — نقش PID 1 در بوت (مقدماتی)<br>P06-01-02 — EXPANDED — systemd به‌عنوان PID 1: مسئولیت‌ها (عمیق) | R1 | P06-01-02 (عمیق) | P02-05-02 `Init Process` هم هم‌معناست (بخش ۵.۳). |
| 9 | Service Startup | P02-06-03 — CORE — مرحلهٔ راه‌اندازی سرویس‌ها در بوت (CORE)<br>P12-02-02 — EXPANDED — جنبهٔ مدیریتی و پیکربندی (EXPANDED) | R1 | P02-06-03 | هدف دوم مدیریت عملی است نه تعریف. |
| 10 | Boot Troubleshooting | P02-06-05 — EXPANDED — شناخت نقاط شکست زنجیرهٔ بوت (مقدماتی)<br>P11-03-04 — EXPANDED — سناریوی آزمایشی LPIC (کاربردی)<br>P12-05-02 — EXPANDED — روش‌شناسی عیب‌یابی بوت (عمیق) | R3 | P12-05-02 | سه رخداد: بدون تعیین محل اصلی خطر تکرار سه‌باره وجود دارد. |
| 11 | Scheduler | P03-04-01 — CORE — زمان‌بند CPU کرنل<br>P13-06-06 — EXPANDED — kube-scheduler: انتساب Pod به Node | R2 | — | هم‌نام ولی مفهوم کاملاً متفاوت. |
| 12 | Group | P04-01-02 — CORE — هویت گروه (GID)<br>P04-02-06 — EXPANDED — کلاس Group در مدل rwx | R2 | — | یک مفهوم در دو نقش؛ P04-02-06 به P04-01-02 ارجاع بدهد. |
| 13 | Repository Configuration | P05-01-05 — EXPANDED — مفهوم عام<br>P05-04-04 — EXPANDED — مختص RPM/DNF (`.repo`) | R1 | P05-01-05 | نام P05-04-04 مختص RPM نیست. پیشنهاد: قید «(RPM/DNF)» فقط در یادداشت. معادل‌های APT (P05-02-04) و Pacman (P05-03-03) نام متفاوت دارند. |
| 14 | Package Cache | P05-01-13 — EXPANDED — مفهوم عام<br>P05-03-10 — EXPANDED — مختص Pacman | R1 | P05-01-13 | P05-03-10 فقط جزئیات Pacman را بگوید. |
| 15 | Make | P05-05-04 — EXPANDED — ابزار Make در ساخت از سورس<br>P15-02-05 — EXPANDED — Make/Kbuild در کامپایل کرنل (عمیق) | R1 | P05-05-04 | P15 فقط جنبهٔ کرنل را بگوید. |
| 16 | Unit Dependencies | P06-01-07 — EXPANDED — مفهوم وابستگی Unit (مقدماتی)<br>P06-04-02 — EXPANDED — Wants/Requires/After/Before (پیشرفته) | R3 | P06-04-02 | P06-01-08 `Unit Relationships` هم هم‌پوشان است (بخش ۵.۳)؛ تمایز «وابستگی» و «ارتباط» نامشخص است. |
| 17 | Log Analysis | P07-03-01 — EXPANDED — تحلیل لاگ با ابزار پایش<br>P12-05-09 — EXPANDED — تحلیل لاگ در روش‌شناسی عیب‌یابی | R1 | P07-03-01 | P12 به ابزارهای P07 ارجاع می‌دهد. |
| 18 | Packet Filtering | P08-06-05 — EXPANDED — مفهوم مقدماتی در مدیریت شبکه<br>P14-05-02 — EXPANDED — مفهوم در Firewall پیشرفته | R1 | P14-05-02 | P08 فقط مقدمه. |
| 19 | SSH Configuration | P08-06-07 — EXPANDED — پیکربندی پایهٔ SSH<br>P14-01-05 — EXPANDED — پیکربندی امن (مبنای Hardening) | R1 | P08-06-07 (پایه) | P14 روی گزینه‌های امنیتی تمرکز کند. |
| 20 | Network Troubleshooting | P08-06-09 — EXPANDED — عیب‌یابی با ابزار شبکه (مقدماتی)<br>P12-05-07 — EXPANDED — روش‌شناسی عیب‌یابی شبکه | R1 | P12-05-07 | P08 به‌صورت تمرین ابزار بماند. |
| 21 | Service Dependencies | P12-02-04 — EXPANDED — وابستگی سرویس systemd<br>P13-04-08 — SUPPLEMENTARY — `depends_on` و ترتیب سرویس در Compose | R2 | — | دو فناوری متفاوت. |
| 22 | Service Troubleshooting | P12-02-05 — EXPANDED — عیب‌یابی در بخش مدیریت سرویس<br>P12-05-08 — EXPANDED — عیب‌یابی سرویس در بخش Troubleshooting | R3 | P12-05-08 | قوی‌ترین هم‌پوشانی: هر دو در یک فاز و یک مفهوم‌اند. |
| 23 | OCI | P13-02-05 — EXPANDED — استاندارد OCI در معرفی کانتینر<br>P13-05-04 — EXPANDED — نقش OCI در Runtime | R1 | P13-02-05 | P13-02-06 `OCI Runtime Specification` هم هم‌پوشان است؛ P13-05-04 فقط جنبهٔ Runtime را بگوید. |
| 24 | Container Networking | P13-02-10 — EXPANDED — شبکهٔ کانتینر (مفهومی)<br>P13-06-21 — EXPANDED — شبکهٔ کانتینر در Kubernetes | R2 | — | P13-06-22 `Kubernetes Networking` و P13-03-17 `Docker Networks` هم‌ریشه‌اند. |

جمع احکام: R1 = 16، R2 = 5، R3 = 3.

### ۵.۳ تکرارهای معنایی که مقایسهٔ رشته‌ای نمی‌گیرد

هیچ‌کدام اصلاح نشده‌اند؛ فقط برای تصمیم مالک ثبت شده‌اند (D6).

| # | گروه | ID ها | یافته |
|---|---|---|---|
| SD1 | PTY ↔ Pseudo Terminal | P01-07-11، P01-07-12 | مفهوم یکسان (PTY مخفف Pseudo Terminal). رودمپ اصلی هم دو مورد جدا داشت. |
| SD2 | Physical/Volume Group/Logical Volume ↔ PV/VG/LV | P09-05-02، P09-05-03، P09-05-04، P09-05-05، P09-05-06، P09-05-07 | اختصار و عبارت کامل به‌صورت آیتم‌های جدا؛ دو برابرشدن بی‌فایدهٔ شناسه. |
| SD3 | PID 1 ↔ Init Process، systemd Initialization ↔ System Initialization | P02-05-01، P02-05-02، P02-05-03، P02-05-04 | مرز «PID 1» و «Init Process» و بین دو «Initialization» نامشخص است. |
| SD4 | Unit Dependencies ↔ Unit Relationships | P06-01-07، P06-01-08، P06-04-02 | سه آیتم برای یک خوشهٔ مفهومی. |
| SD5 | Systemd Journal ↔ Journal ↔ journalctl ↔ Persistent Journal | P06-04-09، P07-01-12، P07-01-13، P07-01-14 | Journal در دو فاز آمده و تقسیم مفهوم/ابزار روشن نیست. |
| SD6 | System Logs ↔ /var/log ↔ Log Files | P07-01-02، P07-01-03، P07-01-04 | سه آیتم هم‌پوشان در یک بخش. |
| SD7 | System Bottlenecks ↔ Bottleneck Analysis ↔ System Bottleneck Analysis | P07-03-06، P12-06-08، P15-04-06 | سه‌گانهٔ هم‌پوشان در سه فاز. |
| SD8 | Memory/CPU/I-O: Analysis ↔ Performance ↔ Profiling | P07-03-03، P07-03-04، P07-03-05، P12-06-02، P12-06-03، P12-06-05، P15-04-02، P15-04-03، P15-04-04 | تحلیل، بهینه‌سازی و پروفایل‌گیری یک منبع در سه فاز؛ هر کدام باید هدف متمایز داشته باشند. |
| SD9 | SSH Key Authentication ↔ SSH Authentication ↔ SSH Keys | P08-06-08، P14-01-02، P14-01-03 | هم‌پوشانی میان فاز ۸ و ۱۴. |
| SD10 | Firewall ↔ Firewall Fundamentals | P08-06-04، P14-05-01 | معرفی مقدماتی و عمیق Firewall؛ یادداشت مقدماتی/عمیق لازم است. |
| SD11 | User/Service/Package Administration ↔ بخش‌های فازهای قبل | P12-01-03، P12-01-04، P12-01-05، P12-01-06، P12-02-01 | عنوان‌های مدیریتی فاز ۱۲ بدون زیرموضوع‌اند و محتوا در P04، P05 و P06 است. |
| SD12 | Process Troubleshooting ↔ Process Analysis و ... | P12-05-04، P07-03-02، P12-05-05، P07-03-03 | عیب‌یابی در فاز ۱۲ و تحلیل در فاز ۷ همان ابزارها را به کار می‌برند. |
| SD13 | Container/Kubernetes/Docker Networking | P13-02-10، P13-03-17، P13-06-21، P13-06-22 | چهار آیتم شبکه در سه بخش. |
| SD14 | Resource Limits (cgroups ↔ Docker) | P13-01-14، P13-03-22 | Docker Resource Limits کاربرد cgroups است. |
| SD15 | Process Termination/Suspension/Resumption ↔ Signals | P03-02-05، P03-02-06، P03-02-07، P03-01-09، P03-01-13، P03-01-14 | عمل و Signal متناظرش (SIGTERM/SIGSTOP/SIGCONT). |
| SD16 | Job Control ↔ Terminal Job Control | P03-03-02، P03-03-10 | تمایز دو آیتم نامشخص. |
| SD17 | Linux Auditing ↔ System Activity Auditing ↔ Security Auditing | P14-04-01، P14-04-07، P14-06-10 | سه آیتم در دو بخش برای یک مفهوم. |
| SD18 | Advanced System Troubleshooting ↔ Troubleshooting؛ `dmesg` Analysis ↔ `dmesg` | P15-05-13، P12-05-01، P15-05-11، P07-01-11 | همپوشانی فاز ۱۵ با فازهای ۷ و ۱۲. |
| SD19 | Filesystem Fundamentals ↔ File System | P09-07-01، P01-05-01 | مقدمهٔ مفهومی در دو فاز. |
| SD20 | Container Isolation ↔ Process/Resource Isolation | P13-02-03، P13-01-01، P13-01-02 | ایزولاسیون در دو بخش. |

### ۵.۴ هم‌نام‌های با مفهوم متفاوت (Homonyms)

| عبارت | رخدادها | تمایز |
|---|---|---|
| Namespace | P13-01-05، P13-06-17 | Linux Namespace (ایزولاسیون کرنل) در برابر Kubernetes Namespace (مرز منطقی در API). مفهوم متفاوت و سطح‌های مختلف. |
| Scheduler | P03-04-01، P13-06-06 | زمان‌بند CPU در برابر kube-scheduler. |
| Service | P06-02-01، P13-04-04، P13-06-14 | systemd Service Unit، Compose Services، Kubernetes Service. |
| Volumes | P13-03-15، P13-04-06، P13-06-18 | Docker Volumes، Compose Volumes، Persistent Volume. |
| Block | P01-05-04، P01-07-05، P01-10-04، P09-01-08 | Block در File System، Block Device، Block Layer و Block در دستگاه. |
| Socket | P06-03-03، P06-04-01، P08-03-07 | Socket Unit/Activation در systemd در برابر Socket شبکه. |

## ۶. بازبینی ضمیمهٔ B (۱۳ نگاشت سطح بخش)

برای هر مورد نگاشت قبلی (سطح بخش) با شواهد در سطح آیتم بازبینی و نتیجه اعلام شد.

| # | Orig ID | موضوع | نتیجهٔ نگاشت | شواهد در سطح آیتم | حکم |
|---|---|---|---|---|---|
| 1 | O01-81 | نقشه ذهنی کل کرنل | نگاشت آیتم‌محور: P01-11-01 (SEMANTIC) | P01-11-01 نقشهٔ کلی است و P01-11-02 تا 07 شش رابطه را تفکیک می‌کنند (User/Kernel، Process/Memory، File System/VFS، Device/Driver، File I/O/Kernel، I/O Stack/Storage). | کمبودی نیست. **حل‌شده در سطح آیتم.** |
| 2 | O05-09 | Build From Source | Umbrella: P05-05 | نُه آیتم P05-05-01 تا 09 کل چرخهٔ ساخت و حذف را می‌پوشانند. | پوشش کامل در سطح فهرست؛ آیتم هم‌نام ندارد (D3). |
| 3 | O11-01 | مرور تمام مباحث | Umbrella: P11-01 | یازده آیتم فازهای ۱ تا ۱۰ را می‌پوشانند. Architecture و Internals هر دو به فاز ۱ می‌روند. | کامل، با دو ابهام نام (Logging ← Monitoring، Process Management ← Signals) (D8). |
| 4 | O11-02 | تست‌های LPIC | آیتم‌محور: P11-02-03 (SEMANTIC) | P11-02-01/02 ساختار آزمون‌های ۱۰۱ و ۱۰۲، P11-02-04/05 مرور دستور و پیکربندی، P11-02-06 تمرین عیب‌یابی. | کامل. تطبیق سرفصل‌های رسمی LPIC-1 با نسخهٔ فعلی آزمون در این مرحله بررسی نشده و باید قبل از Phase Planning فاز ۱۱ تأیید شود. |
| 5 | O11-03 | سناریوهای عملی | Umbrella: P11-03 | هشت سناریو (User، Permission، Package، Boot، Process، Networking، Storage، Shell). | پوشش دارد؛ عدم‌تقارن با P11-01 (D9). |
| 6 | O12-01 | مدیریت کاربران | آیتم‌محور: P12-01-03 (SEMANTIC) + P12-01-04 (EXPANDED) | P12-01-03 عنوان خالی از زیرموضوع است؛ محتوای عملیاتی P04-01-13..23 است. | پوشش در سطح عنوان؛ خطر هم‌پوشانی/ابهام مرز با P04 (D11). |
| 7 | O12-02 | مدیریت سرویس‌ها | آیتم‌محور: P12-01-05 (SEMANTIC) + بخش P12-02 (EXPANDED) | شش آیتم P12-02 زیرموضوع‌اند. نام «Service Administration» و «Service Management» تقریباً یکی است. | پوشش دارد؛ ابهام نام (D11). |
| 8 | O12-06 | Performance Tuning | Umbrella: P12-06 | هشت آیتم، که فقط P12-06-07 صریحاً بهینه‌سازی است. | پوشش با تحفظ؛ ریسک عمق (D10). |
| 9 | O13-05 | Kubernetes Foundations | آیتم‌محور: P13-06-01 (SEMANTIC) | ۲۳ آیتم دیگر P13-06-02 تا 24: Control Plane، Worker Node، API Server، Scheduler، Controller Manager، etcd، Kubelet، Kube-proxy، Pod، Deployment، ReplicaSet، Service، ConfigMap، Secret، Namespace، PV، PVC، Ingress، شبکه، ذخیره‌سازی و kubectl. | کامل. هم‌نام‌های Scheduler، Service و Namespace با مفاهیم Linux فرق دارند (بخش ۵.۴). |
| 10 | O14-05 | Firewall پیشرفته | Umbrella: P14-05 | یازده آیتم: Netfilter، iptables، nftables، Stateful/Stateless، Chains، Rules، Policies و Troubleshooting. | پوشش برای نام موضوع کافی است؛ تعریف «پیشرفته» ابهام دارد (D10). |
| 11 | O15-02 | Kernel Compile | آیتم‌محور: P15-02-06 (SEMANTIC) | دوازده آیتم از Kernel Source تا Rollback چرخهٔ کامل را می‌پوشانند. | کامل. |
| 12 | O15-03 | eBPF (مقدماتی) | آیتم‌محور: P15-03-01 (SEMANTIC) | دوازده آیتم شامل Verifier، Maps، Helpers، XDP. | موضوع پوشش دارد؛ **ریسک عمق** نسبت به «مقدماتی» (D10). |
| 13 | O15-05 | Advanced Debugging | Umbrella: P15-05 | سیزده آیتم: Panic، Oops، Crash/Core Dump، gdb، strace، ltrace، ftrace، trace-cmd و ... | کامل. |

خلاصه: ۷ مورد به آیتم مشخص رسید و ۶ مورد Umbrella ماند. هیچ‌کدام MISSING نیست و ۴ مورد (O11-03، O12-06، O14-05، O15-03) پوشش‌شان با تحفظ است.

## ۷. پیشرفت تاریخی (Legacy Progress)

- `ORIGINAL_ROADMAP.md`: ۵۹ مورد ✅ و ۱۳۹ مورد ⏳. همهٔ ✅ها در فاز ۱ هستند: بخش‌های ۱ تا ۶ و سه مورد اول بخش ۷.
- موقعیت اعلام‌شده: فاز ۱ ← Device Layer ← Character Device و Block Device.
- این ادعاها **تأییدنشده** باقی ماند و وضعیت هیچ موضوعی از `NOT_STARTED` تغییر نکرد.
- ۵۹ موضوع ✅ به 63 آیتم CORE در MASTER می‌رسند (بیش از ۵۹ چون موارد ترکیبی تفکیک شده‌اند).
- 12 آیتم EXPANDED به موضوع‌های ✅ وابسته‌اند، اما در رودمپ اصلی وجود نداشتند و **هیچ ادعای پیشرفتی ندارند:** P01-03-08 (`exec()`)، P01-03-11 (`wait()`)، P01-03-12 (`waitpid()`)، P01-04-01 (Physical Memory)، P01-04-05 (Virtual Address)، P01-04-06 (Physical Address)، P01-04-08 (Page Table)، P01-04-12 (BSS Segment)، P01-05-02 (File System Structure)، P01-05-10 (File System Boundaries)، P01-06-02 (File Descriptor Table)، P01-08-05 (`struct inode`).

پیشنهاد ثبت: ستون جداگانهٔ `Legacy Claim` (مقادیر `CLAIMED_UNVERIFIED` / `NONE`) در رجیستری، بدون اثر بر ستون Status.

## ۸. اصلاحات پیشنهادی (هیچ‌کدام اعمال نشده)

| # | پیشنهاد | اثر بر شناسه‌ها | تصمیم مرتبط |
|---|---|---|---|
| P1 | افزودن ستون‌های `Class`، `Anchor`، `Confidence` به رجیستری از روی `TOPIC_CLASSIFICATION_MATRIX.csv` | ندارد | D1 |
| P2 | افزودن ستون `Legacy Claim` و حفظ ادعای ✅ بدون تغییر Status | ندارد | D13 |
| P3 | ثبت شناسهٔ بخش به‌عنوان Anchor-of-record برای ۱۳ موضوع Umbrella | ندارد | D3 |
| P4 | افزودن ستون `Cross-Ref` برای ۲۴ عبارت تکراری و ۲۰ گروه نزدیک‌تکرار | ندارد | D5، D6 |
| P5 | افزودن ستون `Note` برای هم‌نام‌ها و تمایز مفهوم | ندارد | D7 |
| P6 | اصلاح بند شناسه‌گذاری مقدمهٔ رجیستری: پیشوند `S` فقط برای موضوع‌های جدید آینده | ندارد | D12 |
| P7 | اصلاح متن گزارش مرحلهٔ اول در `PROJECT_STATE.md` (برآورد ۶۹۳ و «۱۳ سطح بخش») با نتایج این ممیزی | ندارد | D1 |
| P8 | ثبت یادداشت‌های دامنه/عمق در `PROJECT_STATE.md` برای Phase Planning (eBPF، Tuning، Firewall، P11) | ندارد | D8، D9، D10 |

اگر هر پیشنهاد به حذف، ادغام یا تغییر نام موضوع منجر شود، فقط بعد از تأیید صریح قابل‌اجراست و هیچ‌کدام از موارد بالا چنین چیزی ندارد.

## ۹. تصمیم‌های نیازمند تأیید صریح مالک

برای هر مورد یکی از `APPROVE`، `REJECT` یا `MODIFY` کافی است.

- [ ] **D1** — پذیرش طبقه‌بندی سه‌سطحی و نتیجه: CORE 196، EXPANDED 668، SUPPLEMENTARY 27 (و ماتریس CSV) به‌عنوان مبنای رجیستری.
- [ ] **D2** — تصمیم دربارهٔ ۲۷ موضوع SUPPLEMENTARY (بخش ۲.۴): نگه‌داشتن در دامنه، تعویق یا بیرون‌گذاشتن از فازهای قفل‌شده. بزرگ‌ترین گروه Docker Compose (۱۱ آیتم) است. `PROJECT_CONTEXT.md` بند ۳ نسبت به جایگزینی مبانی Linux با ابزار DevOps هشدار می‌دهد.
- [ ] **D3** — روش ثبت ۱۳ موضوع Umbrella: (الف) شناسهٔ بخش به‌عنوان Anchor-of-record (پیشنهاد)، (ب) تعیین یک آیتم موجود به‌عنوان CORE، (ج) غیر از این.
- [ ] **D4** — بازبینی 113 طبقه‌بندی با اطمینان M (پیوست الف) یا تأیید یکجا.
- [ ] **D5** — سیاست تکرارها: تأیید احکام R1/R2/R3 و ارجاع متقابل به جای تکرار؛ و تصمیم محل اصلی برای ۳ مورد R3 (`Boot Troubleshooting`، `Unit Dependencies`، `Service Troubleshooting`).
- [ ] **D6** — سیاست ۲۰ گروه نزدیک‌تکرار (بخش ۵.۳): فقط ارجاع و یادداشت، یا بررسی موردی (به‌ویژه PV/VG/LV و PTY/Pseudo Terminal).
- [ ] **D7** — ثبت یادداشت تمایز برای هم‌نام‌ها (بخش ۵.۴).
- [ ] **D8** — ابهام نام در P11-01 («Logging» بدون Monitoring، «Process Management» بدون Signals): فقط یادداشت دامنه (پیشنهاد) یا تغییر نام.
- [ ] **D9** — عدم‌تقارن P11-03: بدون تغییر، یا افزودن سناریو به‌عنوان SUPPLEMENTARY.
- [ ] **D10** — ثبت سقف عمق/دامنه در Phase Planning: eBPF «مقدماتی»، تعریف «پیشرفته» در Firewall، و وزن Tuning در P12-06.
- [ ] **D11** — مرز محتوا و ارجاع میان P12-01/P12-02 و P04/P05/P06 (User/Service/Package Administration).
- [ ] **D12** — شناسه‌های ۲۷ موضوع SUPPLEMENTARY ثابت بمانند و با ستون Class مشخص شوند؛ پیشوند `S` فقط برای موضوع‌های جدید آینده.
- [ ] **D13** — پروتکل شواهد برای بازبینی ادعاهای ✅ قدیمی و نگه‌داشتن آن‌ها با برچسب `CLAIMED_UNVERIFIED` تا آن زمان.
- [ ] **D14** — اجازهٔ اعمال پیشنهادهای P1 تا P8 روی `CURRICULUM_REGISTRY.md` و `PROJECT_STATE.md` پس از تأیید موارد بالا (بدون تغییر شناسه).

تا تأیید صریح شما، هیچ فایلی تغییر نمی‌کند و Phase Planning شروع نمی‌شود.

## پیوست الف — موضوع‌های با اطمینان متوسط (M)

| ID | Topic | Class | Anchor/دلیل |
|---|---|---|---|
| P01-05-10 | File System Boundaries | EXPANDED | O01-33 (File System)؛ O01-41 (`mv` داخل و بین File Systemها) |
| P01-10-01 | I/O Architecture | EXPANDED | §O01-s10 «I/O Stack» |
| P01-02-01 | Operating System Architecture | EXPANDED | §O01-s2 «معماری لینوکس» |
| P02-05-03 | systemd Initialization | CORE | O02-06 (systemd) |
| P02-06-01 | systemd Targets | CORE | O02-07 (Targets) |
| P02-01-05 | Boot Device | EXPANDED | O02-01 (BIOS)؛ O02-02 (UEFI) |
| P02-05-01 | PID 1 | EXPANDED | O02-06 (systemd) |
| P02-05-02 | Init Process | EXPANDED | O02-06 (systemd) |
| P02-05-04 | System Initialization | EXPANDED | O02-06 (systemd) |
| P02-05-05 | Userspace Startup | EXPANDED | O02-06 (systemd) |
| P02-06-04 | Boot Sequence | EXPANDED | O02-08 (Service Startup)؛ O02-06 (systemd) |
| P02-06-05 | Boot Troubleshooting | EXPANDED | O02-03 (GRUB)؛ O02-05 (initramfs)؛ O02-06 (systemd)؛ O02-08 (Service Startup) |
| P02-06-06 | Boot Time Analysis | SUPPLEMENTARY | تحلیل زمان بوت ابزار/مهارت جدید است و در رودمپ اصلی نیست |
| P03-01-01 | Signal Concept | CORE | O03-01 (Signalها) |
| P03-02-05 | Process Termination | EXPANDED | O03-03 (`kill`) |
| P03-02-06 | Process Suspension | EXPANDED | O03-03 (`kill`) |
| P03-02-07 | Process Resumption | EXPANDED | O03-03 (`kill`) |
| P04-01-22 | `su` | EXPANDED | O04-01 (User) |
| P04-01-23 | `sudo` | EXPANDED | O04-01 (User) |
| P04-03-09 | Special Permissions | EXPANDED | O04-09 (SUID)؛ O04-10 (SGID)؛ O04-11 (Sticky Bit) |
| P04-04-01 | Authentication | EXPANDED | O04-12 (PAM) |
| P04-04-02 | Authorization | EXPANDED | O04-12 (PAM) |
| P04-04-04 | PAM Configuration | EXPANDED | O04-12 (PAM) |
| P04-04-05 | PAM Modules | EXPANDED | O04-12 (PAM) |
| P04-04-06 | Login Authentication | EXPANDED | O04-12 (PAM) |
| P05-01-04 | Package Repository | CORE | O05-01 (Repository) |
| P05-01-06 | Package Dependency | CORE | O05-03 (Dependency) |
| P05-03-12 | AUR | SUPPLEMENTARY | AUR/PKGBUILD اکوسیستم تألیف و توزیع بستهٔ جامعه‌ای است و فراتر از مصرف بسته در رودمپ اصلی |
| P05-03-13 | PKGBUILD | SUPPLEMENTARY | AUR/PKGBUILD اکوسیستم تألیف و توزیع بستهٔ جامعه‌ای است و فراتر از مصرف بسته در رودمپ اصلی |
| P05-03-14 | Build Tools | EXPANDED | O05-09 (Build From Source)؛ O05-06 (Pacman) |
| P06-02-01 | Service Unit | CORE | O06-02 (Service) |
| P06-03-01 | Timer Unit | CORE | O06-03 (Timer) |
| P06-03-02 | Target Unit | CORE | O06-04 (Target) |
| P06-04-09 | Systemd Journal | CORE | O06-06 (Journal) |
| P06-01-01 | systemd Architecture | EXPANDED | PT |
| P06-01-02 | PID 1 | EXPANDED | PT |
| P06-04-08 | Systemd Environment | EXPANDED | O06-01 (Unit) |
| P06-04-10 | `systemd-analyze` | SUPPLEMENTARY | systemd-analyze ابزار تحلیل عملکرد بوت است و در رودمپ اصلی نیامده |
| P06-04-11 | `systemd-analyze blame` | SUPPLEMENTARY | systemd-analyze ابزار تحلیل عملکرد بوت است و در رودمپ اصلی نیامده |
| P06-04-12 | `systemd-analyze critical-chain` | SUPPLEMENTARY | systemd-analyze ابزار تحلیل عملکرد بوت است و در رودمپ اصلی نیامده |
| P07-01-07 | rsyslog | EXPANDED | O07-01 (`/var/log`) |
| P07-01-08 | syslog | EXPANDED | O07-01 (`/var/log`) |
| P07-02-01 | System Monitoring Fundamentals | EXPANDED | PT |
| P07-02-12 | Resource Utilization | EXPANDED | O07-04 (`top`)؛ O07-08 (`free`)؛ O07-06 (`vmstat`)؛ O07-07 (`iostat`) |
| P07-03-01 | Log Analysis | EXPANDED | O07-01 (`/var/log`)؛ O07-02 (`journalctl`) |
| P07-03-02 | Process Analysis | EXPANDED | O07-04 (`top`)؛ O07-05 (`htop`) |
| P07-03-03 | Memory Analysis | EXPANDED | O07-08 (`free`)؛ O07-06 (`vmstat`) |
| P07-03-04 | CPU Analysis | EXPANDED | O07-04 (`top`)؛ O07-06 (`vmstat`) |
| P07-03-05 | I/O Analysis | EXPANDED | O07-07 (`iostat`)؛ O07-06 (`vmstat`) |
| P07-03-06 | System Bottlenecks | EXPANDED | O07-06 (`vmstat`)؛ O07-07 (`iostat`) |
| P08-01-03 | OSI Model | CORE | O08-01 (OSI) |
| P08-01-11 | TCP/IP Model | CORE | O08-02 (TCP/IP) |
| P08-01-01 | Computer Networking | EXPANDED | O08-01 (OSI)؛ O08-02 (TCP/IP) |
| P08-01-02 | Network Architecture | EXPANDED | O08-01 (OSI)؛ O08-02 (TCP/IP) |
| P08-04-09 | SFTP | EXPANDED | O08-11 (SSH) |
| P08-04-05 | HTTPS | SUPPLEMENTARY | HTTPS (HTTP+TLS) پروتکل/موضوع جدید است |
| P08-05-07 | `traceroute` | EXPANDED | O08-15 (`ping`) |
| P08-05-08 | `tracepath` | EXPANDED | O08-15 (`ping`) |
| P08-05-13 | `curl` | SUPPLEMENTARY | curl/wget ابزار جدید کلاینت HTTP برای دانلود/تست اند و در رودمپ اصلی نیستند |
| P08-05-14 | `wget` | SUPPLEMENTARY | curl/wget ابزار جدید کلاینت HTTP برای دانلود/تست اند و در رودمپ اصلی نیستند |
| P08-06-01 | Network Interface | EXPANDED | O08-13 (`ip`) |
| P08-06-02 | Network Configuration | EXPANDED | O08-13 (`ip`) |
| P08-06-03 | NetworkManager | SUPPLEMENTARY | NetworkManager ابزار/سرویس جدید مدیریت شبکه است |
| P08-06-06 | Port Management | EXPANDED | O08-08 (Socket)؛ O08-14 (`ss`) |
| P08-06-09 | Network Troubleshooting | EXPANDED | O08-15 (`ping`)؛ O08-13 (`ip`)؛ O08-14 (`ss`)؛ O08-16 (`tcpdump`) |
| P09-04-01 | Swap Space | CORE | O09-05 (Swap) |
| P09-05-01 | Logical Volume Management | CORE | O09-06 (LVM) |
| P09-06-01 | RAID Fundamentals | CORE | O09-07 (RAID) |
| P09-01-01 | Storage Architecture | EXPANDED | O09-01 (HDD / SSD) |
| P09-01-10 | Device Identification | EXPANDED | O09-02 (Partition) |
| P09-02-13 | `lsblk` | EXPANDED | O09-02 (Partition) |
| P09-02-14 | `blkid` | EXPANDED | O09-02 (Partition) |
| P09-07-01 | Filesystem Fundamentals | EXPANDED | O09-08 (ext4)؛ O09-09 (xfs)؛ O09-10 (btrfs) |
| P10-06-01 | Conditions | CORE | O10-07 (Condition) |
| P11-02-04 | Command Review | EXPANDED | O11-01 (مرور تمام مباحث)؛ O11-02 (تست‌های LPIC) |
| P11-02-05 | Configuration Review | EXPANDED | O11-01 (مرور تمام مباحث)؛ O11-02 (تست‌های LPIC) |
| P11-02-06 | Troubleshooting Exercises | EXPANDED | O11-02 (تست‌های LPIC)؛ O11-03 (سناریوهای عملی) |
| P12-01-05 | Service Administration | CORE | O12-02 (مدیریت سرویس‌ها) |
| P12-03-01 | Backup Fundamentals | CORE | O12-03 (Backup) |
| P12-04-01 | Recovery Fundamentals | CORE | O12-04 (Recovery) |
| P12-01-01 | Linux Administration Fundamentals | EXPANDED | PT |
| P12-01-02 | System Configuration | SUPPLEMENTARY | موضوع عمومی مدیریت سیستم که در فهرست رودمپ اصلی فاز ۱۲ نیست (هم‌پوشانی با فازهای قبلی) |
| P12-01-06 | Package Administration | SUPPLEMENTARY | موضوع عمومی مدیریت سیستم که در فهرست رودمپ اصلی فاز ۱۲ نیست (هم‌پوشانی با فازهای قبلی) |
| P12-01-07 | System Maintenance | SUPPLEMENTARY | موضوع عمومی مدیریت سیستم که در فهرست رودمپ اصلی فاز ۱۲ نیست (هم‌پوشانی با فازهای قبلی) |
| P12-02-01 | Service Configuration | EXPANDED | O12-02 (مدیریت سرویس‌ها) |
| P12-02-02 | Service Startup | EXPANDED | O12-02 (مدیریت سرویس‌ها) |
| P12-02-03 | Service Shutdown | EXPANDED | O12-02 (مدیریت سرویس‌ها) |
| P12-02-04 | Service Dependencies | EXPANDED | O12-02 (مدیریت سرویس‌ها) |
| P12-02-05 | Service Troubleshooting | EXPANDED | O12-02 (مدیریت سرویس‌ها) |
| P12-02-06 | Custom systemd Services | EXPANDED | O12-02 (مدیریت سرویس‌ها) |
| P13-02-01 | Container Fundamentals | EXPANDED | O13-03 (Docker)؛ O13-04 (Container Runtime) |
| P13-02-02 | Container Architecture | EXPANDED | O13-03 (Docker)؛ O13-04 (Container Runtime) |
| P13-02-03 | Container Isolation | EXPANDED | O13-03 (Docker)؛ O13-04 (Container Runtime) |
| P13-02-07 | Container Images | EXPANDED | O13-03 (Docker) |
| P13-02-08 | Container Layers | EXPANDED | O13-03 (Docker) |
| P13-02-09 | Container Filesystems | EXPANDED | O13-03 (Docker) |
| P13-02-10 | Container Networking | EXPANDED | O13-03 (Docker) |
| P13-02-11 | Container Storage | EXPANDED | O13-03 (Docker) |
| P13-04-01 | Docker Compose | SUPPLEMENTARY | Docker Compose ابزار جداگانه (چندکانتینری/YAML) و در رودمپ اصلی نیست |
| P13-04-02 | Compose Architecture | SUPPLEMENTARY | Docker Compose ابزار جداگانه (چندکانتینری/YAML) و در رودمپ اصلی نیست |
| P13-04-03 | Compose YAML | SUPPLEMENTARY | Docker Compose ابزار جداگانه (چندکانتینری/YAML) و در رودمپ اصلی نیست |
| P13-04-04 | Services | SUPPLEMENTARY | Docker Compose ابزار جداگانه (چندکانتینری/YAML) و در رودمپ اصلی نیست |
| P13-04-05 | Networks | SUPPLEMENTARY | Docker Compose ابزار جداگانه (چندکانتینری/YAML) و در رودمپ اصلی نیست |
| P13-04-06 | Volumes | SUPPLEMENTARY | Docker Compose ابزار جداگانه (چندکانتینری/YAML) و در رودمپ اصلی نیست |
| P13-04-07 | Environment Configuration | SUPPLEMENTARY | Docker Compose ابزار جداگانه (چندکانتینری/YAML) و در رودمپ اصلی نیست |
| P13-04-08 | Service Dependencies | SUPPLEMENTARY | Docker Compose ابزار جداگانه (چندکانتینری/YAML) و در رودمپ اصلی نیست |
| P13-04-09 | Health Checks | SUPPLEMENTARY | Docker Compose ابزار جداگانه (چندکانتینری/YAML) و در رودمپ اصلی نیست |
| P13-04-10 | Multi-Container Applications | SUPPLEMENTARY | Docker Compose ابزار جداگانه (چندکانتینری/YAML) و در رودمپ اصلی نیست |
| P13-04-11 | Compose Lifecycle | SUPPLEMENTARY | Docker Compose ابزار جداگانه (چندکانتینری/YAML) و در رودمپ اصلی نیست |
| P14-01-01 | SSH Architecture | EXPANDED | O14-01 (SSH Hardening) |
| P14-02-01 | MAC | EXPANDED | O14-02 (SELinux / AppArmor) |
| P14-02-02 | DAC | EXPANDED | O14-02 (SELinux / AppArmor) |
| P15-04-01 | Performance Analysis Fundamentals | CORE | O15-04 (Performance Analysis) |
