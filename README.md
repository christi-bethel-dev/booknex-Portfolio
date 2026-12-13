# BookNex – Wellness & Spa Appointment Booking Platform

BookNex is a modern, responsive wellness and spa appointment booking platform designed to make discovering treatments, booking appointments, and managing customer reservations easier.

The platform provides customers with a smooth booking experience while giving administrators and staff tools to manage appointments, services, customers, and daily operations.

## Live Website

https://booknex-theta.vercel.app/

## Project Overview

BookNex combines an elegant wellness-inspired interface with practical appointment management functionality. It is designed with a clean layout, responsive navigation, and an easy-to-use booking experience across desktop and mobile devices.

## Key Features

### Customer Experience
- Modern and responsive homepage.
- Browse available spa treatments and services.
- Online appointment booking.
- Customer registration and authentication.
- Personal appointment dashboard.
- View, cancel, and reschedule appointments.
- Appointment confirmation page.
- Contact form for customer enquiries.
- WhatsApp contact integration.
- Responsive mobile navigation with a hamburger menu.

### Admin Dashboard
- Appointment overview and management.
- Monitor booking statuses.
- Manage spa services.
- Manage staff profiles.
- View customer information.
- Review customer messages.
- Business settings management.
- Appointment statistics and revenue overview.

### Staff Features
- Dedicated staff area.
- Role-based access for staff and administrators.

### Project Screenshots


# Project Screenshots

This section showcases the BookNex booking platform across its customer, administrator and staff interfaces, as well as its responsive layouts on mobile and tablet devices.

## 1. Customer Interface

The Customer Interface allows users to explore services, choose a therapist, select their preferred appointment date and time, and confirm their reservations.

### Login
![Customer Login](screenshots/Customer/Login.png)

### Services Page
![Services Page](screenshots/Customer/Services%20Page.png)

### Choosing a Therapist
![Customer Choosing Therapist](screenshots/Customer/Customer%20Choosing%20Therapist.png)

### Selecting Appointment Date and Time
![Customer Date and Time Reservation](screenshots/Customer/Customer%20Date%20and%20time%20reservation.png)

### Appointment Confirmation
![Customer Confirmation](screenshots/Customer/Customer%20Confirmation.png)

---

## 2. Admin Dashboard

The Admin Interface provides administrative tools for managing the platform and overseeing appointments.

### Admin Dashboard
![Admin Dashboard](screenshots/admin/Admin%20Dashboard.png)

### Hero Page Administration
![Hero Page Admin](screenshots/admin/Hero%20Page%20Admin.png)

### Admin Appointments
![Admin Appointment](screenshots/admin/Admin%20Appointment%20.png)

---

## 3. Staff Interface

The Staff Interface allows staff members to view and manage appointment confirmation requests.

### Staff Waiting for Confirmation
![Staff Waiting for Confirmation](screenshots/staffs/Staff%20waiting%20for%20confirmation.png)

### Staff Confirmed Appointment
![Staff Confirmed](screenshots/staffs/Staff%20Confirmed.png)

---

## 4. Responsive Design – Mobile and Tablet

BookNex is designed to provide a responsive experience across different screen sizes and devices.

### iPad Pro 11-inch
![BookNex on iPad Pro 11](screenshots/mobile-tablet/iPad-PRO-11-booknex-theta.vercel.app.jpg)

### iPhone 14 Pro – View 1
![BookNex on iPhone 14 Pro View 1](screenshots/mobile-tablet/iPhone-14-PRO-booknex-theta.vercel.app.jpg)

### iPhone 14 Pro – View 2
![BookNex on iPhone 14 Pro View 2](screenshots/mobile-tablet/iPhone-14-PRO-booknex-theta.vercel.app%20(1).jpg)

### Email Notifications
- Booking notification emails.
- Appointment confirmation emails.
- Rescheduling notifications.
- Cancellation notifications.
- Business email notifications for new bookings.
- Contact form message forwarding.

## Technology Stack

| Technology | Purpose |
|---|---|
| React | Frontend development |
| TypeScript | Type-safe development |
| Tailwind CSS | Responsive styling |
| React Router | Application navigation |
| Supabase | Authentication and backend services |
| Supabase Edge Functions | Server-side email functionality |
| Resend | Transactional email delivery |
| Vercel | Website deployment |
| GitHub | Version control and source code management |

## Application Structure

```text
booknex/
├── public/
│   ├── images/
│   └── favicon.svg
│
├── src/
│   ├── components/
│   │   ├── admin/
│   │   └── Navbar.tsx
│   ├── context/
│   ├── data/
│   ├── lib/
│   ├── pages/
│   │   └── admin/
│   ├── App.tsx
│   └── main.tsx
│
├── supabase/
│   └── functions/
│       └── send-email/
│           └── index.ts
│
├── index.html
└── README.md
```

## User Roles

**Customers**
- Create accounts and sign in.
- Browse services.
- Book appointments.
- Manage existing appointments.

**Staff**
- Access their dedicated staff area.

**Administrators**
- Manage appointments, services, staff, customers, messages, and business settings.

## Deployment

The application is deployed using Vercel with GitHub integration.

The deployment workflow follows:

1. Develop and maintain the source code.
2. Push changes to the GitHub repository.
3. Vercel automatically detects new commits.
4. Vercel builds and deploys the updated application.

## Backend Configuration

BookNex uses Supabase for backend functionality and authentication.

The frontend requires the following environment variables:

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

The email Edge Function uses server-side secrets:

```env
RESEND_API_KEY=your_resend_api_key
EMAIL_FROM=your_verified_sender
BUSINESS_EMAIL=your_business_email
SUPABASE_URL=your_supabase_project_url
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key
```

**Security note:** Server-side secrets should only be configured in the Supabase Edge Function environment and must never be exposed in frontend code or committed to GitHub.

## Design Approach

The visual direction focuses on:
- Minimalist luxury aesthetics.
- Warm, neutral colour palettes.
- Elegant typography.
- High-quality wellness and spa imagery.
- Clear calls to action.
- Mobile-first responsive navigation.
- Consistent layouts across customer and administrative pages.

## Project Purpose

This project demonstrates my ability to design and develop a functional business web application, implement responsive user interfaces, integrate backend services, build role-based dashboards, and manage a GitHub-to-Vercel deployment workflow.

---

**Project:** BookNex – Wellness & Spa Booking Platform  
**Category:** Full-Stack Web Application  
**Status:** Portfolio Project
