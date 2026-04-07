# 🍔 Food Ordering System

A full-stack web application demonstrating **Role-Based Access Control (RBAC)**, **JWT authentication**, and **multi-tenant data isolation** — built with NestJS and Next.js.

[![Live Demo](https://img.shields.io/badge/Live-Demo-brightgreen)](https://food-ordering-frontend-ashy.vercel.app)
[![Backend API](https://img.shields.io/badge/Backend-Render-blue)](https://food-ordering-backend-mtlr.onrender.com/api)
[![GitHub](https://img.shields.io/badge/GitHub-kishore0000123-black)](https://github.com/kishore0000123/Food-Ordering-System)

---

## 🌐 Live URLs

| Service | URL |
|---------|-----|
| Frontend | https://food-ordering-frontend-ashy.vercel.app |
| Backend API | https://food-ordering-backend-mtlr.onrender.com |
| Swagger Docs | https://food-ordering-backend-mtlr.onrender.com/api |

---

## 📋 Overview

A multi-tenant food ordering platform where:

- **Admins** have global access across all countries
- **Managers** can manage orders within their assigned country
- **Members** (customers) can browse menus and create draft orders

**Core Focus:** RBAC implementation, JWT-based authentication, and country-based data isolation using modern TypeScript frameworks.

---

## 🏗️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | NestJS + TypeScript |
| Authentication | Passport.js + JWT |
| Frontend | Next.js + React |
| Styling | Tailwind CSS |
| Validation | class-validator |
| Documentation | Swagger/OpenAPI |
| Deployment | Vercel (frontend) + Render (backend) |

---

## 🏛️ Architecture

```
┌─────────────────────────────────────┐
│       CLIENT LAYER (Port 3000)       │
│  Next.js Frontend                    │
│  • Protected Routes                  │
│  • Role-based UI                     │
│  • Axios Interceptors                │
└────────────────┬────────────────────┘
                 │ HTTP (Bearer Token)
┌────────────────┴────────────────────┐
│    APPLICATION LAYER (Port 3001)     │
│  NestJS Backend                      │
│  Controllers → Guards → Services     │
│  JWT Auth + Roles Guard              │
└────────────────┬────────────────────┘
                 │
┌────────────────┴────────────────────┐
│        DATA LAYER (In-Memory)        │
│  Users, Restaurants, Menus, Orders   │
└─────────────────────────────────────┘
```

---

## 🔐 Role-Based Access Control

| Feature | Admin | Manager | Member |
|---------|-------|---------|--------|
| View restaurants & menu | ✅ | ✅ | ✅ |
| Create order | ✅ | ✅ | ✅ |
| Place / Checkout order | ✅ | ✅ | ❌ |
| Cancel order | ✅ | ✅ | ❌ |
| Update payment method | ✅ | ❌ | ❌ |
| View all countries | ✅ | ❌ | ❌ |

---

## 🌍 Country-Based Data Isolation

- **Admin** → sees all restaurants & orders across all countries
- **Manager / Member** → scoped to their assigned country only

---

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- npm

### Backend Setup

```bash
cd backend
npm install
# Create .env file:
# JWT_SECRET=your_secret
# JWT_EXPIRATION=24h
# PORT=3001
npm run start:dev
```

Backend runs at `http://localhost:3001`  
Swagger UI at `http://localhost:3001/api`

### Frontend Setup

```bash
cd frontend
npm install
# Create .env.local file:
# NEXT_PUBLIC_API_URL=http://localhost:3001
npm run dev
```

Frontend runs at `http://localhost:3000`

---

## 👥 Test Accounts

| Email | Password | Role | Country |
|-------|----------|------|---------|
| admin@food.com | admin123 | Admin | All |
| manager.india@food.com | manager123 | Manager | India |
| manager.america@food.com | manager123 | Manager | America |
| member.india@food.com | member123 | Member | India |
| member.america@food.com | member123 | Member | America |

---

## 📚 API Endpoints

### Authentication
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/auth/login` | User login → returns JWT |
| GET | `/auth/profile` | Get current user profile |

### Restaurants
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/restaurants` | List restaurants (country-filtered) |
| GET | `/restaurants/:id` | Get restaurant by ID |

### Menu
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/menu/restaurant/:id` | Get menu for a restaurant |
| GET | `/menu/:id` | Get menu item by ID |

### Orders
| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| POST | `/orders` | Create new order | All |
| GET | `/orders` | List orders | All |
| GET | `/orders/:id` | Get order by ID | All |
| PATCH | `/orders/:id/place` | Place/checkout order | Admin, Manager |
| DELETE | `/orders/:id` | Cancel order | Admin, Manager |

### Payment Methods
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/payment-methods` | List payment methods |
| POST | `/payment-methods` | Add payment method |
| PATCH | `/payment-methods/:id` | Update (Admin only) |
| DELETE | `/payment-methods/:id` | Delete |

---

## 🏗️ Project Structure

```
food-ordering-system/
├── backend/
│   └── src/
│       ├── auth/           # JWT auth, login
│       ├── guards/         # RolesGuard, JwtAuthGuard
│       ├── decorators/     # @Roles(), @CurrentUser()
│       ├── restaurant/     # Restaurant module
│       ├── menu/           # Menu module
│       ├── order/          # Order module
│       └── payment/        # Payment module
│
└── frontend/
    └── src/
        ├── pages/          # Next.js pages
        ├── components/     # React components
        ├── lib/            # API client, auth helpers
        └── types/          # TypeScript types
```

---

## 📝 Mock Data

- 5 Users (1 Admin, 2 Managers, 2 Members)
- Restaurants across India and America
- Menu items per restaurant
- Dynamic in-memory orders

---

## 🛡️ Security

- Password hashing with **bcrypt** (10 rounds)
- **JWT** token expiration (24h)
- **CORS** configured for frontend origin
- Input validation via **class-validator**
- Country-based data isolation at service layer

---

## 🚢 Deployment

| Service | Platform |
|---------|----------|
| Backend | [Render](https://render.com) — `render.yaml` included |
| Frontend | [Vercel](https://vercel.com) — `vercel.json` included |

---

Built with ❤️ using **NestJS** and **Next.js**
