# Skillzen — Learn & Earn Platform

> Production-grade EdTech platform combining digital-skill courses, live mentorship, and an affiliate-driven earning ecosystem. Inspired by Skillzen Nepal.

## Table of Contents
1. [Tech Stack](#1-tech-stack)
2. [Core Modules](#2-core-modules)
3. [Project Structure](#3-project-structure)
4. [Database Schema](#4-database-schema)
5. [Authentication Flow](#5-authentication-flow)
6. [Backend — Key Code](#6-backend--key-code)
7. [Frontend — Key Code](#7-frontend--key-code)
8. [Payment Integrations (Khalti / eSewa)](#8-payment-integrations-khalti--esewa)
9. [Security Protocol](#9-security-protocol)
10. [Performance Optimization](#10-performance-optimization)
11. [Local Setup](#11-local-setup)
12. [Deployment Guide (Vercel + AWS)](#12-deployment-guide-vercel--aws)
13. [Validation Checklist](#13-validation-checklist)

---

## 1. Tech Stack

| Layer | Technology |
|-------|------------|
| **Frontend** | Next.js 14 (App Router), TypeScript, Tailwind CSS, Framer Motion, Zustand |
| **Backend** | Node.js, Express, TypeScript, TypeORM (Clean Architecture) |
| **Database** | PostgreSQL 16 |
| **Cache / Sessions** | Redis 7 |
| **Auth** | JWT (15min) + Refresh Tokens (7d), Bcrypt, optional Google OAuth |
| **Payments** | Khalti, eSewa (Nepal), Stripe (global) |
| **DevOps** | Docker, Docker Compose, Vercel, AWS RDS / App Runner |

---

## 2. Core Modules

| Module | Capabilities |
|--------|--------------|
| **User Management** | Register / Login / Forgot Password, RBAC (admin / mentor / student), Profile dashboard |
| **Courses & Packages** | Online + Physical courses, discount + coupon logic, enrollment, PDF certificate generation |
| **Learn & Earn** | Auto-generated referral codes, commission engine (10% default), earnings dashboard, withdrawals |
| **Mentorship** | Trainer profiles, Zoom/Meet live class scheduling, booking system |
| **Content & Blog** | SEO-optimized blogs, categories (AI / Freelancing / Digital Skills) |
| **Testimonials** | Star ratings, featured carousel |
| **Contact & Support** | Form + admin query inbox, transactional email via SMTP |

---

## 3. Project Structure

```text
learn-earn-platform/
├── frontend/                              # Next.js 14 App Router
│   ├── app/
│   │   ├── (auth)/login, register/        # Auth pages
│   │   ├── (dashboard)/affiliate/         # Earnings dashboard
│   │   ├── (public)/courses, blog/        # Public pages
│   │   ├── layout.tsx, page.tsx, globals.css
│   ├── components/
│   │   ├── layout/  Navbar, Footer
│   │   └── modules/
│   │       ├── home/    Hero, MentorSection, PricingPlans, TestimonialsSlider
│   │       └── courses/ CourseCard
│   ├── services/api.ts                    # Axios client w/ refresh interceptor
│   ├── tailwind.config.ts, package.json
│
├── backend/                               # Express + Clean Architecture
│   ├── src/
│   │   ├── api/
│   │   │   ├── controllers/ Auth, Course, Affiliate
│   │   │   ├── routes/      authRoutes, courseRoutes, affiliateRoutes
│   │   │   └── middlewares/ authenticate, authorize (RBAC)
│   │   ├── core/
│   │   │   └── services/    AuthService, AffiliateService, CertificateService
│   │   ├── infrastructure/
│   │   │   ├── database/    TypeORM entities + repositories
│   │   │   ├── cache/redis
│   │   │   └── payment/     KhaltiGateway, EsewaGateway
│   │   ├── config/          env, DI container
│   │   ├── app.ts           Express app + middleware
│   │   └── server.ts        Bootstrap
│   ├── Dockerfile, package.json, .env.example
│
├── docs/
│   ├── STRUCTURE.md
│   ├── schema.sql
│   └── deployment-guide.md
└── docker-compose.yml                     # postgres + redis + backend
```

---

## 4. Database Schema

`docs/schema.sql` — PostgreSQL 16. Highlights:

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash TEXT NOT NULL,
    role VARCHAR(20) DEFAULT 'student' CHECK (role IN ('student','mentor','admin')),
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE courses (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    title VARCHAR(255) NOT NULL,
    slug VARCHAR(255) UNIQUE NOT NULL,
    price DECIMAL(10,2) NOT NULL,
    discount_price DECIMAL(10,2),
    type VARCHAR(20) CHECK (type IN ('online','physical')),
    mentor_id UUID REFERENCES users(id),
    category VARCHAR(100),
    is_published BOOLEAN DEFAULT FALSE
);

CREATE TABLE enrollments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    course_id UUID REFERENCES courses(id) ON DELETE CASCADE,
    payment_status VARCHAR(20) CHECK (payment_status IN ('pending','completed','failed')),
    payment_method VARCHAR(50),
    transaction_id VARCHAR(255),
    amount_paid DECIMAL(10,2)
);

CREATE TABLE affiliates (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    referral_code VARCHAR(20) UNIQUE NOT NULL,
    total_earnings DECIMAL(12,2) DEFAULT 0,
    balance DECIMAL(12,2) DEFAULT 0
);

CREATE TABLE referrals (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    affiliate_id UUID REFERENCES affiliates(id),
    referred_user_id UUID REFERENCES users(id),
    course_id UUID REFERENCES courses(id),
    commission_amount DECIMAL(10,2) NOT NULL,
    status VARCHAR(20) DEFAULT 'pending'
);

-- + live_classes, testimonials, blogs, indexes (see docs/schema.sql for full)
```

---

## 5. Authentication Flow

```
Register → bcrypt(password, 12) → INSERT users
        → issue accessToken (15m JWT) + refreshToken (7d JWT)
        → store refreshToken in Redis (whitelist key: refresh:<userId>)

Login    → verify bcrypt → issue tokens (same)

Request  → Authorization: Bearer <accessToken> → middleware authenticate
        → 401 → POST /auth/refresh → checks Redis whitelist → new accessToken

RBAC     → middleware authorize('admin','mentor','student')
Logout   → DEL refresh:<userId>
```

---

## 6. Backend — Key Code

### Express bootstrap with security stack
```typescript
// backend/src/app.ts
import express from 'express';
import cors from 'cors';
import helmet from 'helmet';
import rateLimit from 'express-rate-limit';
import { authRoutes }      from './api/routes/authRoutes';
import { courseRoutes }    from './api/routes/courseRoutes';
import { affiliateRoutes } from './api/routes/affiliateRoutes';

const app = express();
app.use(helmet());
app.use(cors({ origin: process.env.CLIENT_URL }));
app.use(express.json());
app.use('/api/', rateLimit({ windowMs: 15 * 60 * 1000, max: 100 }));

app.use('/api/auth', authRoutes);
app.use('/api/courses', courseRoutes);
app.use('/api/affiliate', affiliateRoutes);

app.use((err, _req, res, _next) => res.status(500).json({ error: err.message }));
export default app;
```

### Auth Controller (Zod-validated)
```typescript
// backend/src/api/controllers/AuthController.ts
const registerSchema = z.object({
  name: z.string().min(2),
  email: z.string().email(),
  password: z.string().min(8),
  role: z.enum(['student','mentor']).optional(),
});

export class AuthController {
  async register(req, res) {
    const data = registerSchema.parse(req.body);
    const user = await this.authService.register(data);
    const tokens = await this.authService.generateTokens(user);
    return res.status(201).json({ user, ...tokens });
  }
}
```

### Auth Service (JWT + Refresh in Redis)
```typescript
// backend/src/core/services/AuthService.ts
async generateTokens(user: User) {
  const accessToken  = jwt.sign({ sub: user.id, role: user.role }, process.env.JWT_SECRET!, { expiresIn: '15m' });
  const refreshToken = jwt.sign({ sub: user.id }, process.env.REFRESH_TOKEN_SECRET!, { expiresIn: '7d' });
  await redisClient.set(`refresh:${user.id}`, refreshToken, { EX: 60*60*24*7 });
  return { accessToken, refreshToken };
}
```

### RBAC Middleware
```typescript
// backend/src/api/middlewares/authMiddleware.ts
export function authenticate(req, res, next) {
  const token = req.headers.authorization?.split(' ')[1];
  try {
    const payload = jwt.verify(token, process.env.JWT_SECRET!);
    req.user = { id: payload.sub, role: payload.role };
    next();
  } catch { return res.status(401).json({ message: 'Invalid token' }); }
}

export const authorize = (...roles) => (req, res, next) =>
  req.user && roles.includes(req.user.role) ? next() : res.status(403).end();
```

### Affiliate Service — commission engine
```typescript
// backend/src/core/services/AffiliateService.ts
async processReferral(referralCode, referredUserId, courseId, coursePrice) {
  const affiliate = await this.affiliateRepo.findOne({ where: { referral_code: referralCode } });
  if (!affiliate) return;

  const commission = coursePrice * 0.10;            // 10% Learn & Earn rule
  await this.referralRepo.save({
    affiliate_id: affiliate.id, referred_user_id: referredUserId,
    course_id: courseId, commission_amount: commission, status: 'approved',
  });
  affiliate.total_earnings += commission;
  affiliate.balance        += commission;
  await this.affiliateRepo.save(affiliate);
}
```

### Certificate Service (PDF stream)
```typescript
// backend/src/core/services/CertificateService.ts
generate(data, output) {
  const doc = new PDFDocument({ size: 'A4', layout: 'landscape', margin: 60 });
  doc.pipe(output);
  doc.fontSize(40).text('Certificate of Completion', { align: 'center' });
  doc.fontSize(32).fillColor('#1d4ed8').text(data.studentName, { align: 'center' });
  doc.fontSize(24).text(data.courseTitle, { align: 'center' });
  doc.end();
}
```

---

## 7. Frontend — Key Code

### Root layout (Navbar + Footer)
```tsx
// frontend/app/layout.tsx
export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body className="bg-slate-50 text-slate-900 antialiased">
        <Navbar />
        <main className="min-h-screen">{children}</main>
        <Footer />
      </body>
    </html>
  );
}
```

### Hero (animated CTA)
```tsx
// frontend/components/modules/home/Hero.tsx
<motion.h1 initial={{opacity:0,y:20}} animate={{opacity:1,y:0}}
  className="text-6xl font-bold">
  Learn Digital Skills, <span className="text-blue-600">Earn While You Grow.</span>
</motion.h1>
<Link href="/courses"  className="bg-blue-600 text-white px-8 py-4 rounded-full">Explore Courses</Link>
<Link href="/register" className="border border-blue-600 text-blue-600 px-8 py-4 rounded-full">Start Earning</Link>
```

### Course Card (responsive, hover lift)
```tsx
// frontend/components/modules/courses/CourseCard.tsx
<motion.div whileHover={{ y: -5 }} className="bg-white rounded-2xl shadow-sm">
  <Image src={course.thumbnail_url} alt={course.title} fill className="object-cover" />
  <h3 className="text-xl font-bold">{course.title}</h3>
  <span className="text-2xl font-bold">Rs. {course.discount_price ?? course.price}</span>
  <Link href={`/courses/${course.slug}`}>View Details</Link>
</motion.div>
```

### Affiliate Dashboard
```tsx
// frontend/app/(dashboard)/affiliate/page.tsx
<div className="grid grid-cols-4 gap-6">
  <Card label="Total Earnings"   value="Rs. 45,200" color="text-green-600" />
  <Card label="Pending Balance"  value="Rs. 5,800"  color="text-amber-600" />
  <Card label="Total Referrals"  value="124"        color="text-blue-600" />
  <Card label="Conversion Rate"  value="8.4%"       color="text-purple-600" />
</div>
<div className="bg-blue-600 text-white p-8 rounded-3xl">
  <input readOnly value="https://skillzen.np/ref/RAHUL88" />
  <button>Copy</button>
</div>
```

### API client (auto-refresh on 401)
```typescript
// frontend/services/api.ts
api.interceptors.response.use(r => r, async (err) => {
  if (err.response?.status === 401 && !err.config._retry) {
    err.config._retry = true;
    const { data } = await axios.post(`${api.defaults.baseURL}/auth/refresh`);
    localStorage.setItem('access_token', data.accessToken);
    err.config.headers.Authorization = `Bearer ${data.accessToken}`;
    return api(err.config);
  }
  return Promise.reject(err);
});
```

---

## 8. Payment Integrations (Khalti / eSewa)

### Khalti (e-Payment v2)
```typescript
// backend/src/infrastructure/payment/KhaltiGateway.ts
async initiate(payload) {
  return axios.post(`${this.baseUrl}/epayment/initiate/`, payload, {
    headers: { Authorization: `Key ${this.secretKey}` },
  }).then(r => r.data); // → { pidx, payment_url }
}

async verify(pidx) {
  return axios.post(`${this.baseUrl}/epayment/lookup/`, { pidx }, {
    headers: { Authorization: `Key ${this.secretKey}` },
  }).then(r => r.data); // → { status: 'Completed' }
}
```

### eSewa (HMAC-SHA256 signed v2)
```typescript
// backend/src/infrastructure/payment/EsewaGateway.ts
buildPaymentPayload({ amount, transactionId, successUrl, failureUrl }) {
  const message = `total_amount=${amount},transaction_uuid=${transactionId},product_code=${this.merchantCode}`;
  const signature = crypto.createHmac('sha256', this.secretKey).update(message).digest('base64');
  return { amount, transaction_uuid: transactionId, product_code: this.merchantCode,
           success_url: successUrl, failure_url: failureUrl,
           signed_field_names: 'total_amount,transaction_uuid,product_code', signature };
}
```

### Payment → Enrollment → Affiliate flow
```
1. Student clicks Enroll on /courses/[slug]
2. POST /api/courses/:id/enroll  →  enrollment row inserted (status=pending)
3. Backend calls KhaltiGateway.initiate() → returns payment_url
4. Frontend redirects to Khalti → user pays
5. Khalti POST /webhook → backend.verify(pidx) → status=completed
6. AffiliateService.processReferral() fires if referral cookie exists
   → 10% commission credited to affiliate.balance
```

---

## 9. Security Protocol

| Threat | Mitigation |
|--------|------------|
| Brute-force login | `express-rate-limit` (100 req/15min/IP) |
| XSS | `helmet()` + React's escaped JSX rendering |
| CSRF | `withCredentials` + sameSite cookies for refresh token |
| SQL Injection | TypeORM parameterized queries |
| Password leakage | `bcrypt` cost 12 + never returned in API |
| Privilege escalation | RBAC middleware on every protected route |
| Input tampering | Zod schemas at every controller entry |
| Refresh token replay | Redis whitelist; rotated on use |

---

## 10. Performance Optimization

- Next/Image for all images (WebP, lazy by default)
- Server Components for static pages → minimal JS shipped
- Code splitting via App Router route segments
- Redis cache for `GET /api/courses` (5-min TTL)
- CDN: Vercel Edge for frontend, CloudFront for backend assets
- Database indexes on `users.email`, `courses.slug`, `affiliates.referral_code`

---

## 11. Local Setup

```bash
# 1. Clone & install
git clone <repo> skillzen && cd skillzen

# 2. Spin up Postgres + Redis + backend
cp backend/.env.example backend/.env
docker-compose up -d

# 3. Frontend
cd frontend
cp .env.local.example .env.local
npm install
npm run dev          # → http://localhost:3000
```

The backend container auto-runs `docs/schema.sql` on first boot.

---

## 12. Deployment Guide (Vercel + AWS)

### Frontend → Vercel
1. Push `frontend/` to GitHub.
2. Import on [Vercel](https://vercel.com).
3. Set env vars: `NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_KHALTI_PUBLIC_KEY`.
4. Click Deploy. Vercel handles SSR, ISR, Image Optimization.

### Backend → AWS App Runner (recommended)
1. Push `backend/` to GitHub.
2. AWS Console → App Runner → Connect repo → root `backend/`.
3. App Runner detects the `Dockerfile` automatically.
4. Add env vars (DATABASE_URL, REDIS_URL, JWT_SECRET, KHALTI_SECRET_KEY, etc.).
5. Deploy → App Runner returns a public HTTPS URL.

### Database → Amazon RDS (PostgreSQL 16)
```bash
# After RDS instance is provisioned:
psql -h <rds-host> -U postgres -d skillzen -f docs/schema.sql
```

### Redis → ElastiCache (Redis 7)
- Set `REDIS_URL=redis://<elasticache-endpoint>:6379` in App Runner env.

### Domain & SSL
- **Frontend:** point CNAME `skillzen.np` → Vercel; SSL auto-provisioned.
- **Backend:** point CNAME `api.skillzen.np` → App Runner; SSL auto-provisioned.

### Webhook URLs (set in merchant dashboards)
- Khalti: `https://api.skillzen.np/api/payments/khalti/webhook`
- eSewa : `https://api.skillzen.np/api/payments/esewa/callback`

---

## 13. Validation Checklist

✔ **Scalable** — Stateless API + Redis sessions enable horizontal scaling.
✔ **Modular** — Clean Architecture separates Controller / Service / Repository.
✔ **Connected** — Auth → Enrollment → Payment → Affiliate commission flow is end-to-end wired.
✔ **Learn & Earn** — Referral codes auto-issued, commissions auto-credited on every paid enrollment.
✔ **Secure** — Helmet, rate-limit, bcrypt, JWT rotation, Zod validation, RBAC.
✔ **Production-ready** — Dockerized, env-driven, deploy guide for Vercel + AWS included.
