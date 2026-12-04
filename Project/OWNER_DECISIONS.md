# OWNER_DECISIONS.md

## وضعیت سند

- Status: `APPROVED`
- Approval: `OWNER_APPROVED`
- Approval Date: 2026-12-03
- Approved Decisions: DC-01 تا DC-15 (هر 15 تصمیم)
- Approval Evidence: دستور اجرای صریح مالک در تاریخ 2026-12-03 و commit مبنای `0db0289ebcdd8aaf4cfe70880324b48af44b634d`
- Source: `Project/CURRICULUM_CORRECTION_AUDIT.md`
- Purpose: ثبت تصمیم‌های مالک پروژه پیش از اصلاح اسناد برنامهٔ درسی
- Authorization Scope: اجرای اصلاحات مصوب بخش E گزارش ممیزی، با رعایت قواعد بخش 3 و فهرست موارد باز بخش 5
- Not Authorized: `LOCK_STATE: LOCKED`، Phase Planning و تولید هر محتوای آموزشی

> هر 15 تصمیم اکنون مصوب‌اند. عبارت «انتخاب پیشنهادی» در بخش‌های بعد به معنای گزینهٔ تأییدشدهٔ مالک است و متن گزینه‌ها دست‌نخورده مانده است. جزئیات اجرایی‌ای که بدون ابداع ترجیح مالک تعیین‌شدنی نبود، در بخش 5 به‌عنوان مورد باز ثبت می‌شود و مصوب فرض نمی‌شود.

## 1. تصمیم‌های پیشنهادی

| ID | موضوع | گزینهٔ پیشنهادی | وضعیت |
|---|---|---|---|
| DC-01 | سلسله‌مراتب منابع | C | APPROVED |
| DC-02 | ترتیب درون‌فازی | A | APPROVED |
| DC-03 | قاعدهٔ CORE برای Head-item | C | APPROVED |
| DC-04 | دو موضوع مرزی | B | APPROVED |
| DC-05 | ثبت Umbrella | A | APPROVED |
| DC-06 | سیاست 27 موضوع SUPPLEMENTARY | A | APPROVED |
| DC-07 | طرح‌وارهٔ رجیستری | A | APPROVED |
| DC-08 | نشانه‌گذاری Anchor | A | APPROVED |
| DC-09 | اصطلاحات پوشش | A | APPROVED |
| DC-10 | سیاست تکرار موضوعات | A، با اصلاحات | APPROVED |
| DC-11 | دامنه و پیش‌نیازها | A | APPROVED |
| DC-12 | پیشرفت تاریخی | A | APPROVED |
| DC-13 | مرز محتوای MASTER | A | APPROVED |
| DC-14 | Prompt Library و Gateها | A، با اصلاحات | APPROVED |
| DC-15 | اجازهٔ اعمال تغییرات | A | APPROVED |

## 2. جزئیات تصمیم‌ها

### DC-01: سلسله‌مراتب منابع

**انتخاب پیشنهادی: C**

تفکیک مسئولیت منابع:

- `ORIGINAL_ROADMAP.md`: مرجع دامنهٔ اصلی، 15 فاز و ترتیب اولیه.
- `MASTER_CHECKLIST.md`: تفصیل موضوعات رودمپ اصلی و موضوعات توسعه‌یافته.
- `TOPIC_CLASSIFICATION_MATRIX`: مرجع طبقه‌بندی، Anchor و ارتباط موضوعات.
- `CURRICULUM_REGISTRY.md`: مرجع شناسه‌ها، وضعیت یادگیری و وضعیت قفل.
- `PROJECT_CONTEXT.md` و `LEARNING_STANDARDS.md`: مرجع زمینه و استانداردهای یادگیری.
- `PROMPT_LIBRARY.md`: مرجع فرایندها و دستورالعمل‌های اجرایی.

رجیستری باید با ماتریس هماهنگ باشد و هش ماتریس را ثبت کند.

Project Instructions نیز باید با این سلسله‌مراتب هماهنگ شوند.

### DC-02: ترتیب درون‌فازی

**انتخاب پیشنهادی: A**

ترتیب موضوعات موجود در `MASTER_CHECKLIST.md` به‌عنوان ترتیب آموزشی پیشنهادی پذیرفته شود.

هر 11 وارونگی نسبت به `ORIGINAL_ROADMAP.md` باید صریحاً ثبت شود.

شناسه‌ها تغییر نمی‌کنند.

### DC-03: قاعدهٔ CORE برای Head-item

**انتخاب پیشنهادی: C**

هر 9 مورد به‌صورت مستقل بررسی شوند.

وجود واژه‌هایی مانند `Fundamentals` یا `Concept` به‌تنهایی دلیل کافی برای تغییر طبقه نیست.

قاعدهٔ نهایی:

`CORE` یعنی آیتم MASTER مستقیماً نمایندهٔ یکی از موضوعات رودمپ اصلی باشد.

طبقه‌بندی باید بر اساس معنای آموزشی و نقش موضوع انجام شود، نه صرفاً نام‌گذاری.

### DC-04: موضوعات مرزی

**انتخاب پیشنهادی: B**

موارد زیر به `EXPANDED` تغییر طبقه دهند:

- `P02-05-03`: Anchor = `MSEC:P02-05`
- `P12-01-05`: Anchor = `MSEC:P12-02`

تغییر `P15-04-01` تابع تصمیم DC-03 است.

هیچ شناسه‌ای تغییر نمی‌کند.

### DC-05: روش ثبت Umbrella

**انتخاب پیشنهادی: A**

برای موضوعاتی که معادل مستقل و دقیق در سطح آیتم ندارند، شناسهٔ بخش MASTER به‌عنوان `Anchor-of-record` استفاده شود.

هیچ Topic یا شناسهٔ جدیدی صرفاً برای رفع این مسئله ساخته نشود.

### DC-06: موضوعات SUPPLEMENTARY

**انتخاب پیشنهادی: A**

هر 27 موضوع فعلی در دامنه باقی بمانند.

ویژگی `Necessity` از `Class` مستقل باشد:

- `REQUIRED_SUPPORT`
- `RECOMMENDED`
- `OPTIONAL`

سه‌گانهٔ AUR، PKGBUILD و Build Tools به‌صورت یک مجموعه بررسی شود.

هیچ موضوعی حذف یا به‌صورت خودکار جابه‌جا نشود.

### DC-07: طرح‌وارهٔ شناسه و رجیستری

**انتخاب پیشنهادی: A**

- شناسه‌های موجود ثابت بمانند.
- فیلدهای `Class` و `Anchor` به رجیستری اضافه شوند.
- ماتریس منبع حقیقت برای طبقه‌بندی و Anchor باشد.
- رجیستری نسخهٔ بازتاب‌شدهٔ این اطلاعات و هش ماتریس را نگه دارد.
- `SUPPLEMENTARY` فقط برای موضوعات موجود در MASTER استفاده شود.
- موضوعات جدید خارج از MASTER با وضعیت `PROPOSED_ADDITION` ثبت شوند.
- قالب `Pxx-yy-Szz` فقط برای پیشنهادهای جدید آینده رزرو شود.
- وضعیت `RETIRED` تعریف شود.
- `LOCK_STATE` از وضعیت یادگیری موضوعات جدا باشد.

### DC-08: نشانه‌گذاری Anchor

**انتخاب پیشنهادی: A**

قالب‌های زیر استفاده شوند:

- `ORIG:Oxx-yy`
- `ORIGSEC:O01-Syy`
- `PHASE:Pxx`
- `MSEC:Pxx-yy`

معنای هر قالب در ماتریس و رجیستری مستند شود.

### DC-09: اصطلاحات پوشش

**انتخاب پیشنهادی: A**

پنج بُعد مستقل ثبت شوند:

1. `map_type`
2. `map_completeness`
3. `class`
4. `confidence`
5. `scope_flag`

برچسب‌های مبهم `COVERED*` در اسناد تطبیق حذف شوند تا با وضعیت محتوای آموزشی در Prompt 06 اشتباه نشوند.

### DC-10: سیاست تکرار موضوعات

**انتخاب پیشنهادی: A، با اصلاحات**

برای گروه‌های تکرار، فیلدهای زیر ثبت شوند:

- `RG`
- `canonical`
- `secondary`
- `secondary_depth`
- `cross_reference`

سه محل اصلی پیشنهادی:

- Boot Troubleshooting: `P12-05-02`
- Unit Dependencies: `P06-04-02`
- Service Troubleshooting: `P12-05-08`

گروه‌های PTY و PV/VG/LV نیز با نقش آموزشی مستقل ثبت شوند.

هیچ موضوعی حذف یا ادغام نشود.

پیش از نهایی‌سازی، هم‌پوشانی واقعی در Phase Planning نیز بررسی شود.

### DC-11: دامنه و پیش‌نیازها

**انتخاب پیشنهادی: A**

موضوعات فعلی حفظ شوند و سقف عمق آن‌ها در Phase Planning مشخص شود.

پیشنهادهای جدید به‌صورت مستقل بررسی شوند:

| شناسهٔ پیشنهادی | موضوع | ضرورت پیشنهادی |
|---|---|---|
| PA-1 | TLS و گواهی‌ها | REQUIRED_SUPPORT |
| PA-2 | مبانی YAML | RECOMMENDED |
| PA-3 | `sysctl` و Kernel Tunables | OPTIONAL |
| PA-4 | Connection Tracking و NAT | OPTIONAL |
| PA-5 | `firewalld` و `ufw` | OPTIONAL |
| PA-6 | سناریوهای systemd و Logging | OPTIONAL |

هیچ‌کدام هنوز به MASTER اضافه نمی‌شوند.

برای موارد تأییدشده، شناسهٔ `S` و وضعیت `PROPOSED_ADDITION` در نظر گرفته شود.

وابستگی‌های Tracing و eBPF و همچنین پیش‌نیازهای Compose نیز در طراحی فازها بررسی شوند.

### DC-12: پیشرفت تاریخی

**انتخاب پیشنهادی: A**

59 ادعای تکمیل قبلی با وضعیت `CLAIMED_UNVERIFIED` حفظ شوند.

وضعیت فعلی تمام موضوعات:

`NOT_STARTED`

هیچ موضوعی بدون شواهد بررسی‌شده `COMPLETED` نشود.

### DC-13: متن غیرآموزشی MASTER

**انتخاب پیشنهادی: A**

`MASTER_CHECKLIST.md` بدون تغییر باقی بماند.

مرز پارس در رجیستری ثبت شود:

- خطوط 14 تا 1194: محتوای برنامهٔ درسی
- خطوط 1 تا 13، خط 19 و خطوط 1195 به بعد: محتوای غیرآموزشی

هش فایل اصلی حفظ شود.

### DC-14: Prompt Library و Gateها

**انتخاب پیشنهادی: A، با اصلاحات**

اصلاحات F-1 تا F-9 گزارش ممیزی اعمال شوند.

پروتکل هفت‌مرحله‌ای باید قبل از استفاده دقیق‌تر شود:

1. G1: Reconciliation
2. G2: Owner Approval
3. G3: Registry Finalization
4. G4: Curriculum Lock
5. G5: Phase Planning
6. G6: Phase-plan Approval
7. G7: Content Production

شرایط ورود و خروج هر Gate، اسناد تحت‌حاکمیت، هش‌ها و متن تأیید مالک باید صریح باشند.

هیچ Gate به‌صورت خودکار فعال نشود.

اجرای مجدد Prompt 02 نباید رجیستری یا State موجود را بازنویسی کند.

### DC-15: اجازهٔ اعمال تغییرات

**انتخاب پیشنهادی: A**

تغییرات بخش E گزارش ممیزی فقط پس از تعیین تکلیف و تأیید DC-01 تا DC-14 اعمال شوند.

اعمال تغییرات باید مرحله‌ای، قابل‌ردیابی و همراه با اعتبارسنجی باشد.

پس از اعمال تغییرات، قفل برنامهٔ درسی یک مرحلهٔ مستقل خواهد بود.

## 3. قواعد غیرقابل‌تغییر در طول اصلاحات

1. شناسه‌های موجود تغییر نکنند.
2. هیچ موضوعی بی‌صدا حذف، ادغام یا جابه‌جا نشود.
3. وضعیت‌های یادگیری بدون شواهد تغییر نکنند.
4. موضوع جدید بدون تأیید مالک وارد MASTER نشود.
5. اصلاحات اسناد باید با تصمیم‌های ثبت‌شده مطابقت داشته باشند.
6. هیچ محتوای آموزشی پیش از تأیید ساختار و Phase Plan تولید نشود.
7. همهٔ گزارش‌ها و اسناد آموزشی به زبان فارسی باشند؛ شناسه‌ها، کدها و اصطلاحات فنی اصلی انگلیسی باقی بمانند.

## 4. وضعیت فعلی تصمیم‌ها

تمام 15 تصمیم (DC-01 تا DC-15) در وضعیت `APPROVED` هستند و تأیید مالک `OWNER_APPROVED` ثبت شده است. تاریخ ثبت تأیید 2026-12-03 است.

فایل‌های زیر پس از این تأیید مجاز به اصلاح‌اند (طبق DC-15 و بخش E گزارش ممیزی):

- `CURRICULUM_REGISTRY.md`
- `PROJECT_STATE.md`
- `TOPIC_CLASSIFICATION_MATRIX.md`
- `TOPIC_CLASSIFICATION_MATRIX.csv`
- `RECONCILIATION_AUDIT_REPORT.md` (فقط یادداشت سرصفحه)
- `PROMPT_LIBRARY.md`
- `PROJECT_CONTEXT.md`
- `OWNER_DECISIONS.md` (ثبت اجرا)
- Project Instructions (خارج از مخزن؛ جداگانه و فقط با اقدام واقعی)

فایل‌های زیر تغییر نمی‌کنند:

- `ORIGINAL_ROADMAP.md`
- `MASTER_CHECKLIST.md`
- `LEARNING_STANDARDS.md`

قفل برنامهٔ درسی مرحلهٔ مستقل بعدی است و نیازمند تأیید جداگانهٔ مالک است.

**Next step:** پس از نهایی‌سازی رجیستری، تأیید جداگانهٔ مالک برای Curriculum Lock Gate.

## 5. ثبت اجرا (Implementation Record)

تاریخ اجرا: 2026-12-03. شاخهٔ کاری: `approved/curriculum-reconciliation`. هیچ موضوعی حذف، ادغام، تغییر نام یا جابه‌جا نشد؛ هر 891 شناسه ثابت ماند؛ همهٔ موضوع‌ها `NOT_STARTED` ماندند و `LOCK_STATE` برابر `UNLOCKED` است.

### 5.1 وضعیت اجرای هر تصمیم

| تصمیم | وضعیت اجرا | کجا اجرا شد | نکته |
|---|---|---|---|
| DC-01 | IMPLEMENTED_WITH_OPEN_ITEMS | رجیستری §۱؛ Prompt 01 §2؛ `PROJECT_CONTEXT.md` §8 | Project Instructions خارج از مخزن اصلاح **نشد** (OI-01) |
| DC-02 | IMPLEMENTED | رجیستری §۶ | 11 وارونگی ثبت شد؛ ترتیب MASTER پذیرفته شد |
| DC-03 | IMPLEMENTED_WITH_OPEN_ITEMS | ماتریس §۴ و بخش 5.2 همین سند | بازبینی تک‌به‌تک؛ دامنهٔ بازبینی فقط 9 مورد (OI-03، OI-10) |
| DC-04 | IMPLEMENTED | ماتریس؛ بخش 5.3 | Anchor دقیقاً `MSEC:P02-05` و `MSEC:P12-02` |
| DC-05 | IMPLEMENTED | رجیستری ضمیمهٔ C | 23 Umbrella با Anchor-of-record بخش |
| DC-06 | IMPLEMENTED_WITH_OPEN_ITEMS | ماتریس و رجیستری (`Necessity`) | مقادیر از پیشنهاد B.۹ ممیزی (OI-09)؛ هم‌طبقه‌سازی مجموعهٔ AUR (OI-05) |
| DC-07 | IMPLEMENTED | رجیستری §۲، §۳ و ردیف‌ها | شناسه‌ها ثابت؛ `Class` ستون جدا؛ `S` فقط برای آینده؛ `RETIRED` تعریف شد |
| DC-08 | IMPLEMENTED | ماتریس §۳؛ رجیستری §۳ | 6 ردیف `PT`/`§` مهاجرت کردند؛ یکدست‌سازی فرزندان Umbrella باز است (OI-04) |
| DC-09 | IMPLEMENTED | رجیستری §۳ و ضمیمهٔ B | برچسب‌های `COVERED*` در مرجع جاری حذف شدند؛ گزارش قدیمی فقط یادداشت منسوخ‌شدن گرفت |
| DC-10 | IMPLEMENTED_WITH_OPEN_ITEMS | رجیستری ضمیمهٔ A؛ ستون `RG` ماتریس | 44 گروه؛ 3 canonical مصوب؛ بازبینی هم‌پوشانی واقعی در Phase Planning (OI-02) |
| DC-11 | IMPLEMENTED_WITH_OPEN_ITEMS | رجیستری ضمیمه‌های E و F | PA-1..PA-6 فقط پیشنهاد؛ به MASTER و ماتریس اضافه نشدند (OI-06، OI-08) |
| DC-12 | IMPLEMENTED | رجیستری ضمیمهٔ D؛ ستون `Legacy Claim` | 59 ادعا → 63 آیتم `CLAIMED_UNVERIFIED`؛ وضعیت‌ها تغییر نکرد |
| DC-13 | IMPLEMENTED | رجیستری §۵ | MASTER دست‌نخورده؛ نکتهٔ خط 15 در OI-07 |
| DC-14 | IMPLEMENTED_WITH_OPEN_ITEMS | Prompt 01 §10A و §11؛ Prompt 02/03/06؛ `PROJECT_STATE.md` | Project Instructions اصلاح نشد (OI-01) |
| DC-15 | IMPLEMENTED | همهٔ فایل‌های مجاز | فقط فایل‌های فهرست‌شده در §4 تغییر کردند |

### 5.2 بازبینی تک‌به‌تک 9 مورد Head-item (DC-03)

معیار: `CORE` یعنی آیتم MASTER به‌تنهایی کل دامنهٔ موضوع اصلی را آن‌طور که رودمپ نام برده (با قیود آن) بپوشاند و آیتم‌های هم‌بخش تعمیق اختیاری باشند. وجود واژهٔ `Fundamentals` یا `Concept` به‌تنهایی دلیل نبود. اطمینان مواردی که طبقه‌شان تغییر کرد `M` گذاشته شد تا مالک تأیید کند؛ ارتقای خودکار انجام نشد.

| آیتم | موضوع اصلی | طبقهٔ قبلی | طبقهٔ نهایی | Anchor | اطمینان نهایی | دلیل |
|---|---|---|---|---|---|---|
| P03-01-01 Signal Concept | O03-01 Signalها | CORE (M) | EXPANDED | MSEC:P03-01 | M | موضوع اصلی «Signalها» عنوان کلی و جمع است. آیتم‌های هم‌بخش (Generation، Delivery، Handling، Default Actions، Mask، Pending و 8 Signal مشخص) جزء دامنهٔ همان عنوان‌اند، نه تعمیق اختیاری؛ `Signal Concept` فقط تعریف را می‌پوشاند. `Signal Handler` در رودمپ اصلی موضوع جدا (O03-02) دارد و CORE می‌ماند. |
| P09-06-01 RAID Fundamentals | O09-07 RAID | CORE (M) | EXPANDED | MSEC:P09-06 | M | موضوع اصلی «RAID» یک سرفصل کامل در کنار LVM و ext4 است. سطوح RAID (0/1/5/6/10)، Software RAID، `mdadm` و Recovery جزء همان دامنه‌اند؛ `RAID Fundamentals` فقط مفهوم و هدف را می‌پوشاند. |
| P12-03-01 Backup Fundamentals | O12-03 Backup | CORE (M) | EXPANDED | MSEC:P12-03 | M | «Backup» در رودمپ اصلی کل موضوع است. انواع Backup، ابزار، خودکارسازی و اعتبارسنجی جزء دامنهٔ آن‌اند؛ `Backup Fundamentals` فقط ورودی مفهومی است. |
| P12-04-01 Recovery Fundamentals | O12-04 Recovery | CORE (M) | EXPANDED | MSEC:P12-04 | M | «Recovery» کل موضوع بازیابی است. انواع Recovery و Recovery Testing جزء دامنهٔ آن‌اند؛ `Recovery Fundamentals` فقط مقدمه است. |
| P13-01-04 cgroups Fundamentals | O13-01 cgroups | CORE (H) | EXPANDED | MSEC:P13-01 | M | «cgroups» شامل نسخه‌های v1/v2 و محدودیت‌های CPU/Memory/I-O است که آیتم‌های جدا دارند و جزء دامنهٔ نام‌برده‌اند؛ `cgroups Fundamentals` فقط مفهوم را می‌پوشاند. بخش P13-01 با O13-02 (Namespaces) مشترک است؛ عضویت آیتم‌ها با Anchor `ORIG:` هر آیتم تعیین می‌شود. |
| P13-06-01 Kubernetes Fundamentals | O13-05 Kubernetes Foundations | CORE (H) | EXPANDED | MSEC:P13-06 | M | «Kubernetes Foundations» در رودمپ اصلی مجموعهٔ مفاهیم پایه را می‌گوید (Control Plane تا kubectl)، یعنی کل بخش P13-06؛ آیتم `Kubernetes Fundamentals` فقط مقدمه است. |
| P15-01-01 Kernel Module Fundamentals | O15-01 Kernel Modules | CORE (H) | EXPANDED | MSEC:P15-01 | M | «Kernel Modules» شامل بارگذاری/حذف، `lsmod`/`modprobe`/`insmod`/`rmmod`/`modinfo`، وابستگی و پارامتر است که جزء دامنهٔ نام‌برده‌اند؛ `Kernel Module Fundamentals` فقط مقدمه است. |
| P15-03-01 eBPF Fundamentals | O15-03 eBPF (مقدماتی) | CORE (H) | CORE | ORIG:O15-03 | H | قید «(مقدماتی)» در رودمپ اصلی دامنه را سطح مقدماتی تعریف می‌کند؛ `eBPF Fundamentals` همان پوشش مقدماتی است و به‌تنهایی نمایندهٔ موضوع اصلی است. 11 آیتم دیگر (Verifier، Maps، Helpers، Hooks، XDP و ...) EXPANDED با Anchor `ORIG:O15-03` می‌مانند و عمقشان از دامنه بیشتر است (`scope_flag = DEPTH_EXCEEDS_SCOPE`). |
| P15-04-01 Performance Analysis Fundamentals | O15-04 Performance Analysis | CORE (M) | EXPANDED | MSEC:P15-04 | M | «Performance Analysis» در فاز Advanced Linux کل موضوع (Profiling، `perf`، Flame Graphs، Tracing) است؛ `Performance Analysis Fundamentals` فقط مقدمه است. تصمیم DC-04 به DC-03 واگذار کرده بود. |

نتیجه: 8 مورد به `EXPANDED` تغییر کرد و 1 مورد (`P15-03-01`) `CORE` ماند.

### 5.3 اجرای DC-04

| آیتم | طبقهٔ قبلی | طبقهٔ جدید | Anchor | اطمینان |
|---|---|---|---|---|
| P02-05-03 `systemd Initialization` | CORE (M) | EXPANDED | `MSEC:P02-05` | H (تصمیم مالک) |
| P12-01-05 `Service Administration` | CORE (M) | EXPANDED | `MSEC:P12-02` | H (تصمیم مالک) |
| P15-04-01 `Performance Analysis Fundamentals` | CORE (M) | EXPANDED | `MSEC:P15-04` | M (از DC-03) |

### 5.4 اثر عددی

| کمیت | قبل | بعد |
|---|---|---|
| CORE | 196 | 186 |
| EXPANDED | 668 | 678 |
| SUPPLEMENTARY | 27 | 27 |
| اطمینان H / M | 778 / 113 | 777 / 114 |
| موضوع اصلی با Umbrella | 13 | 23 |
| موضوع اصلی با نگاشت موضوعی | 185 | 175 |

اعداد قبلی در `CURRICULUM_CORRECTION_AUDIT.md` به‌عنوان مشخصات تاریخی بدون تغییر مانده‌اند.

### 5.5 موارد باز (Open Items)

هیچ‌کدام تصمیم‌شده فرض نشده‌اند. ستون «مانع قفل» پیشنهاد اجراکننده است و تصمیم نهایی با مالک است.

| OI | موضوع | وضعیت | مانع قفل |
|---|---|---|---|
| OI-01 | Project Instructions (خارج از مخزن) اصلاح نشد؛ متن پیشنهادی در بخش 5.6 | باز | YES |
| OI-02 | DC-10: بازبینی هم‌پوشانی واقعی گروه‌های RG در Phase Planning (21 گروه `PROPOSED`، 15 گروه `OPEN`) | باز | NO |
| OI-03 | DC-03 فقط 9 مورد را شامل می‌شد؛ آیتم‌های مشابه بازبینی نشدند: P09-04-01 `Swap Space`، P09-05-01 `Logical Volume Management`، P13-01-05 `Linux Namespaces`، P14-03-01 `Linux Capabilities`، P14-04-01 `Linux Auditing`، P06-04-09 `Systemd Journal` و ... | باز | OWNER_DECIDES |
| OI-04 | Anchor فرزندان EXPANDED موضوع‌های Umbrella قدیمی `ORIG:` مانده؛ ده آیتم تغییرکرده `MSEC:` دارند (طبق متن DC-04). یکدست‌سازی تصمیم نشده | باز | NO |
| OI-05 | مجموعهٔ AUR/PKGBUILD/Build Tools: دو SUPPLEMENTARY و یک EXPANDED؛ هم‌طبقه‌سازی تصمیم نشد (27 موضوع باید بمانند) | باز | OWNER_DECIDES |
| OI-06 | وابستگی‌های رو به جلو (AUR → P05-05؛ eBPF پیش از Tracing؛ Compose پیش از Container Runtime؛ HTTPS بدون TLS؛ YAML) در طراحی فاز بررسی شود | باز | NO |
| OI-07 | مرز پارس MASTER: خط 15 (عنوان سند) در فهرست خطوط غیرآموزشی مصوب نبود؛ ثبت شد | باز | NO |
| OI-08 | PA-1..PA-6 هنوز تأیید مستقل نشده‌اند؛ هیچ شناسهٔ S داده نشد و به MASTER اضافه نشدند | باز | NO |
| OI-09 | مقادیر `Necessity` 27 موضوع از پیشنهاد ممیزی گرفته شد؛ دامنهٔ P12-01-02 و P12-01-07 هنوز تعریف نشده | باز | OWNER_DECIDES |
| OI-10 | اطمینان 8 طبقهٔ تغییرکرده در DC-03 برابر M است تا مالک اعمال معیار را تأیید کند | باز | OWNER_DECIDES |
| OI-11 | تأیید G1 و G2 پیش از تعریف توکن‌ها انجام شد (`PRE_PROTOCOL`)؛ G3 فقط `COMPLETED_PENDING_APPROVAL` است | باز | YES |

### 5.6 متن پیشنهادی برای Project Instructions (اعمال نشده)

جایگزین بندهای 1 و 2 اصول اصلی:

```text
1. ORIGINAL_ROADMAP.md defines the original learning scope, the 15 canonical phases and the original topic order. MASTER_CHECKLIST.md is its detailed decomposition and expansion. TOPIC_CLASSIFICATION_MATRIX is the authority for classification (CORE, EXPANDED, SUPPLEMENTARY), anchors and relationships. CURRICULUM_REGISTRY.md is the authority for identifiers, learning status and LOCK_STATE.
2. Never silently remove, merge, reorder or redefine curriculum topics. Do not enter any gate (see the Gate Protocol in PROMPT_LIBRARY.md) without the owner's explicit message naming it.
```

