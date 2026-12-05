# معماری هدف

## رویکرد
ساختار ماژولار با جداسازی منطق تحلیل از نمایش و ابزارهای تعاملی.

## ماژول‌های پیشنهادی
- Market Structure Engine
- Leg / Swing Detection
- Fibonacci & Trade Levels
- Drawing Tools
- FVG / EMA
- Risk-Reward Tool
- Chart Object Manager
- User Interface / Panel
- Inputs & Settings
- Diagnostics / Logging

## الزامات ادغام
- پیشوند یا شناسه یکتا برای اشیای چارت.
- جلوگیری از حذف اشیای متعلق به ماژول دیگر.
- مدیریت واحد OnInit / OnDeinit / OnCalculate / OnChartEvent.
- تفکیک state هر ابزار.
- جلوگیری از تکرار محاسبات سنگین در هر تیک.
- مدیریت صحیح تغییر تایم‌فریم، نماد و پاک‌سازی اشیا.
- حفظ سازگاری ورودی‌ها تا حد امکان.

این معماری هدف است و پس از بررسی سورس‌ها نهایی می‌شود.
