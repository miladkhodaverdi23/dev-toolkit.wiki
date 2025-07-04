
# 🚀 نصب x-ui با Docker

این راهنما توضیح می‌دهد که چگونه به‌سادگی و با یک دستور، پنل مدیریت x-ui را روی Docker نصب و اجرا کنید.

---

## ⚙️ مراحل نصب خودکار

برای نصب سریع x-ui با Docker، کافیست تنها یک دستور اجرا کنید:

```bash
curl -fsSL https://raw.githubusercontent.com/miladkhodaverdi23/dev-toolkit/refs/heads/main/install-xui-docker.sh | bash
```

در صورت تمایل به دانلود دستی:

```bash
wget https://raw.githubusercontent.com/miladkhodaverdi23/dev-toolkit/refs/heads/main/install-xui-docker.sh
chmod +x install-xui-docker.sh
./install-xui-docker.sh
```

---

## 🛠 چه اتفاقی می‌افتد؟

اسکریپت بالا به‌صورت خودکار:

1. Docker را نصب می‌کند (در صورت نیاز)
2. پورت دلخواه شما برای پنل x-ui را دریافت می‌کند (مثلاً 54321)
3. فایل‌های `Dockerfile` و `docker-compose.yml` را می‌سازد
4. یک ایمیج Docker می‌سازد و آن را اجرا می‌کند

---

## 🔗 دسترسی به پنل x-ui

پس از اجرای موفق اسکریپت، مرورگر خود را باز کرده و به آدرس زیر بروید:

```
http://<IP-سرور>:<پورت وارد شده>
```

مثلاً اگر پورت را 54321 وارد کرده‌اید:

```
http://your-server-ip:54321
```

---

## 📂 فایل‌های ساخته شده

- `Dockerfile`: شامل نصب x-ui در کانتینر
- `docker-compose.yml`: برای اجرای آسان و مدیریت شده با Docker Compose

---

## 🧑‍💻 نکات بیشتر

- پورت 54322 نیز به صورت پیش‌فرض باز می‌شود (پورت داخلی x-ui)
- نام کانتینر: `x-ui`
- کانتینر به صورت خودکار با هر بار ریبوت سرور مجدداً اجرا می‌شود

---

## ❓ پشتیبانی

در صورت نیاز به کمک یا گزارش مشکل، لطفاً Issue جدید در مخزن باز کنید یا با ما تماس بگیرید.

---
