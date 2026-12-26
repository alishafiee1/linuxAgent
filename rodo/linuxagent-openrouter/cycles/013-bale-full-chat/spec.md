# 013 — گفتگوی کامل در بله: technical spec

> Rules have IDs (R1, R2 ...). No secrets in this file.

## 1. Summary

ربات بله پیام‌های متنی را به همان مسیر چت وصل می‌کند.

## 2. Rules

- **R1** فقط کاربر شناخته‌شده جواب می‌گیرد.
- **R2** مصرف از همان کیف پول کم می‌شود.

## 3. Data

نگاشت bale_chat_id به user_id.

## 4. API / logic

مسیرها و ورودی/خروجی هنگام کدنویسی در همین فایل اضافه شود. خطاها پیام فارسی ساده بدهند.

## 5. Screens

گفتگوی کامل در بله انجام شود، نه فقط پیام اجازه.

## 6. Files to create or change

- backend: ربات بله

## 7. Edge cases

- کاربر ناشناس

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
