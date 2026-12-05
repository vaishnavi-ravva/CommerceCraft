# CommerceCraft – A Comprehensive E-commerce Website Development Framework

Final project for the **Full Stack Web Development Internship at INNOVATE by HEXAIND** (08 July 2026 – 02 September 2026).

CommerceCraft is a full stack online store built from reusable modules: registration and secure login, a product catalogue with categories and search, a shopping cart, checkout, order tracking and an admin dashboard for products, stock and orders.

**Tech stack:** React.js (Vite) · Node.js · Express.js · MongoDB with Mongoose · JWT · bcrypt · Postman · Git

---

## 1. What you need installed

| Software | Version | Download |
|---|---|---|
| Node.js | 18 or newer (LTS recommended) | https://nodejs.org |
| MongoDB Community Server | 6 or newer | https://www.mongodb.com/try/download/community |
| VS Code (optional) | any | https://code.visualstudio.com |
| Postman (optional) | any | https://www.postman.com/downloads |

While installing MongoDB on Windows, keep **"Install MongoDB as a Service"** ticked so it starts by itself.
To check it is running, open MongoDB Compass and connect to `mongodb://127.0.0.1:27017`.

> **No MongoDB on your laptop?** Make a free cluster on MongoDB Atlas, copy its connection string and paste it as `MONGO_URI` in `backend/.env`.

---

## 2. Run the project (first time)

Open a terminal in the `CommerceCraft` folder and run:

```bash
npm run setup      # installs packages for root, backend and frontend (takes a few minutes)
npm run seed       # loads sample products, users and orders into MongoDB
npm run dev        # starts the API (port 5000) and the website (port 5173) together
```

Now open **http://localhost:5173** in the browser.

Next time you only need `npm run dev`.

### Login details (created by the seed)

| Role | Email | Password |
|---|---|---|
| Customer | vaishnavi@example.com | Vaishnavi@123 |
| Admin | admin@commercecraft.com | Admin@123 |

You can also make a new customer account from the **Sign Up** page.

---

## 3. Things to try

1. **Shop page** – search by name, filter by category and price, sort, and move between pages (8 products per page).
2. **Table Lamp** is out of stock on purpose, and Smart Watch, Running Shoes and Non-stick Frying Pan are low on stock.
3. Log in as the customer, add **Bluetooth Headphones × 1, Ceramic Coffee Mug × 2 and Notebook Set × 1** to the cart. The total is **₹3,446**.
4. Checkout with any address. On a freshly seeded database the order number is **CC-1046**.
5. Open **My Orders** to see the order with its status.
6. Log in as admin → **Admin Dashboard** shows product count, orders, revenue this month and low-stock alerts. Change the status of CC-1046 to Processing → Shipped → Delivered and watch it update on the customer's My Orders page.
7. In the **Products** tab add, edit or delete products.

---

## 4. Run the API tests

With the server running (`npm run dev` in one terminal), open a second terminal:

```bash
npm run seed       # fresh data, so the first order is CC-1046
npm run test:api
```

This runs the 7 test cases from the report and prints the API responses, for example:

```
5. Checkout
     POST /api/orders -> {"orderNo":"CC-1046","total":3446,"status":"Placed"} (201)
   ✔ order placed with status Placed (201)
     POST /api/orders (price edited in browser) -> total is still 3446, calculated on the server
   ✔ total is calculated on the server, browser price ignored
     POST /api/orders (Table Lamp, stock 0) -> {"error":"Table Lamp is out of stock"} (409)
   ✔ order for an out-of-stock product rejected (409)
...
7. Role-based access
     GET /api/admin/orders (customer token) -> {"error":"Admin access only"} (403)
   ✔ customer cannot open admin routes (403)
```

The tests place real orders, so run `npm run seed` again afterwards to get the original sample data back.

**Postman:** import `postman/CommerceCraft.postman_collection.json`. Run "Login (customer)" and "Login (admin)" first; they save the tokens automatically for the other requests.

---

## 5. API endpoints

| Method | Endpoint | Who | What it does |
|---|---|---|---|
| POST | /api/auth/register | public | Create an account, returns a JWT token |
| POST | /api/auth/login | public | Log in, returns a JWT token |
| GET | /api/auth/me | logged in | Current user |
| GET | /api/products | public | List products (`q`, `category`, `minPrice`, `maxPrice`, `sort`, `page`) |
| GET | /api/products/categories | public | All category names |
| GET | /api/products/:id | public | One product |
| GET | /api/cart | customer | View cart with total |
| POST | /api/cart | customer | Add item `{ productId, qty }` |
| PATCH | /api/cart/:productId | customer | Change quantity `{ qty }` |
| DELETE | /api/cart/:productId | customer | Remove one item |
| DELETE | /api/cart | customer | Empty the cart |
| POST | /api/orders | customer | Place order from cart `{ address }` |
| GET | /api/orders/my | customer | Order history |
| GET | /api/orders/:id | owner / admin | One order |
| GET | /api/admin/stats | admin | Dashboard numbers, low stock, recent orders |
| GET, POST | /api/admin/products | admin | List / add products |
| PUT, DELETE | /api/admin/products/:id | admin | Edit / delete a product |
| GET | /api/admin/orders | admin | All orders (`?status=`) |
| PATCH | /api/admin/orders/:id/status | admin | Update status `{ status }` |

---

## 6. Security points

- Passwords are stored only as **bcrypt hashes** (10 salt rounds), never as plain text.
- Login returns a **JWT** that the browser sends in the `Authorization: Bearer` header.
- Admin routes check the role on the server, so a customer token gets **403 Admin access only**.
- At checkout the server **ignores any price or total from the browser**: it reads each product from MongoDB, checks stock, calculates the total and only then saves the order and reduces stock.
- A customer can only open their own orders.
- Login inputs are converted to strings, so NoSQL injection like `{"$ne": ""}` does not work.
- Same error message for wrong email and wrong password, so emails cannot be guessed.

---

## 7. Folder structure

```
CommerceCraft/
├── backend/
│   ├── config/db.js            MongoDB connection
│   ├── middleware/auth.js      JWT check + admin-only check
│   ├── models/                 User, Product, Cart, Order, Counter
│   ├── routes/                 auth, products, cart, orders, admin
│   ├── seed/                   sample data + seed script
│   ├── tests/api-test.js       the 7 test cases
│   ├── server.js               Express app
│   └── .env                    port, MongoDB URI, JWT secret
├── frontend/
│   ├── src/
│   │   ├── components/         Navbar, ProductCard, OrderSteps, ProtectedRoute
│   │   ├── context/            AuthContext, CartContext
│   │   ├── pages/              Shop, ProductDetail, Login, Signup, Cart,
│   │   │                       Checkout, OrderSuccess, MyOrders
│   │   ├── pages/admin/        Dashboard, Overview, ManageProducts, ManageOrders
│   │   ├── api.js              fetch helper
│   │   └── styles.css
│   └── vite.config.js
├── postman/CommerceCraft.postman_collection.json
└── package.json                setup / seed / dev scripts
```

## 8. Database collections

- **users** – name, email (unique), mobile, passwordHash, role (customer / admin)
- **products** – name, description, category, price, stock, icon
- **carts** – one per user, list of `{ productId, qty }`
- **orders** – orderNo, userId, items (name and price copied at the time of purchase), total, address, paymentMethod, status (Placed → Processing → Shipped → Delivered)

Because each order keeps its own copy of the item name and price, changing a product's price later does not change old orders.

---

## 9. Common problems

| Problem | Fix |
|---|---|
| `Could not connect to MongoDB` | MongoDB is not running. On Windows open *Services* and start **MongoDB Server**, or use an Atlas connection string in `backend/.env`. |
| `'npm' is not recognized` | Install Node.js and reopen the terminal. |
| Port 5000 already in use | Change `PORT` in `backend/.env` and the proxy port in `frontend/vite.config.js`. |
| Products page is empty | Run `npm run seed`. |
| Logged out suddenly | The token lasts 1 day. Log in again. |

## 10. Production build (optional)

```bash
npm run build      # builds the React app into frontend/dist
npm start          # Express serves both the API and the website on http://localhost:5000
```

## Future enhancements

Online payment gateway (UPI / cards), mobile app, AI product recommendations, reviews and ratings, multi-factor authentication, multi-language and multi-currency support, sales analytics, and cloud deployment with auto-scaling.

---

**Ravva Vaishnavi** · 24BQ5A4706 · CSE (IoT, Cyber Security including Blockchain Technology), VVIT
