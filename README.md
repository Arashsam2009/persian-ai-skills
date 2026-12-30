# persian-ai-skills

مجموعه‌ای از اسکیل‌های آماده برای ایجنت‌های هوش مصنوعی، مخصوص تولید محتوا و کسب‌وکار به زبان فارسی.

اگر با ایجنت‌هایی کار می‌کنید که از قالب `SKILL.md` پشتیبانی می‌کنند (مثل Muse و ابزارهای مشابه)، این ریپو به ایجنت شما یاد می‌دهد چطور فارسی را طبیعی، دقیق و متناسب با مخاطب ایرانی بنویسد؛ نه ترجمه‌ای و ماشینی.

## اسکیل‌ها

| اسکیل | کاربرد | خروجی نمونه |
|---|---|---|
| [fa-humanizer](skills/fa-humanizer/SKILL.md) | طبیعی‌کردن متن فارسی ماشینی و خشک | بازنویسی روان با لحن انسانی |
| [instagram-caption-fa](skills/instagram-caption-fa/SKILL.md) | کپشن اینستاگرام برای کسب‌وکار و پیج شخصی | چند گزینه کپشن + هشتگ و CTA |
| [product-description-fa](skills/product-description-fa/SKILL.md) | توضیح محصول برای فروشگاه اینترنتی | عنوان، توضیح کوتاه و بلند، مزایا |
| [customer-support-fa](skills/customer-support-fa/SKILL.md) | پاسخ پشتیبانی مشتری به فارسی محترمانه | پاسخ آماده ارسال با لحن درست |
| [resume-fa](skills/resume-fa/SKILL.md) | نوشتن و بهبود رزومه فارسی | رزومه ساخت‌یافته و حرفه‌ای |

## نصب

هر اسکیل یک پوشه مستقل است. کافی است پوشه اسکیل موردنظرتان را داخل پوشه اسکیل‌های ایجنت خود کپی کنید:

ابتدا این ریپو را کلون کنید (دکمه سبز **Code** در بالای صفحه گیت‌هاب، یا دستور `git clone` با آدرس همین ریپو)، بعد:

```bash
cp -r persian-ai-skills/skills/fa-humanizer ~/.your-agent/skills/
```

مسیر دقیق پوشه اسکیل‌ها بسته به ابزاری که استفاده می‌کنید متفاوت است؛ در مستندات همان ابزار دنبال مسیر skills بگردید. اگر می‌خواهید همه اسکیل‌ها را داشته باشید:

```bash
cp -r persian-ai-skills/skills/* ~/.your-agent/skills/
```

## استفاده

بعد از نصب، کافی است درخواستتان را به فارسی (یا حتی انگلیسی) بنویسید؛ ایجنت بر اساس توضیحات هر اسکیل، خودش اسکیل مناسب را انتخاب می‌کند. چند نمونه درخواست:

- «این متن رو طبیعی‌تر کن، خیلی ماشینی شده: ...»
- «برای این عکس محصول یه کپشن اینستاگرام بنویس، لحنش صمیمی باشه»
- «برای این کفش رانینگ توضیح محصول فروشگاهی بنویس»
- «مشتری عصبانیه که سفارشش دیر رسیده، یه پاسخ محترمانه آماده کن»
- «رزومه‌م رو بر اساس این سوابق بازنویسی کن»

اگر ابزاری که استفاده می‌کنید اجازه انتخاب دستی اسکیل را می‌دهد، می‌توانید نام اسکیل را صریح بگویید؛ مثلاً: «با اسکیل instagram-caption-fa برای این پست کپشن بنویس».

## ساختار ریپو

```
persian-ai-skills/
├── README.md
├── LICENSE
└── skills/
    ├── fa-humanizer/SKILL.md
    ├── instagram-caption-fa/SKILL.md
    ├── product-description-fa/SKILL.md
    ├── customer-support-fa/SKILL.md
    └── resume-fa/SKILL.md
```

## نسخه حرفه‌ای و سفارشی‌سازی

این نسخه رایگان و متن‌باز است و برای استفاده عمومی طراحی شده. اگر برای کسب‌وکارتان به اسکیل اختصاصی نیاز دارید — مثلاً اسکیلی که با لحن برند، محصولات و سیاست‌های خودتان آموزش دیده باشد، یا نسخه توسعه‌یافته‌ای با قالب‌ها و مثال‌های بیشتر — از طریق [GitHub Issues](../../issues) همین ریپو درخواستتان را ثبت کنید تا درباره نسخه حرفه‌ای (Pro) یا ساخت اسکیل سفارشی صحبت کنیم.

## مشارکت

پیشنهاد اسکیل جدید، اصلاح مثال‌ها یا بهترشدن لحن فارسی؟ یک Issue باز کنید یا Pull Request بفرستید. لطفاً مثال‌ها را با متن واقعی و طبیعی فارسی بنویسید، نه ترجمه لفظ‌به‌لفظ از انگلیسی.

## مجوز

[MIT](LICENSE) — استفاده، تغییر و انتشار آزاد است.

---

## English Summary

**persian-ai-skills** is an open-source pack of five Persian-language skills for AI agents that support the `SKILL.md` format. Each skill teaches an agent to write natural, audience-appropriate Persian for a specific job:

- **fa-humanizer** — rewrites stiff, machine-sounding Persian into natural human prose
- **instagram-caption-fa** — Instagram captions with hooks, CTAs, and hashtags
- **product-description-fa** — e-commerce product descriptions that sell without hype
- **customer-support-fa** — polite, de-escalating customer-support replies in Persian
- **resume-fa** — structured, professional Persian resumes

**Install:** copy any folder from `skills/` into your agent's skills directory, e.g. `cp -r skills/fa-humanizer ~/.your-agent/skills/`. The agent then picks the right skill automatically based on your request.

**Pro / custom skills:** need a skill tuned to your brand voice, products, and policies? Open a GitHub Issue on this repo to discuss a Pro or custom version.

Licensed under [MIT](LICENSE).


---

## حمایت و سفارش نسخه Pro

این پروژه رایگان و متن‌باز است. برای نسخه Pro (اسکیل‌های تخصصی صنفی) و اسکیل سفارشی با لحن برند شما، قیمت‌های شروع:

| خدمت | قیمت |
|---|---|
| پک Pro (۱۵ اسکیل تخصصی صنفی) | ۱۹ USDT |
| اسکیل سفارشی با لحن برند شما | ۴۹ USDT |
| پک برند: ۵ اسکیل سفارشی + راهنمای لحن | ۱۴۹ USDT |

برای سفارش اول یک Issue باز کنید تا جزئیات را توافق کنیم؛ بعد پرداخت با USDT انجام می‌شود.

- **شبکه:** فقط BNB Chain (BEP20) — روی شبکه‌ی دیگری نفرستید، چون قابل بازیابی نیست.
- **آدرس USDT (BEP20):** `0x03F66F98A4f40FCCf3635dC67C055cf47Ec0153B`

حمایت مالی داوطلبانه هم به همین آدرس ممکن است. ممنون از حمایتتان! 🙏

## Support & Pro orders

This project is free and open source. For Pro/custom work, please open an Issue first so we can agree on scope and price before payment.

- **Network:** BNB Chain (BEP20) only — do not send on any other network.
- **USDT (BEP20) address:** `0x03F66F98A4f40FCCf3635dC67C055cf47Ec0153B`

Voluntary tips to the same address are welcome. Thank you!
