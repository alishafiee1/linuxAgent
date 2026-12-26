# 010 — فیش داخل پنل و صف تأیید: technical spec

> Rules have IDs (R1, R2 ...). No secrets in this file.

## 1. Summary

جدول receipts با وضعیت pending/approved/rejected.

## 2. Rules

- **R1** فقط admin تأیید می‌کند.
- **R2** هر فیش فقط یک بار شارژ می‌دهد.
- **R3** فایل فیش فقط عکس و محدود به حجم مشخص است.

## 3. Data

receipts(id, user_id, amount_rial, file_path, status, reviewed_by, created_at)

## 4. API / logic

مسیرها و ورودی/خروجی هنگام کدنویسی در همین فایل اضافه شود. خطاها پیام فارسی ساده بدهند.

## 5. Screens

کاربر فیش را داخل پنل می‌فرستد. مدیر در یک صف همهٔ پرداخت‌ها را می‌بیند و تأیید می‌کند تا شارژ شود.

## 6. Files to create or change

- backend: آپلود و صف
- frontend: فرم کاربر و صف مدیر

## 7. Edge cases

- تأیید دوباره همان فیش

## Acceptance criteria

- **Must happen:** قواعد بالا (R1، R2 ...) در تست دیده شوند.
- **Must not happen:** دسترسی به داده یا پول کاربر دیگر؛ ذخیرهٔ رمز یا کلید به‌صورت متن ساده.
- **Done when:** تست همین کارت پاس شود و کاربر نتیجه را ببیند.

## Documentation Impact

- none — فقط برنامه‌ریزی؛ کد هنوز نوشته نشده

## Open Questions

- none

## Decisions

- هیچ تصمیم تازه‌ای ثبت نشده. Because این کارت فقط طرح است.
