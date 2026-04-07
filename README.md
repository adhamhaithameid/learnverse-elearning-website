# LearnVerse V2 - Course Marketplace (React + Node + MySQL)

LearnVerse is now a full-stack e-learning commerce platform with:

- React SPA frontend
- Node.js + Express backend API
- MySQL database (XAMPP/phpMyAdmin compatible)
- Session-based authentication
- Cart + Buy Now purchase flow
- Functional demo payment gateway persisted in DB

## Project Structure

```text
.
├── frontend/                # React + Vite client
├── backend/                 # Express API server
│   ├── src/
│   └── sql/
├── index.html               # Legacy static files kept from original project
├── course.html
├── css/
└── js/
```

## Requirements

- Node.js 18+
- XAMPP MySQL running on `localhost:3306`
- phpMyAdmin (included with XAMPP)

## 1) Database Setup (phpMyAdmin)

1. Open phpMyAdmin.
2. Import this file:
   - `backend/sql/learnverse_full.sql`
3. This creates database `learnverse` with schema + seed courses.

## 2) Backend Setup

```bash
cd backend
cp .env.example .env
npm install
npm run dev
```

Default backend URL: `http://localhost:5050`

Update `backend/.env` if your MySQL credentials differ from default XAMPP values.

## 3) Frontend Setup

```bash
cd frontend
cp .env.example .env
npm install
npm run dev
```

Default frontend URL: `http://localhost:5173`

## Core Features Implemented

- Browse/search/filter/sort courses
- Course details page
- Register / Login / Logout (session auth)
- Auth-protected cart
- Add to cart / update quantity / remove
- Buy Now checkout flow
- Cart checkout flow
- Demo gateway with valid/declined/invalid outcomes
- Payment attempts persisted in `payments`
- Successful purchases persist into `orders`, `order_items`, and `enrollments`
- My Learning page lists enrolled courses

## Demo Payment Notes

Use any Luhn-valid card number (example: `4242 4242 4242 4242`) with any non-empty expiry and 3-4 digit CVV.

To force a **declined** payment in the demo gateway, use a valid card number that ends with `0000`.

## Main API Routes

- `POST /api/auth/register`
- `POST /api/auth/login`
- `POST /api/auth/logout`
- `GET /api/auth/me`
- `GET /api/courses`
- `GET /api/courses/:id`
- `GET /api/cart`
- `POST /api/cart/items`
- `PATCH /api/cart/items/:courseId`
- `DELETE /api/cart/items/:courseId`
- `POST /api/checkout/buy-now`
- `POST /api/checkout/cart`
- `GET /api/orders`
- `GET /api/orders/:id`
- `GET /api/enrollments`
