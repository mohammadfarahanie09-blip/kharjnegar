# خرج‌نگار | KharjNegar

**مدیریت هوشمند و حرفه‌ای مخارج روزانه**

یک Progressive Web App کامل که روی **Cloudflare Workers** + **Cloudflare KV** اجرا می‌شود.

- Frontend: HTML + CSS + JavaScript (RTL فارسی)
- Backend: Cloudflare Workers (JavaScript)
- ذخیره‌سازی: Cloudflare KV
- بدون Cloudflare Pages، بدون D1، بدون R2، بدون سرور خارجی

---

## ویژگی‌ها

- ثبت سریع هزینه (مبلغ، عنوان، دسته، تاریخ، ساعت، نوع پرداخت)
- داشبورد با مجموع امروز / هفته / ماه + نمودار
- تاریخچه با جستجو و فیلتر
- گزارش‌های مالی
- دسته‌بندی قابل سفارشی‌سازی
- سقف هزینه روزانه و ماهانه + هشدار
- پشتیبان‌گیری و بازیابی JSON
- خروجی CSV
- احراز هویت با ایمیل یا موبایل + رمز عبور
- Dark / Light Mode
- نصب روی آیفون و اندروید (PWA واقعی)
- پشتیبانی آفلاین (Service Worker)

---

## ساختار پروژه

```
kharjnegar/
├── wrangler.toml          # تنظیمات Worker + Assets + KV
├── package.json
├── README.md
├── src/
│   └── worker.js          # Backend API کامل
└── public/                # فایل‌های استاتیک (توسط Workers Assets سرو می‌شود)
    ├── index.html
    ├── css/styles.css
    ├── js/app.js
    ├── sw.js              # Service Worker مرورگر (PWA)
    ├── manifest.webmanifest
    └── icons/
        ├── icon-192.png
        ├── icon-512.png
        └── apple-touch-icon.png
```

---

## راه‌اندازی مرحله‌به‌مرحله

### ۱. پیش‌نیازها

- حساب Cloudflare
- Node.js 18+ (برای wrangler)
- حساب GitHub (اختیاری ولی توصیه‌شده)

### ۲. کلون / آپلود در GitHub

```bash
# اگر پروژه را دانلود کرده‌اید
cd kharjnegar
git init
git add .
git commit -m "Initial commit - KharjNegar"
# سپس در GitHub یک ریپو بسازید و push کنید
git remote add origin https://github.com/YOUR_USERNAME/kharjnegar.git
git push -u origin main
```

### ۳. نصب Wrangler

```bash
npm install
# یا به صورت سراسری:
npm install -g wrangler
```

وارد حساب Cloudflare شوید:

```bash
npx wrangler login
```

### ۴. ساخت KV Namespace

در داشبورد Cloudflare:

1. به **Workers & Pages** → **KV** بروید
2. **Create a namespace** بزنید
3. نام مثلاً `KHARJ_KV` بگذارید
4. ID ساخته‌شده را کپی کنید

سپس در فایل `wrangler.toml` مقدار را جایگزین کنید:

```toml
[[kv_namespaces]]
binding = "KHARJ_KV"
id = "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"   # ← ID واقعی
preview_id = "yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy"  # برای dev محلی (اختیاری)
```

یا از طریق CLI:

```bash
npx wrangler kv:namespace create "KHARJ_KV"
npx wrangler kv:namespace create "KHARJ_KV" --preview
```

خروجی IDها را در `wrangler.toml` قرار دهید.

### ۵. Deploy مستقیم با Wrangler (روش اصلی)

```bash
npx wrangler deploy
```

پس از deploy، یک آدرس مثل زیر دریافت می‌کنید:

```
https://kharjnegar.YOUR_SUBDOMAIN.workers.dev
```

این همان آدرس نهایی برنامه است. **هیچ نیازی به Cloudflare Pages نیست.**

### ۶. اتصال دامنه اختصاصی (اختیاری)

در Cloudflare Dashboard → Workers → kharjnegar → Settings → Domains & Routes  
دامنه خود را اضافه کنید.

---

## اتصال GitHub به Cloudflare Workers (CI/CD)

1. در Cloudflare Dashboard به **Workers & Pages** بروید
2. **Create** → **Worker** (نه Pages)
3. یا از بخش **Workers** موجود، Settings → Builds را فعال کنید (در صورت پشتیبانی حساب)
4. روش ساده‌تر و پایدار: از GitHub Actions استفاده کنید

نمونه workflow (`.github/workflows/deploy.yml`):

```yaml
name: Deploy KharjNegar
on:
  push:
    branches: [main]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm install
      - run: npx wrangler deploy
        env:
          CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
          CLOUDFLARE_ACCOUNT_ID: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
```

توکن API را از Cloudflare → My Profile → API Tokens با دسترسی Workers و KV بسازید و در GitHub Secrets ذخیره کنید.

**توجه:** bindingهای KV را در داشبورد Worker نیز بررسی کنید تا با `wrangler.toml` هماهنگ باشند.

---

## تست محلی

```bash
npx wrangler dev
```

آدرس معمولاً `http://localhost:8787` است.  
برای KV محلی، `preview_id` را تنظیم کنید یا از `--persist` استفاده نمایید.

---

## نصب روی آیفون (PWA)

1. آدرس Worker را در **Safari** باز کنید (نه Chrome)
2. دکمه **Share** (مربع با فلش) را بزنید
3. **Add to Home Screen** را انتخاب کنید
4. نام را تأیید کنید و Add بزنید
5. از صفحه اصلی آیکون «خرج‌نگار» را باز کنید — مانند اپ مستقل اجرا می‌شود

**نکات:**
- باید از HTTPS باشد (workers.dev به‌صورت پیش‌فرض HTTPS است)
- manifest و Service Worker باید درست لود شوند
- آیکون‌های 192 و 512 موجود هستند

---

## APIهای موجود

| متد | مسیر | توضیح |
|-----|------|-------|
| POST | `/api/register` | ثبت‌نام |
| POST | `/api/login` | ورود |
| POST | `/api/logout` | خروج |
| GET | `/api/me` | اطلاعات کاربر |
| PUT | `/api/settings` | بروزرسانی تنظیمات |
| GET | `/api/expenses` | لیست هزینه‌ها |
| POST | `/api/expenses` | ثبت هزینه |
| PUT | `/api/expenses/:id` | ویرایش |
| DELETE | `/api/expenses/:id` | حذف |
| GET | `/api/stats` | آمار داشبورد |
| GET | `/api/backup` | پشتیبان JSON |
| POST | `/api/restore` | بازیابی |
| POST | `/api/clear` | پاک‌سازی کامل |
| GET | `/api/export/csv` | خروجی CSV |

همه مسیرهای محافظت‌شده نیاز به هدر `Authorization: Bearer <token>` دارند.

---

## امنیت

- رمز عبور با SHA-256 + salt هش می‌شود
- نشست‌ها با توکن تصادفی ۳۰ روزه در KV ذخیره می‌شوند
- داده‌های هر کاربر با پیشوند `user:{id}` و `expense:{userId}:...` جدا هستند
- هیچ کاربر دیگری به داده‌های شما دسترسی ندارد

---

## نکات مهم

- **Cloudflare Pages استفاده نشده** — فقط Workers + Workers Assets
- KV برای ذخیره‌سازی کافی و ارزان است (برای استفاده شخصی و حتی چند صد کاربر مناسب)
- برای ترافیک خیلی بالا می‌توانید بعداً به D1 مهاجرت کنید (در این نسخه عمداً استفاده نشده)
- فونت Vazirmatn از Google Fonts لود می‌شود؛ در صورت نیاز آفلاین می‌توانید فایل فونت را در `public/fonts` قرار دهید

---

## پشتیبانی و توسعه

کد تمیز و قابل توسعه نوشته شده است. می‌توانید:

- دسته‌بندی‌های پیش‌فرض را تغییر دهید
- محدودیت‌های سقف را گسترش دهید
- اعلان‌های push اضافه کنید (نیاز به تنظیمات بیشتر)

موفق باشید!  
**خرج‌نگار** — ساخته‌شده برای استفاده واقعی روزانه.
