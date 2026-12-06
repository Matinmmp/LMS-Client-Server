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

```text
┌────────────────────┐         REST API         ┌────────────────────┐
│  LMS-Client-Front  │ ◄──────────────────────► │                    │
│  (Next.js :3000)   │                          │  LMS-Client-Server │      ┌───────────┐
└────────────────────┘                          │  (Express + TS)    │ ◄──► │  MongoDB  │
┌────────────────────┐         REST API         │                    │      │  (my-app) │
│  LMS-Admin-Front   │ ◄──────────────────────► │                    │      └───────────┘
│  (React Dashboard) │                          └────────────────────┘
└────────────────────┘
