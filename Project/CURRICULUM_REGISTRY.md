# CURRICULUM_REGISTRY.md

# Linux Engineering: Complete Study Series
## Curriculum Registry (رجیستری برنامهٔ درسی)

- **تاریخ ایجاد:** 2026-11-30
- **آخرین به‌روزرسانی:** 2026-12-03
- **وضعیت رجیستری (`REGISTRY_STATUS`):** `FINALIZED_PENDING_G3_APPROVAL`؛ اصلاحات مصوب DC-01 تا DC-15 اعمال شده و منتظر تأیید جدای مالک برای Gate 3 است
- **وضعیت قفل (`LOCK_STATE`):** `UNLOCKED`؛ قفل فقط با Gate 4 و تأیید جدای مالک ممکن است
- **وضعیت یادگیری موضوع‌ها:** همه `NOT_STARTED`؛ از `LOCK_STATE` جداست
- **هیچ محتوای آموزشی‌ای تولید نشده است.**

## ۱. سلسله‌مراتب و مسئولیت منابع (DC-01، گزینهٔ C)

| منبع | مسئولیت | هش SHA-256 |
|---|---|---|
| `ORIGINAL_ROADMAP.md` | مرجع دامنهٔ اصلی، 15 فاز و ترتیب اولیه | `b0120428358a85221f68e76a5edb24e42c6386093de495687ec14b59c04503e2` |
| `MASTER_CHECKLIST.md` | تفصیل موضوع‌های رودمپ اصلی و موضوع‌های توسعه‌یافته | `36dc59d9b92a2f592ceaeef1315530b7e3fb48ad8c95bf67eda70f44f662e5b4` |
| `TOPIC_CLASSIFICATION_MATRIX.csv` | مرجع طبقه‌بندی، Anchor و ارتباط موضوع‌ها (منبع حقیقت) | `4c5df49ffccc14c14a7fc88a3683b5586217adf68029b9b4382698e31114455b` |
| `TOPIC_CLASSIFICATION_MATRIX.md` | نسخهٔ خوانا همان ماتریس | `012778baae594224d8b16ae6a3c0e58502f8c74dc63e824e594fbbeb640fa7dd` |
| `CURRICULUM_REGISTRY.md` (همین سند) | مرجع شناسه‌ها، وضعیت یادگیری و وضعیت قفل؛ نسخهٔ بازتاب‌شدهٔ `Class` و `Anchor` ماتریس | هش در `PROJECT_STATE.md` ثبت می‌شود |
| `PROJECT_CONTEXT.md`، `LEARNING_STANDARDS.md` | زمینه و استانداردهای یادگیری | در `PROJECT_STATE.md` |
| `PROMPT_LIBRARY.md` | فرایندها و دستورالعمل‌های اجرایی | در `PROJECT_STATE.md` |

رجیستری باید با ماتریس هماهنگ بماند. ستون‌های `Class` و `Anchor` این سند عیناً از ماتریس گرفته شده‌اند و اگر هش ماتریس با هش بالا نخواند، رجیستری معتبر نیست. Project Instructions باید با این سلسله‌مراتب هماهنگ شوند (وضعیت: بخش «موارد باز» در `PROJECT_STATE.md`).

## ۲. قواعد شناسه‌گذاری (ID Scheme)

| سطح | قالب | مثال |
|---|---|---|
| فاز (Phase) | `Pxx` | `P01` |
| بخش (Section) | `Pxx-yy` | `P01-03` |
| موضوع (Topic) | `Pxx-yy-zz` | `P01-03-07` |
| موضوع پیشنهادیِ بیرون از MASTER | `Pxx-yy-Szz` | **فقط برای آینده و پس از تأیید مالک؛ هیچ مورد ثبت نشده** |

- شماره‌گذاری بر اساس **ترتیب دقیق** `MASTER_CHECKLIST.md` است و دائمی (permanent) است. هیچ شناسه‌ای تغییر نکرده است.
- شناسه هرگز دوباره استفاده یا جابه‌جا نمی‌شود. در صورت حذف یا ادغام مصوب، شناسه با وضعیت `RETIRED` باقی می‌ماند (تعریف در بخش ۳). تاکنون هیچ موضوعی `RETIRED` نشده است.
- عبارت موضوع‌ها دقیقاً مطابق متن چک‌لیست (Original checklist wording) نگه داشته شده است. نام بخش P01-09 در فایل منبع شامل entity های HTML (`&#x20;`) بود؛ فقط در عنوان بخش پاک‌سازی شد.
- `Class = SUPPLEMENTARY` فقط برای موضوع‌هایی است که **در MASTER هستند** و دامنهٔ رودمپ اصلی را گسترش می‌دهند؛ 27 موضوع فعلی شناسهٔ عادی دارند. موضوع‌های جدید **بیرون از MASTER** با وضعیت `PROPOSED_ADDITION` ثبت می‌شوند و فقط پس از تأیید مالک شناسهٔ `S` می‌گیرند (DC-07).
- `Class` از `Necessity` مستقل است و `LOCK_STATE` از وضعیت یادگیری جداست.

## ۳. وضعیت‌ها، فیلدها و اصطلاحات

| فیلد | مقادیر | توضیح |
|---|---|---|
| وضعیت یادگیری | `NOT_STARTED`، `PLANNED`، `IN_PROGRESS`، `WRITTEN`، `REVIEW_REQUIRED`، `AUDIT_PASSED`، `FINALIZED`، `RETIRED` | `RETIRED`: موضوعِ حذف/ادغام‌شدهٔ مصوب که شناسه‌اش محفوظ می‌ماند. هیچ تغییری بدون شواهد بازبینی‌شده مجاز نیست |
| `LOCK_STATE` | `UNLOCKED`، `LOCKED` | وضعیت قفل کل برنامهٔ درسی؛ مقدار فعلی `UNLOCKED` |
| `Class` | `CORE`، `EXPANDED`، `SUPPLEMENTARY` | CORE: آیتم MASTER مستقیماً نمایندهٔ یکی از موضوع‌های رودمپ اصلی است |
| `Necessity` | `REQUIRED_SUPPORT`، `RECOMMENDED`، `OPTIONAL` | فقط برای 27 موضوع SUPPLEMENTARY |
| `Legacy Claim` | `CLAIMED_UNVERIFIED`، `NONE` | ادعای ✅ قدیمی؛ بر وضعیت یادگیری اثری ندارد |
| `Anchor` | `ORIG:Oxx-yy`، `ORIGSEC:O01-Syy`، `PHASE:Pxx`، `MSEC:Pxx-yy` | `ORIG`: موضوع رودمپ اصلی. `ORIGSEC`: بخش رودمپ اصلی (فقط فاز ۱). `PHASE`: عنوان فاز؛ ضعیف‌ترین Anchor. `MSEC`: بخش MASTER به‌عنوان Anchor-of-record موضوع اصلیِ Umbrella |
| `RG` | `RG-01` تا `RG-44` | گروه تکرار؛ ضمیمهٔ A |

**پنج بُعد مستقل پوشش (DC-09).** برچسب‌های `COVERED*` حذف شدند:

| بُعد | مقادیر | روی چه چیزی |
|---|---|---|
| `map_type` | `MATCH`، `LIGHT`، `SEMANTIC`، `SPLIT`، `UMBRELLA` | موضوع رودمپ اصلی |
| `map_completeness` | `COMPLETE`، `PARTIAL`، `NOT_REPRESENTED` | موضوع رودمپ اصلی؛ آیا همهٔ جنبه‌های نام‌برده در متن اصلی آیتم دارند (فقط وجود در فهرست) |
| `class` | `CORE`، `EXPANDED`، `SUPPLEMENTARY` | آیتم MASTER |
| `confidence` | `H`، `M` | طبقه‌بندی یا نگاشت |
| `scope_flag` | `NONE`، `DEPTH_RISK`، `DEPTH_EXCEEDS_SCOPE`، `SCOPE_UNDEFINED`، `BREADTH_ASYMMETRY`، `OVERLAP`، `NAMING_AMBIGUITY` (چندمقداری با `;`) | موضوع رودمپ اصلی |

پوشش در اینجا فقط یعنی وجود موضوع معادل در فهرست؛ هیچ محتوای آموزشی وجود ندارد و هیچ «پوشش محتوایی» ادعا نمی‌شود.

## ۴. خلاصهٔ آماری

| فاز | عنوان | Volume | بخش‌ها | موضوع‌ها | CORE | EXPANDED | SUPPLEMENTARY |
|---|---|---|---|---|---|---|---|
| P01 | Linux Internals | V01 | 11 | 113 | 88 | 25 | 0 |
| P02 | Boot Process | V02 | 6 | 39 | 7 | 31 | 1 |
| P03 | Signals & Process Management | V03 | 4 | 41 | 12 | 29 | 0 |
| P04 | Users & Permissions | V04 | 4 | 52 | 12 | 40 | 0 |
| P05 | Package Management | V05 | 5 | 61 | 8 | 51 | 2 |
| P06 | systemd | V06 | 4 | 39 | 6 | 30 | 3 |
| P07 | Logging & Monitoring | V07 | 3 | 34 | 9 | 25 | 0 |
| P08 | Networking | V08 | 6 | 73 | 16 | 50 | 7 |
| P09 | Storage | V09 | 7 | 73 | 11 | 62 | 0 |
| P10 | Bash & Shell Scripting | V10 | 9 | 81 | 6 | 75 | 0 |
| P11 | LPIC-1 Review | V11 | 3 | 25 | 1 | 24 | 0 |
| P12 | Linux Administration | V12 | 6 | 46 | 1 | 42 | 3 |
| P13 | DevOps Linux | V13 | 6 | 93 | 2 | 80 | 11 |
| P14 | Linux Security | V14 | 6 | 59 | 5 | 54 | 0 |
| P15 | Advanced Linux | V15 | 5 | 62 | 2 | 60 | 0 |
| **جمع** | | | **85** | **891** | **186** | **678** | **27** |

- موضوع‌های رودمپ اصلی: 198؛ نگاشت موضوعی: 175؛ Umbrella با Anchor-of-record بخش: 23
- اطمینان: `H` = 777، `M` = 114
- Supplementary: **27** (با `Necessity`: REQUIRED_SUPPORT 2، RECOMMENDED 10، OPTIONAL 15)
- ادعاهای قدیمی ✅: 59 (که به 63 آیتم CORE می‌رسد؛ ضمیمهٔ D)
- همهٔ موضوع‌ها: `NOT_STARTED`

## ۵. مرز پارس MASTER_CHECKLIST (DC-13)

`MASTER_CHECKLIST.md` بدون تغییر مانده و هش آن (`36dc59d9b92a2f592ceaeef1315530b7e3fb48ad8c95bf67eda70f44f662e5b4`) حفظ شده است. مرز پارس:

| بازهٔ خطوط | نقش |
|---|---|
| 14 تا 1194 | محتوای برنامهٔ درسی (به‌جز خط‌های زیر) |
| 1 تا 13 | غیرآموزشی: مقدمهٔ گفت‌وگومانند و عنوان سند |
| 19 | غیرآموزشی: عبارت «فاز فعلی ما» |
| 1195 به بعد | غیرآموزشی: بلوک پایان مسیر، آمار و توضیح اعتبار |

جزئیات راستی‌آزمایی‌شده: اولین عنوان فاز خط 17، اولین موضوع خط 23 و آخرین موضوع خط 1193 است. خط 15 (`## **Master Learning Checklist**`) هم عنوان سند است نه موضوع و در فهرست مرز مصوب نیامده بود؛ در این جدول به‌عنوان یادداشت ثبت می‌شود (OI-07).

## ۶. انحراف‌های ترتیب درون‌فازی (DC-02)

ترتیب موضوع‌های MASTER به‌عنوان ترتیب آموزشی پیشنهادی پذیرفته شده است. 11 وارونگی نسبت به `ORIGINAL_ROADMAP.md` ثبت می‌شود. ترتیب فازها و بخش‌های فاز ۱ حفظ شده و هیچ شناسه‌ای تغییر نکرده است.

| # | فاز | موضوع قبلی در ORIGINAL | جایگاه در MASTER | موضوع بعدی در ORIGINAL | جایگاه در MASTER |
|---|---|---|---|---|---|
| 1 | P03 | O03-10 nice / renice | P03-04-05 | O03-11 CPU Scheduling | P03-04-02 |
| 2 | P05 | O05-01 Repository | P05-01-04 | O05-02 Package | P05-01-01 |
| 3 | P07 | O07-02 `journalctl` | P07-01-13 | O07-03 `dmesg` | P07-01-11 |
| 4 | P07 | O07-07 `iostat` | P07-02-07 | O07-08 `free` | P07-02-05 |
| 5 | P07 | O07-08 `free` | P07-02-05 | O07-09 `uptime` | P07-02-04 |
| 6 | P08 | O08-05 Routing | P08-02-14 | O08-06 ARP | P08-02-13 |
| 7 | P08 | O08-07 DNS | P08-04-01 | O08-08 Socket | P08-03-07 |
| 8 | P08 | O08-08 Socket | P08-03-07 | O08-09 TCP | P08-03-01 |
| 9 | P08 | O08-12 Firewall | P08-06-04 | O08-13 `ip` | P08-05-01 |
| 10 | P13 | O13-03 Docker | ابتدای بخش P13-03 | O13-04 Container Runtime | P13-02-04 |
| 11 | P14 | O14-03 Audit | P14-04-01 | O14-04 Capabilities | P14-03-01 |

## ۷. رجیستری کامل

ستون‌های `Class` و `Anchor` از ماتریس بازتاب شده‌اند. `Necessity` فقط برای SUPPLEMENTARY، `Legacy` یعنی `Legacy Claim` و `RG` شناسهٔ گروه تکرار است. وضعیت همهٔ ردیف‌ها `NOT_STARTED` است.

### P01 — فاز ۱: Linux Internals

**Volume:** V01 — Linux Internals

#### P01-01 — تاریخچه و فلسفه Linux

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P01-01-01 | Unix | V01 | NOT_STARTED | CORE | ORIG:O01-01 | — | CLAIMED_UNVERIFIED | — |
| P01-01-02 | GNU | V01 | NOT_STARTED | CORE | ORIG:O01-02 | — | CLAIMED_UNVERIFIED | — |
| P01-01-03 | Linux Kernel | V01 | NOT_STARTED | CORE | ORIG:O01-03 | — | CLAIMED_UNVERIFIED | — |
| P01-01-04 | GNU/Linux | V01 | NOT_STARTED | CORE | ORIG:O01-04 | — | CLAIMED_UNVERIFIED | — |
| P01-01-05 | POSIX | V01 | NOT_STARTED | CORE | ORIG:O01-05 | — | CLAIMED_UNVERIFIED | — |
| P01-01-06 | Everything is a File | V01 | NOT_STARTED | CORE | ORIG:O01-06 | — | CLAIMED_UNVERIFIED | — |

#### P01-02 — معماری Linux

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P01-02-01 | Operating System Architecture | V01 | NOT_STARTED | EXPANDED | ORIGSEC:O01-S02 | — | NONE | — |
| P01-02-02 | User Space | V01 | NOT_STARTED | CORE | ORIG:O01-07 | — | CLAIMED_UNVERIFIED | — |
| P01-02-03 | Kernel Space | V01 | NOT_STARTED | CORE | ORIG:O01-08 | — | CLAIMED_UNVERIFIED | — |
| P01-02-04 | System Call | V01 | NOT_STARTED | CORE | ORIG:O01-09 | — | CLAIMED_UNVERIFIED | — |
| P01-02-05 | libc | V01 | NOT_STARTED | CORE | ORIG:O01-10 | — | CLAIMED_UNVERIFIED | — |
| P01-02-06 | Shell | V01 | NOT_STARTED | CORE | ORIG:O01-11 | — | CLAIMED_UNVERIFIED | RG-07 |
| P01-02-07 | Boot (مقدماتی) | V01 | NOT_STARTED | CORE | ORIG:O01-12 | — | CLAIMED_UNVERIFIED | — |

#### P01-03 — Process

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P01-03-01 | Program | V01 | NOT_STARTED | CORE | ORIG:O01-13 | — | CLAIMED_UNVERIFIED | — |
| P01-03-02 | Process | V01 | NOT_STARTED | CORE | ORIG:O01-14 | — | CLAIMED_UNVERIFIED | — |
| P01-03-03 | Thread | V01 | NOT_STARTED | CORE | ORIG:O01-15 | — | CLAIMED_UNVERIFIED | — |
| P01-03-04 | PID | V01 | NOT_STARTED | CORE | ORIG:O01-16 | — | CLAIMED_UNVERIFIED | — |
| P01-03-05 | PPID | V01 | NOT_STARTED | CORE | ORIG:O01-16 | — | CLAIMED_UNVERIFIED | — |
| P01-03-06 | Process Tree | V01 | NOT_STARTED | CORE | ORIG:O01-17 | — | CLAIMED_UNVERIFIED | — |
| P01-03-07 | `fork()` | V01 | NOT_STARTED | CORE | ORIG:O01-18 | — | CLAIMED_UNVERIFIED | — |
| P01-03-08 | `exec()` | V01 | NOT_STARTED | EXPANDED | ORIG:O01-19 | — | NONE | — |
| P01-03-09 | `execve()` | V01 | NOT_STARTED | CORE | ORIG:O01-19 | — | CLAIMED_UNVERIFIED | — |
| P01-03-10 | Wait | V01 | NOT_STARTED | CORE | ORIG:O01-20 | — | CLAIMED_UNVERIFIED | — |
| P01-03-11 | `wait()` | V01 | NOT_STARTED | EXPANDED | ORIG:O01-20 | — | NONE | — |
| P01-03-12 | `waitpid()` | V01 | NOT_STARTED | EXPANDED | ORIG:O01-20 | — | NONE | — |
| P01-03-13 | Zombie Process | V01 | NOT_STARTED | CORE | ORIG:O01-21 | — | CLAIMED_UNVERIFIED | — |
| P01-03-14 | Orphan Process | V01 | NOT_STARTED | CORE | ORIG:O01-22 | — | CLAIMED_UNVERIFIED | — |

#### P01-04 — Memory Management

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P01-04-01 | Physical Memory | V01 | NOT_STARTED | EXPANDED | ORIG:O01-23 | — | NONE | — |
| P01-04-02 | Virtual Memory | V01 | NOT_STARTED | CORE | ORIG:O01-23 | — | CLAIMED_UNVERIFIED | — |
| P01-04-03 | MMU | V01 | NOT_STARTED | CORE | ORIG:O01-24 | — | CLAIMED_UNVERIFIED | — |
| P01-04-04 | Address Space | V01 | NOT_STARTED | CORE | ORIG:O01-25 | — | CLAIMED_UNVERIFIED | — |
| P01-04-05 | Virtual Address | V01 | NOT_STARTED | EXPANDED | ORIG:O01-23 ; ORIG:O01-25 | — | NONE | — |
| P01-04-06 | Physical Address | V01 | NOT_STARTED | EXPANDED | ORIG:O01-23 ; ORIG:O01-25 | — | NONE | — |
| P01-04-07 | Memory Page | V01 | NOT_STARTED | CORE | ORIG:O01-26 | — | CLAIMED_UNVERIFIED | — |
| P01-04-08 | Page Table | V01 | NOT_STARTED | EXPANDED | ORIG:O01-26 ; ORIG:O01-24 | — | NONE | — |
| P01-04-09 | Stack | V01 | NOT_STARTED | CORE | ORIG:O01-27 | — | CLAIMED_UNVERIFIED | — |
| P01-04-10 | Heap | V01 | NOT_STARTED | CORE | ORIG:O01-28 | — | CLAIMED_UNVERIFIED | — |
| P01-04-11 | Data Segment | V01 | NOT_STARTED | CORE | ORIG:O01-29 | — | CLAIMED_UNVERIFIED | — |
| P01-04-12 | BSS Segment | V01 | NOT_STARTED | EXPANDED | ORIG:O01-29 | — | NONE | — |
| P01-04-13 | Text Segment | V01 | NOT_STARTED | CORE | ORIG:O01-30 | — | CLAIMED_UNVERIFIED | — |
| P01-04-14 | Segmentation Fault | V01 | NOT_STARTED | CORE | ORIG:O01-31 | — | CLAIMED_UNVERIFIED | — |
| P01-04-15 | `mmap()` | V01 | NOT_STARTED | CORE | ORIG:O01-32 | — | CLAIMED_UNVERIFIED | — |

#### P01-05 — File System

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P01-05-01 | File System | V01 | NOT_STARTED | CORE | ORIG:O01-33 | — | CLAIMED_UNVERIFIED | RG-43 |
| P01-05-02 | File System Structure | V01 | NOT_STARTED | EXPANDED | ORIG:O01-33 | — | NONE | — |
| P01-05-03 | Superblock | V01 | NOT_STARTED | CORE | ORIG:O01-34 | — | CLAIMED_UNVERIFIED | — |
| P01-05-04 | Block | V01 | NOT_STARTED | CORE | ORIG:O01-35 | — | CLAIMED_UNVERIFIED | RG-08 |
| P01-05-05 | Inode | V01 | NOT_STARTED | CORE | ORIG:O01-36 | — | CLAIMED_UNVERIFIED | — |
| P01-05-06 | Directory | V01 | NOT_STARTED | CORE | ORIG:O01-37 | — | CLAIMED_UNVERIFIED | — |
| P01-05-07 | Metadata | V01 | NOT_STARTED | CORE | ORIG:O01-38 | — | CLAIMED_UNVERIFIED | — |
| P01-05-08 | Hard Link | V01 | NOT_STARTED | CORE | ORIG:O01-39 | — | CLAIMED_UNVERIFIED | — |
| P01-05-09 | Symbolic Link | V01 | NOT_STARTED | CORE | ORIG:O01-40 | — | CLAIMED_UNVERIFIED | — |
| P01-05-10 | File System Boundaries | V01 | NOT_STARTED | EXPANDED | ORIG:O01-33 ; ORIG:O01-41 | — | NONE | — |
| P01-05-11 | `mv` داخل یک File System | V01 | NOT_STARTED | CORE | ORIG:O01-41 | — | CLAIMED_UNVERIFIED | — |
| P01-05-12 | `mv` بین دو File System | V01 | NOT_STARTED | CORE | ORIG:O01-41 | — | CLAIMED_UNVERIFIED | — |

#### P01-06 — File I/O

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P01-06-01 | File Descriptor | V01 | NOT_STARTED | CORE | ORIG:O01-42 | — | CLAIMED_UNVERIFIED | — |
| P01-06-02 | File Descriptor Table | V01 | NOT_STARTED | EXPANDED | ORIG:O01-42 | — | NONE | — |
| P01-06-03 | stdin | V01 | NOT_STARTED | CORE | ORIG:O01-43 | — | CLAIMED_UNVERIFIED | — |
| P01-06-04 | stdout | V01 | NOT_STARTED | CORE | ORIG:O01-43 | — | CLAIMED_UNVERIFIED | — |
| P01-06-05 | stderr | V01 | NOT_STARTED | CORE | ORIG:O01-43 | — | CLAIMED_UNVERIFIED | — |
| P01-06-06 | `open()` | V01 | NOT_STARTED | CORE | ORIG:O01-44 | — | CLAIMED_UNVERIFIED | — |
| P01-06-07 | `read()` | V01 | NOT_STARTED | CORE | ORIG:O01-45 | — | CLAIMED_UNVERIFIED | — |
| P01-06-08 | `write()` | V01 | NOT_STARTED | CORE | ORIG:O01-46 | — | CLAIMED_UNVERIFIED | — |
| P01-06-09 | `close()` | V01 | NOT_STARTED | CORE | ORIG:O01-47 | — | CLAIMED_UNVERIFIED | — |
| P01-06-10 | File Offset | V01 | NOT_STARTED | CORE | ORIG:O01-48 | — | CLAIMED_UNVERIFIED | — |
| P01-06-11 | `dup()` | V01 | NOT_STARTED | CORE | ORIG:O01-49 | — | CLAIMED_UNVERIFIED | — |
| P01-06-12 | `dup2()` | V01 | NOT_STARTED | CORE | ORIG:O01-50 | — | CLAIMED_UNVERIFIED | — |
| P01-06-13 | Redirection | V01 | NOT_STARTED | CORE | ORIG:O01-51 | — | CLAIMED_UNVERIFIED | — |
| P01-06-14 | Anonymous Pipe | V01 | NOT_STARTED | CORE | ORIG:O01-52 | — | CLAIMED_UNVERIFIED | — |
| P01-06-15 | Pipe Buffer | V01 | NOT_STARTED | CORE | ORIG:O01-53 | — | CLAIMED_UNVERIFIED | — |
| P01-06-16 | Blocking I/O | V01 | NOT_STARTED | CORE | ORIG:O01-54 | — | CLAIMED_UNVERIFIED | — |
| P01-06-17 | `SIGPIPE` | V01 | NOT_STARTED | CORE | ORIG:O01-55 | — | CLAIMED_UNVERIFIED | RG-09 |
| P01-06-18 | Named Pipe (FIFO) | V01 | NOT_STARTED | CORE | ORIG:O01-56 | — | CLAIMED_UNVERIFIED | — |

#### P01-07 — Device Layer

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P01-07-01 | Device Driver | V01 | NOT_STARTED | CORE | ORIG:O01-57 | — | CLAIMED_UNVERIFIED | — |
| P01-07-02 | `/dev` | V01 | NOT_STARTED | CORE | ORIG:O01-58 | — | CLAIMED_UNVERIFIED | — |
| P01-07-03 | `/dev/null` | V01 | NOT_STARTED | CORE | ORIG:O01-59 | — | CLAIMED_UNVERIFIED | — |
| P01-07-04 | Character Device | V01 | NOT_STARTED | CORE | ORIG:O01-60 | — | NONE | — |
| P01-07-05 | Block Device | V01 | NOT_STARTED | CORE | ORIG:O01-61 | — | NONE | RG-10 |
| P01-07-06 | Major Number | V01 | NOT_STARTED | CORE | ORIG:O01-62 | — | NONE | — |
| P01-07-07 | Minor Number | V01 | NOT_STARTED | CORE | ORIG:O01-62 | — | NONE | — |
| P01-07-08 | Device Number | V01 | NOT_STARTED | EXPANDED | ORIG:O01-62 | — | NONE | — |
| P01-07-09 | `mknod` | V01 | NOT_STARTED | CORE | ORIG:O01-63 | — | NONE | — |
| P01-07-10 | TTY | V01 | NOT_STARTED | CORE | ORIG:O01-64 | — | NONE | — |
| P01-07-11 | PTY | V01 | NOT_STARTED | CORE | ORIG:O01-64 | — | NONE | RG-04 |
| P01-07-12 | Pseudo Terminal | V01 | NOT_STARTED | CORE | ORIG:O01-65 | — | NONE | RG-04 |

#### P01-08 — Virtual File System (VFS)

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P01-08-01 | VFS | V01 | NOT_STARTED | CORE | ORIG:O01-66 | — | NONE | — |
| P01-08-02 | VFS Architecture | V01 | NOT_STARTED | EXPANDED | ORIG:O01-66 | — | NONE | — |
| P01-08-03 | File Operations | V01 | NOT_STARTED | CORE | ORIG:O01-67 | — | NONE | — |
| P01-08-04 | `struct file` | V01 | NOT_STARTED | EXPANDED | ORIG:O01-66 ; ORIG:O01-67 | — | NONE | — |
| P01-08-05 | `struct inode` | V01 | NOT_STARTED | EXPANDED | ORIG:O01-66 ; ORIG:O01-36 | — | NONE | — |
| P01-08-06 | `struct dentry` | V01 | NOT_STARTED | EXPANDED | ORIG:O01-68 | — | NONE | — |
| P01-08-07 | Dentry | V01 | NOT_STARTED | CORE | ORIG:O01-68 | — | NONE | — |
| P01-08-08 | Path Lookup | V01 | NOT_STARTED | CORE | ORIG:O01-69 | — | NONE | — |
| P01-08-09 | Mount | V01 | NOT_STARTED | CORE | ORIG:O01-70 | — | NONE | RG-11 |
| P01-08-10 | Mount Point | V01 | NOT_STARTED | EXPANDED | ORIG:O01-70 | — | NONE | RG-12 |
| P01-08-11 | Bind Mount | V01 | NOT_STARTED | CORE | ORIG:O01-71 | — | NONE | — |

#### P01-09 — `/proc` و `/sys`

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P01-09-01 | procfs | V01 | NOT_STARTED | CORE | ORIG:O01-72 | — | NONE | — |
| P01-09-02 | sysfs | V01 | NOT_STARTED | CORE | ORIG:O01-73 | — | NONE | — |
| P01-09-03 | udev | V01 | NOT_STARTED | CORE | ORIG:O01-74 | — | NONE | — |
| P01-09-04 | Kernel Information | V01 | NOT_STARTED | CORE | ORIG:O01-75 | — | NONE | — |
| P01-09-05 | Process Information | V01 | NOT_STARTED | CORE | ORIG:O01-76 | — | NONE | — |

#### P01-10 — I/O Stack

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P01-10-01 | I/O Architecture | V01 | NOT_STARTED | EXPANDED | ORIGSEC:O01-S10 | — | NONE | — |
| P01-10-02 | Page Cache | V01 | NOT_STARTED | CORE | ORIG:O01-77 | — | NONE | — |
| P01-10-03 | Buffer Cache | V01 | NOT_STARTED | CORE | ORIG:O01-78 | — | NONE | — |
| P01-10-04 | Block Layer | V01 | NOT_STARTED | CORE | ORIG:O01-79 | — | NONE | — |
| P01-10-05 | I/O Scheduler | V01 | NOT_STARTED | CORE | ORIG:O01-80 | — | NONE | — |

#### P01-11 — جمع‌بندی Linux Internals

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P01-11-01 | نقشه ذهنی کل Kernel | V01 | NOT_STARTED | CORE | ORIG:O01-81 | — | NONE | — |
| P01-11-02 | ارتباط User Space و Kernel Space | V01 | NOT_STARTED | EXPANDED | ORIG:O01-81 | — | NONE | — |
| P01-11-03 | ارتباط Process و Memory | V01 | NOT_STARTED | EXPANDED | ORIG:O01-81 | — | NONE | — |
| P01-11-04 | ارتباط File System و VFS | V01 | NOT_STARTED | EXPANDED | ORIG:O01-81 | — | NONE | — |
| P01-11-05 | ارتباط Device و Device Driver | V01 | NOT_STARTED | EXPANDED | ORIG:O01-81 | — | NONE | — |
| P01-11-06 | ارتباط File I/O و Kernel | V01 | NOT_STARTED | EXPANDED | ORIG:O01-81 | — | NONE | — |
| P01-11-07 | ارتباط I/O Stack با Storage | V01 | NOT_STARTED | EXPANDED | ORIG:O01-81 | — | NONE | — |
| P01-11-08 | آزمایشگاه جامع Linux Internals | V01 | NOT_STARTED | CORE | ORIG:O01-82 | — | NONE | — |

### P02 — فاز ۲: Boot Process

**Volume:** V02 — Boot Process

#### P02-01 — Firmware

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P02-01-01 | BIOS | V02 | NOT_STARTED | CORE | ORIG:O02-01 | — | NONE | — |
| P02-01-02 | UEFI | V02 | NOT_STARTED | CORE | ORIG:O02-02 | — | NONE | — |
| P02-01-03 | تفاوت BIOS و UEFI | V02 | NOT_STARTED | EXPANDED | ORIG:O02-01 ; ORIG:O02-02 | — | NONE | — |
| P02-01-04 | POST | V02 | NOT_STARTED | EXPANDED | ORIG:O02-01 ; ORIG:O02-02 | — | NONE | — |
| P02-01-05 | Boot Device | V02 | NOT_STARTED | EXPANDED | ORIG:O02-01 ; ORIG:O02-02 | — | NONE | — |
| P02-01-06 | Firmware Boot Order | V02 | NOT_STARTED | EXPANDED | ORIG:O02-01 ; ORIG:O02-02 | — | NONE | — |

#### P02-02 — Bootloader

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P02-02-01 | Bootloader | V02 | NOT_STARTED | EXPANDED | ORIG:O02-03 | — | NONE | — |
| P02-02-02 | GRUB | V02 | NOT_STARTED | CORE | ORIG:O02-03 | — | NONE | — |
| P02-02-03 | GRUB Configuration | V02 | NOT_STARTED | EXPANDED | ORIG:O02-03 | — | NONE | — |
| P02-02-04 | GRUB Menu | V02 | NOT_STARTED | EXPANDED | ORIG:O02-03 | — | NONE | — |
| P02-02-05 | Kernel Parameters | V02 | NOT_STARTED | EXPANDED | ORIG:O02-03 ; ORIG:O02-04 | — | NONE | RG-13 |
| P02-02-06 | Boot Entries | V02 | NOT_STARTED | EXPANDED | ORIG:O02-03 | — | NONE | — |

#### P02-03 — Kernel Loading

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P02-03-01 | Linux Kernel Loading | V02 | NOT_STARTED | CORE | ORIG:O02-04 | — | NONE | — |
| P02-03-02 | Kernel Image | V02 | NOT_STARTED | EXPANDED | ORIG:O02-04 | — | NONE | — |
| P02-03-03 | Kernel Parameters | V02 | NOT_STARTED | EXPANDED | ORIG:O02-04 | — | NONE | RG-13 |
| P02-03-04 | Kernel Initialization | V02 | NOT_STARTED | EXPANDED | ORIG:O02-04 | — | NONE | — |
| P02-03-05 | Hardware Initialization | V02 | NOT_STARTED | EXPANDED | ORIG:O02-04 | — | NONE | — |
| P02-03-06 | Driver Initialization | V02 | NOT_STARTED | EXPANDED | ORIG:O02-04 | — | NONE | — |

#### P02-04 — initramfs

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P02-04-01 | initramfs | V02 | NOT_STARTED | CORE | ORIG:O02-05 | — | NONE | — |
| P02-04-02 | initrd | V02 | NOT_STARTED | EXPANDED | ORIG:O02-05 | — | NONE | — |
| P02-04-03 | تفاوت initramfs و initrd | V02 | NOT_STARTED | EXPANDED | ORIG:O02-05 | — | NONE | — |
| P02-04-04 | Initial Root Filesystem | V02 | NOT_STARTED | EXPANDED | ORIG:O02-05 | — | NONE | — |
| P02-04-05 | Early Userspace | V02 | NOT_STARTED | EXPANDED | ORIG:O02-05 | — | NONE | — |
| P02-04-06 | Loading Kernel Modules | V02 | NOT_STARTED | EXPANDED | ORIG:O02-05 | — | NONE | — |
| P02-04-07 | Root Filesystem Discovery | V02 | NOT_STARTED | EXPANDED | ORIG:O02-05 | — | NONE | — |
| P02-04-08 | Root Filesystem Mounting | V02 | NOT_STARTED | EXPANDED | ORIG:O02-05 | — | NONE | — |
| P02-04-09 | Switch Root | V02 | NOT_STARTED | EXPANDED | ORIG:O02-05 | — | NONE | — |
| P02-04-10 | initramfs Troubleshooting | V02 | NOT_STARTED | EXPANDED | ORIG:O02-05 | — | NONE | RG-01 |

#### P02-05 — Init System

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P02-05-01 | PID 1 | V02 | NOT_STARTED | EXPANDED | ORIG:O02-06 | — | NONE | RG-14, RG-28 |
| P02-05-02 | Init Process | V02 | NOT_STARTED | EXPANDED | ORIG:O02-06 | — | NONE | RG-28 |
| P02-05-03 | systemd Initialization | V02 | NOT_STARTED | EXPANDED | MSEC:P02-05 | — | NONE | RG-28 |
| P02-05-04 | System Initialization | V02 | NOT_STARTED | EXPANDED | ORIG:O02-06 | — | NONE | RG-28 |
| P02-05-05 | Userspace Startup | V02 | NOT_STARTED | EXPANDED | ORIG:O02-06 | — | NONE | — |

#### P02-06 — Startup

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P02-06-01 | systemd Targets | V02 | NOT_STARTED | CORE | ORIG:O02-07 | — | NONE | — |
| P02-06-02 | Default Target | V02 | NOT_STARTED | EXPANDED | ORIG:O02-07 | — | NONE | — |
| P02-06-03 | Service Startup | V02 | NOT_STARTED | CORE | ORIG:O02-08 | — | NONE | RG-15 |
| P02-06-04 | Boot Sequence | V02 | NOT_STARTED | EXPANDED | ORIG:O02-08 ; ORIG:O02-06 | — | NONE | — |
| P02-06-05 | Boot Troubleshooting | V02 | NOT_STARTED | EXPANDED | ORIG:O02-03 ; ORIG:O02-05 ; ORIG:O02-06 ; ORIG:O02-08 | — | NONE | RG-01 |
| P02-06-06 | Boot Time Analysis | V02 | NOT_STARTED | SUPPLEMENTARY |  | RECOMMENDED | NONE | RG-06 |

### P03 — فاز ۳: Signals & Process Management

**Volume:** V03 — Signals & Process Management

#### P03-01 — Signals

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P03-01-01 | Signal Concept | V03 | NOT_STARTED | EXPANDED | MSEC:P03-01 | — | NONE | — |
| P03-01-02 | Signal Generation | V03 | NOT_STARTED | EXPANDED | ORIG:O03-01 | — | NONE | — |
| P03-01-03 | Signal Delivery | V03 | NOT_STARTED | EXPANDED | ORIG:O03-01 | — | NONE | — |
| P03-01-04 | Signal Handling | V03 | NOT_STARTED | EXPANDED | ORIG:O03-02 | — | NONE | — |
| P03-01-05 | Default Signal Actions | V03 | NOT_STARTED | EXPANDED | ORIG:O03-01 | — | NONE | — |
| P03-01-06 | Signal Handler | V03 | NOT_STARTED | CORE | ORIG:O03-02 | — | NONE | — |
| P03-01-07 | Signal Mask | V03 | NOT_STARTED | EXPANDED | ORIG:O03-01 | — | NONE | — |
| P03-01-08 | Pending Signals | V03 | NOT_STARTED | EXPANDED | ORIG:O03-01 | — | NONE | — |
| P03-01-09 | `SIGTERM` | V03 | NOT_STARTED | EXPANDED | ORIG:O03-01 | — | NONE | RG-39 |
| P03-01-10 | `SIGKILL` | V03 | NOT_STARTED | EXPANDED | ORIG:O03-01 | — | NONE | — |
| P03-01-11 | `SIGINT` | V03 | NOT_STARTED | EXPANDED | ORIG:O03-01 | — | NONE | — |
| P03-01-12 | `SIGHUP` | V03 | NOT_STARTED | EXPANDED | ORIG:O03-01 | — | NONE | — |
| P03-01-13 | `SIGSTOP` | V03 | NOT_STARTED | EXPANDED | ORIG:O03-01 | — | NONE | RG-39 |
| P03-01-14 | `SIGCONT` | V03 | NOT_STARTED | EXPANDED | ORIG:O03-01 | — | NONE | RG-39 |
| P03-01-15 | `SIGCHLD` | V03 | NOT_STARTED | EXPANDED | ORIG:O03-01 | — | NONE | — |
| P03-01-16 | `SIGPIPE` | V03 | NOT_STARTED | EXPANDED | ORIG:O03-01 | — | NONE | RG-09 |

#### P03-02 — Process Control

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P03-02-01 | `kill` | V03 | NOT_STARTED | CORE | ORIG:O03-03 | — | NONE | — |
| P03-02-02 | `pkill` | V03 | NOT_STARTED | CORE | ORIG:O03-04 | — | NONE | — |
| P03-02-03 | `killall` | V03 | NOT_STARTED | CORE | ORIG:O03-05 | — | NONE | — |
| P03-02-04 | `nohup` | V03 | NOT_STARTED | CORE | ORIG:O03-06 | — | NONE | — |
| P03-02-05 | Process Termination | V03 | NOT_STARTED | EXPANDED | ORIG:O03-03 | — | NONE | RG-39 |
| P03-02-06 | Process Suspension | V03 | NOT_STARTED | EXPANDED | ORIG:O03-03 | — | NONE | RG-39 |
| P03-02-07 | Process Resumption | V03 | NOT_STARTED | EXPANDED | ORIG:O03-03 | — | NONE | RG-39 |

#### P03-03 — Job Control

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P03-03-01 | Job | V03 | NOT_STARTED | EXPANDED | ORIG:O03-07 | — | NONE | — |
| P03-03-02 | Job Control | V03 | NOT_STARTED | CORE | ORIG:O03-07 | — | NONE | RG-40 |
| P03-03-03 | Foreground Process | V03 | NOT_STARTED | CORE | ORIG:O03-08 | — | NONE | — |
| P03-03-04 | Background Process | V03 | NOT_STARTED | CORE | ORIG:O03-08 | — | NONE | — |
| P03-03-05 | `&` | V03 | NOT_STARTED | EXPANDED | ORIG:O03-08 | — | NONE | — |
| P03-03-06 | `jobs` | V03 | NOT_STARTED | EXPANDED | ORIG:O03-07 | — | NONE | — |
| P03-03-07 | `bg` | V03 | NOT_STARTED | EXPANDED | ORIG:O03-08 | — | NONE | — |
| P03-03-08 | `fg` | V03 | NOT_STARTED | EXPANDED | ORIG:O03-08 | — | NONE | — |
| P03-03-09 | `disown` | V03 | NOT_STARTED | EXPANDED | ORIG:O03-07 | — | NONE | — |
| P03-03-10 | Terminal Job Control | V03 | NOT_STARTED | EXPANDED | ORIG:O03-07 | — | NONE | RG-40 |

#### P03-04 — Process Scheduling

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P03-04-01 | Scheduler | V03 | NOT_STARTED | CORE | ORIG:O03-09 | — | NONE | RG-16 |
| P03-04-02 | CPU Scheduling | V03 | NOT_STARTED | CORE | ORIG:O03-11 | — | NONE | — |
| P03-04-03 | Scheduling Classes | V03 | NOT_STARTED | EXPANDED | ORIG:O03-09 | — | NONE | — |
| P03-04-04 | Process Priority | V03 | NOT_STARTED | EXPANDED | ORIG:O03-10 | — | NONE | — |
| P03-04-05 | nice | V03 | NOT_STARTED | CORE | ORIG:O03-10 | — | NONE | — |
| P03-04-06 | renice | V03 | NOT_STARTED | CORE | ORIG:O03-10 | — | NONE | — |
| P03-04-07 | Context Switching | V03 | NOT_STARTED | EXPANDED | ORIG:O03-11 | — | NONE | — |
| P03-04-08 | CPU Time | V03 | NOT_STARTED | EXPANDED | ORIG:O03-11 | — | NONE | — |

### P04 — فاز ۴: Users & Permissions

**Volume:** V04 — Users & Permissions

#### P04-01 — User Management

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P04-01-01 | User | V04 | NOT_STARTED | CORE | ORIG:O04-01 | — | NONE | — |
| P04-01-02 | Group | V04 | NOT_STARTED | CORE | ORIG:O04-02 | — | NONE | RG-17 |
| P04-01-03 | UID | V04 | NOT_STARTED | CORE | ORIG:O04-03 | — | NONE | — |
| P04-01-04 | GID | V04 | NOT_STARTED | CORE | ORIG:O04-04 | — | NONE | — |
| P04-01-05 | Root User | V04 | NOT_STARTED | EXPANDED | ORIG:O04-01 ; ORIG:O04-03 | — | NONE | — |
| P04-01-06 | System User | V04 | NOT_STARTED | EXPANDED | ORIG:O04-01 ; ORIG:O04-03 | — | NONE | — |
| P04-01-07 | Regular User | V04 | NOT_STARTED | EXPANDED | ORIG:O04-01 ; ORIG:O04-03 | — | NONE | — |
| P04-01-08 | `/etc/passwd` | V04 | NOT_STARTED | EXPANDED | ORIG:O04-01 | — | NONE | — |
| P04-01-09 | `/etc/shadow` | V04 | NOT_STARTED | EXPANDED | ORIG:O04-01 | — | NONE | — |
| P04-01-10 | `/etc/group` | V04 | NOT_STARTED | EXPANDED | ORIG:O04-02 | — | NONE | — |
| P04-01-11 | `/etc/gshadow` | V04 | NOT_STARTED | EXPANDED | ORIG:O04-02 | — | NONE | — |
| P04-01-12 | `/etc/skel` | V04 | NOT_STARTED | EXPANDED | ORIG:O04-01 | — | NONE | — |
| P04-01-13 | `useradd` | V04 | NOT_STARTED | EXPANDED | ORIG:O04-01 | — | NONE | — |
| P04-01-14 | `usermod` | V04 | NOT_STARTED | EXPANDED | ORIG:O04-01 | — | NONE | — |
| P04-01-15 | `userdel` | V04 | NOT_STARTED | EXPANDED | ORIG:O04-01 | — | NONE | — |
| P04-01-16 | `groupadd` | V04 | NOT_STARTED | EXPANDED | ORIG:O04-02 | — | NONE | — |
| P04-01-17 | `groupmod` | V04 | NOT_STARTED | EXPANDED | ORIG:O04-02 | — | NONE | — |
| P04-01-18 | `groupdel` | V04 | NOT_STARTED | EXPANDED | ORIG:O04-02 | — | NONE | — |
| P04-01-19 | `passwd` | V04 | NOT_STARTED | EXPANDED | ORIG:O04-01 | — | NONE | — |
| P04-01-20 | `id` | V04 | NOT_STARTED | EXPANDED | ORIG:O04-01 ; ORIG:O04-02 ; ORIG:O04-03 ; ORIG:O04-04 | — | NONE | — |
| P04-01-21 | `groups` | V04 | NOT_STARTED | EXPANDED | ORIG:O04-01 ; ORIG:O04-02 ; ORIG:O04-03 ; ORIG:O04-04 | — | NONE | — |
| P04-01-22 | `su` | V04 | NOT_STARTED | EXPANDED | ORIG:O04-01 | — | NONE | — |
| P04-01-23 | `sudo` | V04 | NOT_STARTED | EXPANDED | ORIG:O04-01 | — | NONE | — |

#### P04-02 — Permissions

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P04-02-01 | File Permissions | V04 | NOT_STARTED | EXPANDED | ORIG:O04-05 | — | NONE | — |
| P04-02-02 | Read Permission | V04 | NOT_STARTED | EXPANDED | ORIG:O04-05 | — | NONE | — |
| P04-02-03 | Write Permission | V04 | NOT_STARTED | EXPANDED | ORIG:O04-05 | — | NONE | — |
| P04-02-04 | Execute Permission | V04 | NOT_STARTED | EXPANDED | ORIG:O04-05 | — | NONE | — |
| P04-02-05 | Owner | V04 | NOT_STARTED | EXPANDED | ORIG:O04-05 ; ORIG:O04-06 | — | NONE | — |
| P04-02-06 | Group | V04 | NOT_STARTED | EXPANDED | ORIG:O04-05 ; ORIG:O04-06 | — | NONE | RG-17 |
| P04-02-07 | Others | V04 | NOT_STARTED | EXPANDED | ORIG:O04-05 ; ORIG:O04-06 | — | NONE | — |
| P04-02-08 | Numeric Permissions | V04 | NOT_STARTED | EXPANDED | ORIG:O04-05 | — | NONE | — |
| P04-02-09 | Symbolic Permissions | V04 | NOT_STARTED | EXPANDED | ORIG:O04-05 | — | NONE | — |
| P04-02-10 | `chmod` | V04 | NOT_STARTED | CORE | ORIG:O04-05 | — | NONE | — |
| P04-02-11 | `chown` | V04 | NOT_STARTED | CORE | ORIG:O04-06 | — | NONE | — |
| P04-02-12 | `chgrp` | V04 | NOT_STARTED | EXPANDED | ORIG:O04-06 | — | NONE | — |
| P04-02-13 | `umask` | V04 | NOT_STARTED | CORE | ORIG:O04-07 | — | NONE | — |
| P04-02-14 | Default Permissions | V04 | NOT_STARTED | EXPANDED | ORIG:O04-07 | — | NONE | — |

#### P04-03 — Advanced Permissions

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P04-03-01 | ACL | V04 | NOT_STARTED | CORE | ORIG:O04-08 | — | NONE | — |
| P04-03-02 | Access ACL | V04 | NOT_STARTED | EXPANDED | ORIG:O04-08 | — | NONE | — |
| P04-03-03 | Default ACL | V04 | NOT_STARTED | EXPANDED | ORIG:O04-08 | — | NONE | — |
| P04-03-04 | `getfacl` | V04 | NOT_STARTED | EXPANDED | ORIG:O04-08 | — | NONE | — |
| P04-03-05 | `setfacl` | V04 | NOT_STARTED | EXPANDED | ORIG:O04-08 | — | NONE | — |
| P04-03-06 | SUID | V04 | NOT_STARTED | CORE | ORIG:O04-09 | — | NONE | — |
| P04-03-07 | SGID | V04 | NOT_STARTED | CORE | ORIG:O04-10 | — | NONE | — |
| P04-03-08 | Sticky Bit | V04 | NOT_STARTED | CORE | ORIG:O04-11 | — | NONE | — |
| P04-03-09 | Special Permissions | V04 | NOT_STARTED | EXPANDED | ORIG:O04-09 ; ORIG:O04-10 ; ORIG:O04-11 | — | NONE | — |

#### P04-04 — Authentication

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P04-04-01 | Authentication | V04 | NOT_STARTED | EXPANDED | ORIG:O04-12 | — | NONE | — |
| P04-04-02 | Authorization | V04 | NOT_STARTED | EXPANDED | ORIG:O04-12 | — | NONE | — |
| P04-04-03 | PAM | V04 | NOT_STARTED | CORE | ORIG:O04-12 | — | NONE | — |
| P04-04-04 | PAM Configuration | V04 | NOT_STARTED | EXPANDED | ORIG:O04-12 | — | NONE | — |
| P04-04-05 | PAM Modules | V04 | NOT_STARTED | EXPANDED | ORIG:O04-12 | — | NONE | — |
| P04-04-06 | Login Authentication | V04 | NOT_STARTED | EXPANDED | ORIG:O04-12 | — | NONE | — |

### P05 — فاز ۵: Package Management

**Volume:** V05 — Package Management

#### P05-01 — Package Fundamentals

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P05-01-01 | Package | V05 | NOT_STARTED | CORE | ORIG:O05-02 | — | NONE | — |
| P05-01-02 | Package Format | V05 | NOT_STARTED | EXPANDED | ORIG:O05-02 | — | NONE | — |
| P05-01-03 | Package Metadata | V05 | NOT_STARTED | EXPANDED | ORIG:O05-02 | — | NONE | — |
| P05-01-04 | Package Repository | V05 | NOT_STARTED | CORE | ORIG:O05-01 | — | NONE | — |
| P05-01-05 | Repository Configuration | V05 | NOT_STARTED | EXPANDED | ORIG:O05-01 | — | NONE | RG-18 |
| P05-01-06 | Package Dependency | V05 | NOT_STARTED | CORE | ORIG:O05-03 | — | NONE | — |
| P05-01-07 | Dependency Resolution | V05 | NOT_STARTED | EXPANDED | ORIG:O05-03 | — | NONE | — |
| P05-01-08 | Package Installation | V05 | NOT_STARTED | EXPANDED | ORIG:O05-02 | — | NONE | — |
| P05-01-09 | Package Removal | V05 | NOT_STARTED | EXPANDED | ORIG:O05-02 | — | NONE | — |
| P05-01-10 | Package Upgrade | V05 | NOT_STARTED | EXPANDED | ORIG:O05-02 | — | NONE | — |
| P05-01-11 | Package Verification | V05 | NOT_STARTED | EXPANDED | ORIG:O05-02 | — | NONE | — |
| P05-01-12 | Package Signature | V05 | NOT_STARTED | EXPANDED | ORIG:O05-02 | — | NONE | — |
| P05-01-13 | Package Cache | V05 | NOT_STARTED | EXPANDED | ORIG:O05-02 ; ORIG:O05-01 | — | NONE | RG-19 |

#### P05-02 — Debian Package Management

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P05-02-01 | DEB | V05 | NOT_STARTED | EXPANDED | ORIG:O05-02 ; ORIG:O05-05 | — | NONE | — |
| P05-02-02 | APT | V05 | NOT_STARTED | CORE | ORIG:O05-04 | — | NONE | — |
| P05-02-03 | DPKG | V05 | NOT_STARTED | CORE | ORIG:O05-05 | — | NONE | — |
| P05-02-04 | `/etc/apt/sources.list` | V05 | NOT_STARTED | EXPANDED | ORIG:O05-01 ; ORIG:O05-04 | — | NONE | — |
| P05-02-05 | APT Repository | V05 | NOT_STARTED | EXPANDED | ORIG:O05-01 ; ORIG:O05-04 | — | NONE | — |
| P05-02-06 | `apt update` | V05 | NOT_STARTED | EXPANDED | ORIG:O05-04 | — | NONE | — |
| P05-02-07 | `apt upgrade` | V05 | NOT_STARTED | EXPANDED | ORIG:O05-04 | — | NONE | — |
| P05-02-08 | `apt install` | V05 | NOT_STARTED | EXPANDED | ORIG:O05-04 | — | NONE | — |
| P05-02-09 | `apt remove` | V05 | NOT_STARTED | EXPANDED | ORIG:O05-04 | — | NONE | — |
| P05-02-10 | `apt purge` | V05 | NOT_STARTED | EXPANDED | ORIG:O05-04 | — | NONE | — |
| P05-02-11 | `apt autoremove` | V05 | NOT_STARTED | EXPANDED | ORIG:O05-04 | — | NONE | — |
| P05-02-12 | `dpkg -i` | V05 | NOT_STARTED | EXPANDED | ORIG:O05-05 | — | NONE | — |
| P05-02-13 | `dpkg -l` | V05 | NOT_STARTED | EXPANDED | ORIG:O05-05 | — | NONE | — |
| P05-02-14 | `dpkg -r` | V05 | NOT_STARTED | EXPANDED | ORIG:O05-05 | — | NONE | — |
| P05-02-15 | `apt-cache` | V05 | NOT_STARTED | EXPANDED | ORIG:O05-04 | — | NONE | — |

#### P05-03 — Arch Package Management

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P05-03-01 | Pacman | V05 | NOT_STARTED | CORE | ORIG:O05-06 | — | NONE | — |
| P05-03-02 | Pacman Configuration | V05 | NOT_STARTED | EXPANDED | ORIG:O05-06 | — | NONE | — |
| P05-03-03 | Repository Management | V05 | NOT_STARTED | EXPANDED | ORIG:O05-06 | — | NONE | — |
| P05-03-04 | Mirrorlist | V05 | NOT_STARTED | EXPANDED | ORIG:O05-06 | — | NONE | — |
| P05-03-05 | `pacman -S` | V05 | NOT_STARTED | EXPANDED | ORIG:O05-06 | — | NONE | — |
| P05-03-06 | `pacman -R` | V05 | NOT_STARTED | EXPANDED | ORIG:O05-06 | — | NONE | — |
| P05-03-07 | `pacman -U` | V05 | NOT_STARTED | EXPANDED | ORIG:O05-06 | — | NONE | — |
| P05-03-08 | `pacman -Q` | V05 | NOT_STARTED | EXPANDED | ORIG:O05-06 | — | NONE | — |
| P05-03-09 | `pacman -Syu` | V05 | NOT_STARTED | EXPANDED | ORIG:O05-06 | — | NONE | — |
| P05-03-10 | Package Cache | V05 | NOT_STARTED | EXPANDED | ORIG:O05-06 | — | NONE | RG-19 |
| P05-03-11 | Package Database | V05 | NOT_STARTED | EXPANDED | ORIG:O05-06 | — | NONE | — |
| P05-03-12 | AUR | V05 | NOT_STARTED | SUPPLEMENTARY |  | RECOMMENDED | NONE | — |
| P05-03-13 | PKGBUILD | V05 | NOT_STARTED | SUPPLEMENTARY |  | RECOMMENDED | NONE | — |
| P05-03-14 | Build Tools | V05 | NOT_STARTED | EXPANDED | ORIG:O05-09 ; ORIG:O05-06 | — | NONE | — |

#### P05-04 — Red Hat Package Management

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P05-04-01 | RPM | V05 | NOT_STARTED | CORE | ORIG:O05-07 | — | NONE | — |
| P05-04-02 | DNF | V05 | NOT_STARTED | CORE | ORIG:O05-08 | — | NONE | — |
| P05-04-03 | RPM Package Format | V05 | NOT_STARTED | EXPANDED | ORIG:O05-07 | — | NONE | — |
| P05-04-04 | Repository Configuration | V05 | NOT_STARTED | EXPANDED | ORIG:O05-01 ; ORIG:O05-08 | — | NONE | RG-18 |
| P05-04-05 | `rpm` | V05 | NOT_STARTED | EXPANDED | ORIG:O05-07 | — | NONE | — |
| P05-04-06 | `dnf install` | V05 | NOT_STARTED | EXPANDED | ORIG:O05-08 | — | NONE | — |
| P05-04-07 | `dnf remove` | V05 | NOT_STARTED | EXPANDED | ORIG:O05-08 | — | NONE | — |
| P05-04-08 | `dnf update` | V05 | NOT_STARTED | EXPANDED | ORIG:O05-08 | — | NONE | — |
| P05-04-09 | `dnf search` | V05 | NOT_STARTED | EXPANDED | ORIG:O05-08 | — | NONE | — |
| P05-04-10 | `dnf info` | V05 | NOT_STARTED | EXPANDED | ORIG:O05-08 | — | NONE | — |

#### P05-05 — Build From Source

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P05-05-01 | Source Code Distribution | V05 | NOT_STARTED | EXPANDED | ORIG:O05-09 | — | NONE | — |
| P05-05-02 | Build Dependencies | V05 | NOT_STARTED | EXPANDED | ORIG:O05-09 | — | NONE | — |
| P05-05-03 | Configure | V05 | NOT_STARTED | EXPANDED | ORIG:O05-09 | — | NONE | — |
| P05-05-04 | Make | V05 | NOT_STARTED | EXPANDED | ORIG:O05-09 | — | NONE | RG-20 |
| P05-05-05 | Make Install | V05 | NOT_STARTED | EXPANDED | ORIG:O05-09 | — | NONE | — |
| P05-05-06 | Compiler | V05 | NOT_STARTED | EXPANDED | ORIG:O05-09 | — | NONE | — |
| P05-05-07 | Build System | V05 | NOT_STARTED | EXPANDED | ORIG:O05-09 | — | NONE | — |
| P05-05-08 | Installation Prefix | V05 | NOT_STARTED | EXPANDED | ORIG:O05-09 | — | NONE | — |
| P05-05-09 | Uninstallation of Source Packages | V05 | NOT_STARTED | EXPANDED | ORIG:O05-09 | — | NONE | — |

### P06 — فاز ۶: systemd

**Volume:** V06 — systemd

#### P06-01 — systemd Fundamentals

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P06-01-01 | systemd Architecture | V06 | NOT_STARTED | EXPANDED | PHASE:P06 | — | NONE | — |
| P06-01-02 | PID 1 | V06 | NOT_STARTED | EXPANDED | PHASE:P06 | — | NONE | RG-14 |
| P06-01-03 | Unit | V06 | NOT_STARTED | CORE | ORIG:O06-01 | — | NONE | — |
| P06-01-04 | Unit Types | V06 | NOT_STARTED | EXPANDED | ORIG:O06-01 | — | NONE | — |
| P06-01-05 | Unit Files | V06 | NOT_STARTED | EXPANDED | ORIG:O06-01 | — | NONE | — |
| P06-01-06 | Unit Configuration | V06 | NOT_STARTED | EXPANDED | ORIG:O06-01 | — | NONE | — |
| P06-01-07 | Unit Dependencies | V06 | NOT_STARTED | EXPANDED | ORIG:O06-01 | — | NONE | RG-02 |
| P06-01-08 | Unit Relationships | V06 | NOT_STARTED | EXPANDED | ORIG:O06-01 | — | NONE | RG-02 |

#### P06-02 — Services

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P06-02-01 | Service Unit | V06 | NOT_STARTED | CORE | ORIG:O06-02 | — | NONE | — |
| P06-02-02 | Service Lifecycle | V06 | NOT_STARTED | EXPANDED | ORIG:O06-02 | — | NONE | — |
| P06-02-03 | `systemctl` | V06 | NOT_STARTED | EXPANDED | ORIG:O06-02 | — | NONE | — |
| P06-02-04 | `start` | V06 | NOT_STARTED | EXPANDED | ORIG:O06-02 | — | NONE | — |
| P06-02-05 | `stop` | V06 | NOT_STARTED | EXPANDED | ORIG:O06-02 | — | NONE | — |
| P06-02-06 | `restart` | V06 | NOT_STARTED | EXPANDED | ORIG:O06-02 | — | NONE | — |
| P06-02-07 | `reload` | V06 | NOT_STARTED | EXPANDED | ORIG:O06-02 | — | NONE | — |
| P06-02-08 | `enable` | V06 | NOT_STARTED | EXPANDED | ORIG:O06-02 | — | NONE | — |
| P06-02-09 | `disable` | V06 | NOT_STARTED | EXPANDED | ORIG:O06-02 | — | NONE | — |
| P06-02-10 | `status` | V06 | NOT_STARTED | EXPANDED | ORIG:O06-02 | — | NONE | — |
| P06-02-11 | `mask` | V06 | NOT_STARTED | EXPANDED | ORIG:O06-02 | — | NONE | — |
| P06-02-12 | `unmask` | V06 | NOT_STARTED | EXPANDED | ORIG:O06-02 | — | NONE | — |

#### P06-03 — Other Units

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P06-03-01 | Timer Unit | V06 | NOT_STARTED | CORE | ORIG:O06-03 | — | NONE | — |
| P06-03-02 | Target Unit | V06 | NOT_STARTED | CORE | ORIG:O06-04 | — | NONE | — |
| P06-03-03 | Socket Unit | V06 | NOT_STARTED | EXPANDED | ORIG:O06-05 | — | NONE | — |
| P06-03-04 | Mount Unit | V06 | NOT_STARTED | EXPANDED | ORIG:O06-01 | — | NONE | — |
| P06-03-05 | Automount Unit | V06 | NOT_STARTED | EXPANDED | ORIG:O06-01 | — | NONE | — |
| P06-03-06 | Path Unit | V06 | NOT_STARTED | EXPANDED | ORIG:O06-01 | — | NONE | — |
| P06-03-07 | Device Unit | V06 | NOT_STARTED | EXPANDED | ORIG:O06-01 | — | NONE | — |

#### P06-04 — Advanced systemd

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P06-04-01 | Socket Activation | V06 | NOT_STARTED | CORE | ORIG:O06-05 | — | NONE | — |
| P06-04-02 | Unit Dependencies | V06 | NOT_STARTED | EXPANDED | ORIG:O06-01 | — | NONE | RG-02 |
| P06-04-03 | Wants | V06 | NOT_STARTED | EXPANDED | ORIG:O06-01 | — | NONE | — |
| P06-04-04 | Requires | V06 | NOT_STARTED | EXPANDED | ORIG:O06-01 | — | NONE | — |
| P06-04-05 | After | V06 | NOT_STARTED | EXPANDED | ORIG:O06-01 | — | NONE | — |
| P06-04-06 | Before | V06 | NOT_STARTED | EXPANDED | ORIG:O06-01 | — | NONE | — |
| P06-04-07 | Drop-in Configuration | V06 | NOT_STARTED | EXPANDED | ORIG:O06-01 | — | NONE | — |
| P06-04-08 | Systemd Environment | V06 | NOT_STARTED | EXPANDED | ORIG:O06-01 | — | NONE | — |
| P06-04-09 | Systemd Journal | V06 | NOT_STARTED | CORE | ORIG:O06-06 | — | NONE | RG-29 |
| P06-04-10 | `systemd-analyze` | V06 | NOT_STARTED | SUPPLEMENTARY |  | RECOMMENDED | NONE | RG-06 |
| P06-04-11 | `systemd-analyze blame` | V06 | NOT_STARTED | SUPPLEMENTARY |  | RECOMMENDED | NONE | RG-06 |
| P06-04-12 | `systemd-analyze critical-chain` | V06 | NOT_STARTED | SUPPLEMENTARY |  | RECOMMENDED | NONE | RG-06 |

### P07 — فاز ۷: Logging & Monitoring

**Volume:** V07 — Logging & Monitoring

#### P07-01 — Logging

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P07-01-01 | Logging Fundamentals | V07 | NOT_STARTED | EXPANDED | ORIG:O07-01 | — | NONE | — |
| P07-01-02 | System Logs | V07 | NOT_STARTED | EXPANDED | ORIG:O07-01 | — | NONE | RG-30 |
| P07-01-03 | `/var/log` | V07 | NOT_STARTED | CORE | ORIG:O07-01 | — | NONE | RG-30 |
| P07-01-04 | Log Files | V07 | NOT_STARTED | EXPANDED | ORIG:O07-01 | — | NONE | RG-30 |
| P07-01-05 | Log Rotation | V07 | NOT_STARTED | EXPANDED | ORIG:O07-01 | — | NONE | — |
| P07-01-06 | logrotate | V07 | NOT_STARTED | EXPANDED | ORIG:O07-01 | — | NONE | — |
| P07-01-07 | rsyslog | V07 | NOT_STARTED | EXPANDED | ORIG:O07-01 | — | NONE | — |
| P07-01-08 | syslog | V07 | NOT_STARTED | EXPANDED | ORIG:O07-01 | — | NONE | — |
| P07-01-09 | Log Levels | V07 | NOT_STARTED | EXPANDED | ORIG:O07-01 | — | NONE | — |
| P07-01-10 | Kernel Logs | V07 | NOT_STARTED | EXPANDED | ORIG:O07-03 | — | NONE | — |
| P07-01-11 | `dmesg` | V07 | NOT_STARTED | CORE | ORIG:O07-03 | — | NONE | RG-42 |
| P07-01-12 | Journal | V07 | NOT_STARTED | EXPANDED | ORIG:O07-02 | — | NONE | RG-29 |
| P07-01-13 | `journalctl` | V07 | NOT_STARTED | CORE | ORIG:O07-02 | — | NONE | RG-29 |
| P07-01-14 | Persistent Journal | V07 | NOT_STARTED | EXPANDED | ORIG:O07-02 | — | NONE | RG-29 |
| P07-01-15 | Boot Logs | V07 | NOT_STARTED | EXPANDED | ORIG:O07-02 | — | NONE | — |
| P07-01-16 | Service Logs | V07 | NOT_STARTED | EXPANDED | ORIG:O07-02 | — | NONE | — |

#### P07-02 — System Monitoring

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P07-02-01 | System Monitoring Fundamentals | V07 | NOT_STARTED | EXPANDED | PHASE:P07 | — | NONE | — |
| P07-02-02 | `top` | V07 | NOT_STARTED | CORE | ORIG:O07-04 | — | NONE | — |
| P07-02-03 | `htop` | V07 | NOT_STARTED | CORE | ORIG:O07-05 | — | NONE | — |
| P07-02-04 | `uptime` | V07 | NOT_STARTED | CORE | ORIG:O07-09 | — | NONE | — |
| P07-02-05 | `free` | V07 | NOT_STARTED | CORE | ORIG:O07-08 | — | NONE | — |
| P07-02-06 | `vmstat` | V07 | NOT_STARTED | CORE | ORIG:O07-06 | — | NONE | — |
| P07-02-07 | `iostat` | V07 | NOT_STARTED | CORE | ORIG:O07-07 | — | NONE | — |
| P07-02-08 | CPU Monitoring | V07 | NOT_STARTED | EXPANDED | ORIG:O07-04 | — | NONE | — |
| P07-02-09 | Memory Monitoring | V07 | NOT_STARTED | EXPANDED | ORIG:O07-08 | — | NONE | — |
| P07-02-10 | Disk Monitoring | V07 | NOT_STARTED | EXPANDED | ORIG:O07-07 | — | NONE | — |
| P07-02-11 | Load Average | V07 | NOT_STARTED | EXPANDED | ORIG:O07-09 | — | NONE | — |
| P07-02-12 | Resource Utilization | V07 | NOT_STARTED | EXPANDED | ORIG:O07-04 ; ORIG:O07-08 ; ORIG:O07-06 ; ORIG:O07-07 | — | NONE | — |

#### P07-03 — Troubleshooting

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P07-03-01 | Log Analysis | V07 | NOT_STARTED | EXPANDED | ORIG:O07-01 ; ORIG:O07-02 | — | NONE | RG-21 |
| P07-03-02 | Process Analysis | V07 | NOT_STARTED | EXPANDED | ORIG:O07-04 ; ORIG:O07-05 | — | NONE | RG-36 |
| P07-03-03 | Memory Analysis | V07 | NOT_STARTED | EXPANDED | ORIG:O07-08 ; ORIG:O07-06 | — | NONE | RG-32, RG-36 |
| P07-03-04 | CPU Analysis | V07 | NOT_STARTED | EXPANDED | ORIG:O07-04 ; ORIG:O07-06 | — | NONE | RG-32 |
| P07-03-05 | I/O Analysis | V07 | NOT_STARTED | EXPANDED | ORIG:O07-07 ; ORIG:O07-06 | — | NONE | RG-32 |
| P07-03-06 | System Bottlenecks | V07 | NOT_STARTED | EXPANDED | ORIG:O07-06 ; ORIG:O07-07 | — | NONE | RG-31 |

### P08 — فاز ۸: Networking

**Volume:** V08 — Networking

#### P08-01 — Networking Fundamentals

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P08-01-01 | Computer Networking | V08 | NOT_STARTED | EXPANDED | ORIG:O08-01 ; ORIG:O08-02 | — | NONE | — |
| P08-01-02 | Network Architecture | V08 | NOT_STARTED | EXPANDED | ORIG:O08-01 ; ORIG:O08-02 | — | NONE | — |
| P08-01-03 | OSI Model | V08 | NOT_STARTED | CORE | ORIG:O08-01 | — | NONE | — |
| P08-01-04 | Physical Layer | V08 | NOT_STARTED | EXPANDED | ORIG:O08-01 | — | NONE | — |
| P08-01-05 | Data Link Layer | V08 | NOT_STARTED | EXPANDED | ORIG:O08-01 | — | NONE | — |
| P08-01-06 | Network Layer | V08 | NOT_STARTED | EXPANDED | ORIG:O08-01 | — | NONE | — |
| P08-01-07 | Transport Layer | V08 | NOT_STARTED | EXPANDED | ORIG:O08-01 | — | NONE | — |
| P08-01-08 | Session Layer | V08 | NOT_STARTED | EXPANDED | ORIG:O08-01 | — | NONE | — |
| P08-01-09 | Presentation Layer | V08 | NOT_STARTED | EXPANDED | ORIG:O08-01 | — | NONE | — |
| P08-01-10 | Application Layer | V08 | NOT_STARTED | EXPANDED | ORIG:O08-01 | — | NONE | — |
| P08-01-11 | TCP/IP Model | V08 | NOT_STARTED | CORE | ORIG:O08-02 | — | NONE | — |
| P08-01-12 | Encapsulation | V08 | NOT_STARTED | EXPANDED | ORIG:O08-01 ; ORIG:O08-02 | — | NONE | — |
| P08-01-13 | Decapsulation | V08 | NOT_STARTED | EXPANDED | ORIG:O08-01 ; ORIG:O08-02 | — | NONE | — |

#### P08-02 — IP Networking

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P08-02-01 | IP Address | V08 | NOT_STARTED | CORE | ORIG:O08-03 | — | NONE | — |
| P08-02-02 | IPv4 | V08 | NOT_STARTED | EXPANDED | ORIG:O08-03 | — | NONE | — |
| P08-02-03 | IPv6 | V08 | NOT_STARTED | EXPANDED | ORIG:O08-03 | — | NONE | — |
| P08-02-04 | Public IP | V08 | NOT_STARTED | EXPANDED | ORIG:O08-03 | — | NONE | — |
| P08-02-05 | Private IP | V08 | NOT_STARTED | EXPANDED | ORIG:O08-03 | — | NONE | — |
| P08-02-06 | Loopback | V08 | NOT_STARTED | EXPANDED | ORIG:O08-03 | — | NONE | — |
| P08-02-07 | Subnet Mask | V08 | NOT_STARTED | EXPANDED | ORIG:O08-04 | — | NONE | — |
| P08-02-08 | CIDR | V08 | NOT_STARTED | CORE | ORIG:O08-04 | — | NONE | — |
| P08-02-09 | Network Address | V08 | NOT_STARTED | EXPANDED | ORIG:O08-04 | — | NONE | — |
| P08-02-10 | Broadcast Address | V08 | NOT_STARTED | EXPANDED | ORIG:O08-04 | — | NONE | — |
| P08-02-11 | Default Gateway | V08 | NOT_STARTED | EXPANDED | ORIG:O08-05 | — | NONE | — |
| P08-02-12 | MAC Address | V08 | NOT_STARTED | EXPANDED | ORIG:O08-06 | — | NONE | — |
| P08-02-13 | ARP | V08 | NOT_STARTED | CORE | ORIG:O08-06 | — | NONE | — |
| P08-02-14 | Routing | V08 | NOT_STARTED | CORE | ORIG:O08-05 | — | NONE | — |
| P08-02-15 | Routing Table | V08 | NOT_STARTED | EXPANDED | ORIG:O08-05 | — | NONE | — |
| P08-02-16 | Static Routing | V08 | NOT_STARTED | EXPANDED | ORIG:O08-05 | — | NONE | — |
| P08-02-17 | Default Route | V08 | NOT_STARTED | EXPANDED | ORIG:O08-05 | — | NONE | — |

#### P08-03 — Transport Layer

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P08-03-01 | TCP | V08 | NOT_STARTED | CORE | ORIG:O08-09 | — | NONE | — |
| P08-03-02 | UDP | V08 | NOT_STARTED | CORE | ORIG:O08-10 | — | NONE | — |
| P08-03-03 | TCP Three-Way Handshake | V08 | NOT_STARTED | EXPANDED | ORIG:O08-09 | — | NONE | — |
| P08-03-04 | TCP Connection Termination | V08 | NOT_STARTED | EXPANDED | ORIG:O08-09 | — | NONE | — |
| P08-03-05 | TCP Ports | V08 | NOT_STARTED | EXPANDED | ORIG:O08-09 | — | NONE | — |
| P08-03-06 | UDP Ports | V08 | NOT_STARTED | EXPANDED | ORIG:O08-10 | — | NONE | — |
| P08-03-07 | Socket | V08 | NOT_STARTED | CORE | ORIG:O08-08 | — | NONE | — |
| P08-03-08 | Socket Address | V08 | NOT_STARTED | EXPANDED | ORIG:O08-08 | — | NONE | — |
| P08-03-09 | Listening Socket | V08 | NOT_STARTED | EXPANDED | ORIG:O08-08 | — | NONE | — |
| P08-03-10 | Established Connection | V08 | NOT_STARTED | EXPANDED | ORIG:O08-08 | — | NONE | — |

#### P08-04 — Application Layer

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P08-04-01 | DNS | V08 | NOT_STARTED | CORE | ORIG:O08-07 | — | NONE | — |
| P08-04-02 | DNS Resolution | V08 | NOT_STARTED | EXPANDED | ORIG:O08-07 | — | NONE | — |
| P08-04-03 | DNS Records | V08 | NOT_STARTED | EXPANDED | ORIG:O08-07 | — | NONE | — |
| P08-04-04 | HTTP | V08 | NOT_STARTED | SUPPLEMENTARY |  | REQUIRED_SUPPORT | NONE | — |
| P08-04-05 | HTTPS | V08 | NOT_STARTED | SUPPLEMENTARY |  | REQUIRED_SUPPORT | NONE | — |
| P08-04-06 | SSH | V08 | NOT_STARTED | CORE | ORIG:O08-11 | — | NONE | — |
| P08-04-07 | DHCP | V08 | NOT_STARTED | SUPPLEMENTARY |  | RECOMMENDED | NONE | — |
| P08-04-08 | FTP | V08 | NOT_STARTED | SUPPLEMENTARY |  | OPTIONAL | NONE | — |
| P08-04-09 | SFTP | V08 | NOT_STARTED | EXPANDED | ORIG:O08-11 | — | NONE | — |

#### P08-05 — Linux Networking Tools

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P08-05-01 | `ip` | V08 | NOT_STARTED | CORE | ORIG:O08-13 | — | NONE | — |
| P08-05-02 | `ip addr` | V08 | NOT_STARTED | EXPANDED | ORIG:O08-13 | — | NONE | — |
| P08-05-03 | `ip link` | V08 | NOT_STARTED | EXPANDED | ORIG:O08-13 | — | NONE | — |
| P08-05-04 | `ip route` | V08 | NOT_STARTED | EXPANDED | ORIG:O08-13 | — | NONE | — |
| P08-05-05 | `ss` | V08 | NOT_STARTED | CORE | ORIG:O08-14 | — | NONE | — |
| P08-05-06 | `ping` | V08 | NOT_STARTED | CORE | ORIG:O08-15 | — | NONE | — |
| P08-05-07 | `traceroute` | V08 | NOT_STARTED | EXPANDED | ORIG:O08-15 | — | NONE | — |
| P08-05-08 | `tracepath` | V08 | NOT_STARTED | EXPANDED | ORIG:O08-15 | — | NONE | — |
| P08-05-09 | `netstat` | V08 | NOT_STARTED | EXPANDED | ORIG:O08-14 | — | NONE | — |
| P08-05-10 | `dig` | V08 | NOT_STARTED | EXPANDED | ORIG:O08-07 | — | NONE | — |
| P08-05-11 | `nslookup` | V08 | NOT_STARTED | EXPANDED | ORIG:O08-07 | — | NONE | — |
| P08-05-12 | `host` | V08 | NOT_STARTED | EXPANDED | ORIG:O08-07 | — | NONE | — |
| P08-05-13 | `curl` | V08 | NOT_STARTED | SUPPLEMENTARY |  | RECOMMENDED | NONE | — |
| P08-05-14 | `wget` | V08 | NOT_STARTED | SUPPLEMENTARY |  | RECOMMENDED | NONE | — |
| P08-05-15 | `tcpdump` | V08 | NOT_STARTED | CORE | ORIG:O08-16 | — | NONE | — |

#### P08-06 — Network Administration

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P08-06-01 | Network Interface | V08 | NOT_STARTED | EXPANDED | ORIG:O08-13 | — | NONE | — |
| P08-06-02 | Network Configuration | V08 | NOT_STARTED | EXPANDED | ORIG:O08-13 | — | NONE | — |
| P08-06-03 | NetworkManager | V08 | NOT_STARTED | SUPPLEMENTARY |  | RECOMMENDED | NONE | — |
| P08-06-04 | Firewall | V08 | NOT_STARTED | CORE | ORIG:O08-12 | — | NONE | RG-34 |
| P08-06-05 | Packet Filtering | V08 | NOT_STARTED | EXPANDED | ORIG:O08-12 | — | NONE | RG-22 |
| P08-06-06 | Port Management | V08 | NOT_STARTED | EXPANDED | ORIG:O08-08 ; ORIG:O08-14 | — | NONE | — |
| P08-06-07 | SSH Configuration | V08 | NOT_STARTED | EXPANDED | ORIG:O08-11 | — | NONE | RG-23 |
| P08-06-08 | SSH Key Authentication | V08 | NOT_STARTED | EXPANDED | ORIG:O08-11 | — | NONE | RG-33 |
| P08-06-09 | Network Troubleshooting | V08 | NOT_STARTED | EXPANDED | ORIG:O08-15 ; ORIG:O08-13 ; ORIG:O08-14 ; ORIG:O08-16 | — | NONE | RG-24 |

### P09 — فاز ۹: Storage

**Volume:** V09 — Storage

#### P09-01 — Storage Fundamentals

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P09-01-01 | Storage Architecture | V09 | NOT_STARTED | EXPANDED | ORIG:O09-01 | — | NONE | — |
| P09-01-02 | HDD | V09 | NOT_STARTED | CORE | ORIG:O09-01 | — | NONE | — |
| P09-01-03 | SSD | V09 | NOT_STARTED | CORE | ORIG:O09-01 | — | NONE | — |
| P09-01-04 | SATA | V09 | NOT_STARTED | EXPANDED | ORIG:O09-01 | — | NONE | — |
| P09-01-05 | NVMe | V09 | NOT_STARTED | EXPANDED | ORIG:O09-01 | — | NONE | — |
| P09-01-06 | Block Device | V09 | NOT_STARTED | EXPANDED | ORIG:O09-01 | — | NONE | RG-10 |
| P09-01-07 | Sector | V09 | NOT_STARTED | EXPANDED | ORIG:O09-01 | — | NONE | — |
| P09-01-08 | Block | V09 | NOT_STARTED | EXPANDED | ORIG:O09-01 | — | NONE | RG-08 |
| P09-01-09 | Storage Controller | V09 | NOT_STARTED | EXPANDED | ORIG:O09-01 | — | NONE | — |
| P09-01-10 | Device Identification | V09 | NOT_STARTED | EXPANDED | ORIG:O09-02 | — | NONE | — |

#### P09-02 — Partitioning

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P09-02-01 | Partition | V09 | NOT_STARTED | CORE | ORIG:O09-02 | — | NONE | — |
| P09-02-02 | Partition Table | V09 | NOT_STARTED | EXPANDED | ORIG:O09-02 | — | NONE | — |
| P09-02-03 | MBR | V09 | NOT_STARTED | CORE | ORIG:O09-03 | — | NONE | — |
| P09-02-04 | GPT | V09 | NOT_STARTED | CORE | ORIG:O09-03 | — | NONE | — |
| P09-02-05 | Primary Partition | V09 | NOT_STARTED | EXPANDED | ORIG:O09-03 | — | NONE | — |
| P09-02-06 | Extended Partition | V09 | NOT_STARTED | EXPANDED | ORIG:O09-03 | — | NONE | — |
| P09-02-07 | Logical Partition | V09 | NOT_STARTED | EXPANDED | ORIG:O09-03 | — | NONE | — |
| P09-02-08 | EFI System Partition | V09 | NOT_STARTED | EXPANDED | ORIG:O09-03 | — | NONE | — |
| P09-02-09 | Partition Alignment | V09 | NOT_STARTED | EXPANDED | ORIG:O09-02 | — | NONE | — |
| P09-02-10 | `fdisk` | V09 | NOT_STARTED | EXPANDED | ORIG:O09-02 | — | NONE | — |
| P09-02-11 | `gdisk` | V09 | NOT_STARTED | EXPANDED | ORIG:O09-02 | — | NONE | — |
| P09-02-12 | `parted` | V09 | NOT_STARTED | EXPANDED | ORIG:O09-02 | — | NONE | — |
| P09-02-13 | `lsblk` | V09 | NOT_STARTED | EXPANDED | ORIG:O09-02 | — | NONE | — |
| P09-02-14 | `blkid` | V09 | NOT_STARTED | EXPANDED | ORIG:O09-02 | — | NONE | — |

#### P09-03 — Mounting

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P09-03-01 | Mount | V09 | NOT_STARTED | CORE | ORIG:O09-04 | — | NONE | RG-11 |
| P09-03-02 | Mount Point | V09 | NOT_STARTED | EXPANDED | ORIG:O09-04 | — | NONE | RG-12 |
| P09-03-03 | `mount` | V09 | NOT_STARTED | EXPANDED | ORIG:O09-04 | — | NONE | — |
| P09-03-04 | `umount` | V09 | NOT_STARTED | EXPANDED | ORIG:O09-04 | — | NONE | — |
| P09-03-05 | `/etc/fstab` | V09 | NOT_STARTED | EXPANDED | ORIG:O09-04 | — | NONE | — |
| P09-03-06 | UUID | V09 | NOT_STARTED | EXPANDED | ORIG:O09-04 | — | NONE | — |
| P09-03-07 | Filesystem Mount Options | V09 | NOT_STARTED | EXPANDED | ORIG:O09-04 | — | NONE | — |
| P09-03-08 | Automatic Mounting | V09 | NOT_STARTED | EXPANDED | ORIG:O09-04 | — | NONE | — |

#### P09-04 — Swap

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P09-04-01 | Swap Space | V09 | NOT_STARTED | CORE | ORIG:O09-05 | — | NONE | — |
| P09-04-02 | Swap Partition | V09 | NOT_STARTED | EXPANDED | ORIG:O09-05 | — | NONE | — |
| P09-04-03 | Swap File | V09 | NOT_STARTED | EXPANDED | ORIG:O09-05 | — | NONE | — |
| P09-04-04 | Swappiness | V09 | NOT_STARTED | EXPANDED | ORIG:O09-05 | — | NONE | — |
| P09-04-05 | `mkswap` | V09 | NOT_STARTED | EXPANDED | ORIG:O09-05 | — | NONE | — |
| P09-04-06 | `swapon` | V09 | NOT_STARTED | EXPANDED | ORIG:O09-05 | — | NONE | — |
| P09-04-07 | `swapoff` | V09 | NOT_STARTED | EXPANDED | ORIG:O09-05 | — | NONE | — |
| P09-04-08 | `/proc/swaps` | V09 | NOT_STARTED | EXPANDED | ORIG:O09-05 | — | NONE | — |

#### P09-05 — LVM

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P09-05-01 | Logical Volume Management | V09 | NOT_STARTED | CORE | ORIG:O09-06 | — | NONE | — |
| P09-05-02 | Physical Volume | V09 | NOT_STARTED | EXPANDED | ORIG:O09-06 | — | NONE | RG-05 |
| P09-05-03 | Volume Group | V09 | NOT_STARTED | EXPANDED | ORIG:O09-06 | — | NONE | RG-05 |
| P09-05-04 | Logical Volume | V09 | NOT_STARTED | EXPANDED | ORIG:O09-06 | — | NONE | RG-05 |
| P09-05-05 | PV | V09 | NOT_STARTED | EXPANDED | ORIG:O09-06 | — | NONE | RG-05 |
| P09-05-06 | VG | V09 | NOT_STARTED | EXPANDED | ORIG:O09-06 | — | NONE | RG-05 |
| P09-05-07 | LV | V09 | NOT_STARTED | EXPANDED | ORIG:O09-06 | — | NONE | RG-05 |
| P09-05-08 | `pvcreate` | V09 | NOT_STARTED | EXPANDED | ORIG:O09-06 | — | NONE | — |
| P09-05-09 | `vgcreate` | V09 | NOT_STARTED | EXPANDED | ORIG:O09-06 | — | NONE | — |
| P09-05-10 | `lvcreate` | V09 | NOT_STARTED | EXPANDED | ORIG:O09-06 | — | NONE | — |
| P09-05-11 | Volume Extension | V09 | NOT_STARTED | EXPANDED | ORIG:O09-06 | — | NONE | — |
| P09-05-12 | Volume Reduction | V09 | NOT_STARTED | EXPANDED | ORIG:O09-06 | — | NONE | — |
| P09-05-13 | LVM Snapshots | V09 | NOT_STARTED | EXPANDED | ORIG:O09-06 | — | NONE | — |

#### P09-06 — RAID

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P09-06-01 | RAID Fundamentals | V09 | NOT_STARTED | EXPANDED | MSEC:P09-06 | — | NONE | — |
| P09-06-02 | RAID 0 | V09 | NOT_STARTED | EXPANDED | ORIG:O09-07 | — | NONE | — |
| P09-06-03 | RAID 1 | V09 | NOT_STARTED | EXPANDED | ORIG:O09-07 | — | NONE | — |
| P09-06-04 | RAID 5 | V09 | NOT_STARTED | EXPANDED | ORIG:O09-07 | — | NONE | — |
| P09-06-05 | RAID 6 | V09 | NOT_STARTED | EXPANDED | ORIG:O09-07 | — | NONE | — |
| P09-06-06 | RAID 10 | V09 | NOT_STARTED | EXPANDED | ORIG:O09-07 | — | NONE | — |
| P09-06-07 | Software RAID | V09 | NOT_STARTED | EXPANDED | ORIG:O09-07 | — | NONE | — |
| P09-06-08 | `mdadm` | V09 | NOT_STARTED | EXPANDED | ORIG:O09-07 | — | NONE | — |
| P09-06-09 | RAID Recovery | V09 | NOT_STARTED | EXPANDED | ORIG:O09-07 | — | NONE | — |

#### P09-07 — Linux Filesystems

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P09-07-01 | Filesystem Fundamentals | V09 | NOT_STARTED | EXPANDED | ORIG:O09-08 ; ORIG:O09-09 ; ORIG:O09-10 | — | NONE | RG-43 |
| P09-07-02 | ext4 | V09 | NOT_STARTED | CORE | ORIG:O09-08 | — | NONE | — |
| P09-07-03 | XFS | V09 | NOT_STARTED | CORE | ORIG:O09-09 | — | NONE | — |
| P09-07-04 | Btrfs | V09 | NOT_STARTED | CORE | ORIG:O09-10 | — | NONE | — |
| P09-07-05 | Filesystem Creation | V09 | NOT_STARTED | EXPANDED | ORIG:O09-08 ; ORIG:O09-09 ; ORIG:O09-10 | — | NONE | — |
| P09-07-06 | Filesystem Checking | V09 | NOT_STARTED | EXPANDED | ORIG:O09-08 ; ORIG:O09-09 ; ORIG:O09-10 | — | NONE | — |
| P09-07-07 | Filesystem Repair | V09 | NOT_STARTED | EXPANDED | ORIG:O09-08 ; ORIG:O09-09 ; ORIG:O09-10 | — | NONE | — |
| P09-07-08 | `mkfs` | V09 | NOT_STARTED | EXPANDED | ORIG:O09-08 ; ORIG:O09-09 ; ORIG:O09-10 | — | NONE | — |
| P09-07-09 | `fsck` | V09 | NOT_STARTED | EXPANDED | ORIG:O09-08 ; ORIG:O09-09 ; ORIG:O09-10 | — | NONE | — |
| P09-07-10 | Filesystem Features | V09 | NOT_STARTED | EXPANDED | ORIG:O09-08 ; ORIG:O09-09 ; ORIG:O09-10 | — | NONE | — |
| P09-07-11 | Filesystem Comparison | V09 | NOT_STARTED | EXPANDED | ORIG:O09-08 ; ORIG:O09-09 ; ORIG:O09-10 | — | NONE | — |

### P10 — فاز ۱۰: Bash & Shell Scripting

**Volume:** V10 — Bash & Shell Scripting

#### P10-01 — Shell Fundamentals

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P10-01-01 | Shell | V10 | NOT_STARTED | EXPANDED | ORIG:O10-01 | — | NONE | RG-07 |
| P10-01-02 | Bash | V10 | NOT_STARTED | CORE | ORIG:O10-01 | — | NONE | — |
| P10-01-03 | Bash Architecture | V10 | NOT_STARTED | EXPANDED | ORIG:O10-01 | — | NONE | — |
| P10-01-04 | Interactive Shell | V10 | NOT_STARTED | EXPANDED | ORIG:O10-01 | — | NONE | — |
| P10-01-05 | Non-Interactive Shell | V10 | NOT_STARTED | EXPANDED | ORIG:O10-01 | — | NONE | — |
| P10-01-06 | Login Shell | V10 | NOT_STARTED | EXPANDED | ORIG:O10-01 | — | NONE | — |
| P10-01-07 | Non-Login Shell | V10 | NOT_STARTED | EXPANDED | ORIG:O10-01 | — | NONE | — |
| P10-01-08 | Shell Configuration Files | V10 | NOT_STARTED | EXPANDED | ORIG:O10-01 | — | NONE | — |
| P10-01-09 | `.bashrc` | V10 | NOT_STARTED | EXPANDED | ORIG:O10-01 | — | NONE | — |
| P10-01-10 | `.bash_profile` | V10 | NOT_STARTED | EXPANDED | ORIG:O10-01 | — | NONE | — |
| P10-01-11 | `.profile` | V10 | NOT_STARTED | EXPANDED | ORIG:O10-01 | — | NONE | — |

#### P10-02 — Variables

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P10-02-01 | Variables | V10 | NOT_STARTED | CORE | ORIG:O10-02 | — | NONE | — |
| P10-02-02 | Environment Variables | V10 | NOT_STARTED | EXPANDED | ORIG:O10-02 | — | NONE | — |
| P10-02-03 | Local Variables | V10 | NOT_STARTED | EXPANDED | ORIG:O10-02 | — | NONE | — |
| P10-02-04 | Export | V10 | NOT_STARTED | EXPANDED | ORIG:O10-02 | — | NONE | — |
| P10-02-05 | `export` | V10 | NOT_STARTED | EXPANDED | ORIG:O10-02 | — | NONE | — |
| P10-02-06 | `env` | V10 | NOT_STARTED | EXPANDED | ORIG:O10-02 | — | NONE | — |
| P10-02-07 | `printenv` | V10 | NOT_STARTED | EXPANDED | ORIG:O10-02 | — | NONE | — |
| P10-02-08 | `$PATH` | V10 | NOT_STARTED | EXPANDED | ORIG:O10-02 | — | NONE | — |
| P10-02-09 | `$HOME` | V10 | NOT_STARTED | EXPANDED | ORIG:O10-02 | — | NONE | — |
| P10-02-10 | `$USER` | V10 | NOT_STARTED | EXPANDED | ORIG:O10-02 | — | NONE | — |
| P10-02-11 | `$SHELL` | V10 | NOT_STARTED | EXPANDED | ORIG:O10-02 | — | NONE | — |

#### P10-03 — Expansion

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P10-03-01 | Parameter Expansion | V10 | NOT_STARTED | EXPANDED | ORIG:O10-03 | — | NONE | — |
| P10-03-02 | Command Substitution | V10 | NOT_STARTED | EXPANDED | ORIG:O10-03 | — | NONE | — |
| P10-03-03 | Arithmetic Expansion | V10 | NOT_STARTED | EXPANDED | ORIG:O10-03 | — | NONE | — |
| P10-03-04 | Brace Expansion | V10 | NOT_STARTED | EXPANDED | ORIG:O10-03 | — | NONE | — |
| P10-03-05 | Tilde Expansion | V10 | NOT_STARTED | EXPANDED | ORIG:O10-03 | — | NONE | — |
| P10-03-06 | Process Substitution | V10 | NOT_STARTED | EXPANDED | ORIG:O10-03 | — | NONE | — |

#### P10-04 — Quoting & Globbing

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P10-04-01 | Single Quotes | V10 | NOT_STARTED | EXPANDED | ORIG:O10-04 | — | NONE | — |
| P10-04-02 | Double Quotes | V10 | NOT_STARTED | EXPANDED | ORIG:O10-04 | — | NONE | — |
| P10-04-03 | Escape Character | V10 | NOT_STARTED | EXPANDED | ORIG:O10-04 | — | NONE | — |
| P10-04-04 | Word Splitting | V10 | NOT_STARTED | EXPANDED | ORIG:O10-04 ; ORIG:O10-03 | — | NONE | — |
| P10-04-05 | Filename Expansion | V10 | NOT_STARTED | EXPANDED | ORIG:O10-05 ; ORIG:O10-03 | — | NONE | — |
| P10-04-06 | Globbing | V10 | NOT_STARTED | CORE | ORIG:O10-05 | — | NONE | — |
| P10-04-07 | Wildcards | V10 | NOT_STARTED | EXPANDED | ORIG:O10-05 | — | NONE | — |
| P10-04-08 | `*` | V10 | NOT_STARTED | EXPANDED | ORIG:O10-05 | — | NONE | — |
| P10-04-09 | `?` | V10 | NOT_STARTED | EXPANDED | ORIG:O10-05 | — | NONE | — |
| P10-04-10 | `[]` | V10 | NOT_STARTED | EXPANDED | ORIG:O10-05 | — | NONE | — |

#### P10-05 — Bash Functions

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P10-05-01 | Functions | V10 | NOT_STARTED | CORE | ORIG:O10-06 | — | NONE | — |
| P10-05-02 | Function Arguments | V10 | NOT_STARTED | EXPANDED | ORIG:O10-06 | — | NONE | — |
| P10-05-03 | Positional Parameters | V10 | NOT_STARTED | EXPANDED | ORIG:O10-06 | — | NONE | — |
| P10-05-04 | `$1` | V10 | NOT_STARTED | EXPANDED | ORIG:O10-06 | — | NONE | — |
| P10-05-05 | `$2` | V10 | NOT_STARTED | EXPANDED | ORIG:O10-06 | — | NONE | — |
| P10-05-06 | `$@` | V10 | NOT_STARTED | EXPANDED | ORIG:O10-06 | — | NONE | — |
| P10-05-07 | `$*` | V10 | NOT_STARTED | EXPANDED | ORIG:O10-06 | — | NONE | — |
| P10-05-08 | `$#` | V10 | NOT_STARTED | EXPANDED | ORIG:O10-06 | — | NONE | — |
| P10-05-09 | `$?` | V10 | NOT_STARTED | EXPANDED | ORIG:O10-06 | — | NONE | — |
| P10-05-10 | `return` | V10 | NOT_STARTED | EXPANDED | ORIG:O10-06 | — | NONE | — |
| P10-05-11 | `exit` | V10 | NOT_STARTED | EXPANDED | ORIG:O10-06 | — | NONE | — |

#### P10-06 — Conditional Statements

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P10-06-01 | Conditions | V10 | NOT_STARTED | CORE | ORIG:O10-07 | — | NONE | — |
| P10-06-02 | `if` | V10 | NOT_STARTED | EXPANDED | ORIG:O10-07 | — | NONE | — |
| P10-06-03 | `elif` | V10 | NOT_STARTED | EXPANDED | ORIG:O10-07 | — | NONE | — |
| P10-06-04 | `else` | V10 | NOT_STARTED | EXPANDED | ORIG:O10-07 | — | NONE | — |
| P10-06-05 | `case` | V10 | NOT_STARTED | EXPANDED | ORIG:O10-07 | — | NONE | — |
| P10-06-06 | `test` | V10 | NOT_STARTED | EXPANDED | ORIG:O10-07 | — | NONE | — |
| P10-06-07 | `[ ]` | V10 | NOT_STARTED | EXPANDED | ORIG:O10-07 | — | NONE | — |
| P10-06-08 | `[[ ]]` | V10 | NOT_STARTED | EXPANDED | ORIG:O10-07 | — | NONE | — |
| P10-06-09 | String Comparison | V10 | NOT_STARTED | EXPANDED | ORIG:O10-07 | — | NONE | — |
| P10-06-10 | Numeric Comparison | V10 | NOT_STARTED | EXPANDED | ORIG:O10-07 | — | NONE | — |
| P10-06-11 | File Tests | V10 | NOT_STARTED | EXPANDED | ORIG:O10-07 | — | NONE | — |

#### P10-07 — Loops

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P10-07-01 | `for` | V10 | NOT_STARTED | EXPANDED | ORIG:O10-08 | — | NONE | — |
| P10-07-02 | `while` | V10 | NOT_STARTED | EXPANDED | ORIG:O10-08 | — | NONE | — |
| P10-07-03 | `until` | V10 | NOT_STARTED | EXPANDED | ORIG:O10-08 | — | NONE | — |
| P10-07-04 | `break` | V10 | NOT_STARTED | EXPANDED | ORIG:O10-08 | — | NONE | — |
| P10-07-05 | `continue` | V10 | NOT_STARTED | EXPANDED | ORIG:O10-08 | — | NONE | — |
| P10-07-06 | Loop Control | V10 | NOT_STARTED | EXPANDED | ORIG:O10-08 | — | NONE | — |

#### P10-08 — Shell Scripting

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P10-08-01 | Script Structure | V10 | NOT_STARTED | EXPANDED | ORIG:O10-09 | — | NONE | — |
| P10-08-02 | Shebang | V10 | NOT_STARTED | EXPANDED | ORIG:O10-09 | — | NONE | — |
| P10-08-03 | Script Permissions | V10 | NOT_STARTED | EXPANDED | ORIG:O10-09 | — | NONE | — |
| P10-08-04 | Script Execution | V10 | NOT_STARTED | EXPANDED | ORIG:O10-09 | — | NONE | — |
| P10-08-05 | Exit Status | V10 | NOT_STARTED | EXPANDED | ORIG:O10-09 | — | NONE | — |
| P10-08-06 | Error Handling | V10 | NOT_STARTED | EXPANDED | ORIG:O10-09 | — | NONE | — |
| P10-08-07 | Input Handling | V10 | NOT_STARTED | EXPANDED | ORIG:O10-09 | — | NONE | — |
| P10-08-08 | Output Handling | V10 | NOT_STARTED | EXPANDED | ORIG:O10-09 | — | NONE | — |
| P10-08-09 | Debugging | V10 | NOT_STARTED | EXPANDED | ORIG:O10-09 | — | NONE | — |
| P10-08-10 | ShellCheck | V10 | NOT_STARTED | EXPANDED | ORIG:O10-09 | — | NONE | — |

#### P10-09 — Automation

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P10-09-01 | Cron | V10 | NOT_STARTED | CORE | ORIG:O10-10 | — | NONE | — |
| P10-09-02 | Crontab | V10 | NOT_STARTED | EXPANDED | ORIG:O10-10 | — | NONE | — |
| P10-09-03 | Cron Jobs | V10 | NOT_STARTED | EXPANDED | ORIG:O10-10 | — | NONE | — |
| P10-09-04 | `crontab` | V10 | NOT_STARTED | EXPANDED | ORIG:O10-10 | — | NONE | — |
| P10-09-05 | Scheduled Tasks | V10 | NOT_STARTED | EXPANDED | ORIG:O10-10 | — | NONE | — |

### P11 — فاز ۱۱: LPIC-1 Review

**Volume:** V11 — LPIC-1 Review

#### P11-01 — Review

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P11-01-01 | مرور Linux Architecture | V11 | NOT_STARTED | EXPANDED | ORIG:O11-01 | — | NONE | — |
| P11-01-02 | مرور Linux Internals | V11 | NOT_STARTED | EXPANDED | ORIG:O11-01 | — | NONE | — |
| P11-01-03 | مرور Boot Process | V11 | NOT_STARTED | EXPANDED | ORIG:O11-01 | — | NONE | — |
| P11-01-04 | مرور Process Management | V11 | NOT_STARTED | EXPANDED | ORIG:O11-01 | — | NONE | — |
| P11-01-05 | مرور Users & Permissions | V11 | NOT_STARTED | EXPANDED | ORIG:O11-01 | — | NONE | — |
| P11-01-06 | مرور Package Management | V11 | NOT_STARTED | EXPANDED | ORIG:O11-01 | — | NONE | — |
| P11-01-07 | مرور systemd | V11 | NOT_STARTED | EXPANDED | ORIG:O11-01 | — | NONE | — |
| P11-01-08 | مرور Logging | V11 | NOT_STARTED | EXPANDED | ORIG:O11-01 | — | NONE | — |
| P11-01-09 | مرور Networking | V11 | NOT_STARTED | EXPANDED | ORIG:O11-01 | — | NONE | — |
| P11-01-10 | مرور Storage | V11 | NOT_STARTED | EXPANDED | ORIG:O11-01 | — | NONE | — |
| P11-01-11 | مرور Bash | V11 | NOT_STARTED | EXPANDED | ORIG:O11-01 | — | NONE | — |

#### P11-02 — LPIC Examination Preparation

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P11-02-01 | LPIC-1 Exam 101 | V11 | NOT_STARTED | EXPANDED | ORIG:O11-02 | — | NONE | — |
| P11-02-02 | LPIC-1 Exam 102 | V11 | NOT_STARTED | EXPANDED | ORIG:O11-02 | — | NONE | — |
| P11-02-03 | LPIC Practice Tests | V11 | NOT_STARTED | CORE | ORIG:O11-02 | — | NONE | — |
| P11-02-04 | Command Review | V11 | NOT_STARTED | EXPANDED | ORIG:O11-01 ; ORIG:O11-02 | — | NONE | — |
| P11-02-05 | Configuration Review | V11 | NOT_STARTED | EXPANDED | ORIG:O11-01 ; ORIG:O11-02 | — | NONE | — |
| P11-02-06 | Troubleshooting Exercises | V11 | NOT_STARTED | EXPANDED | ORIG:O11-02 ; ORIG:O11-03 | — | NONE | — |

#### P11-03 — Practical Scenarios

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P11-03-01 | User Management Scenarios | V11 | NOT_STARTED | EXPANDED | ORIG:O11-03 | — | NONE | — |
| P11-03-02 | Permission Scenarios | V11 | NOT_STARTED | EXPANDED | ORIG:O11-03 | — | NONE | — |
| P11-03-03 | Package Management Scenarios | V11 | NOT_STARTED | EXPANDED | ORIG:O11-03 | — | NONE | — |
| P11-03-04 | Boot Troubleshooting | V11 | NOT_STARTED | EXPANDED | ORIG:O11-03 | — | NONE | RG-01 |
| P11-03-05 | Process Management Scenarios | V11 | NOT_STARTED | EXPANDED | ORIG:O11-03 | — | NONE | — |
| P11-03-06 | Networking Scenarios | V11 | NOT_STARTED | EXPANDED | ORIG:O11-03 | — | NONE | — |
| P11-03-07 | Storage Scenarios | V11 | NOT_STARTED | EXPANDED | ORIG:O11-03 | — | NONE | — |
| P11-03-08 | Shell Scripting Scenarios | V11 | NOT_STARTED | EXPANDED | ORIG:O11-03 | — | NONE | — |

### P12 — فاز ۱۲: Linux Administration

**Volume:** V12 — Linux Administration

#### P12-01 — System Administration

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P12-01-01 | Linux Administration Fundamentals | V12 | NOT_STARTED | EXPANDED | PHASE:P12 | — | NONE | — |
| P12-01-02 | System Configuration | V12 | NOT_STARTED | SUPPLEMENTARY |  | OPTIONAL | NONE | — |
| P12-01-03 | User Administration | V12 | NOT_STARTED | CORE | ORIG:O12-01 | — | NONE | RG-35 |
| P12-01-04 | Group Administration | V12 | NOT_STARTED | EXPANDED | ORIG:O12-01 | — | NONE | RG-35 |
| P12-01-05 | Service Administration | V12 | NOT_STARTED | EXPANDED | MSEC:P12-02 | — | NONE | RG-35 |
| P12-01-06 | Package Administration | V12 | NOT_STARTED | SUPPLEMENTARY |  | OPTIONAL | NONE | RG-35 |
| P12-01-07 | System Maintenance | V12 | NOT_STARTED | SUPPLEMENTARY |  | OPTIONAL | NONE | — |

#### P12-02 — Service Management

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P12-02-01 | Service Configuration | V12 | NOT_STARTED | EXPANDED | ORIG:O12-02 | — | NONE | RG-35 |
| P12-02-02 | Service Startup | V12 | NOT_STARTED | EXPANDED | ORIG:O12-02 | — | NONE | RG-15 |
| P12-02-03 | Service Shutdown | V12 | NOT_STARTED | EXPANDED | ORIG:O12-02 | — | NONE | — |
| P12-02-04 | Service Dependencies | V12 | NOT_STARTED | EXPANDED | ORIG:O12-02 | — | NONE | RG-25 |
| P12-02-05 | Service Troubleshooting | V12 | NOT_STARTED | EXPANDED | ORIG:O12-02 | — | NONE | RG-03 |
| P12-02-06 | Custom systemd Services | V12 | NOT_STARTED | EXPANDED | ORIG:O12-02 | — | NONE | — |

#### P12-03 — Backup

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P12-03-01 | Backup Fundamentals | V12 | NOT_STARTED | EXPANDED | MSEC:P12-03 | — | NONE | — |
| P12-03-02 | Full Backup | V12 | NOT_STARTED | EXPANDED | ORIG:O12-03 | — | NONE | — |
| P12-03-03 | Incremental Backup | V12 | NOT_STARTED | EXPANDED | ORIG:O12-03 | — | NONE | — |
| P12-03-04 | Differential Backup | V12 | NOT_STARTED | EXPANDED | ORIG:O12-03 | — | NONE | — |
| P12-03-05 | File Backup | V12 | NOT_STARTED | EXPANDED | ORIG:O12-03 | — | NONE | — |
| P12-03-06 | System Backup | V12 | NOT_STARTED | EXPANDED | ORIG:O12-03 | — | NONE | — |
| P12-03-07 | Backup Tools | V12 | NOT_STARTED | EXPANDED | ORIG:O12-03 | — | NONE | — |
| P12-03-08 | Backup Automation | V12 | NOT_STARTED | EXPANDED | ORIG:O12-03 | — | NONE | — |
| P12-03-09 | Backup Verification | V12 | NOT_STARTED | EXPANDED | ORIG:O12-03 | — | NONE | — |

#### P12-04 — Recovery

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P12-04-01 | Recovery Fundamentals | V12 | NOT_STARTED | EXPANDED | MSEC:P12-04 | — | NONE | — |
| P12-04-02 | File Recovery | V12 | NOT_STARTED | EXPANDED | ORIG:O12-04 | — | NONE | — |
| P12-04-03 | Filesystem Recovery | V12 | NOT_STARTED | EXPANDED | ORIG:O12-04 | — | NONE | — |
| P12-04-04 | Boot Recovery | V12 | NOT_STARTED | EXPANDED | ORIG:O12-04 | — | NONE | — |
| P12-04-05 | System Recovery | V12 | NOT_STARTED | EXPANDED | ORIG:O12-04 | — | NONE | — |
| P12-04-06 | Disaster Recovery | V12 | NOT_STARTED | EXPANDED | ORIG:O12-04 | — | NONE | — |
| P12-04-07 | Recovery Testing | V12 | NOT_STARTED | EXPANDED | ORIG:O12-04 | — | NONE | — |

#### P12-05 — Troubleshooting

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P12-05-01 | Troubleshooting Methodology | V12 | NOT_STARTED | EXPANDED | ORIG:O12-05 | — | NONE | RG-42 |
| P12-05-02 | Boot Troubleshooting | V12 | NOT_STARTED | EXPANDED | ORIG:O12-05 | — | NONE | RG-01 |
| P12-05-03 | Kernel Troubleshooting | V12 | NOT_STARTED | EXPANDED | ORIG:O12-05 | — | NONE | — |
| P12-05-04 | Process Troubleshooting | V12 | NOT_STARTED | EXPANDED | ORIG:O12-05 | — | NONE | RG-36 |
| P12-05-05 | Memory Troubleshooting | V12 | NOT_STARTED | EXPANDED | ORIG:O12-05 | — | NONE | RG-36 |
| P12-05-06 | Storage Troubleshooting | V12 | NOT_STARTED | EXPANDED | ORIG:O12-05 | — | NONE | — |
| P12-05-07 | Network Troubleshooting | V12 | NOT_STARTED | EXPANDED | ORIG:O12-05 | — | NONE | RG-24 |
| P12-05-08 | Service Troubleshooting | V12 | NOT_STARTED | EXPANDED | ORIG:O12-05 | — | NONE | RG-03 |
| P12-05-09 | Log Analysis | V12 | NOT_STARTED | EXPANDED | ORIG:O12-05 | — | NONE | RG-21 |

#### P12-06 — Performance Tuning

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P12-06-01 | Performance Analysis | V12 | NOT_STARTED | EXPANDED | ORIG:O12-06 | — | NONE | — |
| P12-06-02 | CPU Performance | V12 | NOT_STARTED | EXPANDED | ORIG:O12-06 | — | NONE | RG-32 |
| P12-06-03 | Memory Performance | V12 | NOT_STARTED | EXPANDED | ORIG:O12-06 | — | NONE | RG-32 |
| P12-06-04 | Disk Performance | V12 | NOT_STARTED | EXPANDED | ORIG:O12-06 | — | NONE | — |
| P12-06-05 | I/O Performance | V12 | NOT_STARTED | EXPANDED | ORIG:O12-06 | — | NONE | RG-32 |
| P12-06-06 | Network Performance | V12 | NOT_STARTED | EXPANDED | ORIG:O12-06 | — | NONE | — |
| P12-06-07 | Resource Optimization | V12 | NOT_STARTED | EXPANDED | ORIG:O12-06 | — | NONE | — |
| P12-06-08 | Bottleneck Analysis | V12 | NOT_STARTED | EXPANDED | ORIG:O12-06 | — | NONE | RG-31 |

### P13 — فاز ۱۳: DevOps Linux

**Volume:** V13 — DevOps Linux

#### P13-01 — Linux Isolation Fundamentals

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P13-01-01 | Process Isolation | V13 | NOT_STARTED | EXPANDED | ORIG:O13-02 | — | NONE | RG-44 |
| P13-01-02 | Resource Isolation | V13 | NOT_STARTED | EXPANDED | ORIG:O13-01 | — | NONE | RG-44 |
| P13-01-03 | Namespace Fundamentals | V13 | NOT_STARTED | EXPANDED | ORIG:O13-02 | — | NONE | — |
| P13-01-04 | cgroups Fundamentals | V13 | NOT_STARTED | EXPANDED | MSEC:P13-01 | — | NONE | — |
| P13-01-05 | Linux Namespaces | V13 | NOT_STARTED | CORE | ORIG:O13-02 | — | NONE | — |
| P13-01-06 | PID Namespace | V13 | NOT_STARTED | EXPANDED | ORIG:O13-02 | — | NONE | — |
| P13-01-07 | Network Namespace | V13 | NOT_STARTED | EXPANDED | ORIG:O13-02 | — | NONE | — |
| P13-01-08 | Mount Namespace | V13 | NOT_STARTED | EXPANDED | ORIG:O13-02 | — | NONE | — |
| P13-01-09 | UTS Namespace | V13 | NOT_STARTED | EXPANDED | ORIG:O13-02 | — | NONE | — |
| P13-01-10 | IPC Namespace | V13 | NOT_STARTED | EXPANDED | ORIG:O13-02 | — | NONE | — |
| P13-01-11 | User Namespace | V13 | NOT_STARTED | EXPANDED | ORIG:O13-02 | — | NONE | — |
| P13-01-12 | cgroups v1 | V13 | NOT_STARTED | EXPANDED | ORIG:O13-01 | — | NONE | — |
| P13-01-13 | cgroups v2 | V13 | NOT_STARTED | EXPANDED | ORIG:O13-01 | — | NONE | — |
| P13-01-14 | Resource Limits | V13 | NOT_STARTED | EXPANDED | ORIG:O13-01 | — | NONE | RG-38 |
| P13-01-15 | CPU Limits | V13 | NOT_STARTED | EXPANDED | ORIG:O13-01 | — | NONE | — |
| P13-01-16 | Memory Limits | V13 | NOT_STARTED | EXPANDED | ORIG:O13-01 | — | NONE | — |
| P13-01-17 | I/O Limits | V13 | NOT_STARTED | EXPANDED | ORIG:O13-01 | — | NONE | — |

#### P13-02 — Containerization

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P13-02-01 | Container Fundamentals | V13 | NOT_STARTED | EXPANDED | ORIG:O13-03 ; ORIG:O13-04 | — | NONE | — |
| P13-02-02 | Container Architecture | V13 | NOT_STARTED | EXPANDED | ORIG:O13-03 ; ORIG:O13-04 | — | NONE | — |
| P13-02-03 | Container Isolation | V13 | NOT_STARTED | EXPANDED | ORIG:O13-03 ; ORIG:O13-04 | — | NONE | RG-44 |
| P13-02-04 | Container Runtime | V13 | NOT_STARTED | CORE | ORIG:O13-04 | — | NONE | — |
| P13-02-05 | OCI | V13 | NOT_STARTED | EXPANDED | ORIG:O13-04 | — | NONE | RG-26 |
| P13-02-06 | OCI Runtime Specification | V13 | NOT_STARTED | EXPANDED | ORIG:O13-04 | — | NONE | — |
| P13-02-07 | Container Images | V13 | NOT_STARTED | EXPANDED | ORIG:O13-03 | — | NONE | — |
| P13-02-08 | Container Layers | V13 | NOT_STARTED | EXPANDED | ORIG:O13-03 | — | NONE | — |
| P13-02-09 | Container Filesystems | V13 | NOT_STARTED | EXPANDED | ORIG:O13-03 | — | NONE | — |
| P13-02-10 | Container Networking | V13 | NOT_STARTED | EXPANDED | ORIG:O13-03 | — | NONE | RG-27, RG-37 |
| P13-02-11 | Container Storage | V13 | NOT_STARTED | EXPANDED | ORIG:O13-03 | — | NONE | — |

#### P13-03 — Docker

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P13-03-01 | Docker Architecture | V13 | NOT_STARTED | EXPANDED | ORIG:O13-03 | — | NONE | — |
| P13-03-02 | Docker Engine | V13 | NOT_STARTED | EXPANDED | ORIG:O13-03 | — | NONE | — |
| P13-03-03 | Docker Daemon | V13 | NOT_STARTED | EXPANDED | ORIG:O13-03 | — | NONE | — |
| P13-03-04 | Docker Client | V13 | NOT_STARTED | EXPANDED | ORIG:O13-03 | — | NONE | — |
| P13-03-05 | Docker Images | V13 | NOT_STARTED | EXPANDED | ORIG:O13-03 | — | NONE | — |
| P13-03-06 | Docker Containers | V13 | NOT_STARTED | EXPANDED | ORIG:O13-03 | — | NONE | — |
| P13-03-07 | Docker Registry | V13 | NOT_STARTED | EXPANDED | ORIG:O13-03 | — | NONE | — |
| P13-03-08 | Docker Hub | V13 | NOT_STARTED | EXPANDED | ORIG:O13-03 | — | NONE | — |
| P13-03-09 | Dockerfile | V13 | NOT_STARTED | EXPANDED | ORIG:O13-03 | — | NONE | — |
| P13-03-10 | Docker Build | V13 | NOT_STARTED | EXPANDED | ORIG:O13-03 | — | NONE | — |
| P13-03-11 | Docker Run | V13 | NOT_STARTED | EXPANDED | ORIG:O13-03 | — | NONE | — |
| P13-03-12 | Docker Exec | V13 | NOT_STARTED | EXPANDED | ORIG:O13-03 | — | NONE | — |
| P13-03-13 | Docker Logs | V13 | NOT_STARTED | EXPANDED | ORIG:O13-03 | — | NONE | — |
| P13-03-14 | Docker Inspect | V13 | NOT_STARTED | EXPANDED | ORIG:O13-03 | — | NONE | — |
| P13-03-15 | Docker Volumes | V13 | NOT_STARTED | EXPANDED | ORIG:O13-03 | — | NONE | — |
| P13-03-16 | Docker Bind Mounts | V13 | NOT_STARTED | EXPANDED | ORIG:O13-03 | — | NONE | — |
| P13-03-17 | Docker Networks | V13 | NOT_STARTED | EXPANDED | ORIG:O13-03 | — | NONE | RG-37 |
| P13-03-18 | Docker Bridge Network | V13 | NOT_STARTED | EXPANDED | ORIG:O13-03 | — | NONE | — |
| P13-03-19 | Docker Host Network | V13 | NOT_STARTED | EXPANDED | ORIG:O13-03 | — | NONE | — |
| P13-03-20 | Docker Port Mapping | V13 | NOT_STARTED | EXPANDED | ORIG:O13-03 | — | NONE | — |
| P13-03-21 | Docker Environment Variables | V13 | NOT_STARTED | EXPANDED | ORIG:O13-03 | — | NONE | — |
| P13-03-22 | Docker Resource Limits | V13 | NOT_STARTED | EXPANDED | ORIG:O13-03 | — | NONE | RG-38 |
| P13-03-23 | Docker Security | V13 | NOT_STARTED | EXPANDED | ORIG:O13-03 | — | NONE | — |

#### P13-04 — Docker Compose

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P13-04-01 | Docker Compose | V13 | NOT_STARTED | SUPPLEMENTARY |  | OPTIONAL | NONE | — |
| P13-04-02 | Compose Architecture | V13 | NOT_STARTED | SUPPLEMENTARY |  | OPTIONAL | NONE | — |
| P13-04-03 | Compose YAML | V13 | NOT_STARTED | SUPPLEMENTARY |  | OPTIONAL | NONE | — |
| P13-04-04 | Services | V13 | NOT_STARTED | SUPPLEMENTARY |  | OPTIONAL | NONE | — |
| P13-04-05 | Networks | V13 | NOT_STARTED | SUPPLEMENTARY |  | OPTIONAL | NONE | — |
| P13-04-06 | Volumes | V13 | NOT_STARTED | SUPPLEMENTARY |  | OPTIONAL | NONE | — |
| P13-04-07 | Environment Configuration | V13 | NOT_STARTED | SUPPLEMENTARY |  | OPTIONAL | NONE | — |
| P13-04-08 | Service Dependencies | V13 | NOT_STARTED | SUPPLEMENTARY |  | OPTIONAL | NONE | RG-25 |
| P13-04-09 | Health Checks | V13 | NOT_STARTED | SUPPLEMENTARY |  | OPTIONAL | NONE | — |
| P13-04-10 | Multi-Container Applications | V13 | NOT_STARTED | SUPPLEMENTARY |  | OPTIONAL | NONE | — |
| P13-04-11 | Compose Lifecycle | V13 | NOT_STARTED | SUPPLEMENTARY |  | OPTIONAL | NONE | — |

#### P13-05 — Container Runtime

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P13-05-01 | Containerd | V13 | NOT_STARTED | EXPANDED | ORIG:O13-04 | — | NONE | — |
| P13-05-02 | runc | V13 | NOT_STARTED | EXPANDED | ORIG:O13-04 | — | NONE | — |
| P13-05-03 | CRI | V13 | NOT_STARTED | EXPANDED | ORIG:O13-04 | — | NONE | — |
| P13-05-04 | OCI | V13 | NOT_STARTED | EXPANDED | ORIG:O13-04 | — | NONE | RG-26 |
| P13-05-05 | Container Runtime Architecture | V13 | NOT_STARTED | EXPANDED | ORIG:O13-04 | — | NONE | — |
| P13-05-06 | Runtime Lifecycle | V13 | NOT_STARTED | EXPANDED | ORIG:O13-04 | — | NONE | — |
| P13-05-07 | Container Runtime Security | V13 | NOT_STARTED | EXPANDED | ORIG:O13-04 | — | NONE | — |

#### P13-06 — Kubernetes Foundations

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P13-06-01 | Kubernetes Fundamentals | V13 | NOT_STARTED | EXPANDED | MSEC:P13-06 | — | NONE | — |
| P13-06-02 | Kubernetes Architecture | V13 | NOT_STARTED | EXPANDED | ORIG:O13-05 | — | NONE | — |
| P13-06-03 | Control Plane | V13 | NOT_STARTED | EXPANDED | ORIG:O13-05 | — | NONE | — |
| P13-06-04 | Worker Node | V13 | NOT_STARTED | EXPANDED | ORIG:O13-05 | — | NONE | — |
| P13-06-05 | API Server | V13 | NOT_STARTED | EXPANDED | ORIG:O13-05 | — | NONE | — |
| P13-06-06 | Scheduler | V13 | NOT_STARTED | EXPANDED | ORIG:O13-05 | — | NONE | RG-16 |
| P13-06-07 | Controller Manager | V13 | NOT_STARTED | EXPANDED | ORIG:O13-05 | — | NONE | — |
| P13-06-08 | etcd | V13 | NOT_STARTED | EXPANDED | ORIG:O13-05 | — | NONE | — |
| P13-06-09 | Kubelet | V13 | NOT_STARTED | EXPANDED | ORIG:O13-05 | — | NONE | — |
| P13-06-10 | Kube-proxy | V13 | NOT_STARTED | EXPANDED | ORIG:O13-05 | — | NONE | — |
| P13-06-11 | Pod | V13 | NOT_STARTED | EXPANDED | ORIG:O13-05 | — | NONE | — |
| P13-06-12 | Deployment | V13 | NOT_STARTED | EXPANDED | ORIG:O13-05 | — | NONE | — |
| P13-06-13 | ReplicaSet | V13 | NOT_STARTED | EXPANDED | ORIG:O13-05 | — | NONE | — |
| P13-06-14 | Service | V13 | NOT_STARTED | EXPANDED | ORIG:O13-05 | — | NONE | — |
| P13-06-15 | ConfigMap | V13 | NOT_STARTED | EXPANDED | ORIG:O13-05 | — | NONE | — |
| P13-06-16 | Secret | V13 | NOT_STARTED | EXPANDED | ORIG:O13-05 | — | NONE | — |
| P13-06-17 | Namespace | V13 | NOT_STARTED | EXPANDED | ORIG:O13-05 | — | NONE | — |
| P13-06-18 | Persistent Volume | V13 | NOT_STARTED | EXPANDED | ORIG:O13-05 | — | NONE | — |
| P13-06-19 | Persistent Volume Claim | V13 | NOT_STARTED | EXPANDED | ORIG:O13-05 | — | NONE | — |
| P13-06-20 | Ingress | V13 | NOT_STARTED | EXPANDED | ORIG:O13-05 | — | NONE | — |
| P13-06-21 | Container Networking | V13 | NOT_STARTED | EXPANDED | ORIG:O13-05 | — | NONE | RG-27, RG-37 |
| P13-06-22 | Kubernetes Networking | V13 | NOT_STARTED | EXPANDED | ORIG:O13-05 | — | NONE | RG-37 |
| P13-06-23 | Kubernetes Storage | V13 | NOT_STARTED | EXPANDED | ORIG:O13-05 | — | NONE | — |
| P13-06-24 | Kubernetes CLI (`kubectl`) | V13 | NOT_STARTED | EXPANDED | ORIG:O13-05 | — | NONE | — |

### P14 — فاز ۱۴: Linux Security

**Volume:** V14 — Linux Security

#### P14-01 — SSH Security

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P14-01-01 | SSH Architecture | V14 | NOT_STARTED | EXPANDED | ORIG:O14-01 | — | NONE | — |
| P14-01-02 | SSH Authentication | V14 | NOT_STARTED | EXPANDED | ORIG:O14-01 | — | NONE | RG-33 |
| P14-01-03 | SSH Keys | V14 | NOT_STARTED | EXPANDED | ORIG:O14-01 | — | NONE | RG-33 |
| P14-01-04 | SSH Key Permissions | V14 | NOT_STARTED | EXPANDED | ORIG:O14-01 | — | NONE | — |
| P14-01-05 | SSH Configuration | V14 | NOT_STARTED | EXPANDED | ORIG:O14-01 | — | NONE | RG-23 |
| P14-01-06 | SSH Hardening | V14 | NOT_STARTED | CORE | ORIG:O14-01 | — | NONE | — |
| P14-01-07 | SSH Access Control | V14 | NOT_STARTED | EXPANDED | ORIG:O14-01 | — | NONE | — |
| P14-01-08 | Root Login Restrictions | V14 | NOT_STARTED | EXPANDED | ORIG:O14-01 | — | NONE | — |
| P14-01-09 | Password Authentication Restrictions | V14 | NOT_STARTED | EXPANDED | ORIG:O14-01 | — | NONE | — |

#### P14-02 — Mandatory Access Control

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P14-02-01 | MAC | V14 | NOT_STARTED | EXPANDED | ORIG:O14-02 | — | NONE | — |
| P14-02-02 | DAC | V14 | NOT_STARTED | EXPANDED | ORIG:O14-02 | — | NONE | — |
| P14-02-03 | SELinux | V14 | NOT_STARTED | CORE | ORIG:O14-02 | — | NONE | — |
| P14-02-04 | SELinux Architecture | V14 | NOT_STARTED | EXPANDED | ORIG:O14-02 | — | NONE | — |
| P14-02-05 | SELinux Modes | V14 | NOT_STARTED | EXPANDED | ORIG:O14-02 | — | NONE | — |
| P14-02-06 | SELinux Contexts | V14 | NOT_STARTED | EXPANDED | ORIG:O14-02 | — | NONE | — |
| P14-02-07 | SELinux Policies | V14 | NOT_STARTED | EXPANDED | ORIG:O14-02 | — | NONE | — |
| P14-02-08 | SELinux Troubleshooting | V14 | NOT_STARTED | EXPANDED | ORIG:O14-02 | — | NONE | — |
| P14-02-09 | AppArmor | V14 | NOT_STARTED | CORE | ORIG:O14-02 | — | NONE | — |
| P14-02-10 | AppArmor Profiles | V14 | NOT_STARTED | EXPANDED | ORIG:O14-02 | — | NONE | — |
| P14-02-11 | AppArmor Modes | V14 | NOT_STARTED | EXPANDED | ORIG:O14-02 | — | NONE | — |
| P14-02-12 | AppArmor Troubleshooting | V14 | NOT_STARTED | EXPANDED | ORIG:O14-02 | — | NONE | — |

#### P14-03 — Linux Capabilities

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P14-03-01 | Linux Capabilities | V14 | NOT_STARTED | CORE | ORIG:O14-04 | — | NONE | — |
| P14-03-02 | Capability Model | V14 | NOT_STARTED | EXPANDED | ORIG:O14-04 | — | NONE | — |
| P14-03-03 | Process Capabilities | V14 | NOT_STARTED | EXPANDED | ORIG:O14-04 | — | NONE | — |
| P14-03-04 | File Capabilities | V14 | NOT_STARTED | EXPANDED | ORIG:O14-04 | — | NONE | — |
| P14-03-05 | Effective Capabilities | V14 | NOT_STARTED | EXPANDED | ORIG:O14-04 | — | NONE | — |
| P14-03-06 | Permitted Capabilities | V14 | NOT_STARTED | EXPANDED | ORIG:O14-04 | — | NONE | — |
| P14-03-07 | Inheritable Capabilities | V14 | NOT_STARTED | EXPANDED | ORIG:O14-04 | — | NONE | — |
| P14-03-08 | Ambient Capabilities | V14 | NOT_STARTED | EXPANDED | ORIG:O14-04 | — | NONE | — |
| P14-03-09 | `getcap` | V14 | NOT_STARTED | EXPANDED | ORIG:O14-04 | — | NONE | — |
| P14-03-10 | `setcap` | V14 | NOT_STARTED | EXPANDED | ORIG:O14-04 | — | NONE | — |

#### P14-04 — Auditing

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P14-04-01 | Linux Auditing | V14 | NOT_STARTED | CORE | ORIG:O14-03 | — | NONE | RG-41 |
| P14-04-02 | Audit Framework | V14 | NOT_STARTED | EXPANDED | ORIG:O14-03 | — | NONE | — |
| P14-04-03 | auditd | V14 | NOT_STARTED | EXPANDED | ORIG:O14-03 | — | NONE | — |
| P14-04-04 | Audit Rules | V14 | NOT_STARTED | EXPANDED | ORIG:O14-03 | — | NONE | — |
| P14-04-05 | Audit Logs | V14 | NOT_STARTED | EXPANDED | ORIG:O14-03 | — | NONE | — |
| P14-04-06 | Security Event Monitoring | V14 | NOT_STARTED | EXPANDED | ORIG:O14-03 | — | NONE | — |
| P14-04-07 | System Activity Auditing | V14 | NOT_STARTED | EXPANDED | ORIG:O14-03 | — | NONE | RG-41 |

#### P14-05 — Firewall

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P14-05-01 | Firewall Fundamentals | V14 | NOT_STARTED | EXPANDED | ORIG:O14-05 | — | NONE | RG-34 |
| P14-05-02 | Packet Filtering | V14 | NOT_STARTED | EXPANDED | ORIG:O14-05 | — | NONE | RG-22 |
| P14-05-03 | Stateful Firewall | V14 | NOT_STARTED | EXPANDED | ORIG:O14-05 | — | NONE | — |
| P14-05-04 | Stateless Firewall | V14 | NOT_STARTED | EXPANDED | ORIG:O14-05 | — | NONE | — |
| P14-05-05 | Netfilter | V14 | NOT_STARTED | EXPANDED | ORIG:O14-05 | — | NONE | — |
| P14-05-06 | iptables | V14 | NOT_STARTED | EXPANDED | ORIG:O14-05 | — | NONE | — |
| P14-05-07 | nftables | V14 | NOT_STARTED | EXPANDED | ORIG:O14-05 | — | NONE | — |
| P14-05-08 | Firewall Rules | V14 | NOT_STARTED | EXPANDED | ORIG:O14-05 | — | NONE | — |
| P14-05-09 | Firewall Chains | V14 | NOT_STARTED | EXPANDED | ORIG:O14-05 | — | NONE | — |
| P14-05-10 | Firewall Policies | V14 | NOT_STARTED | EXPANDED | ORIG:O14-05 | — | NONE | — |
| P14-05-11 | Firewall Troubleshooting | V14 | NOT_STARTED | EXPANDED | ORIG:O14-05 | — | NONE | — |

#### P14-06 — System Hardening

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P14-06-01 | Linux Security Fundamentals | V14 | NOT_STARTED | EXPANDED | ORIG:O14-06 | — | NONE | — |
| P14-06-02 | Attack Surface | V14 | NOT_STARTED | EXPANDED | ORIG:O14-06 | — | NONE | — |
| P14-06-03 | Service Hardening | V14 | NOT_STARTED | EXPANDED | ORIG:O14-06 | — | NONE | — |
| P14-06-04 | Kernel Hardening | V14 | NOT_STARTED | EXPANDED | ORIG:O14-06 | — | NONE | — |
| P14-06-05 | User Security | V14 | NOT_STARTED | EXPANDED | ORIG:O14-06 | — | NONE | — |
| P14-06-06 | Permission Hardening | V14 | NOT_STARTED | EXPANDED | ORIG:O14-06 | — | NONE | — |
| P14-06-07 | Network Hardening | V14 | NOT_STARTED | EXPANDED | ORIG:O14-06 | — | NONE | — |
| P14-06-08 | Filesystem Security | V14 | NOT_STARTED | EXPANDED | ORIG:O14-06 | — | NONE | — |
| P14-06-09 | Secure Configuration | V14 | NOT_STARTED | EXPANDED | ORIG:O14-06 | — | NONE | — |
| P14-06-10 | Security Auditing | V14 | NOT_STARTED | EXPANDED | ORIG:O14-06 | — | NONE | RG-41 |

### P15 — فاز ۱۵: Advanced Linux

**Volume:** V15 — Advanced Linux

#### P15-01 — Kernel Modules

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P15-01-01 | Kernel Module Fundamentals | V15 | NOT_STARTED | EXPANDED | MSEC:P15-01 | — | NONE | — |
| P15-01-02 | Kernel Module Architecture | V15 | NOT_STARTED | EXPANDED | ORIG:O15-01 | — | NONE | — |
| P15-01-03 | Loadable Kernel Modules | V15 | NOT_STARTED | EXPANDED | ORIG:O15-01 | — | NONE | — |
| P15-01-04 | Module Loading | V15 | NOT_STARTED | EXPANDED | ORIG:O15-01 | — | NONE | — |
| P15-01-05 | Module Unloading | V15 | NOT_STARTED | EXPANDED | ORIG:O15-01 | — | NONE | — |
| P15-01-06 | `lsmod` | V15 | NOT_STARTED | EXPANDED | ORIG:O15-01 | — | NONE | — |
| P15-01-07 | `modprobe` | V15 | NOT_STARTED | EXPANDED | ORIG:O15-01 | — | NONE | — |
| P15-01-08 | `insmod` | V15 | NOT_STARTED | EXPANDED | ORIG:O15-01 | — | NONE | — |
| P15-01-09 | `rmmod` | V15 | NOT_STARTED | EXPANDED | ORIG:O15-01 | — | NONE | — |
| P15-01-10 | `modinfo` | V15 | NOT_STARTED | EXPANDED | ORIG:O15-01 | — | NONE | — |
| P15-01-11 | Module Dependencies | V15 | NOT_STARTED | EXPANDED | ORIG:O15-01 | — | NONE | — |
| P15-01-12 | Module Parameters | V15 | NOT_STARTED | EXPANDED | ORIG:O15-01 | — | NONE | — |
| P15-01-13 | Module Configuration | V15 | NOT_STARTED | EXPANDED | ORIG:O15-01 | — | NONE | — |
| P15-01-14 | Kernel Module Troubleshooting | V15 | NOT_STARTED | EXPANDED | ORIG:O15-01 | — | NONE | — |

#### P15-02 — Kernel Compilation

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P15-02-01 | Linux Kernel Source | V15 | NOT_STARTED | EXPANDED | ORIG:O15-02 | — | NONE | — |
| P15-02-02 | Kernel Configuration | V15 | NOT_STARTED | EXPANDED | ORIG:O15-02 | — | NONE | — |
| P15-02-03 | Kernel Build System | V15 | NOT_STARTED | EXPANDED | ORIG:O15-02 | — | NONE | — |
| P15-02-04 | Kconfig | V15 | NOT_STARTED | EXPANDED | ORIG:O15-02 | — | NONE | — |
| P15-02-05 | Make | V15 | NOT_STARTED | EXPANDED | ORIG:O15-02 | — | NONE | RG-20 |
| P15-02-06 | Kernel Compilation | V15 | NOT_STARTED | CORE | ORIG:O15-02 | — | NONE | — |
| P15-02-07 | Kernel Installation | V15 | NOT_STARTED | EXPANDED | ORIG:O15-02 | — | NONE | — |
| P15-02-08 | Kernel Modules Installation | V15 | NOT_STARTED | EXPANDED | ORIG:O15-02 | — | NONE | — |
| P15-02-09 | Custom Kernel | V15 | NOT_STARTED | EXPANDED | ORIG:O15-02 | — | NONE | — |
| P15-02-10 | Kernel Boot Configuration | V15 | NOT_STARTED | EXPANDED | ORIG:O15-02 | — | NONE | — |
| P15-02-11 | Kernel Upgrade | V15 | NOT_STARTED | EXPANDED | ORIG:O15-02 | — | NONE | — |
| P15-02-12 | Kernel Rollback | V15 | NOT_STARTED | EXPANDED | ORIG:O15-02 | — | NONE | — |

#### P15-03 — eBPF

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P15-03-01 | eBPF Fundamentals | V15 | NOT_STARTED | CORE | ORIG:O15-03 | — | NONE | — |
| P15-03-02 | eBPF Architecture | V15 | NOT_STARTED | EXPANDED | ORIG:O15-03 | — | NONE | — |
| P15-03-03 | eBPF Virtual Machine | V15 | NOT_STARTED | EXPANDED | ORIG:O15-03 | — | NONE | — |
| P15-03-04 | eBPF Programs | V15 | NOT_STARTED | EXPANDED | ORIG:O15-03 | — | NONE | — |
| P15-03-05 | eBPF Maps | V15 | NOT_STARTED | EXPANDED | ORIG:O15-03 | — | NONE | — |
| P15-03-06 | eBPF Verifier | V15 | NOT_STARTED | EXPANDED | ORIG:O15-03 | — | NONE | — |
| P15-03-07 | eBPF Helpers | V15 | NOT_STARTED | EXPANDED | ORIG:O15-03 | — | NONE | — |
| P15-03-08 | eBPF Hooks | V15 | NOT_STARTED | EXPANDED | ORIG:O15-03 | — | NONE | — |
| P15-03-09 | XDP | V15 | NOT_STARTED | EXPANDED | ORIG:O15-03 | — | NONE | — |
| P15-03-10 | BPF Tools | V15 | NOT_STARTED | EXPANDED | ORIG:O15-03 | — | NONE | — |
| P15-03-11 | eBPF Observability | V15 | NOT_STARTED | EXPANDED | ORIG:O15-03 | — | NONE | — |
| P15-03-12 | eBPF Networking (مقدماتی) | V15 | NOT_STARTED | EXPANDED | ORIG:O15-03 | — | NONE | — |

#### P15-04 — Performance Analysis

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P15-04-01 | Performance Analysis Fundamentals | V15 | NOT_STARTED | EXPANDED | MSEC:P15-04 | — | NONE | — |
| P15-04-02 | CPU Profiling | V15 | NOT_STARTED | EXPANDED | ORIG:O15-04 | — | NONE | RG-32 |
| P15-04-03 | Memory Profiling | V15 | NOT_STARTED | EXPANDED | ORIG:O15-04 | — | NONE | RG-32 |
| P15-04-04 | I/O Profiling | V15 | NOT_STARTED | EXPANDED | ORIG:O15-04 | — | NONE | RG-32 |
| P15-04-05 | Network Profiling | V15 | NOT_STARTED | EXPANDED | ORIG:O15-04 | — | NONE | — |
| P15-04-06 | System Bottleneck Analysis | V15 | NOT_STARTED | EXPANDED | ORIG:O15-04 | — | NONE | RG-31 |
| P15-04-07 | `perf` | V15 | NOT_STARTED | EXPANDED | ORIG:O15-04 | — | NONE | — |
| P15-04-08 | Flame Graphs | V15 | NOT_STARTED | EXPANDED | ORIG:O15-04 | — | NONE | — |
| P15-04-09 | System Tracing | V15 | NOT_STARTED | EXPANDED | ORIG:O15-04 | — | NONE | — |
| P15-04-10 | Kernel Tracing | V15 | NOT_STARTED | EXPANDED | ORIG:O15-04 | — | NONE | — |
| P15-04-11 | Performance Optimization | V15 | NOT_STARTED | EXPANDED | ORIG:O15-04 | — | NONE | — |

#### P15-05 — Advanced Debugging

| ID | Topic (Original wording) | Volume | Status | Class | Anchor | Necessity | Legacy | RG |
|---|---|---|---|---|---|---|---|---|
| P15-05-01 | Kernel Debugging | V15 | NOT_STARTED | EXPANDED | ORIG:O15-05 | — | NONE | — |
| P15-05-02 | Kernel Panic Analysis | V15 | NOT_STARTED | EXPANDED | ORIG:O15-05 | — | NONE | — |
| P15-05-03 | Oops Analysis | V15 | NOT_STARTED | EXPANDED | ORIG:O15-05 | — | NONE | — |
| P15-05-04 | Crash Dump | V15 | NOT_STARTED | EXPANDED | ORIG:O15-05 | — | NONE | — |
| P15-05-05 | Core Dump | V15 | NOT_STARTED | EXPANDED | ORIG:O15-05 | — | NONE | — |
| P15-05-06 | `gdb` | V15 | NOT_STARTED | EXPANDED | ORIG:O15-05 | — | NONE | — |
| P15-05-07 | `strace` | V15 | NOT_STARTED | EXPANDED | ORIG:O15-05 | — | NONE | — |
| P15-05-08 | `ltrace` | V15 | NOT_STARTED | EXPANDED | ORIG:O15-05 | — | NONE | — |
| P15-05-09 | `ftrace` | V15 | NOT_STARTED | EXPANDED | ORIG:O15-05 | — | NONE | — |
| P15-05-10 | `trace-cmd` | V15 | NOT_STARTED | EXPANDED | ORIG:O15-05 | — | NONE | — |
| P15-05-11 | `dmesg` Analysis | V15 | NOT_STARTED | EXPANDED | ORIG:O15-05 | — | NONE | RG-42 |
| P15-05-12 | Debug Symbols | V15 | NOT_STARTED | EXPANDED | ORIG:O15-05 | — | NONE | — |
| P15-05-13 | Advanced System Troubleshooting | V15 | NOT_STARTED | EXPANDED | ORIG:O15-05 | — | NONE | RG-42 |

## ضمیمهٔ A — گروه‌های تکرار (RG) (DC-10)

همهٔ 24 عبارت تکراری و 20 گروه تکرار معنایی ثبت شده‌اند و هیچ موضوعی حذف یا ادغام نشده است. وضعیت `APPROVED` فقط برای سه canonical مصوب مالک است؛ `PROPOSED` یعنی پیشنهاد قابل‌اتکا ولی تأییدنشده؛ `OPEN` یعنی تمایز هنوز تعیین نشده و هم‌ارزی فرض نشده؛ `NOT_REQUIRED` یعنی مفاهیم متمایزند. مطابق DC-10، هم‌پوشانی واقعی همهٔ گروه‌ها در Phase Planning هم باید بازبینی شود (OI-02).

| RG | نام | نوع | اعضا | حکم | canonical | secondary | secondary_depth | cross_reference | وضعیت | تمایز حل‌نشده / یادداشت |
|---|---|---|---|---|---|---|---|---|---|---|
| RG-01 | Boot Troubleshooting | PHRASE+SEMANTIC | P02-06-05, P11-03-04, P12-05-02, P02-04-10 | R3 | P12-05-02 | P02-06-05, P11-03-04, P02-04-10 | P02-06-05: INTRODUCTORY؛ P11-03-04: PRACTICAL؛ P02-04-10: PRACTICAL (مختص initramfs) | V02 → ارجاع رو به جلو به P12-05-02؛ V11 و V12 → ارجاع به عقب به P02. P02-06-05 باید به‌تنهایی قابل‌فهم باشد (V02 ده جلد پیش از V12 است) | APPROVED | P02-04-10 `initramfs Troubleshooting` عضو خانواده است ولی در 24 عبارت تکراری نبود؛ مرز آن با P12-05-02 در Phase Planning سنجیده شود |
| RG-02 | Unit Dependencies / Unit Relationships | PHRASE+SEMANTIC | P06-01-07, P06-01-08, P06-04-02 | R3 | P06-04-02 | P06-01-07, P06-01-08 | P06-01-07: INTRODUCTORY؛ P06-01-08: UNDETERMINED | هر سه به P06-04-02 ارجاع دهند | APPROVED | تفاوت P06-01-08 `Unit Relationships` با P06-01-07 `Unit Dependencies` تعریف نشده است؛ هم‌ارزی فرض نشد |
| RG-03 | Service Troubleshooting | PHRASE | P12-02-05, P12-05-08 | R3 | P12-05-08 | P12-02-05 | P12-02-05: PRACTICAL | P12-02-05 به P12-05-08 ارجاع دهد و `status`/`journalctl -u` را فقط ابزار معرفی کند | APPROVED | قوی‌ترین هم‌پوشانی در یک فاز؛ هم‌پوشانی واقعی در Phase Planning بازبینی شود |
| RG-04 | PTY / Pseudo Terminal | SEMANTIC | P01-07-11, P01-07-12 | S | P01-07-12 | P01-07-11 | P01-07-12: مفهوم (INTRODUCTORY)؛ P01-07-11: PRACTICAL/نمادگذاری (کاربرد PTY در `ssh`، `script` و ...) | ارجاع متقابل؛ بدون تعریف دوباره | PROPOSED | رودمپ اصلی هر دو را جدا ثبت کرده بود (O01-64 و O01-65)؛ نقش آموزشی مستقل ثبت شد ولی استقلال محتوایی در Phase Planning سنجیده شود. P01-07-10 `TTY` عضو مجاور است |
| RG-05 | PV/VG/LV و شکل کامل آن‌ها | SEMANTIC | P09-05-02, P09-05-03, P09-05-04, P09-05-05, P09-05-06, P09-05-07 | S | P09-05-02..04 | P09-05-05, P09-05-06, P09-05-07 | P09-05-02..04: INTRODUCTORY (ساختار و نقش لایه)؛ P09-05-05..07: PRACTICAL/نمادگذاری (خانوادهٔ دستورهای pv*/vg*/lv* و خروجی‌ها) | آیتم‌های اختصار فقط به آیتم‌های مفهومی و به P09-05-08..10 (دستورهای ایجاد) ارجاع دهند | PROPOSED | هدف آموزشی مستقل P09-05-05..07 ثابت نشده؛ ممکن است نام مستعار باشند. هم‌ارزی فرض نشد |
| RG-06 | Boot Time Analysis / systemd-analyze | SEMANTIC | P02-06-06, P06-04-10, P06-04-11, P06-04-12 | S | P06-04-10..12 | P02-06-06 | P02-06-06: INTRODUCTORY (اجزای زمان بوت: firmware، loader، kernel، userspace)؛ P06-04-10..12: PRACTICAL (ابزار و تفسیر) | P02-06-06 ⇄ P06-04-10؛ از P06 یک‌طرفه به P07-03-06 و P15-04-06 | PROPOSED | این گروه در گزارش مرحلهٔ ۲ نبود و اکنون ثبت شد؛ هر چهار آیتم SUPPLEMENTARY‌اند |
| RG-07 | Shell | PHRASE | P01-02-06, P10-01-01 | R1 | P10-01-01 | P01-02-06 | P01-02-06: INTRODUCTORY | ارجاع متقابل؛ توضیح کامل فقط در canonical؛ در رخداد ثانویه خلاصهٔ کوتاه و ارجاع | PROPOSED | هدف P01 فهم جایگاه، هدف P10 تسلط عملی. P10 نباید تعریف را از نو بنویسد. |
| RG-08 | Block | PHRASE | P01-05-04, P09-01-08 | R2 | NONE (مفاهیم متمایز) | P01-05-04, P09-01-08 | DISTINCT_CONCEPT | یادداشت تمایز در Phase Planning؛ ارجاع محتوایی لازم نیست | NOT_REQUIRED | هم‌نام با مفهوم متفاوت: دو معنای متفاوت (و یک معنای سوم در `Block Layer` در P01-10-04). یادداشت تمایز لازم است. |
| RG-09 | SIGPIPE | PHRASE | P01-06-17, P03-01-16 | R1 | P01-06-17 | P03-01-16 | P03-01-16: CATALOG_ENTRY | ارجاع متقابل؛ توضیح کامل فقط در canonical؛ در رخداد ثانویه خلاصهٔ کوتاه و ارجاع | PROPOSED | P03-01-16 فقط ورودی کوتاه و ارجاع باشد؛ تکرار توضیح مجاز نیست. |
| RG-10 | Block Device | PHRASE | P01-07-05, P09-01-06 | R1 | P01-07-05 | P09-01-06 | P09-01-06: PRACTICAL | ارجاع متقابل؛ توضیح کامل فقط در canonical؛ در رخداد ثانویه خلاصهٔ کوتاه و ارجاع | PROPOSED | P09 به مدل P01 ارجاع می‌دهد و روی کاربرد ذخیره‌سازی تمرکز می‌کند. |
| RG-11 | Mount | PHRASE | P01-08-09, P09-03-01 | R1 | DUAL: P01-08-09 و P09-03-01 | — | P01-08-09: MECHANISM؛ P09-03-01: PRACTICAL | ارجاع متقابل؛ توضیح کامل فقط در canonical؛ در رخداد ثانویه خلاصهٔ کوتاه و ارجاع | PROPOSED | محور تمایز مکانیزم/مدیریت است. رودمپ اصلی هم این تکرار را داشت (O01-70 و O09-04). |
| RG-12 | Mount Point | PHRASE | P01-08-10, P09-03-02 | R1 | P01-08-10 | P09-03-02 | P09-03-02: UNDETERMINED | ارجاع متقابل؛ توضیح کامل فقط در canonical؛ در رخداد ثانویه خلاصهٔ کوتاه و ارجاع | PROPOSED | همانند `Mount`. |
| RG-13 | Kernel Parameters | PHRASE | P02-02-05, P02-03-03 | R1 | UNDETERMINED | P02-02-05, P02-03-03 | P02-02-05: COMPLEMENTARY_SIDE؛ P02-03-03: COMPLEMENTARY_SIDE | ارجاع متقابل؛ توضیح کامل فقط در canonical؛ در رخداد ثانویه خلاصهٔ کوتاه و ارجاع | PROPOSED | دو جنبهٔ مکمل در بخش‌های مجاور. ارجاع متقابل کافی است. |
| RG-14 | PID 1 | PHRASE | P02-05-01, P06-01-02 | R1 | P06-01-02 | P02-05-01 | P02-05-01: INTRODUCTORY | ارجاع متقابل؛ توضیح کامل فقط در canonical؛ در رخداد ثانویه خلاصهٔ کوتاه و ارجاع | PROPOSED | P02-05-02 `Init Process` هم هم‌معناست (بخش ۵.۳). |
| RG-15 | Service Startup | PHRASE | P02-06-03, P12-02-02 | R1 | P02-06-03 | P12-02-02 | P12-02-02: PRACTICAL | ارجاع متقابل؛ توضیح کامل فقط در canonical؛ در رخداد ثانویه خلاصهٔ کوتاه و ارجاع | PROPOSED | هدف دوم مدیریت عملی است نه تعریف. |
| RG-16 | Scheduler | PHRASE | P03-04-01, P13-06-06 | R2 | NONE (مفاهیم متمایز) | P03-04-01, P13-06-06 | DISTINCT_CONCEPT | یادداشت تمایز در Phase Planning؛ ارجاع محتوایی لازم نیست | NOT_REQUIRED | هم‌نام با مفهوم متفاوت: هم‌نام ولی مفهوم کاملاً متفاوت. |
| RG-17 | Group | PHRASE | P04-01-02, P04-02-06 | R2 | NONE (مفاهیم متمایز) | P04-01-02, P04-02-06 | DISTINCT_CONCEPT | یادداشت تمایز در Phase Planning؛ ارجاع محتوایی لازم نیست | NOT_REQUIRED | هم‌نام با مفهوم متفاوت: یک مفهوم در دو نقش؛ P04-02-06 به P04-01-02 ارجاع بدهد. |
| RG-18 | Repository Configuration | PHRASE | P05-01-05, P05-04-04 | R1 | P05-01-05 | P05-04-04 | P05-04-04: SPECIFIC | ارجاع متقابل؛ توضیح کامل فقط در canonical؛ در رخداد ثانویه خلاصهٔ کوتاه و ارجاع | PROPOSED | نام P05-04-04 مختص RPM نیست. پیشنهاد: قید «(RPM/DNF)» فقط در یادداشت. معادل‌های APT (P05-02-04) و Pacman (P05-03-03) نام متفاوت دارند. |
| RG-19 | Package Cache | PHRASE | P05-01-13, P05-03-10 | R1 | P05-01-13 | P05-03-10 | P05-03-10: SPECIFIC | ارجاع متقابل؛ توضیح کامل فقط در canonical؛ در رخداد ثانویه خلاصهٔ کوتاه و ارجاع | PROPOSED | P05-03-10 فقط جزئیات Pacman را بگوید. |
| RG-20 | Make | PHRASE | P05-05-04, P15-02-05 | R1 | P05-05-04 | P15-02-05 | P15-02-05: ADVANCED | ارجاع متقابل؛ توضیح کامل فقط در canonical؛ در رخداد ثانویه خلاصهٔ کوتاه و ارجاع | PROPOSED | P15 فقط جنبهٔ کرنل را بگوید. |
| RG-21 | Log Analysis | PHRASE | P07-03-01, P12-05-09 | R1 | P07-03-01 | P12-05-09 | P12-05-09: UNDETERMINED | ارجاع متقابل؛ توضیح کامل فقط در canonical؛ در رخداد ثانویه خلاصهٔ کوتاه و ارجاع | PROPOSED | P12 به ابزارهای P07 ارجاع می‌دهد. |
| RG-22 | Packet Filtering | PHRASE | P08-06-05, P14-05-02 | R1 | P14-05-02 | P08-06-05 | P08-06-05: INTRODUCTORY | ارجاع متقابل؛ توضیح کامل فقط در canonical؛ در رخداد ثانویه خلاصهٔ کوتاه و ارجاع | PROPOSED | P08 فقط مقدمه. |
| RG-23 | SSH Configuration | PHRASE | P08-06-07, P14-01-05 | R1 | P08-06-07 | P14-01-05 | P14-01-05: UNDETERMINED | ارجاع متقابل؛ توضیح کامل فقط در canonical؛ در رخداد ثانویه خلاصهٔ کوتاه و ارجاع | PROPOSED | P14 روی گزینه‌های امنیتی تمرکز کند. |
| RG-24 | Network Troubleshooting | PHRASE | P08-06-09, P12-05-07 | R1 | P12-05-07 | P08-06-09 | P08-06-09: INTRODUCTORY | ارجاع متقابل؛ توضیح کامل فقط در canonical؛ در رخداد ثانویه خلاصهٔ کوتاه و ارجاع | PROPOSED | P08 به‌صورت تمرین ابزار بماند. |
| RG-25 | Service Dependencies | PHRASE | P12-02-04, P13-04-08 | R2 | NONE (مفاهیم متمایز) | P12-02-04, P13-04-08 | DISTINCT_CONCEPT | یادداشت تمایز در Phase Planning؛ ارجاع محتوایی لازم نیست | NOT_REQUIRED | هم‌نام با مفهوم متفاوت: دو فناوری متفاوت. |
| RG-26 | OCI | PHRASE | P13-02-05, P13-05-04 | R1 | P13-02-05 | P13-05-04 | P13-05-04: UNDETERMINED | ارجاع متقابل؛ توضیح کامل فقط در canonical؛ در رخداد ثانویه خلاصهٔ کوتاه و ارجاع | PROPOSED | P13-02-06 `OCI Runtime Specification` هم هم‌پوشان است؛ P13-05-04 فقط جنبهٔ Runtime را بگوید. |
| RG-27 | Container Networking | PHRASE | P13-02-10, P13-06-21 | R2 | NONE (مفاهیم متمایز) | P13-02-10, P13-06-21 | DISTINCT_CONCEPT | یادداشت تمایز در Phase Planning؛ ارجاع محتوایی لازم نیست | NOT_REQUIRED | هم‌نام با مفهوم متفاوت: P13-06-22 `Kubernetes Networking` و P13-03-17 `Docker Networks` هم‌ریشه‌اند. |
| RG-28 | PID 1 ↔ Init Process، systemd Initialization ↔ System Initialization | SEMANTIC | P02-05-01, P02-05-02, P02-05-03, P02-05-04 | S | OPEN | P02-05-01, P02-05-02, P02-05-03, P02-05-04 | UNDETERMINED | ارجاع متقابل پس از تعیین canonical | OPEN | مرز «PID 1» با «Init Process» و دو «Initialization» تعریف نشده است. P02-05-03 اکنون EXPANDED با Anchor `MSEC:P02-05` است. هم‌ارزی فرض نشد |
| RG-29 | Systemd Journal ↔ Journal ↔ journalctl ↔ Persistent Journal | SEMANTIC | P06-04-09, P07-01-12, P07-01-13, P07-01-14 | S | OPEN | P06-04-09, P07-01-12, P07-01-13, P07-01-14 | UNDETERMINED | ارجاع متقابل بین V06 و V07 | OPEN | پیشنهاد اولیه: معماری journald در P06-04-09 و کاربرد در P07-01-13..14؛ تقسیم میان دو فاز تعیین‌نشده است |
| RG-30 | System Logs ↔ /var/log ↔ Log Files | SEMANTIC | P07-01-02, P07-01-03, P07-01-04 | S | OPEN | P07-01-02, P07-01-03, P07-01-04 | UNDETERMINED | ارجاع متقابل | OPEN | سه آیتم هم‌پوشان در یک بخش؛ تمایز مفهوم/مکان/فایل تعریف نشده |
| RG-31 | System Bottlenecks ↔ Bottleneck Analysis ↔ System Bottleneck Analysis | SEMANTIC | P07-03-06, P12-06-08, P15-04-06 | S | OPEN | P07-03-06, P12-06-08, P15-04-06 | P07-03-06: INTRODUCTORY (با ابزار پایش)؛ P12-06-08: PRACTICAL (Tuning)؛ P15-04-06: ADVANCED (Profiling) | ارجاع رو به جلو/عقب بین V07، V12 و V15 | OPEN | سه نقش پیشنهادی ثبت شد ولی هم‌پوشانی واقعی بررسی نشده و canonical تعیین نشد |
| RG-32 | Memory/CPU/I-O: Analysis ↔ Performance ↔ Profiling | SEMANTIC | P07-03-03, P07-03-04, P07-03-05, P12-06-02, P12-06-03, P12-06-05, P15-04-02, P15-04-03, P15-04-04 | S | OPEN | P07-03-03, P07-03-04, P07-03-05, P12-06-02, P12-06-03, P12-06-05, P15-04-02, P15-04-03, P15-04-04 | V07: INTRODUCTORY؛ V12: PRACTICAL؛ V15: ADVANCED | ارجاع رو به جلو/عقب | OPEN | نُه آیتم در سه فاز؛ هدف متمایز هر فاز باید در Phase Planning تأیید شود |
| RG-33 | SSH Key Authentication ↔ SSH Authentication ↔ SSH Keys | SEMANTIC | P08-06-08, P14-01-02, P14-01-03 | S | OPEN | P08-06-08, P14-01-02, P14-01-03 | P08-06-08: PRACTICAL؛ P14-01-02/03: ADVANCED | ارجاع متقابل V08 و V14 | OPEN | تمایز «Authentication» و «Keys» تعریف نشده است |
| RG-34 | Firewall ↔ Firewall Fundamentals | SEMANTIC | P08-06-04, P14-05-01 | S | P14-05-01 | P08-06-04 | P08-06-04: INTRODUCTORY | P08 به P14-05 ارجاع رو به جلو دهد | PROPOSED | P14-05 اکنون Anchor-of-record موضوع O14-05 است؛ تعریف «پیشرفته» هنوز تعیین‌نشده (OI) |
| RG-35 | User/Group/Service/Package Administration ↔ بخش‌های فازهای قبل | SEMANTIC | P12-01-03, P12-01-04, P12-01-05, P12-01-06, P12-02-01 | S | OPEN | P12-01-03, P12-01-04, P12-01-05, P12-01-06, P12-02-01 | UNDETERMINED | ارجاع به P04، P05، P06 | OPEN | عنوان‌های مدیریتی بدون زیرموضوع‌اند؛ مرز محتوا با P04/P05/P06 تعریف نشده (P12-01-05 اکنون EXPANDED با `MSEC:P12-02`) |
| RG-36 | Process Troubleshooting ↔ Process Analysis | SEMANTIC | P12-05-04, P07-03-02, P12-05-05, P07-03-03 | S | OPEN | P12-05-04, P07-03-02, P12-05-05, P07-03-03 | P07-03: INTRODUCTORY؛ P12-05: PRACTICAL | ارجاع بین V07 و V12 | OPEN | تحلیل و عیب‌یابی از ابزار مشترک استفاده می‌کنند؛ تفکیک نقش تعیین‌نشده |
| RG-37 | Container/Kubernetes/Docker Networking | SEMANTIC | P13-02-10, P13-03-17, P13-06-21, P13-06-22 | S | OPEN | P13-02-10, P13-03-17, P13-06-21, P13-06-22 | P13-02-10: INTRODUCTORY؛ P13-03-17: PRACTICAL؛ P13-06-21/22: ADVANCED | ارجاع متقابل میان سه بخش | OPEN | چهار آیتم شبکه در سه بخش؛ نقش هر فناوری باید در Phase Planning تأیید شود |
| RG-38 | Resource Limits (cgroups ↔ Docker) | SEMANTIC | P13-01-14, P13-03-22 | S | P13-01-14 | P13-03-22 | P13-03-22: PRACTICAL | P13-03-22 به P13-01-14 ارجاع دهد | PROPOSED | Docker Resource Limits کاربرد cgroups است؛ هم‌ارزی کامل فرض نشد |
| RG-39 | Process Termination/Suspension/Resumption ↔ Signals | SEMANTIC | P03-02-05, P03-02-06, P03-02-07, P03-01-09, P03-01-13, P03-01-14 | S | OPEN | P03-02-05, P03-02-06, P03-02-07, P03-01-09, P03-01-13, P03-01-14 | UNDETERMINED | ارجاع متقابل | OPEN | عمل (kill) و Signal متناظر (SIGTERM/SIGSTOP/SIGCONT)؛ مرز عمل/سازوکار تعریف نشده |
| RG-40 | Job Control ↔ Terminal Job Control | SEMANTIC | P03-03-02, P03-03-10 | S | OPEN | P03-03-02, P03-03-10 | UNDETERMINED | ارجاع متقابل | OPEN | تمایز دو آیتم تعریف نشده |
| RG-41 | Linux Auditing ↔ System Activity Auditing ↔ Security Auditing | SEMANTIC | P14-04-01, P14-04-07, P14-06-10 | S | OPEN | P14-04-01, P14-04-07, P14-06-10 | UNDETERMINED | ارجاع متقابل میان P14-04 و P14-06 | OPEN | سه آیتم در دو بخش برای یک مفهوم؛ تفاوت تعریف نشده |
| RG-42 | Advanced System Troubleshooting ↔ Troubleshooting؛ dmesg Analysis ↔ dmesg | SEMANTIC | P15-05-13, P12-05-01, P15-05-11, P07-01-11 | S | OPEN | P15-05-13, P12-05-01, P15-05-11, P07-01-11 | P15-05: ADVANCED؛ P12-05-01: PRACTICAL؛ P07-01-11: INTRODUCTORY | ارجاع رو به جلو/عقب | OPEN | هم‌پوشانی فاز ۱۵ با فازهای ۷ و ۱۲؛ مرز تعیین نشد |
| RG-43 | Filesystem Fundamentals ↔ File System | SEMANTIC | P09-07-01, P01-05-01 | S | OPEN | P09-07-01, P01-05-01 | P01-05-01: INTRODUCTORY (سازوکار)؛ P09-07-01: PRACTICAL (انواع) | ارجاع متقابل V01 و V09 | OPEN | مقدمهٔ مفهومی در دو فاز؛ مرز تعیین نشد |
| RG-44 | Container Isolation ↔ Process/Resource Isolation | SEMANTIC | P13-02-03, P13-01-01, P13-01-02 | S | OPEN | P13-02-03, P13-01-01, P13-01-02 | UNDETERMINED | ارجاع متقابل | OPEN | ایزولاسیون در دو بخش؛ تمایز تعریف نشده |

جمع: 44 گروه؛ `APPROVED` = 3، `PROPOSED` = 21، `OPEN` = 15، `NOT_REQUIRED` = 5.

## ضمیمهٔ B — ردیابی 198 موضوع رودمپ اصلی (پنج بُعد DC-09)

ستون `ID(های) MASTER` برای Umbrella به `MSEC:` اشاره دارد. `class` و `confidence` ویژگی آیتم‌هاست و در بخش ۷ و ماتریس ثبت شده است. ستون «ادعای قدیمی» از `ORIGINAL_ROADMAP.md` گرفته شده و تأییدنشده است.

| Orig ID | موضوع رودمپ اصلی | ادعای قدیمی | map_type | map_completeness | ID(های) MASTER / Anchor-of-record | scope_flag | یادداشت |
|---|---|---|---|---|---|---|---|
| O01-01 | Unix | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-01-01 | NONE | — |
| O01-02 | GNU | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-01-02 | NONE | — |
| O01-03 | Linux Kernel | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-01-03 | NONE | — |
| O01-04 | GNU/Linux | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-01-04 | NONE | — |
| O01-05 | POSIX | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-01-05 | NONE | — |
| O01-06 | Everything is a File | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-01-06 | NONE | — |
| O01-07 | User Space | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-02-02 | NONE | — |
| O01-08 | Kernel Space | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-02-03 | NONE | — |
| O01-09 | System Call | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-02-04 | NONE | — |
| O01-10 | libc | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-02-05 | NONE | — |
| O01-11 | Shell | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-02-06 | NONE | — |
| O01-12 | Boot (مقدماتی) | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-02-07 | NONE | — |
| O01-13 | Program | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-03-01 | NONE | — |
| O01-14 | Process | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-03-02 | NONE | — |
| O01-15 | Thread | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-03-03 | NONE | — |
| O01-16 | PID / PPID | CLAIMED_UNVERIFIED | SPLIT | COMPLETE | P01-03-04، P01-03-05 | NONE | موضوع ترکیبی در رودمپ اصلی؛ در MASTER به: «PID»، «PPID» |
| O01-17 | Process Tree | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-03-06 | NONE | — |
| O01-18 | `fork()` | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-03-07 | NONE | — |
| O01-19 | `execve()` | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-03-09 | NONE | — |
| O01-20 | Wait | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-03-10 | NONE | — |
| O01-21 | Zombie | CLAIMED_UNVERIFIED | LIGHT | COMPLETE | P01-03-13 | NONE | نام کامل‌تر در MASTER: «Zombie Process» |
| O01-22 | Orphan | CLAIMED_UNVERIFIED | LIGHT | COMPLETE | P01-03-14 | NONE | نام کامل‌تر در MASTER: «Orphan Process» |
| O01-23 | Virtual Memory | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-04-02 | NONE | — |
| O01-24 | MMU | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-04-03 | NONE | — |
| O01-25 | Address Space | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-04-04 | NONE | — |
| O01-26 | Page | CLAIMED_UNVERIFIED | LIGHT | COMPLETE | P01-04-07 | NONE | نام کامل‌تر در MASTER: «Memory Page» |
| O01-27 | Stack | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-04-09 | NONE | — |
| O01-28 | Heap | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-04-10 | NONE | — |
| O01-29 | Data Segment | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-04-11 | NONE | — |
| O01-30 | Text Segment | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-04-13 | NONE | — |
| O01-31 | Segmentation Fault | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-04-14 | NONE | — |
| O01-32 | `mmap()` | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-04-15 | NONE | — |
| O01-33 | File System | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-05-01 | NONE | — |
| O01-34 | Superblock | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-05-03 | NONE | — |
| O01-35 | Block | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-05-04 | NONE | — |
| O01-36 | Inode | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-05-05 | NONE | — |
| O01-37 | Directory | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-05-06 | NONE | — |
| O01-38 | Metadata | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-05-07 | NONE | — |
| O01-39 | Hard Link | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-05-08 | NONE | — |
| O01-40 | Symbolic Link | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-05-09 | NONE | — |
| O01-41 | `mv` داخل و بین File Systemها | CLAIMED_UNVERIFIED | SPLIT | COMPLETE | P01-05-11، P01-05-12 | NONE | موضوع ترکیبی در رودمپ اصلی؛ در MASTER به: «`mv` داخل یک File System»، «`mv` بین دو File System» |
| O01-42 | File Descriptor | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-06-01 | NONE | — |
| O01-43 | stdin / stdout / stderr | CLAIMED_UNVERIFIED | SPLIT | COMPLETE | P01-06-03، P01-06-04، P01-06-05 | NONE | موضوع ترکیبی در رودمپ اصلی؛ در MASTER به: «stdin»، «stdout»، «stderr» |
| O01-44 | `open()` | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-06-06 | NONE | — |
| O01-45 | `read()` | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-06-07 | NONE | — |
| O01-46 | `write()` | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-06-08 | NONE | — |
| O01-47 | `close()` | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-06-09 | NONE | — |
| O01-48 | Offset | CLAIMED_UNVERIFIED | LIGHT | COMPLETE | P01-06-10 | NONE | نام کامل‌تر در MASTER: «File Offset» |
| O01-49 | `dup()` | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-06-11 | NONE | — |
| O01-50 | `dup2()` | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-06-12 | NONE | — |
| O01-51 | Redirection | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-06-13 | NONE | — |
| O01-52 | Anonymous Pipe | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-06-14 | NONE | — |
| O01-53 | Pipe Buffer | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-06-15 | NONE | — |
| O01-54 | Blocking | CLAIMED_UNVERIFIED | LIGHT | COMPLETE | P01-06-16 | NONE | نام کامل‌تر در MASTER: «Blocking I/O» |
| O01-55 | `SIGPIPE` | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-06-17 | NONE | — |
| O01-56 | Named Pipe (FIFO) | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-06-18 | NONE | — |
| O01-57 | Device Driver | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-07-01 | NONE | — |
| O01-58 | `/dev` | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-07-02 | NONE | — |
| O01-59 | `/dev/null` | CLAIMED_UNVERIFIED | MATCH | COMPLETE | P01-07-03 | NONE | — |
| O01-60 | Character Device | NONE | MATCH | COMPLETE | P01-07-04 | NONE | — |
| O01-61 | Block Device | NONE | MATCH | COMPLETE | P01-07-05 | NONE | — |
| O01-62 | Major / Minor Number | NONE | SPLIT | COMPLETE | P01-07-06، P01-07-07 | NONE | موضوع ترکیبی در رودمپ اصلی؛ در MASTER به: «Major Number»، «Minor Number» |
| O01-63 | `mknod` | NONE | MATCH | COMPLETE | P01-07-09 | NONE | — |
| O01-64 | TTY / PTY | NONE | SPLIT | COMPLETE | P01-07-10، P01-07-11 | NONE | موضوع ترکیبی در رودمپ اصلی؛ در MASTER به: «TTY»، «PTY» |
| O01-65 | Pseudo Terminal | NONE | MATCH | COMPLETE | P01-07-12 | NONE | — |
| O01-66 | VFS | NONE | MATCH | COMPLETE | P01-08-01 | NONE | — |
| O01-67 | File Operations | NONE | MATCH | COMPLETE | P01-08-03 | NONE | — |
| O01-68 | Dentry | NONE | MATCH | COMPLETE | P01-08-07 | NONE | — |
| O01-69 | Path Lookup | NONE | MATCH | COMPLETE | P01-08-08 | NONE | — |
| O01-70 | Mount | NONE | MATCH | COMPLETE | P01-08-09 | NONE | — |
| O01-71 | Bind Mount | NONE | MATCH | COMPLETE | P01-08-11 | NONE | — |
| O01-72 | procfs | NONE | MATCH | COMPLETE | P01-09-01 | NONE | — |
| O01-73 | sysfs | NONE | MATCH | COMPLETE | P01-09-02 | NONE | — |
| O01-74 | udev | NONE | MATCH | COMPLETE | P01-09-03 | NONE | — |
| O01-75 | Kernel Information | NONE | MATCH | COMPLETE | P01-09-04 | NONE | — |
| O01-76 | Process Information | NONE | MATCH | COMPLETE | P01-09-05 | NONE | — |
| O01-77 | Page Cache | NONE | MATCH | COMPLETE | P01-10-02 | NONE | — |
| O01-78 | Buffer Cache | NONE | MATCH | COMPLETE | P01-10-03 | NONE | — |
| O01-79 | Block Layer | NONE | MATCH | COMPLETE | P01-10-04 | NONE | — |
| O01-80 | I/O Scheduler | NONE | MATCH | COMPLETE | P01-10-05 | NONE | — |
| O01-81 | نقشه ذهنی کل کرنل | NONE | SEMANTIC | COMPLETE | P01-11-01 | NONE | تفاوت صرفاً املایی «کرنل» و «Kernel»؛ همان «نقشه ذهنی کل Kernel». |
| O01-82 | آزمایشگاه جامع | NONE | LIGHT | COMPLETE | P01-11-08 | NONE | نام کامل‌تر در MASTER: «آزمایشگاه جامع Linux Internals» |
| O02-01 | BIOS | NONE | MATCH | COMPLETE | P02-01-01 | NONE | — |
| O02-02 | UEFI | NONE | MATCH | COMPLETE | P02-01-02 | NONE | — |
| O02-03 | GRUB | NONE | MATCH | COMPLETE | P02-02-02 | NONE | — |
| O02-04 | Linux Kernel Loading | NONE | MATCH | COMPLETE | P02-03-01 | NONE | — |
| O02-05 | initramfs | NONE | MATCH | COMPLETE | P02-04-01 | NONE | — |
| O02-06 | systemd | NONE | UMBRELLA | COMPLETE | MSEC:P02-05 | NONE | DC-04: «systemd» در فاز Boot معادل بخش Init System است؛ P02-05-03 به EXPANDED تغییر کرد. |
| O02-07 | Targets | NONE | LIGHT | COMPLETE | P02-06-01 | NONE | نام کامل‌تر در MASTER: «systemd Targets» |
| O02-08 | Service Startup | NONE | MATCH | COMPLETE | P02-06-03 | NONE | — |
| O03-01 | Signalها | NONE | UMBRELLA | COMPLETE | MSEC:P03-01 | NONE | DC-03: آیتم head-item EXPANDED شد؛ بخش Anchor-of-record است (بخش ۵ OWNER_DECISIONS). |
| O03-02 | Signal Handler | NONE | MATCH | COMPLETE | P03-01-06 | NONE | — |
| O03-03 | `kill` | NONE | MATCH | COMPLETE | P03-02-01 | NONE | — |
| O03-04 | `pkill` | NONE | MATCH | COMPLETE | P03-02-02 | NONE | — |
| O03-05 | `killall` | NONE | MATCH | COMPLETE | P03-02-03 | NONE | — |
| O03-06 | `nohup` | NONE | MATCH | COMPLETE | P03-02-04 | NONE | — |
| O03-07 | Job Control | NONE | MATCH | COMPLETE | P03-03-02 | NONE | — |
| O03-08 | Foreground / Background | NONE | SPLIT | COMPLETE | P03-03-03، P03-03-04 | NONE | موضوع ترکیبی در رودمپ اصلی؛ در MASTER به: «Foreground Process»، «Background Process» |
| O03-09 | Scheduler | NONE | MATCH | COMPLETE | P03-04-01 | NONE | — |
| O03-10 | nice / renice | NONE | SPLIT | COMPLETE | P03-04-05، P03-04-06 | NONE | موضوع ترکیبی در رودمپ اصلی؛ در MASTER به: «nice»، «renice» |
| O03-11 | CPU Scheduling | NONE | MATCH | COMPLETE | P03-04-02 | NONE | — |
| O04-01 | User | NONE | MATCH | COMPLETE | P04-01-01 | NONE | — |
| O04-02 | Group | NONE | MATCH | COMPLETE | P04-01-02 | NONE | — |
| O04-03 | UID | NONE | MATCH | COMPLETE | P04-01-03 | NONE | — |
| O04-04 | GID | NONE | MATCH | COMPLETE | P04-01-04 | NONE | — |
| O04-05 | chmod | NONE | MATCH | COMPLETE | P04-02-10 | NONE | — |
| O04-06 | chown | NONE | MATCH | COMPLETE | P04-02-11 | NONE | — |
| O04-07 | umask | NONE | MATCH | COMPLETE | P04-02-13 | NONE | — |
| O04-08 | ACL | NONE | MATCH | COMPLETE | P04-03-01 | NONE | — |
| O04-09 | SUID | NONE | MATCH | COMPLETE | P04-03-06 | NONE | — |
| O04-10 | SGID | NONE | MATCH | COMPLETE | P04-03-07 | NONE | — |
| O04-11 | Sticky Bit | NONE | MATCH | COMPLETE | P04-03-08 | NONE | — |
| O04-12 | PAM | NONE | MATCH | COMPLETE | P04-04-03 | NONE | — |
| O05-01 | Repository | NONE | LIGHT | COMPLETE | P05-01-04 | NONE | نام کامل‌تر در MASTER: «Package Repository» |
| O05-02 | Package | NONE | MATCH | COMPLETE | P05-01-01 | NONE | — |
| O05-03 | Dependency | NONE | LIGHT | COMPLETE | P05-01-06 | NONE | نام کامل‌تر در MASTER: «Package Dependency» |
| O05-04 | APT | NONE | MATCH | COMPLETE | P05-02-02 | NONE | — |
| O05-05 | DPKG | NONE | MATCH | COMPLETE | P05-02-03 | NONE | — |
| O05-06 | Pacman | NONE | MATCH | COMPLETE | P05-03-01 | NONE | — |
| O05-07 | RPM | NONE | MATCH | COMPLETE | P05-04-01 | NONE | — |
| O05-08 | DNF | NONE | MATCH | COMPLETE | P05-04-02 | NONE | — |
| O05-09 | Build From Source | NONE | UMBRELLA | COMPLETE | MSEC:P05-05 | NONE | کمبود محتوایی در سطح فهرست دیده نشد. نکتهٔ آموزشی: Uninstallation به وجود هدف uninstall در هر پروژه وابسته است. |
| O06-01 | Unit | NONE | MATCH | COMPLETE | P06-01-03 | NONE | — |
| O06-02 | Service | NONE | LIGHT | COMPLETE | P06-02-01 | NONE | نام کامل‌تر در MASTER: «Service Unit» |
| O06-03 | Timer | NONE | LIGHT | COMPLETE | P06-03-01 | NONE | نام کامل‌تر در MASTER: «Timer Unit» |
| O06-04 | Target | NONE | LIGHT | COMPLETE | P06-03-02 | NONE | نام کامل‌تر در MASTER: «Target Unit» |
| O06-05 | Socket Activation | NONE | MATCH | COMPLETE | P06-04-01 | NONE | — |
| O06-06 | Journal | NONE | LIGHT | COMPLETE | P06-04-09 | NONE | نام کامل‌تر در MASTER: «Systemd Journal» |
| O07-01 | `/var/log` | NONE | MATCH | COMPLETE | P07-01-03 | NONE | — |
| O07-02 | `journalctl` | NONE | MATCH | COMPLETE | P07-01-13 | NONE | — |
| O07-03 | `dmesg` | NONE | MATCH | COMPLETE | P07-01-11 | NONE | — |
| O07-04 | `top` | NONE | MATCH | COMPLETE | P07-02-02 | NONE | — |
| O07-05 | `htop` | NONE | MATCH | COMPLETE | P07-02-03 | NONE | — |
| O07-06 | `vmstat` | NONE | MATCH | COMPLETE | P07-02-06 | NONE | — |
| O07-07 | `iostat` | NONE | MATCH | COMPLETE | P07-02-07 | NONE | — |
| O07-08 | `free` | NONE | MATCH | COMPLETE | P07-02-05 | NONE | — |
| O07-09 | `uptime` | NONE | MATCH | COMPLETE | P07-02-04 | NONE | — |
| O08-01 | OSI | NONE | LIGHT | COMPLETE | P08-01-03 | NONE | نام کامل‌تر در MASTER: «OSI Model» |
| O08-02 | TCP/IP | NONE | LIGHT | COMPLETE | P08-01-11 | NONE | نام کامل‌تر در MASTER: «TCP/IP Model» |
| O08-03 | IP Address | NONE | MATCH | COMPLETE | P08-02-01 | NONE | — |
| O08-04 | CIDR | NONE | MATCH | COMPLETE | P08-02-08 | NONE | — |
| O08-05 | Routing | NONE | MATCH | COMPLETE | P08-02-14 | NONE | — |
| O08-06 | ARP | NONE | MATCH | COMPLETE | P08-02-13 | NONE | — |
| O08-07 | DNS | NONE | MATCH | COMPLETE | P08-04-01 | NONE | — |
| O08-08 | Socket | NONE | MATCH | COMPLETE | P08-03-07 | NONE | — |
| O08-09 | TCP | NONE | MATCH | COMPLETE | P08-03-01 | NONE | — |
| O08-10 | UDP | NONE | MATCH | COMPLETE | P08-03-02 | NONE | — |
| O08-11 | SSH | NONE | MATCH | COMPLETE | P08-04-06 | NONE | — |
| O08-12 | Firewall | NONE | MATCH | COMPLETE | P08-06-04 | NONE | — |
| O08-13 | `ip` | NONE | MATCH | COMPLETE | P08-05-01 | NONE | — |
| O08-14 | `ss` | NONE | MATCH | COMPLETE | P08-05-05 | NONE | — |
| O08-15 | `ping` | NONE | MATCH | COMPLETE | P08-05-06 | NONE | — |
| O08-16 | `tcpdump` | NONE | MATCH | COMPLETE | P08-05-15 | NONE | — |
| O09-01 | HDD / SSD | NONE | SPLIT | COMPLETE | P09-01-02، P09-01-03 | NONE | موضوع ترکیبی در رودمپ اصلی؛ در MASTER به: «HDD»، «SSD» |
| O09-02 | Partition | NONE | MATCH | COMPLETE | P09-02-01 | NONE | — |
| O09-03 | GPT / MBR | NONE | SPLIT | COMPLETE | P09-02-03، P09-02-04 | NONE | موضوع ترکیبی در رودمپ اصلی؛ در MASTER به: «MBR»، «GPT» |
| O09-04 | Mount | NONE | MATCH | COMPLETE | P09-03-01 | NONE | — |
| O09-05 | Swap | NONE | LIGHT | COMPLETE | P09-04-01 | NONE | نام کامل‌تر در MASTER: «Swap Space» |
| O09-06 | LVM | NONE | SEMANTIC | COMPLETE | P09-05-01 | NONE | LVM = گسترش اختصار «Logical Volume Management». |
| O09-07 | RAID | NONE | UMBRELLA | COMPLETE | MSEC:P09-06 | NONE | DC-03: آیتم head-item EXPANDED شد؛ بخش Anchor-of-record است (بخش ۵ OWNER_DECISIONS). |
| O09-08 | ext4 | NONE | MATCH | COMPLETE | P09-07-02 | NONE | — |
| O09-09 | xfs | NONE | MATCH | COMPLETE | P09-07-03 | NONE | — |
| O09-10 | btrfs | NONE | MATCH | COMPLETE | P09-07-04 | NONE | — |
| O10-01 | Bash | NONE | MATCH | COMPLETE | P10-01-02 | NONE | — |
| O10-02 | Variables | NONE | MATCH | COMPLETE | P10-02-01 | NONE | — |
| O10-03 | Expansion | NONE | UMBRELLA | COMPLETE | MSEC:P10-03 | NONE | کامل. Filename Expansion در P10-04-05 است؛ ارجاع لازم. |
| O10-04 | Quoting | NONE | UMBRELLA | COMPLETE | MSEC:P10-04 | NONE | کامل. |
| O10-05 | Globbing | NONE | MATCH | COMPLETE | P10-04-06 | NONE | — |
| O10-06 | Functions | NONE | MATCH | COMPLETE | P10-05-01 | NONE | — |
| O10-07 | Condition | NONE | LIGHT | COMPLETE | P10-06-01 | NONE | نام کامل‌تر در MASTER: «Conditions» |
| O10-08 | Loop | NONE | UMBRELLA | COMPLETE | MSEC:P10-07 | NONE | کامل. |
| O10-09 | Script | NONE | UMBRELLA | COMPLETE | MSEC:P10-08 | NONE | کامل. |
| O10-10 | Cron | NONE | MATCH | COMPLETE | P10-09-01 | NONE | — |
| O11-01 | مرور تمام مباحث | NONE | UMBRELLA | COMPLETE | MSEC:P11-01 | NAMING_AMBIGUITY | همهٔ فازهای ۱ تا ۱۰ پوشش داده شده‌اند. دو ابهام نام‌گذاری: «مرور Logging» عبارت Monitoring از فاز ۷ را ندارد و «مرور Process Management» عبارت Signals از فاز ۳ را ندارد (جزئیات در بخش ۶). |
| O11-02 | تست‌های LPIC | NONE | SEMANTIC | COMPLETE | P11-02-03 | NONE | «تست‌های LPIC» ترجمهٔ فارسی «LPIC Practice Tests». |
| O11-03 | سناریوهای عملی | NONE | UMBRELLA | COMPLETE | MSEC:P11-03 | BREADTH_ASYMMETRY | رودمپ اصلی فهرست سناریوها را مشخص نکرده، پس کمبودی نسبت به آن نیست؛ اما نسبت به P11-01 سناریو برای systemd، Logging & Monitoring و Internals وجود ندارد (تصمیم مالک). |
| O12-01 | مدیریت کاربران | NONE | SEMANTIC | COMPLETE | P12-01-03 | OVERLAP;NAMING_AMBIGUITY | «مدیریت کاربران» ترجمهٔ فارسی «User Administration»؛ محتوای عملیاتی عمدتاً در P04-01 است (خطر هم‌پوشانی؛ بخش ۴). |
| O12-02 | مدیریت سرویس‌ها | NONE | UMBRELLA | COMPLETE | MSEC:P12-02 | OVERLAP;NAMING_AMBIGUITY | DC-04: «Service Management» معادل بخش P12-02 است؛ P12-01-05 به EXPANDED تغییر کرد. |
| O12-03 | Backup | NONE | UMBRELLA | COMPLETE | MSEC:P12-03 | NONE | DC-03: آیتم head-item EXPANDED شد؛ بخش Anchor-of-record است (بخش ۵ OWNER_DECISIONS). |
| O12-04 | Recovery | NONE | UMBRELLA | COMPLETE | MSEC:P12-04 | NONE | DC-03: آیتم head-item EXPANDED شد؛ بخش Anchor-of-record است (بخش ۵ OWNER_DECISIONS). |
| O12-05 | Troubleshooting | NONE | UMBRELLA | COMPLETE | MSEC:P12-05 | NONE | کامل؛ هم‌پوشانی با P02-06-05، P07-03، P08-06-09 و P12-02-05 (بخش ۵). |
| O12-06 | Performance Tuning | NONE | UMBRELLA | COMPLETE | MSEC:P12-06 | DEPTH_RISK | تنها P12-06-07 به‌صراحت «بهینه‌سازی/Tuning» است؛ بقیه تحلیل‌اند. خطر: حجم Tuning واقعی در Phase Planning کم‌نمایی شود. موضوع جدید پیشنهاد نمی‌شود؛ فقط ثبت عمق مورد انتظار. |
| O13-01 | cgroups | NONE | UMBRELLA | COMPLETE | MSEC:P13-01 | NONE | DC-03: آیتم head-item EXPANDED شد؛ بخش Anchor-of-record است (بخش ۵ OWNER_DECISIONS). |
| O13-02 | Namespaces | NONE | LIGHT | COMPLETE | P13-01-05 | NONE | نام کامل‌تر در MASTER: «Linux Namespaces» |
| O13-03 | Docker | NONE | UMBRELLA | COMPLETE | MSEC:P13-03 | NONE | کامل؛ هم‌پوشانی مفهومی با P13-02 و P13-05. |
| O13-04 | Container Runtime | NONE | MATCH | COMPLETE | P13-02-04 | NONE | — |
| O13-05 | Kubernetes Foundations | NONE | UMBRELLA | COMPLETE | MSEC:P13-06 | NONE | DC-03: آیتم head-item EXPANDED شد؛ بخش Anchor-of-record است (بخش ۵ OWNER_DECISIONS). |
| O14-01 | SSH Hardening | NONE | MATCH | COMPLETE | P14-01-06 | NONE | — |
| O14-02 | SELinux / AppArmor | NONE | SPLIT | COMPLETE | P14-02-03، P14-02-09 | NONE | موضوع ترکیبی در رودمپ اصلی؛ در MASTER به: «SELinux»، «AppArmor» |
| O14-03 | Audit | NONE | SEMANTIC | COMPLETE | P14-04-01 | NONE | «Audit» (مفهوم/سامانه) ≈ «Linux Auditing». |
| O14-04 | Capabilities | NONE | LIGHT | COMPLETE | P14-03-01 | NONE | نام کامل‌تر در MASTER: «Linux Capabilities» |
| O14-05 | Firewall پیشرفته | NONE | UMBRELLA | COMPLETE | MSEC:P14-05 | SCOPE_UNDEFINED | قید «پیشرفته» در رودمپ اصلی تعریف نشده است. مواردی مانند connection tracking/NAT و frontendهایی مثل firewalld/ufw در فهرست نیستند؛ این‌ها کمبود مستند نسبت به رودمپ اصلی نیستند، فقط پرسش دامنه برای مالک‌اند. |
| O14-06 | Hardening | NONE | UMBRELLA | COMPLETE | MSEC:P14-06 | NONE | کامل؛ هم‌پوشانی P14-06-10 با P14-04 و P14-06-06 با P04. |
| O15-01 | Kernel Modules | NONE | UMBRELLA | COMPLETE | MSEC:P15-01 | NONE | DC-03: آیتم head-item EXPANDED شد؛ بخش Anchor-of-record است (بخش ۵ OWNER_DECISIONS). |
| O15-02 | Kernel Compile | NONE | SEMANTIC | COMPLETE | P15-02-06 | NONE | «Compile» (فعل) ≈ «Compilation» (اسم)؛ عنوان بخش P15-02 «Kernel Compilation». |
| O15-03 | eBPF (مقدماتی) | NONE | SEMANTIC | COMPLETE | P15-03-01 | DEPTH_EXCEEDS_SCOPE | DC-03: P15-03-01 به‌عنوان CORE حفظ شد؛ قید «مقدماتی» دامنه را مقدماتی تعریف می‌کند و `eBPF Fundamentals` همان پوشش است. 11 آیتم دیگر EXPANDED‌اند و عمقشان از دامنه بیشتر است. |
| O15-04 | Performance Analysis | NONE | UMBRELLA | COMPLETE | MSEC:P15-04 | NONE | DC-03: آیتم head-item EXPANDED شد؛ بخش Anchor-of-record است (بخش ۵ OWNER_DECISIONS). |
| O15-05 | Advanced Debugging | NONE | UMBRELLA | COMPLETE | MSEC:P15-05 | NONE | کامل. |

جمع: LIGHT = 19، MATCH = 139، SEMANTIC = 7، SPLIT = 10، UMBRELLA = 23 (= 198). `PARTIAL` و `NOT_REPRESENTED`: 0.

## ضمیمهٔ C — Anchor-of-record موضوع‌های Umbrella (DC-05)

برای هر موضوع اصلی که آیتم مستقل هم‌ارز ندارد، شناسهٔ بخش MASTER ثبت شده است؛ هیچ آیتم یا شناسهٔ جدیدی ساخته نشده است. «بخش مشترک» یعنی بخش چند موضوع اصلی را می‌پوشاند و عضویت آیتم‌ها با Anchor `ORIG:` هر آیتم تعیین می‌شود.

| Orig ID | موضوع | Anchor-of-record | عنوان بخش | منشأ | بخش مشترک |
|---|---|---|---|---|---|
| O05-09 | Build From Source | `MSEC:P05-05` | Build From Source | سطح اول (بدون آیتم هم‌نام) | خیر |
| O10-03 | Expansion | `MSEC:P10-03` | Expansion | سطح اول (بدون آیتم هم‌نام) | خیر |
| O10-04 | Quoting | `MSEC:P10-04` | Quoting & Globbing | سطح اول (بدون آیتم هم‌نام) | بله، با O10-03, O10-05 |
| O10-08 | Loop | `MSEC:P10-07` | Loops | سطح اول (بدون آیتم هم‌نام) | خیر |
| O10-09 | Script | `MSEC:P10-08` | Shell Scripting | سطح اول (بدون آیتم هم‌نام) | خیر |
| O11-01 | مرور تمام مباحث | `MSEC:P11-01` | Review | سطح اول (بدون آیتم هم‌نام) | خیر |
| O11-03 | سناریوهای عملی | `MSEC:P11-03` | Practical Scenarios | سطح اول (بدون آیتم هم‌نام) | خیر |
| O12-05 | Troubleshooting | `MSEC:P12-05` | Troubleshooting | سطح اول (بدون آیتم هم‌نام) | خیر |
| O12-06 | Performance Tuning | `MSEC:P12-06` | Performance Tuning | سطح اول (بدون آیتم هم‌نام) | خیر |
| O13-03 | Docker | `MSEC:P13-03` | Docker | سطح اول (بدون آیتم هم‌نام) | خیر |
| O14-05 | Firewall پیشرفته | `MSEC:P14-05` | Firewall | سطح اول (بدون آیتم هم‌نام) | خیر |
| O14-06 | Hardening | `MSEC:P14-06` | System Hardening | سطح اول (بدون آیتم هم‌نام) | خیر |
| O15-05 | Advanced Debugging | `MSEC:P15-05` | Advanced Debugging | سطح اول (بدون آیتم هم‌نام) | خیر |
| O02-06 | systemd | `MSEC:P02-05` | Init System | DC-04 | خیر |
| O12-02 | مدیریت سرویس‌ها | `MSEC:P12-02` | Service Management | DC-04 | خیر |
| O03-01 | Signalها | `MSEC:P03-01` | Signals | DC-03 | بله، با O03-02 |
| O09-07 | RAID | `MSEC:P09-06` | RAID | DC-03 | خیر |
| O12-03 | Backup | `MSEC:P12-03` | Backup | DC-03 | خیر |
| O12-04 | Recovery | `MSEC:P12-04` | Recovery | DC-03 | خیر |
| O13-01 | cgroups | `MSEC:P13-01` | Linux Isolation Fundamentals | DC-03 | بله، با O13-02 |
| O13-05 | Kubernetes Foundations | `MSEC:P13-06` | Kubernetes Foundations | DC-03 | خیر |
| O15-01 | Kernel Modules | `MSEC:P15-01` | Kernel Modules | DC-03 | خیر |
| O15-04 | Performance Analysis | `MSEC:P15-04` | Performance Analysis | DC-03 | خیر |

## ضمیمهٔ D — ادعاهای پیشرفت قدیمی (`CLAIMED_UNVERIFIED`) (DC-12)

59 ادعای ✅ `ORIGINAL_ROADMAP.md` نگه داشته شده‌اند. بدون شواهد بازبینی‌شده هیچ وضعیت یادگیری تغییر نمی‌کند و همهٔ موضوع‌ها `NOT_STARTED` هستند. موقعیت اعلام‌شدهٔ قدیمی: فاز ۱، بخش Device Layer، موضوع بعدی Character Device و Block Device (آن هم `CLAIMED_UNVERIFIED`). ۱۲ آیتم EXPANDED که به موضوع‌های ✅ وابسته‌اند ادعای پیشرفتی ندارند.

| Orig ID | موضوع | ادعا | آیتم(های) CORE در MASTER |
|---|---|---|---|
| O01-01 | Unix | CLAIMED_UNVERIFIED | P01-01-01 |
| O01-02 | GNU | CLAIMED_UNVERIFIED | P01-01-02 |
| O01-03 | Linux Kernel | CLAIMED_UNVERIFIED | P01-01-03 |
| O01-04 | GNU/Linux | CLAIMED_UNVERIFIED | P01-01-04 |
| O01-05 | POSIX | CLAIMED_UNVERIFIED | P01-01-05 |
| O01-06 | Everything is a File | CLAIMED_UNVERIFIED | P01-01-06 |
| O01-07 | User Space | CLAIMED_UNVERIFIED | P01-02-02 |
| O01-08 | Kernel Space | CLAIMED_UNVERIFIED | P01-02-03 |
| O01-09 | System Call | CLAIMED_UNVERIFIED | P01-02-04 |
| O01-10 | libc | CLAIMED_UNVERIFIED | P01-02-05 |
| O01-11 | Shell | CLAIMED_UNVERIFIED | P01-02-06 |
| O01-12 | Boot (مقدماتی) | CLAIMED_UNVERIFIED | P01-02-07 |
| O01-13 | Program | CLAIMED_UNVERIFIED | P01-03-01 |
| O01-14 | Process | CLAIMED_UNVERIFIED | P01-03-02 |
| O01-15 | Thread | CLAIMED_UNVERIFIED | P01-03-03 |
| O01-16 | PID / PPID | CLAIMED_UNVERIFIED | P01-03-04، P01-03-05 |
| O01-17 | Process Tree | CLAIMED_UNVERIFIED | P01-03-06 |
| O01-18 | `fork()` | CLAIMED_UNVERIFIED | P01-03-07 |
| O01-19 | `execve()` | CLAIMED_UNVERIFIED | P01-03-09 |
| O01-20 | Wait | CLAIMED_UNVERIFIED | P01-03-10 |
| O01-21 | Zombie | CLAIMED_UNVERIFIED | P01-03-13 |
| O01-22 | Orphan | CLAIMED_UNVERIFIED | P01-03-14 |
| O01-23 | Virtual Memory | CLAIMED_UNVERIFIED | P01-04-02 |
| O01-24 | MMU | CLAIMED_UNVERIFIED | P01-04-03 |
| O01-25 | Address Space | CLAIMED_UNVERIFIED | P01-04-04 |
| O01-26 | Page | CLAIMED_UNVERIFIED | P01-04-07 |
| O01-27 | Stack | CLAIMED_UNVERIFIED | P01-04-09 |
| O01-28 | Heap | CLAIMED_UNVERIFIED | P01-04-10 |
| O01-29 | Data Segment | CLAIMED_UNVERIFIED | P01-04-11 |
| O01-30 | Text Segment | CLAIMED_UNVERIFIED | P01-04-13 |
| O01-31 | Segmentation Fault | CLAIMED_UNVERIFIED | P01-04-14 |
| O01-32 | `mmap()` | CLAIMED_UNVERIFIED | P01-04-15 |
| O01-33 | File System | CLAIMED_UNVERIFIED | P01-05-01 |
| O01-34 | Superblock | CLAIMED_UNVERIFIED | P01-05-03 |
| O01-35 | Block | CLAIMED_UNVERIFIED | P01-05-04 |
| O01-36 | Inode | CLAIMED_UNVERIFIED | P01-05-05 |
| O01-37 | Directory | CLAIMED_UNVERIFIED | P01-05-06 |
| O01-38 | Metadata | CLAIMED_UNVERIFIED | P01-05-07 |
| O01-39 | Hard Link | CLAIMED_UNVERIFIED | P01-05-08 |
| O01-40 | Symbolic Link | CLAIMED_UNVERIFIED | P01-05-09 |
| O01-41 | `mv` داخل و بین File Systemها | CLAIMED_UNVERIFIED | P01-05-11، P01-05-12 |
| O01-42 | File Descriptor | CLAIMED_UNVERIFIED | P01-06-01 |
| O01-43 | stdin / stdout / stderr | CLAIMED_UNVERIFIED | P01-06-03، P01-06-04، P01-06-05 |
| O01-44 | `open()` | CLAIMED_UNVERIFIED | P01-06-06 |
| O01-45 | `read()` | CLAIMED_UNVERIFIED | P01-06-07 |
| O01-46 | `write()` | CLAIMED_UNVERIFIED | P01-06-08 |
| O01-47 | `close()` | CLAIMED_UNVERIFIED | P01-06-09 |
| O01-48 | Offset | CLAIMED_UNVERIFIED | P01-06-10 |
| O01-49 | `dup()` | CLAIMED_UNVERIFIED | P01-06-11 |
| O01-50 | `dup2()` | CLAIMED_UNVERIFIED | P01-06-12 |
| O01-51 | Redirection | CLAIMED_UNVERIFIED | P01-06-13 |
| O01-52 | Anonymous Pipe | CLAIMED_UNVERIFIED | P01-06-14 |
| O01-53 | Pipe Buffer | CLAIMED_UNVERIFIED | P01-06-15 |
| O01-54 | Blocking | CLAIMED_UNVERIFIED | P01-06-16 |
| O01-55 | `SIGPIPE` | CLAIMED_UNVERIFIED | P01-06-17 |
| O01-56 | Named Pipe (FIFO) | CLAIMED_UNVERIFIED | P01-06-18 |
| O01-57 | Device Driver | CLAIMED_UNVERIFIED | P01-07-01 |
| O01-58 | `/dev` | CLAIMED_UNVERIFIED | P01-07-02 |
| O01-59 | `/dev/null` | CLAIMED_UNVERIFIED | P01-07-03 |

## ضمیمهٔ E — پیشنهادهای افزودن (PROPOSED_ADDITION) (DC-11)

این موارد **موضوع برنامهٔ درسی نیستند** و به MASTER اضافه نشده‌اند. شناسهٔ `Pxx-yy-Szz` فقط پس از تأیید مستقل هر مورد داده می‌شود؛ فعلاً به هیچ‌کدام شناسهٔ `S` داده نشده است. ضرورت ستون زیر همان ضرورت پیشنهادی DC-11 است.

| پیشنهاد | موضوع | ضرورت پیشنهادی | موضوع‌های موجود مرتبط | وضعیت | شناسهٔ S |
|---|---|---|---|---|---|
| PA-1 | TLS و گواهی‌ها | REQUIRED_SUPPORT | P08-04-05، P13-03-07، P13-03-08 | `PROPOSED_ADDITION` — در انتظار بررسی مستقل | تخصیص‌نشده |
| PA-2 | مبانی YAML | RECOMMENDED | P13-04-03، P13-06 | `PROPOSED_ADDITION` — در انتظار بررسی مستقل | تخصیص‌نشده |
| PA-3 | `sysctl` و Kernel Tunables | OPTIONAL | P12-06-07 | `PROPOSED_ADDITION` — در انتظار بررسی مستقل | تخصیص‌نشده |
| PA-4 | Connection Tracking و NAT | OPTIONAL | P14-05-03 | `PROPOSED_ADDITION` — در انتظار بررسی مستقل | تخصیص‌نشده |
| PA-5 | `firewalld` و `ufw` | OPTIONAL | P14-05 | `PROPOSED_ADDITION` — در انتظار بررسی مستقل | تخصیص‌نشده |
| PA-6 | سناریوهای systemd و Logging | OPTIONAL | P11-03، P11-01-07، P11-01-08 | `PROPOSED_ADDITION` — در انتظار بررسی مستقل | تخصیص‌نشده |

## ضمیمهٔ F — مجموعه‌ها و وابستگی‌های رو به جلو (DC-06، DC-11)

| مورد | اعضا | یادداشت |
|---|---|---|
| مجموعهٔ AUR/PKGBUILD/Build Tools (DC-06) | P05-03-12 (SUPPLEMENTARY، RECOMMENDED)، P05-03-13 (SUPPLEMENTARY، RECOMMENDED)، P05-03-14 (EXPANDED، Anchor `ORIG:O05-09`) | به‌صورت یک مجموعه بررسی شد. هر سه به P05-05 (Build From Source) تکیه دارند که بعد از آن‌ها می‌آید. طبقهٔ P05-03-14 تغییر نکرد چون 27 موضوع SUPPLEMENTARY باید بمانند؛ هم‌طبقه‌سازی مجموعه OI-05 است |
| وابستگی Tracing و eBPF (DC-11) | P15-03 پیش از P15-04-09/10 و P15-05-09/10 | فقط ثبت شد؛ در Phase Planning بررسی شود (OI-06) |
| پیش‌نیازهای Compose (DC-11) | P13-04 پس از P13-03، قبل از P13-05؛ YAML در MASTER فقط در P13-04-03 | فقط ثبت شد؛ در Phase Planning بررسی شود (PA-2، OI-06) |

