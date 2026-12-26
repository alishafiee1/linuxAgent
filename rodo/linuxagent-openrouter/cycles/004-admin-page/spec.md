# 004 — صفحه مدیر: technical spec

> Rules have IDs (R1, R2 ...). No secrets in this file.

## 1. Summary

صفحهٔ /admin فقط برای role=admin؛ جدول و عمل شارژ دستی.

## 2. Rules

- **R1** فقط admin به این صفحه و APIهایش دسترسی دارد.
- **R2** شارژ دستی یک رکورد در wallet_tx با نام مدیر می‌سازد.

## 3. Data

از کیف پول و کاربر استفاده می‌کند؛ جدول تازه ندارد.

## 4. API / logic

مسیرها و ورودی/خروجی هنگام کدنویسی در همین فایل اضافه شود. خطاها پیام فارسی ساده بدهند.

## 5. Screens

مدیر یک صفحه دارد: کاربرها را وصل می‌کند، شارژ و مصرف هر کس را در جدول می‌بیند و می‌تواند دستی شارژ کند.

## 6. Files to create or change

- frontend: صفحهٔ admin
- backend: API مدیر

## 7. Edge cases

- مبلغ منفی یا صفر
- کاربر حذف‌شده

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
