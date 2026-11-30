# UT Dining Reservation Bot

ربات رزرو غذای دانشگاه تهران با استفاده از Python، Playwright و Chromium.

این برنامه به‌صورت خودکار وارد سامانه تغذیه دانشگاه تهران می‌شود، وعده‌های قابل رزرو را بررسی می‌کند و به‌صورت خودکار برای موارد موجود درخواست رزرو ارسال می‌کند.

## پیش‌نیازها

- دسترسی به حساب کاربری سامانه تغذیه دانشگاه تهران
- نام کاربری و رمز عبور
- اتصال اینترنت

اطلاعات ورود از طریق Environment Variables دریافت می‌شوند:

| Variable | Description |
|---|---|
| `DINING_USERNAME` | نام کاربری سامانه تغذیه |
| `DINING_PASSWORD` | رمز عبور سامانه تغذیه |

---

# روش اول: اجرای مستقیم با Python (Local)

در این روش برنامه مستقیماً روی سیستم شخصی شما اجرا می‌شود و نیازی به Docker ندارید.

### 1. دریافت پروژه

```bash
git clone https://hamgit.ir/sjavanmardp/dining-reserve.git
cd dining-reserve
```

### 2. نصب وابستگی‌ها

```bash
python3 -m venv venv
source venv/bin/activate

pip install -r requirements.txt
```

نصب مرورگر Chromium و وابستگی‌های موردنیاز:

```bash
playwright install --with-deps chromium
```

### 3. تنظیم اطلاعات ورود

در Linux:

```bash
export DINING_USERNAME="your_username"
export DINING_PASSWORD="your_password"
```

### 4. اجرای برنامه

```bash
python code.py
```

برنامه شروع به کار می‌کند و خروجی عملیات را در ترمینال نمایش می‌دهد.

---

# روش دوم: اجرای Docker روی سیستم شخصی

در این روش نیازی به نصب Python، Playwright یا Chromium روی سیستم میزبان ندارید. تمام وابستگی‌ها داخل Docker Image قرار می‌گیرند.

### 1. دریافت پروژه

```bash
git clone https://hamgit.ir/sjavanmardp/dining-reserve.git
cd dining-reserve
```

### 2. تنظیم Environment Variables

یک فایل با نام `.env` ایجاد کنید:

```env
DINING_USERNAME=your_username
DINING_PASSWORD=your_password
```

### 3. Build کردن Docker Image

```bash
docker build -t dining-reserve .
```

### 4. اجرای کانتینر

```bash
docker run -d \
  --name dining-reserve \
  --restart unless-stopped \
  --env-file .env \
  -v dining-data:/data \
  dining-reserve
```

### 5. مشاهده خروجی برنامه

```bash
docker logs -f dining-reserve
```

### مدیریت کانتینر

توقف:

```bash
docker stop dining-reserve
```

شروع مجدد:

```bash
docker start dining-reserve
```

حذف کانتینر:

```bash
docker rm -f dining-reserve
```

اطلاعات پروفایل مرورگر و لاگ‌ها در Volume ذخیره می‌شوند و با حذف کانتینر از بین نمی‌روند.

---

# روش سوم: استقرار روی VPS

اگر می‌خواهید برنامه به‌صورت ۲۴ ساعته اجرا شود، می‌توانید آن را روی یک VPS لینوکسی مستقر کنید.

### 1. آماده‌سازی VPS

یک VPS با سیستم‌عامل Linux تهیه کنید.

پیشنهاد اولیه:

- Ubuntu 22.04 یا جدیدتر
- حداقل 1GB RAM
- حداقل 1 vCPU
- نصب Docker و Docker Compose

نصب Docker را می‌توانید از مستندات رسمی دنبال کنید:

https://docs.docker.com/engine/install/

### 2. دریافت پروژه روی VPS

```bash
git clone https://hamgit.ir/sjavanmardp/dining-reserve.git
cd dining-reserve
```

### 3. تنظیم اطلاعات حساب

```bash
nano .env
```

محتوا:

```env
DINING_USERNAME=your_username
DINING_PASSWORD=your_password
```

### 4. Build و اجرای برنامه

```bash
docker compose up -d --build
```

در این حالت Docker Compose برنامه را در پس‌زمینه اجرا می‌کند.

### 5. بررسی وضعیت برنامه

```bash
docker compose ps
docker compose logs -f
```

با استفاده از Restart Policy، در صورت Crash شدن برنامه، Docker به‌صورت خودکار آن را مجدداً اجرا می‌کند.

همچنین پس از راه‌اندازی مجدد VPS، کانتینر دوباره اجرا خواهد شد.

---

# روش چهارم: استفاده از زیرساخت همروش (روش پیشنهادی)

اگر به زیرساخت همروش دسترسی دارید، می‌توانید بدون تهیه VPS شخصی و مدیریت دستی Docker، برنامه را مستقیماً روی زیرساخت همروش اجرا کنید.

در این روش همروش وظیفه Build و اجرای Docker Image را بر عهده می‌گیرد.

### 1. ورود به همروش

وارد پنل همروش شوید و یک Application یا سرویس جدید ایجاد کنید.

### 2. اتصال Repository

Repository زیر را به سرویس متصل کنید:

https://hamgit.ir/sjavanmardp/dining-reserve

در صورت نیاز، دسترسی همروش به Repository را فراهم کنید.

### 3. انتخاب روش استقرار

روش Build را روی Dockerfile قرار دهید تا همروش با استفاده از Dockerfile موجود در Repository، Image موردنیاز را بسازد.

نیازی به تعریف دستی Python، Playwright یا Chromium نیست؛ این وابستگی‌ها در Dockerfile نصب می‌شوند.

### 4. تنظیم Environment Variables

در تنظیمات Environment Variables سرویس، دو متغیر زیر را تعریف کنید:

| Key | Value |
|---|---|
| `DINING_USERNAME` | نام کاربری سامانه تغذیه |
| `DINING_PASSWORD` | رمز عبور سامانه تغذیه |

مقادیر واقعی حساب خود را وارد کنید.

**نکته امنیتی:** اطلاعات حساب را در کد یا Repository قرار ندهید. آن‌ها را فقط از طریق تنظیمات Environment Variables پنل همروش تعریف کنید.

### 5. اجرا و استقرار

سرویس را Deploy کنید.

همروش با استفاده از Dockerfile، Image را Build کرده و کانتینر را اجرا می‌کند.

برنامه پس از شروع کانتینر، به‌صورت خودکار فرآیند رزرو را آغاز می‌کند و نیازی به اجرای دستی دستور یا ورود تعاملی ندارد.

### 6. مشاهده لاگ‌ها

از قسمت Logs در پنل همروش می‌توانید خروجی اجرای برنامه را مشاهده کنید.

در صورت Crash شدن برنامه، تنظیم Restart Policy سرویس را طوری قرار دهید که کانتینر مجدداً اجرا شود.

---

# نکات مهم

- برنامه از Chromium در حالت Headless استفاده می‌کند و به محیط گرافیکی نیاز ندارد.
- برای اجرای برنامه در حالت دائمی، روش VPS یا همروش پیشنهاد می‌شود.
- اطلاعات ورود خود را در اختیار دیگران قرار ندهید.
- در صورت اجرای هم‌زمان چند نسخه از برنامه با یک حساب کاربری، ممکن است درخواست‌های رزرو با یکدیگر تداخل پیدا کنند. بهتر است برای هر حساب فقط یک Instance فعال باشد.
- در روش‌های Docker، برای حفظ اطلاعات نشست مرورگر و لاگ‌ها، Volume پایدار در نظر بگیرید.
- در صورت مشاهده خطا، ابتدا Logs برنامه را بررسی کنید.

## Repository

https://hamgit.ir/sjavanmardp/dining-reserve

