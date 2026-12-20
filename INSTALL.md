# Installation · نصب فارسی‌نویس ۱۲ Universal R02

[**Download ZIP / دانلود بسته نصاب**](https://github.com/3zip/FarsiNevis/releases/latest/download/FarsiNevis12_Universal_Setup_Protected_R02.zip) · Windows x64 · Rhino 5–9

<div dir="rtl" lang="fa">

## پیش‌نیازها

- ویندوز ۶۴ بیتی و نسخه قابل اجرای Rhino 5، 6، 7، 8 یا 9.
- نصب برای حساب فعلی ویندوز انجام می‌شود. نصب‌کننده به Administrator، رمز، لایسنس، PowerShell، نصب Python مستقل یا دانلود اضافی نیاز ندارد. پیش‌نیازهای خود Rhino باید آماده باشند.
- از نقشه‌ها پشتیبان بگیرید. اگر نسخه قبلی در Rhino 8 فعال است، در صورت دسترسی فرمان FarsiOff را اجرا کنید. سپس تمام پنجره‌های Rhino را ببندید.

## مراحل نصب

1. فایل ZIP را دانلود و تمام محتویات آن را استخراج کنید.
2. فایل <code>FarsiNevis12_Universal_Setup.exe</code> را اجرا کنید.
3. حالت خودکار جدیدترین نسخه موجود را انتخاب می‌کند. در صورت نیاز نسخه ۵ تا ۹ را دستی انتخاب کنید؛ اگر پیدا نشد، مسیر Rhino.exe را معرفی کنید.
4. روی دکمه نصب فارسی‌نویس کلیک کنید. نصاب Rhino را باز می‌کند، نصب داخلی را انجام می‌دهد و نتیجه را دریافت می‌کند. در صورت درخواست راه‌اندازی یا مجوز از طرف Rhino، آن را بررسی کنید.
5. برای نصب روی نسخه‌ای دیگر، Rhino را ببندید و همین نصاب را مجدداً برای آن نسخه اجرا کنید.

## بعد از نصب و رفع اشکال

- **Rhino 5–7:** از FarsiText، FarsiEdit، FarsiTextObject، FarsiFix، FarsiRestore، FarsiRepair، FarsiCalibrate، FarsiOptions و FarsiInfo استفاده کنید. این مسیر سازگار، اتصال خودکار به پنجره‌های داخلی Text/TextObject ندارد.
- **Rhino 8–9:** از موتور اصلی استفاده می‌شود. اگر ویرایش خودکار در جلسه بعد فعال نیست، FarsiAll را اجرا کنید. در صورت نیاز، آن را فقط یک بار در Tools > Options > General > Run these commands every time Rhino starts اضافه کنید. از FarsiOff برای توقف در نسخه اصلی استفاده کنید.
- اگر نوار ابزار دیده نشد، از Show Toolbars یا در راینو قدیمی Tools > Toolbar Layout استفاده کنید. مسیرهای RUI در بخش انگلیسی زیر آمده‌اند. فرمان FarsiText را نیز می‌توانید مستقیماً در خط فرمان بنویسید.
- هشدار نصب یعنی ثبت فرمان‌ها انجام شده اما فعال‌سازی نوار ابزار یا قلاب پنجره‌ها نیازمند بررسی است. خطا یا عدم تأیید را موفقیت تلقی نکنید؛ جزئیات نصب را باز کنید و پس از رفع خطا دوباره نصب کنید.
- نصاب امضای دیجیتال ناشر ندارد؛ ممکن است ویندوز هشدار ناشر ناشناخته نشان دهد. فایل را از همین مخزن رسمی دریافت و SHA-256 آن را با صفحه انتشار مقایسه کنید.

## آزمون اولیه

در یک فایل جدید نمونه «سلام چه خبر» را با فونت Tahoma، ارتفاع ۱ و خروجی Curves ایجاد کنید. از FarsiTextObject در مسیر سازگار استفاده کنید. شکل اتصال حروف، جهت نوشتار، نقطه‌ها و حفره‌های حروف را کنترل کنید و در صورت نیاز FarsiCalibrate را اجرا کنید. پیش از استفاده تولیدی، هندسه و ابعاد را بررسی کنید.

**توجه:** انتخاب نسخه، رمزگشایی و مسیرهای نتیجه در محیط شبیه‌سازی بررسی شده‌اند. آزمایش واقعی نصاب روی Windows و Rhino انجام نشده؛ به‌خصوص سازگاری ۵ تا ۷ و ۹ باید تأیید شود. امکانات دو مسیر نصب یکسان نیست.

</div>

## Prerequisites and installation

- 64-bit Windows; one or more already installed, working Rhino versions (5–9). Install separately for each Windows account.
- No installation password, license key, administrator privileges, separate Python installation or extra downloads by the installer. Rhino's own prerequisites may still be needed.
- Back up your drawings. If an earlier original-engine version is active, run FarsiOff if available, save your work and close all Rhino instances.
1. Download and extract the ZIP completely.
2. Run **FarsiNevis12_Universal_Setup.exe**.
3. Select Auto (newest detected Rhino) or manually choose Rhino 5, 6, 7, 8 or 9. If detection fails, browse to Rhino.exe.
4. Click Install. The installer launches Rhino, runs the internal installation and reports the result. Review any Rhino first-run or permission prompts.
5. To install for another version, close Rhino and repeat.

## Commands and toolbar recovery

| Rhino | Usage | RUI path |
| --- | --- | --- |
| 5–7 | Dedicated FarsiText, FarsiEdit, FarsiTextObject, FarsiFix, FarsiRestore, FarsiRepair, FarsiCalibrate, FarsiOptions, FarsiInfo. No automatic native dialog hooks. | `%APPDATA%\ArabiFarsiLegacy\5\FarsiNevis12_Legacy.rui` (replace 5 with 6 or 7) |
| 8–9 | Original-engine route. Run FarsiAll if automatic editing is not active; FarsiOff pauses the original engine. | `%APPDATA%\ArabiFarsi8\FarsiNevis12.rui` |

Use Show Toolbars (or Tools > Toolbar Layout on older Rhino), or open the RUI file in Rhino. You can also type FarsiText directly. If necessary for Rhino 8–9, add FarsiAll once to Tools > Options > General > Run these commands every time Rhino starts; avoid duplicate entries. A warning means the command/files were registered but toolbar or hook activation needs checking. An error/unconfirmed result is not a successful installation. Open installation details if available, resolve the issue, close Rhino and retry.

## Test and validation

Create a test drawing with **سلام چه خبر**, Tahoma, height 1, and Curves output. Use FarsiTextObject in compatibility mode. Check direction, joined letters, dots, closed contours, counters and dimensions; calibrate when needed. Some original-engine polyline fallback outlines may be approximate. The compatibility adapter is more conservative for ambiguous geometry.

Version selection, package authentication and OK/WARN/ERROR result handling were tested in a simulated environment. Actual Windows/Rhino runtime validation is pending, especially for Rhino 5–7 and 9. The executable does not have an Authenticode publisher signature; Windows may display an unknown-publisher warning. Download only from the official release and compare its SHA-256 digest.

For assistance, open an [issue](https://github.com/3zip/FarsiNevis/issues) with Rhino version, Windows version, font, steps, installer result and the F2 command history. Remove confidential content.

© 2026 Mohsen Arabi · محسن عربی — [Proprietary Freeware](LICENSE)
