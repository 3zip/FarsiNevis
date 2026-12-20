<p align="center"><img src="09_Project_Icon.png" width="96" alt="FarsiNevis"></p>

# FarsiNevis 12 Universal R02 · فارسی‌نویس

**Rhino 5–9 · Windows x64 · Proprietary Freeware**

[**Download ZIP / دانلود مستقیم**](https://github.com/3zip/FarsiNevis/releases/latest/download/FarsiNevis12_Universal_Setup_Protected_R02.zip) · [Release / انتشار](https://github.com/3zip/FarsiNevis/releases/latest) · [Install / نصب](INSTALL.md) · [Changes / تغییرات](CHANGELOG.md) · [Support / پشتیبانی](https://github.com/3zip/FarsiNevis/issues)

<div dir="rtl" lang="fa">

## فارسی‌نویسی در راینو

فارسی‌نویس برای ایجاد و ویرایش نوشته‌های فارسی در پلان، نقشه، مدل سه‌بعدی و تبدیل حروف به منحنی‌های CAD طراحی شده است. نسخه یونیورسال R02 یک نصاب گرافیکی با تشخیص خودکار یا انتخاب دستی نسخه راینو دارد؛ نصب رایگان و بدون رمز یا فعال‌سازی است.

### نصب سریع

1. فایل ZIP را از لینک دانلود بالا دریافت و کامل استخراج کنید.
2. نقشه‌ها را ذخیره و تمام پنجره‌های راینو را ببندید.
3. فایل <code>FarsiNevis12_Universal_Setup.exe</code> را اجرا کنید. نسخه راینو را خودکار یا دستی انتخاب کنید؛ در صورت عدم تشخیص، مسیر Rhino.exe را معرفی کنید.
4. روی دکمه نصب کلیک کنید و منتظر نتیجه بمانید. برای نصب روی نسخه دیگری، همین مراحل را تکرار کنید.

در راینو ۵ تا ۷ از فرمان‌های اختصاصی <code>FarsiText</code>، <code>FarsiEdit</code> و <code>FarsiTextObject</code> استفاده کنید. در راینو ۸ و ۹ از مسیر موتور اصلی استفاده می‌شود؛ اگر ویرایش خودکار فعال نیست، <code>FarsiAll</code> را اجرا کنید. برای ترمیم، فقط منحنی‌های نوشته را انتخاب کنید و <code>FarsiRepair</code> را اجرا کنید. پیش از ساخت، خطوط بسته و حفره‌های حروف را بررسی کنید.

**وضعیت آزمون:** نصاب و انتخاب نسخه‌های ۵ تا ۹ در محیط شبیه‌سازی آزموده شده‌اند؛ آزمون روی ویندوز و راینو واقعی هنوز انجام نشده است. امکانات مسیر سازگار ۵ تا ۷ با اتصال به پنجره‌های داخلی در ۸ و ۹ یکسان نیست. نصاب امضای دیجیتال ناشر ندارد. جزئیات در [راهنمای نصب](INSTALL.md) آمده است.

</div>

## Persian lettering in Rhino

Create and edit Persian labels for plans and drawings, produce CAD outlines, and repair selected lettering curves. Universal R02 packages a graphical, per-user installer for Rhino 5–9 on 64-bit Windows. Automatic detection selects the newest installed Rhino; manual selection and an executable-path option are also available. No license key, installation password, or additional installer download is required.

| Target Rhino | Installation route | Usage |
| --- | --- | --- |
| 5, 6, 7 | Compatibility adapter | Dedicated commands (FarsiText, FarsiEdit, FarsiTextObject); no automatic native dialog hooks |
| 8, 9 | Original-engine route | FarsiNevis commands and version-dependent native dialog integration |

**Installation:** Download and extract the ZIP, close Rhino, run the EXE, select the version, and click Install. See [INSTALL.md](INSTALL.md) for troubleshooting and toolbar recovery.

**Validation:** Installer selection, package authentication and result handling were tested in a simulated environment. Actual Windows/Rhino runtime validation is pending, especially for Rhino 5–7 and 9. The EXE is unsigned. Verify font shaping, contours and dimensions before fabrication. Where the original engine reports a polyline fallback, some outlines may be approximate.

For support, open an [issue](https://github.com/3zip/FarsiNevis/issues) with your Rhino version, font, steps to reproduce, installation details and F2 command history. Remove confidential drawing details first.

## Gallery · تصاویر

Examples from the original Rhino 8 interface; compatibility-mode interfaces may differ.

| Persian text · نوشتن متن | Toolbar · نوار ابزار |
| --- | --- |
| ![Persian text creation](02_Persian_Text_Creation.png) | ![Toolbar](03_FarsiNevis_Toolbar.png) |
| **Before and after · قبل و بعد** | **CAD outlines · منحنی حروف** |
| ![Comparison](04_Before_After_Comparison.png) | ![CAD curves](05_Text_To_CAD_Curves.png) |
| **Repair · ترمیم منحنی** | **Applications · کاربردها** |
| ![Curve repair](06_Persian_Curve_Repair.png) | ![Applications](07_Professional_Applications.png) |

## License · مجوز

© 2026 Mohsen Arabi · محسن عربی — [Proprietary Freeware](LICENSE)

Free for personal and professional use. The application is closed source; the public ZIP contains the protected installer and instructions, not the private development source. GitHub's automatic source archives contain only repository documentation and graphics. Share the official release link.

استفاده شخصی و حرفه‌ای رایگان است. نرم‌افزار متن‌باز نیست؛ فایل عمومی شامل نصاب محافظت‌شده و راهنما است و سورس توسعه خصوصی منتشر نشده است.
