# HTML-Smuggling-Defense-Analysis

<div dir="rtl">

# 📧 بخش دوم — کارزارهای ایمیلی و حملات واقعی (نسخه توسعه‌یافته و تحلیلی)

## 🔹 مقدمه

HTML Smuggling یکی از تکنیک‌های **Living off the Land** در وب است: به جای دانلود فایل مخرب از سرور، محتوای بدافزار در مرورگر قربانی بازسازی می‌شود. این باعث می‌شود:

- **Secure Email Gateway (SEG)** نتواند payload واقعی را اسکن کند.
- **Sandboxهای ساده** که فقط به دنبال فایل پیوست هستند، چیزی پیدا نکنند.
- تحلیل‌گران مجبور شوند نمونه را در مرورگر واقعی (با جاوااسکریپت فعال) اجرا کنند.

از نظر مهاجم، این روش **مقرون‌به‌صرفه** است، زیرا نیاز به زنجیره زیرساختی پیچیده ندارد و می‌تواند با هاست‌های قانونی (Cloudflare R2, S3, OneDrive) ترکیب شود.

---

## 🔹 مطالعه‌های موردی با Kill Chain و IOC

### 🐍 مطالعهٔ موردی ۱ — Trickbot Loader (DEV-0193 / Periwinkle Tempest)

**هدف:** توزیع loader که بدافزار Trickbot را نصب می‌کند و در نهایت به باج‌افزار منتهی می‌شود.

**Kill Chain:**

1. **Reconnaissance:** مهاجمان لیست ایمیل‌های سازمان را جمع‌آوری می‌کنند.
2. **Weaponization:** ساخت فایل HTML حاوی اسکریپت مخفی (Base64 + Blob API).
3. **Delivery:** ارسال ایمیل با پیوست `.html`.
4. **Exploitation:** کاربر فایل HTML را باز می‌کند، مرورگر کد JS را اجرا می‌کند.
5. **Installation:** Blob → createObjectURL → دانلود فایل JS/ISO → PowerShell اجرا می‌شود.
6. **Command & Control:** Trickbot به C2 متصل می‌شود.
7. **Actions on Objectives:** استخراج اطلاعات، lateral movement، نصب باج‌افزار Ryuk/Conti.

**روش‌های پنهان‌سازی:**

- استفاده از رشته‌های **URL-encoded** برای مخفی‌کردن کد.
- Base64 در قطعات کوچک برای جلوگیری از تطبیق ساده.
- تأخیر زمانی (setTimeout) برای جلوگیری از تحلیل در sandbox.

**IOCهای نمونه:**

- دامنه‌های توزیع: `cdn-images-trk[.]com`, `news-updates-europe[.]org`
- هش نمونه: SHA256 شناخته‌شده از loaderها (در گزارش Microsoft Threat Intel لیست شده).
- الگوی regex: `new Blob(` + `URL.createObjectURL(` + `a.download`.

**فرصت‌های کشف:**

- SIEM می‌تواند ایمیل‌هایی که attachment HTML با رشته Base64 > 2000 کاراکتر دارند را flag کند.
- EDR می‌تواند اجرای PowerShell پس از باز کردن مرورگر را بررسی کند.

---

### 🎭 مطالعهٔ موردی ۲ — NOBELIUM (APT29)

**هدف:** جاسوسی و سرقت داده‌های حساس دولتی و دیپلماتیک.

**Kill Chain:**

1. **Reconnaissance:** انتخاب قربانیان خاص (سازمان‌های دولتی، NGOها).
2. **Weaponization:** ساخت HTML که یک ZIP رمزدار را inline دارد.
3. **Delivery:** ایمیل Spear-phishing با رمز در متن.
4. **Exploitation:** قربانی ZIP را دانلود و باز می‌کند → فایل ISO اجرا می‌شود.
5. **Installation:** فایل LNK یا DLL در ISO اجرا شده و beacon را نصب می‌کند.
6. **C2:** ارتباط رمزنگاری‌شده به سرورهای مهاجم.
7. **Actions:** جمع‌آوری داده‌ها، lateral movement، پاک کردن ردپا.

**نکات جالب:**

- زیرساخت چرخشی (Domain rotation) برای C2.
- رمزگذاری فایل ZIP با الگوریتم ساده برای عبور از آنتی‌ویروس.

**IOCهای نمونه:**

- دامنه‌های C2: لیست در MSTIC منتشر شده (مثلاً `policy-update[.]net`).
- فایل‌ها: `.iso`, `.lnk` با نام‌های متقاعدکننده مثل `Documents.iso`.

**Detection Opportunities:**

- مانیتورینگ بازشدن فایل‌های ISO از ایمیل.
- تشخیص ساخت پروسه rundll32 پس از mount ISO.

---

### 💳 مطالعهٔ موردی ۳ — کمپین American Express / Qakbot

**هدف:** سرقت اعتبار کاربری یا نصب Qakbot برای botnet.

**Kill Chain:**

1. ایمیل فیشینگ با لوگوی AmEx → لینک به Cloudflare R2.
2. Cloudflare فایل HTML را برمی‌گرداند → JS اجرا می‌شود.
3. Base64 decode → ساخت صفحه فیشینگ در مرورگر.
4. قربانی اطلاعات کارت را وارد می‌کند → ارسال به مهاجم.
5. در نسخه Qakbot: ZIP رمزدار دانلود می‌شود → DLL اجرا می‌شود → Qakbot فعال می‌شود.

**ویژگی‌ها:**

- هاست قانونی باعث می‌شود URL در ایمیل کم‌ریسک به نظر برسد.
- رمز ZIP در ایمیل → عبور از آنتی‌ویروس.

**IOCهای نمونه:**

- دامنه‌های Cloudflare R2 مخصوص این حمله.
- نام فایل‌ها: `invoice.zip`, `payment-details.html`.

**Detection Opportunities:**

- ردیابی حجم زیاد ایمیل با پسوند `.html`.
- بررسی فایل‌هایی که شامل `atob()` و `createObjectURL` هستند.

---

### 🦠 مطالعهٔ موردی ۴ — AZORult / AsyncRAT

**هدف:** دزدی پسوردها و کنترل سیستم از راه دور.

**Kill Chain:**

1. ایمیل → HTML attachment با کد JS.
2. JS لینک دانلود EXE را می‌سازد و روی مرورگر دانلود می‌کند.
3. قربانی EXE را اجرا می‌کند → نصب RAT.
4. RAT با سرور C2 ارتباط برقرار می‌کند و دستورات دریافت می‌کند.

**IOCهای نمونه:**

- دامنه‌های مخرب: `dropfiles[.]xyz`, `software-update[.]info`.
- هش‌ها: SHA256 نمونه‌های AZORult و AsyncRAT در گزارش Cofense.

**Detection Opportunities:**

- بررسی دانلود باینری از مرورگر پس از بازشدن HTML.
- هشدار روی ایجاد پروسه EXE ناشناس از پوشه Downloads.

---

## 🔹 روندهای اخیر

- **شیفت پس از مسدودسازی ماکروهای VBA در آفیس (2022):** افزایش چشمگیر HTML Smuggling.
- **افزایش Blob URI attacks:** حملاتی که هیچ URL واقعی ندارند و فقط در حافظه ساخته می‌شوند.
- **استفاده از هاست‌های قانونی:** Cloudflare R2، Google Drive، OneDrive.
- **Obfuscation پیشرفته‌تر:** استفاده از XOR encoding، `String.fromCharCode()` و split کردن کد در چند متغیر.

---

## 🔹 Kill Chain Visualization

```text
Phishing Email → Open HTML → JS Execution → Blob/CreateObjectURL → Payload Download → Execution (PowerShell/EXE) → C2 → Objective
