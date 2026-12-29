# Amir.mah – دستیار هوش مصنوعی چندزبانه

نسخه ۱.۰ – آماده برای انتشار عمومی (MVP تولیدی)

## معماری نهایی

```
┌─────────────────┐     ┌──────────────────────┐     ┌─────────────────┐
│  Next.js 15     │────▶│  API Routes (Server) │────▶│  PostgreSQL     │
│  + next-intl    │     │  + Auth.js + RBAC    │     │  (Prisma)       │
│  + Tailwind     │     │  + Quota Atomic Tx   │     └─────────────────┘
│  + PWA          │     │  + Rate Limit        │
└────────┬────────┘     │  + AI Gateway        │     ┌─────────────────┐
         │              │  + S3 Upload         │────▶│  Redis + BullMQ │
         │              └──────────────────────┘     │  (Video Queue)  │
         │                                           └─────────────────┘
         ▼
┌─────────────────┐
│  Capacitor      │  →  APK اندروید
└─────────────────┘
```

### ویژگی‌های پیاده‌سازی‌شده (واقعی، نه نمایشی)

1. **سهمیه روزانه اتمیک** با PostgreSQL Transaction + unique (userId, date)
2. **ثبت مصرف و هزینه** در جدول Usage
3. **صف ویدئو** با BullMQ + Redis (worker جدا)
4. **RBAC** برای APIهای ادمین (فقط Role.ADMIN)
5. **Rate Limiting** (Upstash یا memory fallback)
6. **Object Storage** (S3/R2/MinIO)
7. **Webhook پرداخت** (مسیر آماده)
8. **کلیدهای API فقط سمت سرور**
9. **PWA + Capacitor** آماده
10. **تم و تنظیمات کاربر** در دیتابیس

### محدودیت‌های پلن (سخت‌کد و کنترل‌شده سمت سرور)

| پلن   | تصویر روزانه | ویدئو روزانه | پیام چت |
|-------|--------------|--------------|---------|
| FREE  | ۳۰           | ۰            | ۲۰۰     |
| PRO   | ۲۰۰ (منصفانه)| ۱۰           | ۲۰۰۰    |

هیچ قابلیت «نامحدود» وعده داده نشده است.

---

## پیش‌نیازها

- Node.js 20+
- PostgreSQL 15+
- Redis 7+ (برای صف ویدئو و rate-limit)
- حساب OpenAI (یا xAI) برای چت و تصویر
- (اختیاری) Cloudflare R2 یا AWS S3 برای فایل‌ها
- (اختیاری) Stripe / زرین‌پال برای پرداخت

---

## راه‌اندازی گام‌به‌گام

### ۱. کلون / استخراج و نصب

```bash
cd amir-mah
cp .env.example .env
# فایل .env را با مقادیر واقعی پر کنید
npm install
```

### ۲. دیتابیس

```bash
npx prisma generate
npx prisma migrate dev --name init
# یا برای محیط production:
# npx prisma migrate deploy
```

### ۳. اجرای توسعه

```bash
# ترمینال ۱ – وب
npm run dev

# ترمینال ۲ – worker ویدئو (فقط اگر Redis دارید)
npm run worker
```

### ۴. ساخت و انتشار

```bash
npm run build
npm start
```

### ۵. اندروید (Capacitor)

```bash
npm install @capacitor/core @capacitor/cli @capacitor/android
npx cap init "Amir.mah" "com.amirmah.app" --web-dir=out
# در next.config خروجی static export را فعال کنید اگر لازم است
npx cap add android
npx cap sync
npx cap open android
```

سپس از Android Studio APK بسازید.

---

## متغیرهای محیطی مهم

همه کلیدهای حساس فقط در `.env` سمت سرور:

- `DATABASE_URL`
- `NEXTAUTH_SECRET`
- `OPENAI_API_KEY` / `XAI_API_KEY`
- `REDIS_URL`
- `S3_*`
- `STRIPE_SECRET_KEY` + `STRIPE_WEBHOOK_SECRET`

**هرگز** این مقادیر را در کد کلاینت یا repository عمومی قرار ندهید.

---

## تست امنیتی اولیه

```bash
npm run test:security
```

این اسکریپت بررسی‌های پایه (وجود کلید در کد، مسیرهای ادمین بدون نقش، و ...) را انجام می‌دهد.

---

## نکات تولید (Production Checklist)

- [ ] HTTPS اجباری
- [ ] `NEXTAUTH_SECRET` قوی و یکتا
- [ ] Rate limit واقعی با Redis/Upstash
- [ ] Monitoring (Sentry یا مشابه)
- [ ] Backup روزانه PostgreSQL
- [ ] Worker ویدئو به صورت سرویس جدا (systemd / Docker)
- [ ] CORS و CSP مناسب
- [ ] لاگ‌های Audit برای اقدامات ادمین

---

## محدودیت‌های فعلی و کارهای باقی‌مانده

- تولید ویدئو واقعی نیاز به پیاده‌سازی provider (Runway/Luma/...) دارد – فعلاً job را ثبت و در صف می‌گذارد.
- ورود با شماره موبایل نیاز به Twilio Verify یا سرویس مشابه دارد.
- درگاه پرداخت زرین‌پال / Stripe webhook باید کامل پیاده‌سازی شود.
- تست‌های واحد و e2e هنوز اضافه نشده‌اند.

این پروژه یک **پایه تولیدی واقعی** است، نه یک mockup. با اتصال کلیدهای واقعی و تکمیل provider ویدئو و پرداخت، قابل انتشار عمومی است.

---

ساخته شده برای برند **Amir.mah**
