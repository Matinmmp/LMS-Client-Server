<div align="center">

# ⚙️ پلتفرم آموزش آنلاین (LMS — سرویس بک‌اند و REST API)

**هسته سمت سرور سامانه مدیریت یادگیری، توسعه‌یافته با Node.js، Express، TypeScript و MongoDB**

<p>
  <img src="https://img.shields.io/badge/Node.js-18+-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white" alt="JWT" />
</p>

<p>
  <a href="https://github.com/Matinmmp/LMS-Client-Front">🎓 مخزن کلاینت کاربری (Front-End)</a>
   • 
  <a href="https://github.com/Matinmmp/LMS-Admin-Front">📊 مخزن پنل مدیریت (Admin)</a>
</p>

</div>

---

<div dir="rtl">

## 📌 معرفی پروژه

**LMS-Client-Server** سرویس سمت سرور (RESTful API) برای سامانه آموزش آنلاین و فروش دوره است که ارتباط بین دیتابیس **MongoDB**، بخش کاربری ([LMS-Client-Front](https://github.com/Matinmmp/LMS-Client-Front)) و پنل مدیریت ([LMS-Admin-Front](https://github.com/Matinmmp/LMS-Admin-Front)) را مدیریت می‌کند.

این مخزن همچنین شامل پوشه `my-app` حاوی فایل‌های پشتیبان (Dump) دیتابیس است تا بتوانید پروژه را در کمترین زمان با داده‌های نمونه اجرا و تست کنید.

> **⚠️ نکته اتصال:** برای عملکرد صحیح تنظیمات CORS و ارتباط کامل با رابط کاربری، اطمینان حاصل کنید مخزن `LMS-Client-Front` به صورت هم‌زمان روی پورت `3000` در حال اجرا باشد.

---

## 🏗 معماری ارتباطی

</div>

~~~text
┌────────────────────┐         REST API         ┌────────────────────┐
│  LMS-Client-Front  │ ◄──────────────────────► │                    │
│  (Next.js :3000)   │                          │  LMS-Client-Server │      ┌───────────┐
└────────────────────┘                          │  (Express + TS)    │ ◄──► │  MongoDB  │
┌────────────────────┐         REST API         │                    │      │  (my-app) │
│  LMS-Admin-Front   │ ◄──────────────────────► │                    │      └───────────┘
│  (React Dashboard) │                          └────────────────────┘
└────────────────────┘
~~~

<div dir="rtl">

---

## ✨ قابلیت‌های کلیدی

- **احراز هویت و امنیت چندلایه:** مدیریت نشست‌ها با `express-session` و `connect-mongo`، صدور و اعتبارسنجی توکن با `JWT` و رمزنگاری رمز عبور با `bcryptjs`.
- **اتصال به درگاه پرداخت آنلاین:** پیاده‌سازی فرایند خرید و تسویه حساب دوره‌ها با `zarinpal-checkout`.
- **جستجوی هوشمند سمت سرور:** پشتیبانی از جستجوی سریع و خطاپذیر با `fuse.js`.
- **توسعه ساختاریافته با TypeScript:** تعریف تایپ‌های دقیق برای مدل‌ها، درخواست‌ها و پاسخ‌های API.
- **دیتابیس آماده راه‌اندازی:** شامل پوشه `my-app` برای بازیابی مستقیم داده‌ها با `mongorestore`.

---

## 🛠 تکنولوژی‌ها و کتابخانه‌ها

| دسته‌بندی | کتابخانه‌ها و کاربرد |
| :--- | :--- |
| **دیتابیس و احراز هویت** | `mongoose` (مدل‌سازی MongoDB) · `express-session` & `connect-mongo` (مدیریت سشن) · `jsonwebtoken` (JWT) · `bcryptjs` (هش رمز عبور) |
| **هسته سرور و ارتباطات** | `express` · `cors` · `cookie-parser` · `dotenv` · `axios` |
| **پرداخت و پردازش** | `zarinpal-checkout` (درگاه پرداخت) · `fuse.js` (جستجوی هوشمند) · `lodash` · `moment` |
| **ابزارهای توسعه** | `typescript` · `ts-node` · `ts-node-dev` · `@types/*` |

---

## ⚙️ پیش‌نیازها

- **Node.js** (نسخه 18 یا بالاتر)
- **MongoDB** (نصب محلی یا از طریق Docker)
- **MongoDB Database Tools** (برای اجرای دستور `mongorestore`)
- **Git**

---

## 🚀 مراحل راه‌اندازی و اجرا

### ۱. کلون کردن مخزن و نصب وابستگی‌ها

</div>

~~~bash
git clone https://github.com/Matinmmp/LMS-Client-Server.git
cd LMS-Client-Server
npm install
~~~

<div dir="rtl">

### ۲. بازیابی دیتابیس MongoDB

ابتدا مطمئن شوید سرویس MongoDB روی سیستم شما فعال است، سپس داده‌های نمونه موجود در پوشه `my-app` را وارد دیتابیس کنید:

</div>

~~~bash
mongorestore --db my-app ./my-app
~~~

<div dir="rtl">

### ۳. اجرای سرور در حالت توسعه

</div>

~~~bash
npm run dev
~~~

<div dir="rtl">

---

## 🧭 اکوسیستم کامل پروژه LMS

| بخش | مخزن | تکنولوژی اصلی |
| :--- | :--- | :--- |
| **کلاینت کاربری** | [LMS-Client-Front](https://github.com/Matinmmp/LMS-Client-Front) | Next.js · TypeScript · React Query · Tailwind CSS |
| **سرویس بک‌اند (مخزن فعلی)** | [LMS-Client-Server](https://github.com/Matinmmp/LMS-Client-Server) | Node.js · Express · TypeScript · MongoDB |
| **پنل مدیریت (Admin)** | [LMS-Admin-Front](https://github.com/Matinmmp/LMS-Admin-Front) | React · Redux Toolkit · Tailwind CSS · DaisyUI |

</div>
