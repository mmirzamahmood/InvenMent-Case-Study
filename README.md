# InvenMent — Real-Time Distribution & Inventory System

**Role:** Sole designer and developer (built, deployed and migrated single-handedly)
**Deployed:** Mudassar Enterprises — my own distribution business, founded 2008; InvenMent in use since 2018 · **Modernised:** 2024
**Users:** 1 branch — 1 owner, 2 admin users, 3 sales staff

## The problem

Mudassar Enterprises is my own distribution business, which I founded in 2008. For its first ten years it ran on purchased off-the-shelf software. As the business grew, that software no longer matched how we actually worked — a distribution business runs on three things being right at the same time: what is in stock, what has been sold, and who still owes money. So in 2018 I built InvenMent to fit the business's real processes. By 2024 the original ASP.NET Web Forms application (.NET Framework 3.5) had become ageing, desktop-bound technology, invisible to the salesmen/bookers in the field, who could not see live inventory or a customer's pending bills while taking orders.

## The solution

InvenMent is a real-time distribution, inventory and sales management system, designed, built and maintained by one person end to end:

- **Back-office web system** — login and role-based access, dashboard, customers, products, sales entry, sale invoice reporting, transactional sale deletion, and daily, stock, tax/discount and expense-claim reports.
- **Field Android app (native, Java)** — salesmen/bookers see orders, pending bills and product inventory at their own level, in the field, against the same live data.
- **Mobile API** — a dedicated .NET API serving the Android app, with SQL deployment scripts.

## The migration (2024)

In 2024 the whole platform was modernised without stopping the business:

- Legacy **ASP.NET Web Forms (.NET Framework 3.5)** migrated to **ASP.NET Core 8 MVC** with SQL Server, using a side-by-side migration approach so the live system kept running during the move.
- The Android field app and its mobile API were added in the same modernisation, taking the system from desktop-only to web + mobile.

## Scale, stated honestly

This is a single-branch deployment with 6 users. Its value is not scale; it is depth and longevity: a real business has run on it daily since 2018, through a full platform migration, designed, built, deployed and supported by one person. Every layer — database, business logic, web UI, API, Android client, deployment — is first-hand work.

## What it demonstrates

- **Legacy modernisation:** migrating a live business system across two technology generations without downtime.
- **Business-process understanding:** distribution workflows — orders, pending bills, stock, tax/discount, expense claims — modelled as working software, not diagrams.
- **Full-stack delivery:** SQL Server, ASP.NET Core 8, REST-style mobile API, native Android.
- **Ownership:** requirements, development, deployment and support carried alone over 8 years of live operation.
- **Entrepreneurship:** the system exists because I run the business it serves — founded in 2008, moved off purchased software onto my own platform in 2018 when the business outgrew it.

## Teaching link

InvenMent is also teaching material: the same order-to-cash, inventory and reporting processes taught in Information Systems, Databases and Web Development courses are shown to students as a system that a real business depends on every day — and the decision to build rather than buy, taken as a business owner, is a live case for the Technology Entrepreneurship course.
