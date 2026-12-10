# وضعیت اجرای پروژه

| مرحله | وضعیت | شاهد |
|---|---|---|
| DISCOVER | PASS | مخزن پیش از شروع فاقد commit و branch قابل استفاده بود |
| BASELINE | PASS | commit پایه README روی main ایجاد شد |
| PLAN | PASS | شبکه اجرا، ADR index و Issues موج صفر ثبت شدند |
| IMPLEMENT | PASS | فقط مستندات؛ بدون کد محصول یا احراز هویت |
| TEST | NOT_RUN | پس از ثبت تغییرات اجرا می‌شود |
| REPAIR | NOT_RUN | شکست ثبت‌شده‌ای وجود ندارد |
| REVIEW | NOT_RUN | بازبینی مستقل لازم است |
| PR | NOT_RUN | پس از TEST و REVIEW |
| MERGE | NOT_RUN | نیازمند مجوز مالک و CI سبز |
| VERIFY | NOT_RUN | پس از PR |

## موانع خارجی

- انتخاب سرویس SIP ایران: BLOCKED تا استعلام و حساب آزمایشی
- ارزیابی صوت فارسی: BLOCKED تا تهیه نمونه‌ها و دسترسی سرویس‌های آزمایشی
- اتصال حساب‌های پیام‌رسان: BLOCKED تا ارائه حساب‌ها و Tokenهای رسمی
- WooCommerce: BLOCKED تا ارائه URL و کلید فقط‌خواندنی
