# 015 — جدا بودن فایل و گفتگوی هر کاربر: technical spec

> Rules have IDs (R1, R2 ...). No secrets in this file.

## 1. Summary

هر مسیر فایل و هر query با user_id فیلتر شود.

## 2. Rules

- **R1** هر API فایل و گفتگو user_id صاحب را چک می‌کند.
- **R2** مسیر فایل‌ها پوشهٔ جدا برای هر کاربر است.

## 3. Data

ستون user_id روی گفتگو و فایل.

## 4. API / logic

مسیرها و ورودی/خروجی هنگام کدنویسی در همین فایل اضافه شود. خطاها پیام فارسی ساده بدهند.

## 5. Screens

فایل و گفتگوی هر کاربر جدا از بقیه می‌ماند و کسی چیز دیگری را نمی‌بیند.

## 6. Files to create or change

- backend: چک دسترسی
- storage: پوشهٔ هر کاربر

## 7. Edge cases

- لینک مستقیم فایل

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
