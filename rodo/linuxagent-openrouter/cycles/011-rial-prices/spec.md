# 011 — قیمت ریالی هر مدل: technical spec

> Rules have IDs (R1, R2 ...). No secrets in this file.

## 1. Summary

جدول قیمت مدل؛ هزینهٔ ریالی هنگام ثبت درخواست محاسبه می‌شود.

## 2. Rules

- **R1** هزینهٔ کاربر از قیمت ریالی می‌آید نه از ضرب دلار.
- **R2** تغییر قیمت فقط روی درخواست‌های بعدی اثر دارد.

## 3. Data

model_prices(model, rial_per_1k_in, rial_per_1k_out, updated_at)

## 4. API / logic

مسیرها و ورودی/خروجی هنگام کدنویسی در همین فایل اضافه شود. خطاها پیام فارسی ساده بدهند.

## 5. Screens

هر مدل یک قیمت ریالی دارد که جدا از هزینهٔ دلاری اوپن‌روتر است، تا بتوانیم سود بگذاریم.

## 6. Files to create or change

- backend: قیمت‌گذاری
- frontend: صفحهٔ مدیر

## 7. Edge cases

- مدلی که قیمت ندارد: رد شود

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
