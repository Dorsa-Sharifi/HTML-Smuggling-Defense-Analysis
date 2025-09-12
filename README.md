# گزارش جامع تحلیل HTML Smuggling

##  فهرست مطالب
- [مقدمه و اهداف](#مقدمه-و-اهداف)
- [تعریف HTML Smuggling](#تعریف-html-smuggling)
- [مکانیزم‌های اصلی](#مکانیزمهای-اصلی)
- [الگوهای تشخیصی](#الگوهای-تشخیصی)
- [قواعد Regex](#قواعد-regex)
- [Kill Chain و IOC](#kill-chain-و-ioc)
- [مطالعات موردی](#مطالعات-موردی)
- [دفاع در برابر HTML Smuggling](#دفاع-در-برابر-html-smuggling)
- [تکنیک‌های تشخیص](#تکنیکهای-تشخیص)
- [Proof of Concept (PoC)](#proof-of-concept-poc)
- [موارد مثبت کاذب (`False Positive`) و قانونی](#موارد-مثبت-کاذب-false-positive-و-قانونی)
- [چک‌لیست عملی برای SOC](#چکلیست-عملی-برای-soc)

---

##  مقدمه و اهداف

این گزارش تحلیل جامع در خصوص تکنیک‌های **HTML Smuggling** و روش‌های مقابله با آن‌ها است. هدف از این مطالعه:

-  **شناسایی الگوهای مشکوک** و ارائه راهکارهای عملی برای تیم‌های امنیتی
-  **ارائه سیاست‌ها و قوانین** برای کاهش ریسک حملات
-  **تحلیل مطالعات موردی** واقعی از حملات شناخته‌شده
-  **راه‌اندازی سریع** سیستم‌های تشخیص و پاسخ به حادثه

---

##  تعریف HTML Smuggling

### تعریف کلی
 یک تکنیک پیشرفته مهاجم است که در آن فایل‌های مخرب به صورت مخفی در صفحات وب معتبر جاسازی می‌شوند. این روش به مهاجمان اجازه می‌دهد تا سیستم‌های امنیتی سنتی را دور بزنند.

### ویژگی‌های کلیدی:
-  **دور زدن فیلترهای امنیتی**: عبور از WAF و آنتی‌ویروس‌ها
-  **ایجاد فایل در سمت کلاینت**: بجای دانلود مستقیم
-  **استفاده از تکنولوژی‌های وب استاندارد**: HTML5 و JavaScript
-  **عدم نیاز به سرور خارجی**: کل فرآیند در مرورگر انجام می‌شود

### کاربردهای مخرب:
-  توزیع malware و ransomware
-  حملات phishing پیشرفته
-  سرقت اطلاعات (data exfiltration)
-  جاسوسی سایبری

---

##  مکانیزم‌های اصلی

### 1. Blob Objects
```javascript
var blob = new Blob([data], {type: 'application/octet-stream'});
```
این کد یک **Blob object** ایجاد می‌کند که داده‌های باینری را در حافظه مرورگر ذخیره می‌کند. پارامتر اول حاوی داده‌ها و پارامتر دوم نوع MIME فایل را مشخص می‌کند.

** خطر**: امکان ذخیره محتوای مخرب بدون تشخیص

### 2. URL.createObjectURL()
```javascript
var url = URL.createObjectURL(blob);
```
این متد یک **URL موقت** (Object URL) برای Blob object ایجاد می‌کند. این URL به شکل `blob:` شروع می‌شود و به مرورگر اجازه می‌دهد تا محتوای Blob را مانند یک فایل معمولی در دسترس قرار دهد.

** خطر**: ایجاد لینک دانلود بدون نظارت سرور

### 3. Data URLs
```javascript
data:application/octet-stream;base64,TVqQAAMAAAAEAAAA...
```
یک روش برای جاسازی مستقیم فایل‌ها در کد HTML/JavaScript. در این مثال، `TVqQAAMAAAAEAAAA...` نشان‌دهنده شروع یک فایل PE (Portable Executable) در Windows است که به صورت base64 کدگذاری شده است.

** خطر**: مخفی کردن کامل محتوای مخرب

### 4. Download Attribute
```html
<a href="..." download="malware.exe">دانلود</a>
```
ویژگی `download` در تگ `<a>` به مرورگر دستور می‌دهد که بجای باز کردن فایل، آن را دانلود کند.

** خطر**: دانلود خودکار بدون تأیید کاربر

---

##  الگوهای تشخیصی

### الگو ۱: ایجاد و استفاده از Blob
```javascript
var data = atob('TVqQAAMAAAAEAAAA...');
var blob = new Blob([data], {type: 'application/octet-stream'});
var url = URL.createObjectURL(blob);

var a = document.createElement('a');
a.href = url;
a.download = 'update.exe';
a.click();
```

** تحلیل کد**: 
- خط اول: رمزگشایی رشته base64 احتمالاً حاوی کد اجرایی
- خط دوم: ایجاد Blob با نوع فایل باینری عمومی
- خط سوم: تولید URL موقت برای Blob
- خط‌های ۵-۷: ایجاد element لینک و تنظیم ویژگی‌ها
- خط هشتم: اجرای خودکار کلیک بدون مداخله کاربر

### الگو ۲: Data URL با محتوای اجرایی
```html
<a href="data:application/zip;base64,UEsDBAoAAAAAAIdU..." 
   download="documents.zip">
   دانلود اسناد
</a>
```
این تگ محتوای فایل ZIP را به صورت مستقیم در href جاسازی کرده است.

### الگو ۳: رمزگشایی پویا
```javascript
function decode(encoded) {
  return atob(encoded.split('').reverse().join(''));
}
var payload = decode('=gCI0V2Z...');
var blob = new Blob([payload], {type: 'application/x-msdownload'});
```

**🔬 تحلیل کد**:
- تابع `decode`: ابتدا رشته را برعکس می‌کند سپس base64 decode می‌کند
- استفاده برای مخفی کردن محتوا از تحلیل‌گرهای ایستا
- نوع `application/x-msdownload` مخصوص فایل‌های اجرایی Windows

---

##  قواعد Regex

### قانون ۱: تشخیص Blob Constructor
```regex
/new\s+Blob\s*\(\s*\[.*\]\s*,\s*\{.*type.*\}\s*\)/i
```
تشخیص الگوی ایجاد Blob objects

### قانون ۲: تشخیص URL.createObjectURL
```regex
/URL\.createObjectURL\s*\(\s*.*\s*\)/i
```
شناسایی استفاده از متد `createObjectURL`

### قانون ۳: تشخیص Data URL خطرناک
```regex
/data:application\/(octet-stream|x-msdownload|zip|x-zip-compressed)/i
```
تشخیص Data URLs با content types خطرناک

### قانون ۴: تشخیص Download Attribute
```regex
/<a[^>]*download\s*=\s*["'][^"']*\.(exe|scr|bat|com|pif|cmd)["'][^>]*>/i
```
شناسایی تگ‌های `<a>` با ویژگی download برای فایل‌های اجرایی

### قانون ۵: تشخیص Base64 Decoding
```regex
/atob\s*\(\s*['"][^'"]*['"]\s*\)/i
```
تشخیص استفاده از تابع `atob` برای decode کردن رشته‌های base64

---

<h2 dir="rtl">Kill Chain و IOC</h2>

### <p dir="rtl"> Kill Chain چیست؟ </p>
<p dir="rtl">
<b>Kill Chain</b> مدل مرحله‌ای است که توالی فعالیت‌های مهاجم را توضیح می‌دهد:
</p>

<ol dir="rtl">
  <li><b>Reconnaissance</b> (شناسایی)</li>
  <li><b>Weaponization</b> (آماده‌سازی)</li>
  <li><b>Delivery</b> (تحویل)</li>
  <li><b>Exploitation</b> (بهره‌برداری)</li>
  <li><b>Installation</b> (نصب/اجرای مرحله‌ای)</li>
  <li><b>Command &amp; Control</b> (ارتباط با C2)</li>
  <li><b>Actions on Objectives</b> (اقدامات نهایی)</li>
</ol>

###  <p dir="rtl"> IOC چیست؟ </p>
<p dir="rtl">
IOC (Indicator of Compromise) هر نشانه قابل مشاهده‌ای که نشان‌دهنده رخداد مخرب است:
</p>

-  هش فایل
-  نام دامنه
-  آدرس IP
-  الگوهای متنی در فایل‌ها
-  رفتارهای غیرعادی روی endpoint

---

##  مطالعات موردی

### مطالعه موردی ۱: Trickbot Loader (DEV-0193)

####  هدف کلی
رساندن loader سبک برای دانلود ماژول‌های کامل‌تر و نصب باج‌افزار

#### <p dir="rtl"> Kill Chain </p>
<ol dir="rtl">
  <li><b>Reconnaissance</b>: جمع‌آوری ایمیل‌ها و لیست‌های هدف</li>
  <li><b>Weaponization</b>: ساخت فایل HTML حاوی JS رمزگذاری‌شده</li>
  <li><b>Delivery</b>: ایمیل با پیوست .html یا لینک به هاست معتبر</li>
  <li><b>Exploitation</b>: کاربر پیوست را باز می‌کند</li>
  <li><b>Installation</b>: مرورگر فایل را برای دانلود تولید می‌کند</li>
  <li><b>C2</b>: loader به C2 وصل و ماژول‌ها را دریافت می‌کند</li>
  <li><b>Actions</b>: credential theft، lateral movement، نصب باج‌افزار</li>
</ol>

####  روش‌های پنهان‌سازی
- تقسیم Base64 به قطعات کوچک
- استفاده از Unicode escapes
- تأخیر زمانی برای دورزدن sandbox
- میزبانی بر روی CDNهای قانونی

####  <p dir="rtl">  IOCهای نمونه </p>
- **دامنه‌ها**: `cdn-images-trk[.]com`, `news-updates-europe[.]org`
- **الگوهای کد**: `new Blob(...)`, `URL.createObjectURL(...)`, `atob(...)`
- **رفتار endpoint**: اجرای PowerShell با parent مرورگر

### مطالعه موردی ۲: NOBELIUM (APT29)

####  هدف کلی
عملیات جاسوسی و سرقت داده‌های حساس؛ دسترسی بلندمدت

####  <p dir="rtl">  Kill Chain </p>
<ol dir="rtl">
  <li><b>Reconnaissance</b>: انتخاب اهداف حساس</li>
  <li><b>Weaponization</b>: HTML شامل ZIP رمزدار یا لینک به ISO</li>
  <li><b>Delivery</b>: Spear-phishing با درج رمز در متن ایمیل</li>
  <li><b>Exploitation</b>: کاربر ZIP را باز و ISO را mount می‌کند</li>
  <li><b>Installation</b>: اجرای LNK/DLL از ISO و نصب beacon</li>
  <li><b>C2</b>: ارتباط رمزنگاری‌شده با domain rotation</li>
  <li><b>Actions</b>: جمع‌آوری داده، lateral movement، پاک‌سازی لاگ</li>
</ol>

####  <p dir="rtl">  IOCها </p>
- **دامنه‌های C2**: `policy-update[.]net`
- **فایل‌ها**: `Documents.iso`, LNK با نام‌های فریبنده
- **رفتار**: mount کردن ISO، اجرای `rundll32`

### مطالعه موردی ۳: Qakbot / American Express-style phishing

####  هدف
سرقت کارت‌های اعتباری یا نصب Qakbot

####  چگونگی اجرا
<ul dir="rtl">
  <li><b>Email</b>: ایمیل فیشینگ شبیه AmEx با لینک به Cloudflare R2</li>
  <li><b>Payload</b>: صفحه HTML که با <code>atob</code> صفحه فیشینگ می‌سازد</li>
  <li><b>Outcome</b>: سرقت اطلاعات یا نصب بدافزار</li>
</ul>


### مطالعه موردی ۴: AZORult / AsyncRAT

####  هدف
سرقت رموز و کنترل از راه دور با RAT

####  روش حمله
-  <p dir="rtl"> Email با HTML attachment که JS لینک یا فایل EXE تولید می‌کند </p>
- کاربر EXE را اجرا می‌کند و RAT نصب می‌شود

---

##  دفاع در برابر HTML Smuggling

###  راهنمای سریع اجرا (Quick Start)

#### 1. فعال‌سازی کنترل‌های پایه در M365/EOP
<ul dir="rtl">
  <li><b>Safe Attachments</b>: سطح <i>Standard</i> یا <i>Strict</i></li>
  <li><b>Safe Links</b>: فعال‌سازی Time-of-Click</li>
  <li><b>Quarantine Policies</b>: محدودسازی release توسط کاربر</li>
</ul>


#### 2. ایجاد Mail Flow Rule
```powershell
# قانون پایه: قرنطینه پیوست‌های HTML/HTM از خارج سازمان
New-TransportRule "Block HTML/HTM Attachments (External)" `
  -FromScope NotInOrganization `
  -AttachmentExtensionMatchesWords "html","htm" `
  -SetSCL 9 `
  -SetHeaderName "X-ETR-Reason" `
  -SetHeaderValue "Block HTML/HTM attachment (risk: HTML Smuggling)" `
  -Enabled $true

# استثناها برای دامنه‌های مطمئن
Set-TransportRule "Block HTML/HTM Attachments (External)" `
  -ExceptIfSenderDomainIs "yourcorp.com","trustedpartner.example"
```

#### 3. استقرار Detectionها

<p dir="rtl">
<b>KQL برای Microsoft Sentinel:</b>
</p>

```kusto
let since = ago(14d);
EmailAttachmentInfo
| where Timestamp >= since
| where FileType =~ "html" or FileName endswith ".html" or FileName endswith ".htm"
| project Timestamp, NetworkMessageId, RecipientEmailAddress, SenderFromAddress, FileName, FileType, SHA256, ThreatTypes, ThreatNames, DetectionMethods
| join kind=leftouter (
    EmailEvents
    | where Timestamp >= since
    | project NetworkMessageId, DeliveryAction, DeliveryLocation, EmailAction, EmailActionPolicy, Subject, SenderFromDomain, AttachmentCount
) on NetworkMessageId
| order by Timestamp desc
```
<p dir="rtl">
<b>SPL برای Splunk:</b>
</p> 

```spl
index=o365 sourcetype=o365:reporting:messagetrace AttachmentCount>0
| rex field=Attachments "(?<AttachmentList>[^,]+)"
| where like(AttachmentList, "%.html") OR like(AttachmentList, "%.htm")
| stats values(AttachmentList) as attachments, dc(MessageId) as msgs by RecipientAddress, SenderAddress, Subject
| sort - msgs
```

<p dir="rtl">
<b>Sigma Rule:</b>
</p>

```yaml
title: Suspicious HTML Attachment Likely Used For HTML Smuggling
id: 7b1e9c8a-0f7a-4ee5-9c6c-htm1smugg1e
status: test
description: Detect inbound emails with .html/.htm attachments and potential ETR/Quarantine actions
author: Blue Team
date: 2025/09/12
logsource:
  product: m365
  service: email
detection:
  selection_ext:
    AttachmentExtension|endswith:
      - ".html"
      - ".htm"
  selection_policy:
    EmailActionPolicy|contains: "Enterprise Transport Rules"
  condition: selection_ext or ( selection_ext and selection_policy )
fields:
  - RecipientEmailAddress
  - SenderFromAddress
  - Subject
  - FileName
  - DeliveryLocation
falsepositives:
  - خروجی‌های قانونی HTML (گزارش/Export داخلی)
level: medium
tags:
  - attack.T1027.006
```

<p dir="rtl">
<b>4. Playbook واکنش به حادثه (IR)</b>
</p>

1. **قرنطینه پیام‌ها**: انتقال پیام‌های هم‌خانواده به قرنطینه
2. **تحلیل در Sandbox**: دیتونیشن امن و بررسی الگوهای مشکوک
3. **استخراج IOC**: دامنه/URL، هش فایل‌ها، الگوهای نام فایل
4. **پاک‌سازی و مهار**: بلاک‌لیست IOCها، تشدید قوانین
5. **اطلاع‌رسانی**: اعلان به کاربران، ریست رمز در صورت نیاز
6. **بازبینی پساحادثه**: تحلیل FP/FN، بهبود آموزش

---

##  تکنیک‌های تشخیص

### فرصت‌های کشف و دفاع

#### در Email Gateway:
- قرنطینه پیوست‌های `.html/.htm` مشکوک
- اجرای detonation headful (مرورگر واقعی با JS فعال)

#### در SIEM:
<ul dir="rtl">
  <li>Hunting برای الگوهای <code>new Blob</code>، <code>URL.createObjectURL</code>، <code>atob</code></li>
  <li>شناسایی رشته‌های Base64 طولانی (&gt;2000 کاراکتر)</li>
</ul>

#### در EDR:
- تشخیص اجرای PowerShell/mshta/wscript با parent process مرورگر
- پایش ایجاد فایل‌ها در پوشه Downloads

#### سیاست Endpoint:
- جلوگیری از اجرای خودکار از پوشه `Downloads`
- الزام تعامل کاربر برای اجرای فایل‌ها

---

<h2 dir="rtl">Proof of Concept (PoC)</h2>


```html
<!doctype html>
<html lang="fa">
<head>
  <meta charset="utf-8" />
  <title>PoC — HTML Smuggling (Safe Demo)</title>
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <style>
    body { font-family: Tahoma, Arial, sans-serif; direction: rtl; padding: 20px; }
    pre { background:#f4f4f4; padding:10px; border-radius:6px; overflow:auto; }
    button { padding:10px 14px; font-size:16px; margin-top:8px; cursor:pointer; }
    .hint { color:#444; margin-top:8px; }
  </style>
</head>
<body>
  <h2>PoC امن: ساخت و دانلود فایل با <code>Blob</code> و <code>URL.createObjectURL</code></h2>

  <p>این صفحه یک فایل متنی ساده می‌سازد و با استفاده از <code>Blob</code> و <code>createObjectURL</code> آن را برای دانلود آماده می‌کند.</p>

  <button id="makeAndDownload">ایجاد و دانلود فایل متنی</button>
  <p class="hint">برای دموی خود: DevTools → Network را باز کنید تا دانلود را ببینید.</p>

  <h3>کد نمونه (درون صفحه اجرا می‌شود)</h3>
  <pre id="codeBlock">
// محتویات فایلی که ساخته می‌شود
const text = "این یک نمونهٔ بی‌خطر است — فقط برای نمایش HTML Smuggling.\nتاریخ: " + new Date().toLocaleString();

// ساخت Blob از رشتهٔ متنی
const blob = new Blob([text], { type: "text/plain;charset=utf-8" });

// ساخت URL موقتی برای Blob
const url = URL.createObjectURL(blob);

// ایجاد تگ <a> با ویژگی download برای شروع دانلود
const a = document.createElement("a");
a.href = url;
a.download = "demo.txt";
document.body.appendChild(a);
a.click();

// پاکسازی
a.remove();
URL.revokeObjectURL(url);
  </pre>

  <script>
  document.getElementById('makeAndDownload').addEventListener('click', () => {
    const text = "این یک نمونهٔ بی‌خطر است — فقط برای نمایش HTML Smuggling.\nتاریخ: " + new Date().toLocaleString();
    const blob = new Blob([text], { type: "text/plain;charset=utf-8" });
    const url = URL.createObjectURL(blob);
    
    const a = document.createElement('a');
    a.href = url;
    a.download = 'demo.txt';
    document.body.appendChild(a);
    a.click();
    
    a.remove();
    URL.revokeObjectURL(url);
  });
  </script>
</body>
</html>
```

### راهنمای اجرای PoC
1. فایل را با نام `html_smuggling_poc.html` ذخیره کنید
2. مرورگر و DevTools → Network را باز کنید
3. فایل را در مرورگر باز کنید
4. دکمه «ایجاد و دانلود فایل متنی» را فشار دهید
5. در Network مشاهده کنید که درخواست دانلود از نوع `blob:` رخ می‌دهد

---

##  موارد مثبت کاذب (`False Positive`) و قانونی

### موارد بی‌خطر:

#### 1. سیستم‌های گزارش‌گیری
```javascript
var csvContent = "data:text/csv;charset=utf-8," + csvData;
var link = document.createElement("a");
link.setAttribute("href", encodeURI(csvContent));
link.setAttribute("download", "report.csv");
```
استفاده برای export داده‌ها به فرمت CSV - کاملاً بی‌خطر

#### 2. ویرایشگرهای آنلاین
```javascript
var textBlob = new Blob([textContent], {type: 'text/plain'});
var url = URL.createObjectURL(textBlob);
```
ذخیره محتوای ویرایش شده توسط کاربر

#### 3. پردازش تصویر
```javascript
canvas.toBlob(function(blob) {
var url = URL.createObjectURL(blob);
});
```
تبدیل محتوای canvas به Blob برای دانلود

###  شاخص‌های تشخیص استفاده بی‌خطر:
-  **دامنه معتبر**: استفاده در وب‌سایت‌های شناخته‌شده
-  **فرمت امن**: txt, csv, pdf, jpg, png
-  **کد شفاف**: عدم وجود obfuscation
-  **مستندسازی**: توضیحات مناسب در کد
-  **تعامل کاربر**: نیاز به کلیک صریح کاربر

---

##  چک‌لیست عملی برای SOC

###  فوری (قابل اجرا در کوتاه‌مدت)
<ol dir="rtl">
  <li><b>Email Gateway</b>: قرنطینه attachments HTML مشکوک</li>
  <li><b>SIEM</b>: پیاده‌سازی جستجوی منظم با regex</li>
  <li><b>EDR</b>: تعریف rule برای PowerShell/mshta با parent مرورگر</li>
  <li><b>Endpoint Policy</b>: محدودسازی اجرای خودکار از Downloads</li>
  <li><b>IR Playbook</b>: آماده‌سازی پلی‌بوک واکنش به حادثه</li>
</ol>

<h3 dir="rtl"> میان‌مدت (پایداری و تقویت)</h3>
<ul dir="rtl">
  <li>اعمال فیلترهای content-disposition</li>
  <li>پیاده‌سازی sandbox headful خودکار</li>
  <li>واردکردن IOC از منابع معتبر TI</li>
</ul>

<h3 dir="rtl"> کنترل کیفیت</h3>
<ul dir="rtl">
  <li><b>FP Management</b>: بازبینی روزانه و افزودن استثناهای محدود</li>
  <li><b>Testing</b>: اجرای Query روی داده نمونه</li>
  <li><b>Change Control</b>: ثبت تاریخ اعمال و دامنه تأثیر</li>
  <li><b>پایش اولیه</b>: ۷-۱۴ روز مانیتورینگ</li>
</ul>

<h3 dir="rtl"> پیکربندی‌های کلیدی</h3>
<div align="center">
<table dir="rtl">
  <thead>
    <tr>
      <th>کلید</th>
      <th>توضیح</th>
      <th>مقدار نمونه</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>AllowedSenderDomains</code></td>
      <td>دامنه‌های مجاز برای استثناها</td>
      <td><code>yourcorp.com, partner.example</code></td>
    </tr>
    <tr>
      <td><code>QuarantinePolicy</code></td>
      <td>سیاست قرنطینه اعمالی</td>
      <td><code>HighConfidencePhish</code></td>
    </tr>
    <tr>
      <td><code>PresetLevel</code></td>
      <td>سطح Preset Security</td>
      <td><code>Standard</code> / <code>Strict</code></td>
    </tr>
    <tr>
      <td><code>LookbackWindow</code></td>
      <td>بازه تحلیل اولیه</td>
      <td><code>14d</code></td>
    </tr>
  </tbody>
</table>
</div>


##  خلاصه و نتیجه‌گیری

<p dir="rtl">
<b>HTML Smuggling</b> یکی از تکنیک‌های پیشرفته و در حال رشد در حملات سایبری است که با استفاده از قابلیت‌های استاندارد مرورگرها، سیستم‌های امنیتی سنتی را دور می‌زند.
</p>


### کلیدهای موفقیت در دفاع:
1. **تشخیص چندلایه**: ترکیب Gateway، SIEM و EDR
2. **پایش مستمر**: استفاده از KQL، SPL و Sigma rules
3. **واکنش سریع**: پلی‌بوک آماده برای IR
4. **آموزش کاربران**: آگاهی‌بخشی مداوم
5. **به‌روزرسانی مستمر**: تطبیق با تکنیک‌های جدید
   
