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

---

## 🔹 مطالعه‌های موردی با Kill Chain و IOC

### 🐍 مطالعهٔ موردی ۱ — Trickbot Loader (DEV-0193 / Periwinkle Tempest)

<b>🎯 هدف:</b>  
توزیع <span dir="ltr">Loader</span> که بدافزار Trickbot را نصب می‌کند و در نهایت به باج‌افزار منتهی می‌شود.

<div dir="rtl" style="text-align: right;">


<h3>🔗 Kill Chain — نمونه Trickbot</h3>

<ol class="rtl">
  <li><b><span dir="ltr">:Reconnaissance</span></b> مهاجمان لیست ایمیل‌های سازمان را جمع‌آوری می‌کنند.</li>
  <li><b><span dir="ltr">:Weaponization</span></b> ساخت فایل <span dir="ltr">HTML</span> حاوی اسکریپت مخفی (<span class="code">Base64</span> + <span class="code">Blob API</span>).</li>
  <li><b><span dir="ltr">:Delivery</span></b> ارسال ایمیل با پیوست <span class="code">.html</span>.</li>
  <li><b><span dir="ltr">:Exploitation</span></b> کاربر فایل را باز می‌کند و مرورگر کد جاوااسکریپت را اجرا می‌کند.</li>
  <li><b><span dir="ltr">:Installation</span></b> استفاده از <span class="code">Blob</span> → <span class="code">URL.createObjectURL</span> → دانلود JS/ISO → اجرای <span class="code">PowerShell</span>.</li>
  <li><b><span dir="ltr">:Command & Control</span></b> بدافزار به سرور C2 متصل می‌شود.</li>
  <li><b><span dir="ltr">:Actions on Objectives</span></b> استخراج اطلاعات، <span dir="ltr">lateral movement</span>، نصب باج‌افزار.</li>
</ol>

</div>





<b>🎭 روش‌های پنهان‌سازی:</b>
<ul>
<li>استفاده از رشته‌های <b>URL-encoded</b> برای مخفی‌کردن کد.</li>
<li>تقسیم <code>Base64</code> به قطعات کوچک برای جلوگیری از تشخیص ساده.</li>
<li>استفاده از تأخیر زمانی (<code>setTimeout</code>) برای فرار از <span dir="ltr">sandbox</span>.</li>
</ul>

<b>🧩 :IOCهای نمونه</b>
<ul>
<li>دامنه‌های توزیع: <code>cdn-images-trk[.]com</code>, <code>news-updates-europe[.]org</code></li>
<li>هش نمونه: <span dir="ltr">SHA256</span> شناخته‌شده از Loaderها (در گزارش <span dir="ltr">Microsoft Threat Intel</span>).</li>
<li>الگوی <span dir="ltr">Regex:</span> <code>new Blob(</code> + <code>URL.createObjectURL(</code> + <code>a.download</code></li>
</ul>

<div dir="rtl" style="text-align: right;">

<b>🎯 فرصت‌های کشف:</b>

<ul style="direction: rtl; text-align: right; list-style-position: inside; padding-right: 0;">
  <li>
    <span>SIEM می‌تواند ایمیل‌هایی که </span>
    <span dir="ltr">HTML attachment</span>
    <span> با رشته </span>
    <code>Base64</code>
    <span> بزرگ‌تر از 2000 کاراکتر دارند را Flag کند.</span>
  </li>
  <li>
    <span>EDR می‌تواند اجرای </span>
    <span dir="ltr">PowerShell</span>
    <span> پس از باز کردن مرورگر را شناسایی کند.</span>
  </li>
</ul>

</div>

---


### 🎭 مطالعهٔ موردی ۲ — NOBELIUM (APT29)

<b>🎯 هدف:</b>  
جاسوسی و سرقت داده‌های حساس دولتی و دیپلماتیک.

<b>🔗 Kill Chain:</b>

<ol>
<li><b>Reconnaissance:</b> انتخاب قربانیان خاص (سازمان‌های دولتی، NGOها).</li>
<li><b>Weaponization:</b> ساخت HTML که یک ZIP رمزدار را <span dir="ltr">inline</span> دارد.</li>
<li><b>Delivery:</b> ایمیل <span dir="ltr">Spear-phishing</span> با رمز در متن.</li>
<li><b>Exploitation:</b> قربانی ZIP را دانلود و باز می‌کند → فایل ISO اجرا می‌شود.</li>
<li><b>Installation:</b> فایل LNK یا DLL در ISO اجرا شده و beacon را نصب می‌کند.</li>
<li><b>C2:</b> ارتباط رمزنگاری‌شده به سرورهای مهاجم.</li>
<li><b>Actions:</b> جمع‌آوری داده‌ها، <span dir="ltr">lateral movement</span>، پاک کردن ردپا.</li>
</ol>

<b>🧩 IOCهای نمونه:</b>
<ul>
<li>دامنه‌های C2: <code>policy-update[.]net</code> (MSTIC)</li>
<li>فایل‌ها: <code>.iso</code>, <code>.lnk</code> با نام‌های متقاعدکننده مثل <code>Documents.iso</code></li>
</ul>

<b>🎯 فرصت‌های کشف:</b>
<ul>
<li>مانیتورینگ بازشدن فایل‌های ISO از ایمیل.</li>
<li>تشخیص ساخت پروسه rundll32 پس از mount ISO.</li>
</ul>

---

### 💳 مطالعهٔ موردی ۳ — American Express / Qakbot

<b>🎯 هدف:</b>  
سرقت اعتبار کاربری یا نصب Qakbot برای <span dir="ltr">botnet</span>.

<b>🔗 Kill Chain:</b>
<ul>
<li>ایمیل فیشینگ با لوگوی AmEx → لینک به Cloudflare R2.</li>
<li>Cloudflare فایل HTML را برمی‌گرداند → JS اجرا می‌شود.</li>
<li>Base64 decode → ساخت صفحه فیشینگ در مرورگر.</li>
<li>قربانی اطلاعات کارت را وارد می‌کند → ارسال به مهاجم.</li>
<li>در نسخه Qakbot: ZIP رمزدار دانلود می‌شود → DLL اجرا می‌شود → Qakbot فعال می‌شود.</li>
</ul>

<b>🧩 IOCهای نمونه:</b>
<ul>
<li>دامنه‌های Cloudflare R2 مخصوص این حمله.</li>
<li>نام فایل‌ها: <code>invoice.zip</code>, <code>payment-details.html</code></li>
</ul>

---

### 🦠 مطالعهٔ موردی ۴ — AZORult / AsyncRAT

<b>🎯 هدف:</b>  
دزدی پسوردها و کنترل سیستم از راه دور.

<b>🔗 Kill Chain:</b>
<ul>
<li>ایمیل → HTML attachment با کد JS.</li>
<li>JS لینک دانلود EXE را می‌سازد و روی مرورگر دانلود می‌کند.</li>
<li>قربانی EXE را اجرا می‌کند → نصب RAT.</li>
<li>RAT با سرور C2 ارتباط برقرار می‌کند و دستورات دریافت می‌کند.</li>
</ul>

<b>🧩 IOCهای نمونه:</b>
<ul>
<li>دامنه‌های مخرب: <code>dropfiles[.]xyz</code>, <code>software-update[.]info</code></li>
<li>هش‌ها: SHA256 نمونه‌های AZORult و AsyncRAT در گزارش Cofense</li>
</ul>

---

## 🔹 جدول مقایسه نهایی

| کارزار              | تکنیک‌ها                       | IOCها (نمونه)                              | MITRE                |
| ------------------- | ------------------------------ | ------------------------------------------ | -------------------- |
| Trickbot (DEV-0193) | HTML → Blob → JS → PowerShell  | `cdn-images-trk[.]com`, regex: `new Blob(` | T1027.006, T1059.001 |
| NOBELIUM (APT29)    | HTML → ZIP → ISO → DLL         | `policy-update[.]net`, فایل‌های ISO        | T1027.006, T1105     |
| Qakbot/AmEx         | HTML → Cloudflare → ZIP رمزدار | دامنه‌های R2، فایل‌های `invoice.zip`       | T1027.006            |
| AZORult/AsyncRAT    | HTML → JS → EXE                | دامنه‌های `dropfiles[.]xyz`, هش‌های EXE    | T1027.006, T1071     |

</div>
