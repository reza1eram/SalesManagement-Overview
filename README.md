<h1 align="center">Sales Management</h1>

<p align="center">A Persian, right-to-left web platform for door, window and roller-shutter shops:<br>quotes, versioned invoices, made-to-measure products, stock, cheques and customer accounts.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Django_6-092E20?style=flat-square&logo=django&logoColor=white" alt="Django 6">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Status-In_production-0e7490?style=flat-square" alt="Status: in production">
</p>

<p align="center"><b>English</b> · <a href="#فارسی">فارسی</a></p>

![Invoice editor](assets/invoice-editor.png)

> The source code is private because the system runs a real business. This repository only introduces the project. Every name, number and price in the screenshots is sample data.

## The problem

A shutter or a glass door is not sold off the shelf. Each order is priced from its width and height, contains a motor, slats and accessories, is renegotiated several times, and is often paid partly in cash and partly by post-dated cheque. The platform keeps that whole path in one place, from the first quote to the settled account.

## What it does

| Area | Features |
|---|---|
| **Invoices** | Quotes and sales invoices, conversion between them, customer and trade prices, discount, tax, custom numbering, A4 print and Excel export |
| **Versions** | Every amendment is kept as a snapshot. Staff can open any earlier version and make it the final one, and nothing in the history is deleted |
| **Composite products** | Items built from parts, with quantities calculated from width and height by formulas the shop writes itself |
| **Finance** | Payments, cheque tracking, and a line-by-line customer statement with a running balance |
| **Stock and customers** | Products, categories, price lists, customer records and projects |
| **Management** | Dashboard, users with fine-grained permissions, an audit trail, a Jalali calendar and SMS campaign lists |

## Screens

**Invoice versions**

![Invoice versions shown as tabs](assets/invoice-versions.png)

**Customer statement**

<p align="center"><img src="assets/customer-statement.png" width="640" alt="Customer statement with running balance"></p>

**Animated 3D sign-in page**

![A roller shutter opens to reveal gold letters](assets/login-3d.webp)

**3D service renders for the public website**

![Renders of glass doors, shutters and partitions](assets/service-renders.jpg)

## Engineering notes

- **Separate data for each shop.** One installation can serve several shops. Queries are limited to the current shop, and return nothing when no shop is known.
- **A formula engine without `eval`.** Shop-written formulas go through a hand-built lexer, parser and evaluator, with limits on length, depth and size.
- **Safe version history.** Choosing an older invoice version copies its snapshot forward and adds a new history row instead of rewriting the past.
- **Light 3D pages.** The sign-in scene was first drawn live with three.js, then pre-rendered to short videos. That cut the first visit from about 1.4 MB to 0.64 MB with the same look.
- **Migration from the old system.** Existing data moves from MySQL to PostgreSQL in a single transaction, so an import either completes or changes nothing.
- **Persian throughout.** Right-to-left layout, Jalali dates, Persian digits and amounts in words.

## Stack

Python, Django 6, PostgreSQL, Gunicorn, Nginx, vanilla JavaScript, HTML and CSS, openpyxl, three.js and Blender

---

<div dir="rtl">

## فارسی

**سامانه‌ی مدیریت فروش** یک پلتفرم وب فارسی و راست‌چین برای فروشگاه‌های درب، پنجره و کرکره است که همه‌ی مسیر فروش را، از اولین پیش‌فاکتور تا تسویه‌ی حساب مشتری، در یک جا نگه می‌دارد. این سامانه هم‌اکنون در یک فروشگاه واقعی در حال استفاده است.

- **فاکتور و پیش‌فاکتور:** قیمت مشتری و همکار، تخفیف، مالیات، شماره‌گذاری دلخواه، چاپ A4 و خروجی اکسل
- **نسخه‌های فاکتور:** هر اصلاحیه جداگانه نگه داشته می‌شود و هر نسخه‌ای را می‌توان نهایی کرد، بدون آنکه چیزی از تاریخچه پاک شود
- **کالای ترکیبی:** محاسبه‌ی خودکار مقدار اجزا از روی عرض و ارتفاع، با فرمول‌هایی که خود فروشگاه می‌نویسد
- **امور مالی:** دریافت‌ها، پیگیری چک و صورتحساب ریز مشتری با مانده‌ی حساب در هر ردیف
- **انبار و مشتریان:** کالاها، دسته‌بندی، فهرست قیمت، پرونده‌ی مشتری و پروژه‌ها
- **مدیریت:** داشبورد، سطح دسترسی کاربران، ثبت رویدادها، تقویم شمسی و فهرست‌های پیامکی
- **صفحه‌های سه‌بعدی:** ورود متحرک و تصویرهای سه‌بعدی خدمات برای سایت عمومی

سورس‌کد این پروژه خصوصی است و این مخزن فقط برای معرفی آن است. همه‌ی نام‌ها، شماره‌ها و قیمت‌های داخل تصاویر نمونه‌اند.

</div>

---

<p align="center">Built by <a href="https://github.com/reza1eram">Alireza Eram</a></p>
