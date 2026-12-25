# 🍽️ Food Profile App

A modern food business website with an integrated Content Management System (CMS), built using **Next.js 16**, **Supabase**, **TypeScript**, and **Tailwind CSS**.

![Next.js](https://img.shields.io/badge/Next.js-16-black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-blue)
![Supabase](https://img.shields.io/badge/Supabase-Database-green)
![License](https://img.shields.io/badge/License-MIT-yellow)

This project is designed for food businesses such as restaurants, cafés, catering services, bakeries, or street food vendors to showcase their products and manage website content through a simple admin dashboard.

---

## ✨ Features

### 🌐 Public Website

- Responsive landing page
- Hero section
- About section
- Menu showcase
- Gallery section
- WhatsApp Call-to-Action
- Dynamic SEO Metadata
- Mobile friendly
- Custom 404 Page

---

### 🔐 Admin Dashboard

- Secure Authentication
- Protected Admin Routes
- Dashboard Statistics
- Site Settings Management
- Menu Management (CRUD)
- Gallery Management (CRUD)
- Image Upload via Supabase Storage
- Loading Skeleton
- Empty State
- Toast Notifications
- Responsive Admin Layout

---

## 🛠️ Tech Stack

| Technology   | Description                        |
| ------------ | ---------------------------------- |
| Next.js 16   | React Framework                    |
| TypeScript   | Static Typing                      |
| Tailwind CSS | Utility-first CSS                  |
| shadcn/ui    | UI Components                      |
| Supabase     | Database, Authentication & Storage |
| PostgreSQL   | Database                           |
| Vercel       | Deployment                         |

---

<<<<<<< HEAD
## 📸 Screenshots

### Home Page

![Home](docs/site.png)

### Admin Dashboard

![Admin](docs/cms.png)

### Menu Management

![Menu](docs/menu.png)

---

=======
>>>>>>> b73f4103c443351b71adc8cf67b25488199cf3c2
## 📁 Project Structure

```
app/
│
├── (public)/
│   ├── page.tsx
│   ├── layout.tsx
│
├── admin/
│   ├── dashboard
│   ├── settings
│   ├── menu
│   └── gallery
│
├── login
│
components/
│
services/
│
lib/
│
supabase/
```

---

## 🚀 Getting Started

Clone the repository

```bash
git clone https://github.com/dyalamuhammad/food-profile-app.git
```

Install dependencies

```bash
npm install
```

Create environment variables

```env
NEXT_PUBLIC_SUPABASE_URL=

NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=
```

Run development server

```bash
npm run dev
```

Open

```
http://localhost:3000
```

---

## 🔑 Environment Variables

```
NEXT_PUBLIC_SUPABASE_URL

NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY
```

---

## 📦 Main Functionalities

- Authentication using Supabase Auth
- Dynamic Website Settings
- CRUD Menu
- CRUD Gallery
- Image Upload
- Dynamic SEO
- Dashboard Statistics
- Responsive Design
- Protected Admin Panel

---

## 🎯 Future Improvements

- Product Categories
- Blog Management
- Order Management
- Online Reservation
- Customer Testimonials
- Multi-language Support
- Dark Mode
- Analytics Dashboard
- Role Based Access Control

---

## 🌍 Live Demo

https://food-profile-app.vercel.app

---

## 📄 License

This project is created for learning purposes and portfolio demonstration.
