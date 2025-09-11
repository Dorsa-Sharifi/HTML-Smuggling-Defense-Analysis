# HTML-Smuggling-Defense-Analysis

<div dir="rtl">

# 📧 بخش دوم — کارزارهای ایمیلی و حملات واقعی (نسخه توسعه‌یافته و تحلیلی)
<div dir="rtl" align="right">

<p>
<span dir="ltr">HTML Smuggling</span> یکی از تکنیک‌های <b><span dir="ltr">Living off the Land</span></b> در وب است:  
به جای دانلود فایل مخرب از سرور، محتوای بدافزار در مرورگر قربانی بازسازی می‌شود.  
این باعث می‌شود:
</p>

<ul>
<li><b><span dir="ltr">Secure Email Gateway (SEG)</span></b> نتواند payload واقعی را اسکن کند.</li>
<li><b>Sandboxهای ساده</b> که فقط به دنبال فایل پیوست هستند، چیزی پیدا نکنند.</li>
<li>تحلیل‌گران مجبور شوند نمونه را در مرورگر واقعی (با جاوااسکریپت فعال) اجرا کنند.</li>
</ul>

<p>
از نظر مهاجم، این روش <b>مقرون‌به‌صرفه</b> است،  
زیرا نیاز به زنجیره زیرساختی پیچیده ندارد  
و می‌تواند با هاست‌های قانونی (<span dir="ltr">Cloudflare R2, S3, OneDrive</span>) ترکیب شود.
</p>

</div>





---
<div dir="rtl" align="right">

## 🔹 مطالعه‌های موردی با Kill Chain و IOC

### 🐍 مطالعهٔ موردی ۱ — Trickbot Loader (DEV-0193 / Periwinkle Tempest)

**هدف:**  
توزیع loader که بدافزار Trickbot را نصب می‌کند و در نهایت به باج‌افزار منتهی می‌شود.

**🔗 Kill Chain:**

1. **Reconnaissance:** مهاجمان لیست ایمیل‌های سازمان را جمع‌آوری می‌کنند.  
2. **Weaponization:** ساخت فایل HTML حاوی اسکریپت مخفی (Base64 + Blob API).  
3. **Delivery:** ارسال ایمیل با پیوست `.html`.  
4. **Exploitation:** کاربر فایل HTML را باز می‌کند، مرورگر کد JS را اجرا می‌کند.  
5. **Installation:** استفاده از `Blob` و `URL.createObjectURL` → دانلود فایل JS/ISO → اجرای PowerShell.  
6. **Command & Control:** Trickbot به C2 متصل می‌شود.  
7. **Actions on Objectives:** استخراج اطلاعات، lateral movement، نصب باج‌افزار Ryuk/Conti.  

**🎭 روش‌های پنهان‌سازی:**

- استفاده از رشته‌های **URL-encoded** برای مخفی‌کردن کد.  
- تقسیم Base64 به قطعات کوچک برای جلوگیری از تشخیص ساده.  
- استفاده از تأخیر زمانی (`setTimeout`) برای فرار از sandbox.  

**🧩 IOCهای نمونه:**

- دامنه‌های توزیع: `cdn-images-trk[.]com`, `news-updates-europe[.]org`  
- هش نمونه: SHA256 شناخته‌شده از loaderها (در گزارش Microsoft Threat Intel).  
- الگوی regex: `new Blob(` + `URL.createObjectURL(` + `a.download`.  

**🎯 فرصت‌های کشف:**

- SIEM می‌تواند ایمیل‌هایی که attachment HTML با رشته Base64 بزرگ‌تر از 2000 کاراکتر دارند را Flag کند.  
- EDR می‌تواند اجرای PowerShell پس از باز کردن مرورگر را شناسایی کند.

---

### 🎭 مطالعهٔ موردی ۲ — NOBELIUM (APT29)

**هدف:**  
جاسوسی و سرقت داده‌های حساس دولتی و دیپلماتیک.

(ادامه بخش‌های بعدی این مطالعهٔ موردی هم می‌تواند به همین شکل فرمت‌بندی شود)
</div>

