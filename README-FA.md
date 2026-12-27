# HENACO — انتشار در GitHub و ساخت APK

## انتشار PWA (تست آنلاین)
1. یک مخزن (Repository) جدید در GitHub بسازید (مثلاً `HENACO-PWA`) و همه فایل‌های این پوشه را در آن آپلود/پوش کنید.
2. در GitHub: Settings ← Pages ← Branch: `main` / (root) ← Save
3. لینک تست: `https://USERNAME.github.io/HENACO-PWA/` (نام کاربری خودتان را جای USERNAME بگذارید)

## ساخت خودکار فایل APK
1. همین فایل‌ها را در مخزن GitHub پوش کنید (شاخه `main`).
2. وارد تب **Actions** شوید؛ اجرای «Build HENACO APK» خودکار شروع می‌شود (یا دستی: Run workflow).
3. بعد از سبز شدن اجرا، وارد همان اجرا شوید و از بخش **Artifacts** فایل `HENACO-debug-apk` را دانلود کنید — داخلش `app-debug.apk` است.
4. فایل APK را روی گوشی اندرویدی نصب و تست کنید.

نکته: APK خروجی این روش، نسخه Debug برای تست است. برای انتشار در بازار/گوگل‌پلی بعداً کلید امضای Release جدا لازم است.

## وب‌سایت
www.henaco.ir
