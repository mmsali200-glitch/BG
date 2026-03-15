# 🚀 نظام إدارة المشاريع – بيزنس جيت

نظام Full-Stack متكامل لإدارة مشاريع Odoo والاستشارات التقنية.

---

## 🏗️ المعمارية

```
Frontend  → React 18 + Vite + React Query + Zustand
Backend   → Node.js + Express + Socket.io
Database  → PostgreSQL 16
Realtime  → Socket.io WebSockets
Deploy    → Docker Compose
```

---

## ⚡ التشغيل السريع (Docker)

```bash
# 1. استنسخ المشروع
git clone <repo-url>
cd projectmanager

# 2. شغّل كل شيء بأمر واحد
docker compose up -d

# 3. افتح المتصفح
# Frontend: http://localhost:3000
# Backend:  http://localhost:4000
# API Docs: http://localhost:4000/health
```

**بيانات الدخول الافتراضية:**
- اسم المستخدم: `admin`
- كلمة المرور: `admin123`

---

## 🛠️ التشغيل المحلي (بدون Docker)

### المتطلبات
- Node.js 20+
- PostgreSQL 16+

### الخطوات

```bash
# 1. أنشئ قاعدة البيانات
createdb projectmanager
psql projectmanager < server/schema.sql

# 2. Server
cd server
cp .env.example .env        # عدّل DATABASE_URL و JWT_SECRET
npm install
npm run dev                 # يعمل على http://localhost:4000

# 3. Client (terminal جديد)
cd client
npm install
npm run dev                 # يعمل على http://localhost:5173
```

---

## 📁 هيكل المشروع

```
projectmanager/
├── server/
│   ├── src/
│   │   ├── config/         # DB connection
│   │   ├── middleware/      # JWT auth, RBAC
│   │   ├── controllers/     # Business logic
│   │   ├── routes/          # API endpoints
│   │   └── socket/          # Real-time handlers
│   ├── schema.sql           # Database schema + seed
│   └── Dockerfile
├── client/
│   ├── src/
│   │   ├── api/             # Axios + API methods
│   │   ├── store/           # Zustand (auth, socket)
│   │   ├── hooks/           # React Query hooks
│   │   ├── components/      # UI + Layout
│   │   └── pages/           # Routes/Views
│   └── Dockerfile
└── docker-compose.yml
```

---

## 🌐 API Endpoints

| Method | Endpoint | الوصف |
|--------|----------|-------|
| POST | `/api/auth/login` | تسجيل الدخول |
| GET  | `/api/auth/me` | بيانات المستخدم الحالي |
| GET  | `/api/projects` | جميع المشاريع |
| POST | `/api/projects` | إنشاء مشروع |
| GET  | `/api/projects/:id` | مشروع مع المراحل والمهام |
| POST | `/api/tasks` | إضافة مهمة |
| PUT  | `/api/tasks/:id/actual` | تحديث الساعات الفعلية |
| POST | `/api/import/tasks` | استيراد من Excel |
| GET  | `/api/clients` | قائمة العملاء |
| GET  | `/api/users` | قائمة المستخدمين |

---

## ⚡ Real-time Events (Socket.io)

| Event | الاتجاه | الوصف |
|-------|---------|-------|
| `join:project` | Client→Server | انضمام لغرفة المشروع |
| `task:status`  | Client→Server | تغيير حالة مهمة |
| `task:updated` | Server→Client | إشعار بتحديث مهمة |
| `comment:send` | Client→Server | إرسال تعليق |
| `comment:new`  | Server→Client | تعليق جديد |

---

## 🔐 نظام الصلاحيات

| الدور | الصلاحيات |
|-------|----------|
| `admin` | كامل الصلاحيات + إدارة المستخدمين |
| `manager` | إدارة المشاريع والمهام |
| `member` | عرض وتحديث المهام |

---

## 🚀 النشر على Railway (مجاناً)

```bash
# 1. سجّل في railway.app
# 2. New Project → Deploy from GitHub
# 3. أضف PostgreSQL service
# 4. عيّن متغيرات البيئة:
#    DATABASE_URL = (من Railway تلقائياً)
#    JWT_SECRET   = (أي string عشوائي طويل)
#    CORS_ORIGIN  = https://your-frontend.vercel.app
```

---

## 📦 التقنيات المستخدمة

**Backend:** Express · PostgreSQL · Socket.io · JWT · bcryptjs · xlsx · multer

**Frontend:** React 18 · Vite · React Query · Zustand · React Router · Axios · Socket.io-client
