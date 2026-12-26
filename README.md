# Shifaa (شفاء): Medical Services & Appointments Web App

**Live Demo:** [https://shifaa.doasp.net](https://shifaa.doasp.net/)

Shifaa is a full-stack bilingual (Arabic RTL / English) healthcare web application that helps patients find doctors, book appointments, manage medical records and prescriptions, send prescriptions to pharmacies, and follow up online. It was developed as a graduation project for the Business Information Systems (BIS) Department.

> **Disclaimer:** This is an educational graduation project powered by seeded/demo accounts and placeholder clinic/pharmacy locations—not real clinical data. Payment features (Paymob) are currently UI placeholders under integration and do not process real transactions.

## The Problem
Booking medical care often relies on phone calls, waiting in person, scattered doctor schedules, lost paper prescriptions, and fragmented communication with clinics and pharmacies.

## The Solution
A single organized platform connecting patients, doctors, and administrators:
- **Patients** can search doctors by specialty and area, book available time slots, keep a digital medical record, receive prescriptions, upload prescription files to pharmacies, track order status, contact support, and chat with doctors.
- **Doctors** manage appointments, view patient medical records, issue digital prescriptions, chat with booked patients, and review feedback from a tabbed dashboard.
- **Admins** oversee platform analytics, user moderation, pharmacy orders, reviews, support tickets, and single-use admin invitations.

## Key Features

### Patients
- Multi-step registration and login with real-time email and phone availability validation
- Search and filter doctors by specialty, area/region, price ceiling, and rating
- Book appointments with slot conflict prevention and self-service cancellation
- **Personal Medical Record (*ملفي الطبي*):** Store vitals, allergies, chronic conditions, medications, surgeries, and emergency contacts in SQL Server with live BMI calculation
- **Digital Prescriptions (*روشتاتي الطبية*) & Pharmacy Orders:** View doctor-issued prescriptions, upload prescription files (`PNG`, `JPG`, `WEBP`, `PDF`) to pharmacies, and track order/delivery status
- **Doctor Communication:** Real-time text and voice-note chat after booking a consultation
- **Doctor Reviews & Map Lookup:** Rate and review booked doctors, and browse nearby pharmacy map details
- **Support & Complaints:** Submit inquiries or complaints tracked directly by the Admin team

### Doctors
- Tabbed dashboard (`Overview`, `Appointments`, `Patients`, `Chats`, `Prescriptions`, `Reviews`, `Settings`)
- Confirm, complete, or cancel appointments with day and status filters
- Securely inspect the medical records of booked patients
- Issue digital prescriptions linked directly to patient accounts
- Text & voice-note chat with patients, patient rating visibility, and clinic profile management

### Admin
- Platform overview with real-time KPIs, 6-month Chart.js activity chart, and CSV report exports (Appointments & Support)
- User moderation (warnings, timed suspensions with automatic expiry, bans with reason, and reactivation) with a complete audit log
- Track and update pharmacy prescription order statuses, moderate reviews, and reply to support/complaint tickets
- Generate expiring single-use Admin invitation links

> **Payment Integration Status:** Electronic payment options shown in the UI (Paymob) are currently experimental/under integration and are not connected to live billing.

The interface is responsive across desktop and mobile browsers and supports Arabic (RTL) and English.

## Tech Stack & Security
- **Backend:** C#, ASP.NET Core MVC (`.NET 10`), Entity Framework Core (`Migrations` & `DbSeeder`), ADO.NET (`DbHelper`)
- **Frontend:** Razor Views, HTML5, CSS3, JavaScript, Chart.js, Lucide Icons, OpenStreetMap
- **Database & Hosting:** Microsoft SQL Server 2025, deployed live on MonsterASP.NET
- **Security & SEO:** PBKDF2 `PasswordHasher`, HttpOnly Session & Anti-Forgery cookies, Data Protection key persistence, Auth Rate Limiting, HTTPS/HSTS, Security Headers (`CSP`, `X-Frame-Options`, `X-Content-Type-Options`), `robots.txt`, dynamic `sitemap.xml`, and Web App Manifest
- **Planning & Design Tools:** Figma, Draw.io / Visual Paradigm / ERDPlus, Visual Studio, Git & GitHub

## Getting Started
1. Clone the repository.
2. Open `SHIFAA.slnx` in Visual Studio 2022/2026 (`.NET 10` SDK).
3. Ensure SQL Server is running and check `ShifaaConnection` in `SHIFAA/appsettings.json`.
4. Build and run (`F5`) — Entity Framework Core migrations and demo seed data (30 doctors, 50 patients, 90 appointments, reviews, prescriptions, and sample chats) are applied automatically on first startup.

## Team & Supervision
**Team Leader & Web Developer:** Doaa Mohamed Salah ([GitHub](https://github.com/doaamhmdxo-netizen) · [LinkedIn](https://linkedin.com/in/doaa-mohamed-091164375))
Developed and maintained by Doaa Mohamed Salah

**Supervised by:** Dr. Seham Mohsen and Mr. Ali Samy
