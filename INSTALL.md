# Installation · نصب فارسی‌نویس

[Download ZIP · دریافت بسته](https://github.com/3zip/FarsiNevis/releases/latest/download/FarsiNevis12_Rhino8.zip) · Rhino 8 for Windows

<div dir="rtl" lang="fa">

## نصب و آزمون

۱. از نقشه نسخه پشتیبان بگیرید. اگر نسخه قبلی فعال است، <code>FarsiOff</code> را اجرا کنید. همه فایل‌های ZIP را در یک پوشه استخراج کنید.

۲. در Rhino 8 دستور <code>RunPythonScript</code> را اجرا و فقط <code>Install_FarsiNevis12.py</code> را انتخاب کنید. نصب را برای هر حساب ویندوز جداگانه انجام دهید.

۳. از چرخ‌دنده ردیف VehicleSweep گزینه Show Toolbars را بزنید و در فهرست FarsiNevis12 گزینه «فارسی نویس» را فعال کنید. اگر مجموعه دیده نمی‌شود، فایل <code>FarsiNevis12.rui</code> را در راینو باز کنید.

۴. در <code>TextObject</code> متن قبلی را پاک کنید و «سلام چه خبر» را با فونت Tahoma، ارتفاع ۱ و خروجی Curves بسازید. گزینه‌های Add spacing و Engraving font خاموش باشند. محل را انتخاب کنید و پس از اتمام، اتصال حروف و نقطه‌ها را کنترل کنید.

برای توقف و فعال‌سازی دوباره به‌ترتیب از <code>FarsiOff</code> و <code>FarsiAll</code> استفاده کنید. دستور دوم را در Startup تکرار نکنید. برای حذف، خط راه‌اندازی فارسی‌نویس را از Startup بردارید و <code>Remove.py</code> را با RunPythonScript اجرا کنید.

</div>

## Install and test

1. Back up the drawing. Run `FarsiOff` if an earlier version is active. Extract the entire ZIP into one folder.
2. In Rhino 8, run `RunPythonScript` and select only `Install_FarsiNevis12.py`. Repeat installation for each Windows account.
3. Open **Show Toolbars** from the VehicleSweep row gear. Under **FarsiNevis12**, enable **فارسی نویس**. If the collection is missing, open `FarsiNevis12.rui` in Rhino.
4. In `TextObject`, clear the previous text and enter **سلام چه خبر**. Choose Tahoma, height 1 and **Curves**. Disable **Add spacing** and **Engraving font**. Pick a point, wait for processing and check letter joins and dots.

Use `FarsiOff` to pause and `FarsiAll` to resume. Avoid duplicate Startup entries. To uninstall, remove the FarsiNevis Startup line and run `Remove.py` with `RunPythonScript`.

![Installation overview](08_Quick_Installation_Guide.png)
