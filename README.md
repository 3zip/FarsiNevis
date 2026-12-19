<p align="center"><img src="09_Project_Icon.png" width="96" alt="FarsiNevis"></p>

# FarsiNevis 12 · فارسی‌نویس

**Rhino 8 for Windows** · [Download ZIP / دانلود مستقیم](https://github.com/3zip/FarsiNevis/releases/latest/download/FarsiNevis12_Rhino8.zip) · [Install / نصب](INSTALL.md) · [Changes / تغییرات](CHANGELOG.md) · [Support / پشتیبانی](https://github.com/3zip/FarsiNevis/issues)

![FarsiNevis 12 for Rhino 8](01_FarsiNevis_Main_Cover.png)

<div dir="rtl" lang="fa">

## فارسی‌نویسی در راینو

برای نام‌گذاری فضاها روی پلان، نوشتن توضیحات نقشه یا طراحی حروف برای برش، متن فارسی را در راینو ایجاد و ویرایش کنید. برای ساخت خطوط دور حروف، در <code>TextObject</code> خروجی Curves را انتخاب کنید.

برای اصلاح نوشته‌های قبلی، فقط منحنی‌های همان نوشته را انتخاب و <code>FarsiRepair</code> را اجرا کنید. اگر پیام <code>Joined using polyline fallback</code> را دیدید، بخشی از منحنی‌ها تقریبی‌اند. پیش از ساخت، ابعاد، حفره‌های حروف و بسته بودن خطوط را بررسی کنید.

برای گزارش مشکل، نسخه راینو، نام فونت، مراحل بازتولید و تصویر خروجی F2 را در Issues قرار دهید. اطلاعات محرمانه نقشه را حذف کنید.

</div>

## Persian lettering in Rhino

Create and edit Persian labels for plans and drawings. For signs or cut lettering, choose **Curves** in `TextObject` to generate outlines.

To clean up existing lettering, select only its curves and run `FarsiRepair`. The command merges intersecting closed curves on the same plane and layer. Separate dots and gaps stay separate. If Rhino reports **Joined using polyline fallback**, some outlines are approximate. Check dimensions, counters and closed contours before fabrication.

For support, open an issue with your Rhino version, font, steps to reproduce and a screenshot of the F2 history. Remove confidential drawing details first.

## Gallery · تصاویر

| Persian text · نوشتن متن | Toolbar · نوار ابزار |
| --- | --- |
| ![Persian text creation](02_Persian_Text_Creation.png) | ![Toolbar](03_FarsiNevis_Toolbar.png) |
| **Before and after · قبل و بعد** | **CAD outlines · منحنی حروف** |
| ![Comparison](04_Before_After_Comparison.png) | ![CAD curves](05_Text_To_CAD_Curves.png) |
| **Repair · ترمیم منحنی** | **Applications · کاربردها** |
| ![Curve repair](06_Persian_Curve_Repair.png) | ![Applications](07_Professional_Applications.png) |

![Quick installation guide · راهنمای نصب](08_Quick_Installation_Guide.png)

## License · مجوز

© 2026 Mohsen Arabi · محسن عربی — [Proprietary Freeware](LICENSE)

Free for personal and professional use. The software is closed source. Share the official release link.

استفاده شخصی و حرفه‌ای رایگان است. نرم‌افزار متن‌باز نیست. برای معرفی آن، لینک انتشار رسمی را به اشتراک بگذارید.
