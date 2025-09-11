# HTML-Smuggling-Defense-Analysis

<div dir="rtl">

# 📧 بخش دوم — کارزارهای ایمیلی و حملات واقعی (نسخه توسعه‌یافته و تحلیلی)
<div dir="rtl" align="right">

<h2>🔹 مقدمه</h2>

<p>
<b><span dir="ltr">HTML Smuggling</span></b> یکی از تکنیک‌های 
<b><span dir="ltr">Living off the Land</span></b> در وب است:  
به جای دانلود مستقیم فایل مخرب از سرور، محتوای بدافزار در مرورگر قربانی بازسازی می‌شود.  
این موضوع باعث می‌شود:
</p>

<ul>
<li><b>دروازه ایمیل امن</b> (<span dir="ltr">SEG</span>) نتواند محتوای واقعی را اسکن کند.</li>
<li><b>سندباکس‌های ساده</b> که فقط به دنبال فایل پیوست هستند، چیزی پیدا نکنند.</li>
<li>تحلیل‌گران امنیت مجبور شوند نمونه را در مرورگر واقعی (با جاوااسکریپت فعال) اجرا کنند.</li>
</ul>

<p>
از دید مهاجم، این روش <b>مقرون‌به‌صرفه و کم‌هزینه</b> است، زیرا نیاز به زیرساخت پیچیده ندارد  
و می‌تواند از سرویس‌های قانونی (<span dir="ltr">Cloudflare R2, AWS S3, OneDrive</span>)  
برای میزبانی استفاده کند و ریسک شناسایی را پایین بیاورد.
</p>

</div>




---

## 🔹 مطالعه‌های موردی (Case Studies) + Kill Chain + IOC

### 🐍 مطالعهٔ موردی ۱ — Trickbot Loader (DEV-0193 / Periwinkle Tempest)

**هدف:** نصب Trickbot و آماده‌سازی سیستم قربانی برای باج‌افزارهای Ryuk و Conti.

**زنجیره حمله (Kill Chain):**

1. **Reconnaissance (شناسایی):** جمع‌آوری لیست ایمیل‌های سازمان‌های هدف.
2. **Weaponization (تسلیح):** ساخت فایل HTML حاوی اسکریپت مخفی با Base64 و Blob API.
3. **Delivery (ارسال):** ارسال ایمیل حاوی پیوست `.html`.
4. **Exploitation (بهره‌برداری):** کاربر فایل را باز می‌کند و مرورگر کد جاوااسکریپت را اجرا می‌کند.
5. **Installation (نصب):** ایجاد فایل در سیستم با `Blob → createObjectURL` → دانلود JS/ISO → اجرای PowerShell.
6. **Command & Control (C2):** اتصال Trickbot به سرور فرمان و کنترل.
7. **Actions on Objectives (اقدامات نهایی):** استخراج اطلاعات، حرکت جانبی (lateral movement)، و در نهایت نصب باج‌افزار.

**روش‌های پنهان‌سازی:**

- استفاده از URL-encoding و Base64 برای مخفی‌کردن کد.
- تقسیم داده‌ها به قطعات کوچک برای عبور از اسکنر.
- اضافه‌کردن تأخیر زمانی (setTimeout) برای دورزدن sandbox.

**IOCهای نمونه:**

- دامنه‌ها: `cdn-images-trk[.]com`, `news-updates-europe[.]org`
- هش‌ها: نمونه‌های SHA256 گزارش‌شده توسط Microsoft Threat Intel
- الگوی regex:  
  ```regex
  new Blob\(.*\) .* URL\.createObjectURL\(.*\)
