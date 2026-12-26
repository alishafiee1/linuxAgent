# 005 — دفتر هر درخواست: technical spec

> Rules have IDs (R1, R2 ...). No secrets in this file.

## 1. Summary

جدول requests ثبت‌شده بعد از هر پاسخ.

## 2. Rules

- **R1** هر درخواست موفق دقیقاً یک ردیف دارد.
- **R2** کاربر عادی فقط ردیف‌های خودش را می‌بیند.

## 3. Data

requests(id, user_id, model, tokens_in, tokens_out, cost_usd, cost_rial, created_at)

## 4. API / logic

مسیرها و ورودی/خروجی هنگام کدنویسی در همین فایل اضافه شود. خطاها پیام فارسی ساده بدهند.

## 5. Screens

برای هر درخواست یک خط ثبت می‌شود: کی بود، کدام مدل، چه زمانی و چقدر خرج شد.

## 6. Files to create or change

- backend: ثبت و API فهرست
- frontend: جدول

## 7. Edge cases

- درخواست ناموفق (هزینه صفر ثبت شود یا نه؟ پیش‌فرض: ثبت با وضعیت خطا)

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
