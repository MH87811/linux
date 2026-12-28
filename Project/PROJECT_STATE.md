# PROJECT_STATE.md

# Linux Engineering: Complete Study Series — Project State

- **آخرین به‌روزرسانی:** 2026-12-28
- **مرحله:** `G3_APPROVED_AWAITING_ENTER_G4`
- **وضعیت قفل:** `LOCK_STATE: UNLOCKED`
- **شاخهٔ کاری:** `approved/curriculum-reconciliation`
- **commit مبنا:** `0db0289ebcdd8aaf4cfe70880324b48af44b634d`
- **آخرین commit محتوا (پیش از commit این فایل):** `9b8a942a14a33fd328fd4b33f39f5e67ce5f0ecb`
- **فاز فعال برای تولید محتوا:** هیچ‌کدام
- **محتوای آموزشی تولیدشده:** ندارد
- **وضعیت یادگیری همهٔ 891 موضوع:** `NOT_STARTED`

## ۱. وضعیت دروازه‌ها (`GATE_STATE`)

پروتکل کامل در `Prompts/PROMPT_LIBRARY.md` بخش 10A است. هیچ دروازه‌ای خودکار فعال یا تأیید نمی‌شود.

| دروازه | وضعیت | مدرک / توضیح |
|---|---|---|
| G1 Curriculum reconciliation | `APPROVED` (`PRE_PROTOCOL`) | ماتریس، `RECONCILIATION_AUDIT_REPORT.md` و `CURRICULUM_CORRECTION_AUDIT.md` تولید و با تأیید G2 مالک پذیرفته شدند؛ توکن `APPROVE G1` وجود ندارد چون پروتکل آن زمان تعریف نشده بود |
| G2 Explicit owner approval | `APPROVED` (`PRE_PROTOCOL`) | `Project/OWNER_DECISIONS.md`: `Status: APPROVED`، `Approval: OWNER_APPROVED`، تاریخ 2026-12-03 و تأیید DC-01 تا DC-15؛ commit مبنا `0db0289ebcdd8aaf4cfe70880324b48af44b634d`؛ توکن `APPROVE G2` وجود ندارد (پیش از پروتکل) |
| G3 Registry finalization | `APPROVED` | توکن مالک (عین پیام، 2026-12-28): `APPROVE G3 @a584ccb`؛ commit کامل `a584ccbc41ca089b48976742c8c940cacc79d977` که با HEAD شاخه برابر بود. پیش از ثبت، دفتر هش 11/11 معتبر و اعتبارسنجی 10/10 پاس بود. آخرین تغییر محتوای governed در `9b8a942a14a33fd328fd4b33f39f5e67ce5f0ecb` است. تأیید به commit نام‌برده وابسته است |
| G4 Curriculum lock | `NOT_ENTERED` | نیازمند `ENTER G4` و سپس `LOCK @<commit7> registry=<12hex>` |
| G5 Phase planning | `NOT_ENTERED` | شروع نشده |
| G6 Phase-plan approval | `NOT_ENTERED` | شروع نشده |
| G7 Content production | `NOT_ENTERED` | شروع نشده |

اعتبار تأیید G1 و G2 صراحتاً پیش از پروتکل است (OI-11). G3 با توکن بالا تأیید شد. ورود به G4 خودکار نیست و فقط با پیام جدای مالک `ENTER G4` ممکن است؛ تا آن زمان G4 در وضعیت `NOT_ENTERED` می‌ماند و `LOCK_STATE` همچنان `UNLOCKED` است.

## ۲. دفتر هش‌ها (Hash Ledger)

هش‌ها برای محتوای شاخه در commit `9b8a942a14a33fd328fd4b33f39f5e67ce5f0ecb` محاسبه شده‌اند. اگر هر فایل با هش خود نخواند، تأیید دروازهٔ مربوط و دروازه‌های بعدی `INVALIDATED` می‌شود. `PROJECT_STATE.md` خود در دفتر نیست.

| فایل | SHA-256 | نقش |
|---|---|---|
| `Project/ORIGINAL_ROADMAP.md` | `b0120428358a85221f68e76a5edb24e42c6386093de495687ec14b59c04503e2` | رودمپ اصلی (بدون تغییر) |
| `Project/MASTER_CHECKLIST.md` | `36dc59d9b92a2f592ceaeef1315530b7e3fb48ad8c95bf67eda70f44f662e5b4` | چک‌لیست تفصیلی (بدون تغییر) |
| `Project/LEARNING_STANDARDS.md` | `55312690aa2e6181f06e09fd51b444f52b4346d79b6955a39efbdffd965d30b3` | استانداردها (بدون تغییر) |
| `Project/PROJECT_CONTEXT.md` | `277c8284fb06990dfc1635b033168b2fa24e94f9613f15bb8c155989c5fd512d` | زمینه (§8 و سیاست زبان فارسی اصلاح شد) |
| `Project/CURRICULUM_REGISTRY.md` | `3b54ae8231054fd8f13fee2f0a03c00ac5c713c14fd9978d0d0b9661e61f07a4` | رجیستری |
| `Project/TOPIC_CLASSIFICATION_MATRIX.md` | `012778baae594224d8b16ae6a3c0e58502f8c74dc63e824e594fbbeb640fa7dd` | ماتریس (خوانا) |
| `Project/TOPIC_CLASSIFICATION_MATRIX.csv` | `4c5df49ffccc14c14a7fc88a3683b5586217adf68029b9b4382698e31114455b` | ماتریس (منبع حقیقت) |
| `Project/OWNER_DECISIONS.md` | `4f3162ef53d6f2d135a6581ac2c1dd607870224db37b688688cccaf225f3cb6f` | تصمیم‌های مالک و ثبت اجرا |
| `Project/RECONCILIATION_AUDIT_REPORT.md` | `b61342f3e68ac3c4d005346b0597a1871b2c6a45c50b07ce04aa18a019a9052f` | ممیزی مرحلهٔ ۲ (یادداشت منسوخ‌شدن) |
| `Project/CURRICULUM_CORRECTION_AUDIT.md` | `2914991299478da36877f2889fcf90655ad9e984e3426c38cf8232e5055648db` | ممیزی اصلاحی (مشخصات اجرا؛ بدون تغییر) |
| `Prompts/PROMPT_LIBRARY.md` | `c8dc9afeb01e5a902bc9d491ac480046d22fad88d91881b003c981d4091c3ec3` | کتابخانهٔ پرامپت |

## ۳. آمار برنامهٔ درسی

| مورد | مقدار |
|---|---|
| فازها / بخش‌ها / موضوع‌ها | 15 / 85 / 891 |
| CORE | 186 |
| EXPANDED | 678 |
| SUPPLEMENTARY | 27 (`REQUIRED_SUPPORT` 2، `RECOMMENDED` 10، `OPTIONAL` 15) |
| اطمینان H / M | 777 / 114 |
| موضوع‌های رودمپ اصلی | 198 (نگاشت موضوعی 175، Umbrella 23) |
| گروه‌های تکرار | 44 (`APPROVED` 3، `PROPOSED` 21، `OPEN` 15، `NOT_REQUIRED` 5) |
| انحراف ترتیب درون‌فازی ثبت‌شده | 11 |
| ادعای قدیمی ✅ | 59 (`CLAIMED_UNVERIFIED`؛ 63 آیتم CORE) |
| پیشنهاد افزودن (PA) | 6 (بدون شناسه؛ در انتظار بررسی مستقل) |

## ۴. نتایج اعتبارسنجی (G3)

اعتبارسنجی با اسکریپت مستقل از مولد‌ها و با پارس دوبارهٔ فایل‌های مخزن انجام شد.

| # | بررسی | نتیجه |
|---|---|---|
| 1 | 15 فاز، 85 بخش، 891 موضوع حساب می‌شوند | PASS |
| 2 | شناسه‌ها نسبت به commit مبنا بدون تغییر و یکتا هستند | PASS |
| 3 | مجموع طبقه‌ها با ماتریس می‌خواند (186/678/27) | PASS |
| 4 | هر 198 موضوع اصلی نگاشت یا محدودیت مستند دارد | PASS |
| 5 | هر 23 Umbrella بخش Anchor معتبر با آیتم‌های عضو دارد | PASS |
| 6 | 44 گروه تکرار با فیلدهای canonical، secondary و cross-reference سازگارند | PASS |
| 7 | `Class`، `Anchor`، `Necessity` و `Legacy` رجیستری برابر ماتریس است | PASS |
| 8 | Prompt Library با سلسله‌مراتب و پروتکل دروازه‌ها ناسازگار نیست | PASS |
| 9 | این فایل دروازه، قفل و مدرک تأیید را درست ثبت می‌کند و هش‌ها می‌خوانند | PASS |
| 10 | هیچ محتوای آموزشی تولید نشده؛ فقط فایل‌های مجاز تغییر کرده‌اند | PASS |

یک اشکال در خودِ اسکریپت اعتبارسنجی (رشتهٔ جست‌وجوی `LOCK_STATE`) در اجرای اول به FAIL کاذب انجام داد و پیش از ثبت نتیجه اصلاح شد؛ دادهٔ رجیستری تغییری نکرد.

## ۵. ادعاهای پیشرفت قدیمی

59 ادعای ✅ فاز ۱ در `CURRICULUM_REGISTRY.md` ضمیمهٔ D به‌صورت `CLAIMED_UNVERIFIED` نگه داشته شده‌اند. هیچ وضعیت یادگیری تغییر نکرده است. موقعیت اعلام‌شدهٔ قدیمی (فاز ۱، Device Layer، Character Device و Block Device) هم تأییدنشده است.

## ۶. موارد باز

جزئیات در `OWNER_DECISIONS.md` بخش 5.5. «مانع قفل» پیشنهاد اجراکننده است.

| OI | موضوع | مانع قفل |
|---|---|---|
| OI-01 | Project Instructions (خارج از مخزن): مالک در 2026-12-28 تأیید کرد که سلسله‌مراتب مصوب منابع و سیاست زبان فارسی را خودش دستی در Project Instructions به‌روز کرده است. این تغییر را Claude انجام نداده و از مخزن قابل راستی‌آزمایی نیست؛ فقط بر پایهٔ اعلام مالک ثبت شد | NO (`OWNER_CONFIRMED`) |
| OI-02 | بازبینی هم‌پوشانی واقعی گروه‌های RG در Phase Planning | NO |
| OI-03 | آیتم‌های CORE مشابه 9 مورد DC-03 بازبینی نشدند | OWNER_DECIDES |
| OI-04 | یکدست‌سازی Anchor فرزندان EXPANDED موضوع‌های Umbrella | NO |
| OI-05 | هم‌طبقه‌سازی مجموعهٔ AUR/PKGBUILD/Build Tools | OWNER_DECIDES |
| OI-06 | وابستگی‌های رو به جلو و پیش‌نیازهای غایب (TLS، YAML) | NO |
| OI-07 | خط 15 MASTER در مرز غیرآموزشی ثبت‌شده نبود | NO |
| OI-08 | PA-1..PA-6 در انتظار تأیید مستقل؛ بدون شناسهٔ S | NO |
| OI-09 | `Necessity` از پیشنهاد ممیزی؛ دامنهٔ P12-01-02 و P12-01-07 تعریف‌نشده | OWNER_DECIDES |
| OI-10 | اطمینان M بازبینی DC-03 تا تأیید مالک | OWNER_DECIDES |
| OI-11 | تأیید G1/G2 پیش از پروتکل (باقی)؛ G3 در 2026-12-28 تأیید شد | OWNER_DECIDES |

**ناهمخوانی ثبت‌شدهٔ OI-11 (حل‌نشده):** `OWNER_DECISIONS.md` بخش 5.5 هنوز OI-11 را با متن پیش از تأیید می‌آورد («G3 فقط `COMPLETED_PENDING_APPROVAL` است»، مانع قفل `YES`)، اما این فایل طبق ثبت بالا G3 را `APPROVED` و مانع قفل را `OWNER_DECIDES` نشان می‌دهد. `OWNER_DECISIONS.md` عمداً دست‌نخورده مانده است (هش آن دفتر G2 و G3 را نگه می‌دارد). رفع ناهمخوانی نیازمند مجوز و تصمیم جدای مالک است و هیچ تأیید قبلی باطل نشده است.

## ۷. گام بعدی

G3 تأیید شده است. Curriculum Lock دروازهٔ مستقل G4 است و نیازمند پیام `ENTER G4` و سپس `LOCK @<commit7> registry=<12hex>` است. طبق پروتکل، ورود به G4 مستلزم معتبربودن هش‌ها و نبودن مورد باز با مانع قفل است؛ OI-01 بر پایهٔ تأیید مالک بسته‌شده ثبت است و هیچ مورد باز با مانع `YES` نمانده؛ OI-03، OI-05، OI-09، OI-10 و OI-11 با `OWNER_DECIDES` برای تصمیم مالک باقی‌اند. Phase Planning شروع نشده و تا پایان G4 مجاز نیست.
