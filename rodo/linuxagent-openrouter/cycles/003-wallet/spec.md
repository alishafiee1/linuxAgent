# 003 — کیف پول و کم شدن خودکار هزینه: technical spec

> Rules have IDs (R1, R2 ...). No secrets in this file.

## 1. Summary

ledger دوطرفه: شارژ و کسر، مانده از جمع رکوردها یا ستون مانده با تراکنش.

## 2. Rules

- **R1** مانده هیچ‌وقت با کار هم‌زمان خراب نمی‌شود (تراکنش اتمیک).
- **R2** هر شارژ و کسر یک رکورد با زمان دارد.

## 3. Data

wallets(user_id, balance_rial); wallet_tx(id, user_id, kind topup|charge, amount_rial, ref, created_at)

## 4. API / logic

مسیرها و ورودی/خروجی هنگام کدنویسی در همین فایل اضافه شود. خطاها پیام فارسی ساده بدهند.

## 5. Screens

هر کاربر یک کیف پول دارد. مانده را می‌بیند، سابقهٔ شارژها را می‌بیند و با هر درخواست هزینه‌اش خودکار کم می‌شود.

## 6. Files to create or change

- backend: ماژول wallet
- frontend: نمایش مانده و سابقه

## 7. Edge cases

- دو درخواست هم‌زمان
- مانده منفی نشود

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
