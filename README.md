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





















# 🛡 دفاع در برابر HTML Smuggling — Blue Team (Microsoft 365)

> **هدف این ریپو:** ارائهٔ سیاست‌ها، قوانین شناسایی، اسکریپت‌ها و Playbook واکنش به حادثه برای کاهش ریسک حملات مبتنی‌بر **HTML Smuggling** در محیط‌های Microsoft 365 / Exchange Online.

---

## فهرست مطالب
- [دامنه و اهداف](#دامنه-و-اهداف)
- [پیش‌نیازها](#پیشنیازها)
- [ساختار مخزن](#ساختار-مخزن)
- [راهنمای سریع اجرا (Quick Start)](#راهنمای-سریع-اجرا-quick-start)
- [سیاست‌ها و قوانین Mail Flow](#سیاستها-و-قوانین-mail-flow)
- [محتوای کشفیات (Detections)](#محتوای-کشفیات-detections)
  - [KQL — Microsoft 365 Defender / Sentinel](#kql--microsoft-365-defender--sentinel)
  - [SPL — Splunk](#spl--splunk)
  - [Sigma](#sigma)
- [Playbook واکنش به حادثه (IR)](#playbook-واکنش-به-حادثه-ir)
- [آگاهی‌بخشی کاربر (User Awareness)](#آگاهیبخشی-کاربر-user-awareness)
- [کنترل کیفیت (Quality Gates)](#کنترل-کیفیت-quality-gates)
- [پیکربندی‌ها و متغیرها](#پیکربندیها-و-متغیرها)
- [نسخه‌بندی و تغییرات](#نسخبندی-و-تغییرات)
- [سلب مسئولیت](#سلب-مسئولیت)

---

## دامنه و اهداف
- **کاهش سطح حمله:** محدودسازی پیوست‌های `.html/.htm` و محتوای HTML دارای سازوکار دانلود/اجرای غیرمستقیم (Blob/`URL.createObjectURL`/`data:`/`<a download>`).
- **شناسایی مؤثر:** ارائهٔ Queryها و قواعد قابل استفاده در Defender/Sentinel و Splunk، به‌همراه یک قاعدهٔ Sigma.
- **پاسخ سریع:** Playbook شش‌مرحله‌ای برای قرنطینه، دیتونیشن، استخراج IOC و سخت‌سازی سیاست‌ها.
- **قابلیت نگهداشت:** الگوهای رسمی برای مستندسازی، استثناها، و پایش FP/FN.

---

## پیش‌نیازها
- دسترسی مدیریتی به **Defender for Office 365 / EOP** و **Exchange Online**.
- دسترسی به **Microsoft Sentinel** یا **Microsoft 365 Advanced Hunting** (برای KQL).
- دسترسی به **Splunk** (در صورت استفاده از بخش SPL) و دریافت لاگ‌های Message Trace/Defender.
- PowerShell با ماژول **ExchangeOnlineManagement** برای مدیریت Transport Rules.

---

## ساختار مخزن
```
/defense
  └─ /m365
      ├─ mailflow-rules.md          # راهنمای ساخت Ruleها و استثناها
      └─ powershell.ps1             # نمونه اسکریپت‌های New/Set/Get-TransportRule
/detections
  ├─ sentinel.kql                   # KQL: پیوست‌های HTML/HTM، URLهای data:/blob:, قرنطینه/ETR
  ├─ splunk.spl                     # SPL: Message Trace/Defender ingestion
  └─ sigma/html_smuggling_email.yml # قاعدهٔ Sigma
/ir
  └─ playbook.md                    # Playbook واکنش به حادثه (۶ مرحله)
/awareness
  ├─ email-template.md              # الگوی اطلاع‌رسانی به کاربران
  └─ one-pager.pdf                  # برگهٔ یک‌صفحه‌ای آموزشی (اختیاری)
README.md
```

---

## راهنمای سریع اجرا (Quick Start)
1. **فعال‌سازی کنترل‌های پایه در M365/EOP**  
   - Safe Attachments: سطح حداقلی *Standard*، برای گروه‌های حساس *Strict* (Block یا Dynamic Delivery).  
   - Safe Links: فعال‌سازی Time-of-Click برای Email/Office/Teams.  
   - Quarantine Policies: محدودسازی release توسط کاربر؛ امکان گزارش FP.

2. **ایجاد Mail Flow Rule برای `.html/.htm`**  
   - قرنطینه/افزایش SCL و تعریف استثناهای محدود (دامنه‌های داخلی/پارتنر مطمئن).

3. **استقرار Detectionها**  
   - اجرای Queryهای KQL و SPL (پوشهٔ `detections/`).  
   - افزودن قاعدهٔ Sigma (در صورت وجود مبدل/پشتیبانی).

4. **راه‌اندازی Playbook IR**  
   - پیاده‌سازی مراحل قرنطینه، دیتونیشن، استخراج IOC و بستن مسیر (پوشهٔ `ir/`).

5. **آگاهی‌بخشی کاربران**  
   - انتشار الگوهای اطلاع‌رسانی و برگهٔ آموزشی (پوشهٔ `awareness/`).

> **پایش اولیه:** ۷–۱۴ روز رصد نرخ FP/FN؛ سپس تشدید سیاست‌ها در صورت پایدار بودن.

---

## سیاست‌ها و قوانین Mail Flow
### نمونه (رابط کاربری EAC)
- **Apply this rule if…** → *Any attachment* → *file extension includes these words* → `html`, `htm`  
- **And (اختیاری):** *The sender is located…* → *Outside the organization*  
- **Do the following…** → *Quarantine the message* **یا** *Set the spam confidence level (SCL) to 9*  
- **Except if…** → *The sender domain is…* → `yourcorp.com`, `trustedpartner.example`

### PowerShell (نمونهٔ عملی)
> پیش‌نیاز: اتصال به Exchange Online PowerShell و مجوز مناسب.
```powershell
# قانون پایه: علامت‌گذاری پیام‌های دارای پیوست HTML/HTM از بیرون سازمان
New-TransportRule "Block HTML/HTM Attachments (External)" `
  -FromScope NotInOrganization `
  -AttachmentExtensionMatchesWords "html","htm" `
  -SetSCL 9 `
  -SetHeaderName "X-ETR-Reason" `
  -SetHeaderValue "Block HTML/HTM attachment (risk: HTML Smuggling)" `
  -Enabled $true

# استثناها (دامنه‌های مجاز/مصرف داخلی)
Set-TransportRule "Block HTML/HTM Attachments (External)" `
  -ExceptIfSenderDomainIs "yourcorp.com","trustedpartner.example"

# بازبینی قوانین
Get-TransportRule | Format-Table Name, State, Mode, Priority
```
> نکته: استفاده از `-SetSCL 9` منوط به سیاست ضداسپم است تا پیام به قرنطینه هدایت شود. برای اکشن «Quarantine the message» از EAC و سیاست قرنطینهٔ متناظر استفاده کنید.

---

## محتوای کشفیات (Detections)

### KQL — Microsoft 365 Defender / Sentinel
**الف) ایمیل‌های دارای پیوست `.html/.htm`:**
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

**ب) URLهای پرخطر (`data:`/`blob:`) در HTML:**
```kusto
let since = ago(14d);
EmailUrlInfo
| where Timestamp >= since
| where Url startswith "data:" or Url startswith "blob:"
| join kind=leftouter (
    EmailEvents
    | where Timestamp >= since
    | project NetworkMessageId, RecipientEmailAddress, SenderFromAddress, Subject, DeliveryAction
) on NetworkMessageId
```

**ج) همبستگی با Transport Rule و قرنطینه:**
```kusto
let since = ago(14d);
EmailEvents
| where Timestamp >= since
| where EmailActionPolicy has "Enterprise Transport Rules"
| where DeliveryLocation =~ "Quarantine"
| project Timestamp, RecipientEmailAddress, SenderFromAddress, Subject, EmailAction, EmailActionPolicy, DeliveryLocation, NetworkMessageId
| join kind=leftouter (
    EmailAttachmentInfo
    | project NetworkMessageId, FileName, FileType
) on NetworkMessageId
| where FileName endswith ".html" or FileName endswith ".htm" or FileType =~ "html"
```
> توجه: نام جداول/ستون‌ها ممکن است در به‌روزرسانی‌های مایکروسافت تغییر کند؛ در صورت خطا، با اسکیماهای جاری تطبیق دهید.

---

### SPL — Splunk
> نمونه‌ها را با فیلدهای محیط خود تطبیق دهید (Message Trace/Defender ingestion).
**الف) پیوست‌های HTML/HTM:**
```spl
index=o365 sourcetype=o365:reporting:messagetrace AttachmentCount>0
| rex field=Attachments "(?<AttachmentList>[^,]+)"
| where like(AttachmentList, "%.html") OR like(AttachmentList, "%.htm")
| stats values(AttachmentList) as attachments, dc(MessageId) as msgs by RecipientAddress, SenderAddress, Subject
| sort - msgs
```
**ب) قرنطینه به‌دلیل Transport Rule:**
```spl
index=o365 sourcetype=o365:reporting:messagetrace (Action="Quarantined" OR DeliveryLocation="Quarantine")
| search Reason="Transport Rule" OR Policy="Enterprise Transport Rules"
| stats count by RecipientAddress, SenderAddress, Subject, Policy
```

---

### Sigma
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

---

## Playbook واکنش به حادثه (IR)
1. **قرنطینهٔ پیام‌ها:** انتقال پیام‌های هم‌خانواده (بر اساس `NetworkMessageId/EmailClusterId/Subject/Sender`) به قرنطینه.  
2. **تحلیل در Sandbox:** دیتونیشن امن؛ بررسی الگوهای `Blob`, `URL.createObjectURL`, `data:`, `<a download>`, کلیک خودکار (`a.click()`)، و روش‌های کدگذاری (Base64/Unicode).  
3. **استخراج IOC:** دامنه/URL، هش فایل‌های ثانویه، الگوهای نام فایل؛ ثبت در مخزن IOC داخلی با زمان/منبع.  
4. **پاک‌سازی و مهار:** بلاک‌لیست کردن IOCها (Safe Links/tenant allow-block)، تشدید Mail Flow Rule، و فعال‌سازی Custom Detections.  
5. **اطلاع‌رسانی و بازیابی:** اعلان به کاربرانی که فایل را باز کرده‌اند؛ ریست رمز/جلسات در صورت نیاز؛ ثبت تیکت و مستندسازی.  
6. **بازبینی پساحادثه:** تحلیل FP/FN، به‌روزرسانی استثناها، بهبود آموزش کاربر، و تهیهٔ گزارش نهایی.

---

## آگاهی‌بخشی کاربر (User Awareness)
- با پیوست‌های `.html/.htm` مانند فایل‌های اجرایی برخورد شود؛ در صورت عدم انتظار قبلی از باز کردن خودداری گردد.  
- لینک‌های آغازشونده با `data:` یا دانلود خودکار پرریسک هستند.  
- در صورت ایجاد ZIP/ISO یا شروع دانلود خودکار پس از بازکردن HTML، فوراً پنجره بسته و مورد گزارش شود.  
- استفاده از دکمهٔ **Report Phish** برای موارد مشکوک الزامی است.

---

## کنترل کیفیت (Quality Gates)
- **FP Management:** شروع با قرنطینه برای منابع خارجی + بازبینی روزانهٔ FP و افزودن استثناهای محدود.  
- **Testing:** اجرای Queryها روی دادهٔ نمونه و ثبت خروجی؛ نمونه‌های مثبت/منفی برای هر Rule.  
- **Change Control:** ثبت تاریخ اعمال، دامنهٔ کاربران تحت تأثیر، و استدلال تغییر در Change Log.  
- **پایش اولیه:** ۷–۱۴ روز؛ در صورت پایدار بودن، مهاجرت به حالت‌های سخت‌گیرانه‌تر (Reject/Block).

---

## پیکربندی‌ها و متغیرها
| کلید | توضیح | مقدار نمونه |
|---|---|---|
| `AllowedSenderDomains` | دامنه‌های مجاز برای استثناها | `yourcorp.com, trustedpartner.example` |
| `QuarantinePolicy` | سیاست قرنطینهٔ اعمالی | `HighConfidencePhish` یا سفارشی |
| `PresetLevel` | سطح Preset Security | `Standard` / `Strict` |
| `LookbackWindow` | بازهٔ تحلیل اولیه | `14d` |

> پیشنهاد: مقادیر بالا را در یک فایل پیکربندی داخلی (مثلاً `config.md` یا `settings.json`) نگهداری کنید.

---

## نسخه‌بندی و تغییرات
- از **Semantic Versioning** (مثلاً `v1.2.0`) برای انتشار Rules/Queryها استفاده کنید.  
- تغییرات را در `CHANGELOG.md` با قالب زیر ثبت کنید:
```
## [1.2.0] - 2025-09-12
### Added
- افزودن KQL برای URLهای data:/blob:
### Changed
- به‌روزرسانی Rule قرنطینه برای محدودسازی استثناها
### Fixed
- اصلاح نام فیلد در SPL برای ingestion جدید
```

---

## سلب مسئولیت
- نمونه‌های ارائه‌شده **باید** قبل از استقرار در تولید، در محیط آزمایشی بررسی و با اسکیما/فیلدهای جاری سازمان شما تطبیق داده شوند.  
- نام جداول/ستون‌ها و قابلیت‌های محصولات ممکن است با گذشت زمان تغییر کند؛ مسئولیت به‌روزرسانی با تیم بهره‌بردار است.  
- استثناها باید محدود، قابل‌ردیابی و دارای بازهٔ بازبینی باشند.


