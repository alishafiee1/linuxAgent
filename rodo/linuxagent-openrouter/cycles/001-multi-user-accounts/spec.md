# 001 — حساب جدا برای چند نفر و مدیر: technical spec

> Rules have IDs (R1, R2 ...). No secrets in this file.

## 1. Summary

جدول کاربر با نقش admin/user؛ ورود با نام و رمز؛ رمز hash شده.

## 2. Rules

- **R1** هر کاربر یک id یکتا و نقش دارد (admin یا user).
- **R2** رمز هرگز به‌صورت متن ساده ذخیره نمی‌شود.
- **R3** فقط admin کاربر می‌سازد؛ بقیه خطای «اجازه نداری» می‌گیرند.

## 3. Data

users(id, username unique, password_hash, role, created_at)

## 4. API / logic

مسیرها و ورودی/خروجی هنگام کدنویسی در همین فایل اضافه شود. خطاها پیام فارسی ساده بدهند.

## 5. Screens

الان پنل فقط مال یک نفر است. بعد از این هر کس حساب خودش را دارد و یک مدیر هم هست که همه را می‌بیند.

## 6. Files to create or change

- backend: auth و مدل کاربر
- frontend: صفحه ورود

## 7. Edge cases

- نام کاربری تکراری
- اولین مدیر از کجا ساخته می‌شود (پیش‌فرض: از تنظیمات سرور)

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
