# Velora Time — Luxury Watch E-Commerce Website

A complete, premium luxury watch e-commerce website with a full **User Store** and **Admin Panel**, built with pure HTML, CSS, and JavaScript. All data is stored in `localStorage` — no backend required.

---

## 🌟 Features

### 🛍️ User Store
| Feature | Details |
|---|---|
| **Homepage** | Hero banner, featured products, categories, about, testimonials, Instagram feed, newsletter |
| **Product Listing** | Filter by category, price range, badge; search; sort by price/name/rating |
| **Product Detail** | Image gallery with thumbnails, specs table, WhatsApp Buy Now, wishlist, share |
| **Shopping Cart** | Add/remove/update qty, GST calculation, coupon field, WhatsApp checkout |
| **About Page** | Brand story, timeline, team, stats counter |
| **Contact Page** | Contact form, WhatsApp quick connect, info blocks |
| **Cart Drawer** | Slide-in cart on every page |
| **Quick View** | Modal preview without leaving the page |

### 🔐 Admin Panel
| Feature | Details |
|---|---|
| **Secure Login** | Session-based auth (8h expiry), redirect guard on all admin pages |
| **Dashboard** | Revenue, order stats, recent orders, status chart, top products, low stock alert |
| **Product Manager** | Add / Edit / Delete products, image upload (file or URL), specs builder, featured toggle, pagination |
| **Order Manager** | View all orders, order detail modal, update status, customer WhatsApp link, CSV export, delete |

---

## 📁 Folder Structure

```
velora-time/
├── index.html              ← Homepage
├── products.html           ← Product listing with filters
├── product.html            ← Product detail page
├── cart.html               ← Shopping cart
├── about.html              ← About brand
├── contact.html            ← Contact page
│
├── admin/
│   ├── login.html          ← Admin login
│   ├── dashboard.html      ← Admin dashboard
│   ├── products.html       ← Product CRUD
│   └── orders.html         ← Order management
│
├── css/
│   ├── style.css           ← Main user store styles
│   └── admin.css           ← Admin panel styles
│
└── js/
    ├── data.js             ← Shared data store (localStorage)
    ├── app.js              ← Main user-facing JS
    └── admin.js            ← Admin shared utilities
```

---

## 🚀 Getting Started (Local)

### Option 1: Open Directly (Simplest)
Just double-click `index.html` in Windows Explorer — it opens in your browser immediately!

> ⚠️ Some browsers block `localStorage` for `file://` URLs. If images or data don't load, use Option 2.

### Option 2: VS Code Live Server (Recommended)
1. Open the folder in **VS Code**
2. Install the **Live Server** extension
3. Right-click `index.html` → **Open with Live Server**
4. Site runs at `http://127.0.0.1:5500`

### Option 3: Python Simple Server
```bash
cd C:\Users\moham\Downloads\anti
python -m http.server 3000
# Open: http://localhost:3000
```

### Option 4: Node.js
```bash
cd C:\Users\moham\Downloads\anti
npx serve .
# Open the URL shown in terminal
```

---

## 🔑 Admin Login Credentials

```
URL:      /admin/login.html
Email:    admin@veloratime.com
Password: velora2026
```

> 💡 Change credentials in `js/data.js` → `Auth.CREDENTIALS`

---

## 📱 WhatsApp Integration

To connect your real WhatsApp number:

1. Open `js/data.js`
2. Find `DEFAULT_SETTINGS`
3. Change `whatsapp: '919876543210'` to your number with country code (no spaces, no +)

```js
// Example: For +91-98765-43210
whatsapp: '919876543210'

// Example: For UK +44-7911-123456
whatsapp: '447911123456'
```

---

## 🌐 Deployment Guide

### GitHub Pages (Free)
1. Create a GitHub account → New repository → `velora-time`
2. Upload all files (drag & drop into GitHub or use Git)
3. Go to **Settings → Pages → Source → main branch → / (root)**
4. Your site is live at: `https://yourusername.github.io/velora-time`

```bash
# Using Git CLI
git init
git add .
git commit -m "Initial commit: Velora Time"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/velora-time.git
git push -u origin main
```

### Netlify (Recommended — Free + Custom Domain)
1. Go to [netlify.com](https://netlify.com) → Sign up free
2. Click **"Add new site" → "Deploy manually"**
3. **Drag and drop** your entire `anti` folder onto the Netlify dashboard
4. Site is instantly live at a `*.netlify.app` URL
5. Add your custom domain in **Domain settings**

### Vercel (Free)
```bash
npm install -g vercel
cd C:\Users\moham\Downloads\anti
vercel
# Follow prompts — site is live instantly
```

---

## ⚙️ Customisation Guide

### Change Store Name
In `js/data.js` → `DEFAULT_SETTINGS`:
```js
storeName: 'Your Store Name',
```
Also update brand name in each HTML file (search for `Velora Time`).

### Change Currency
```js
currency: 'USD',
currencySymbol: '$',
```

### Add/Edit Products
- **Via Admin Panel:** Go to `/admin/products.html` → click **+ Add Product**
- **Via Code:** Edit `DEFAULT_PRODUCTS` array in `js/data.js`

> ⚠️ `DEFAULT_PRODUCTS` only loads the first time (when localStorage is empty). To reset: open browser DevTools → Application → Local Storage → clear all `velora_*` keys.

### Change Instagram Handle
```js
instagram: '@yourbrand',
```

### Change Colors
Edit CSS variables in `css/style.css`:
```css
:root {
  --gold: #c9a84c;      /* gold accent color */
  --black: #0a0a0a;     /* main background */
  --gold-light: #e8c96a;
}
```

---

## 🔄 Reset Data

To reset all data (products, orders, cart) back to defaults:
1. Open browser DevTools (F12)
2. Go to **Application → Local Storage**
3. Delete all keys starting with `velora_`
4. Refresh the page

---

## 📊 Data Persistence

All data is stored in browser `localStorage`:

| Key | Contents |
|---|---|
| `velora_products` | Product catalogue |
| `velora_orders` | Customer orders |
| `velora_cart` | Shopping cart |
| `velora_wishlist` | Wishlisted product IDs |
| `velora_admin_auth` | Admin session |
| `velora_settings` | Store settings |

> ⚠️ `localStorage` is per-browser per-device. For a real multi-device backend, integrate **Firebase Firestore** or **Supabase**.

---

## 🔒 Security Notes

- The admin auth is client-side only (suitable for personal/small business use)
- For production security, upgrade to a real backend (Firebase Auth, Supabase, Node.js)
- Never expose admin credentials publicly in a production deployment

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Structure | HTML5 (Semantic) |
| Styling | Vanilla CSS (Custom Properties, Grid, Flexbox, Animations) |
| Logic | Vanilla JavaScript (ES6+, Modules pattern) |
| Data | localStorage (JSON) |
| Fonts | Google Fonts (Cormorant Garamond + Inter) |
| Images | Unsplash (placeholder), User uploads via FileReader API |
| Payments | WhatsApp API (wa.me) |

---

## 📱 Browser Support

| Browser | Status |
|---|---|
| Chrome 90+ | ✅ Full support |
| Firefox 88+ | ✅ Full support |
| Safari 14+ | ✅ Full support |
| Edge 90+ | ✅ Full support |
| Mobile (iOS/Android) | ✅ Responsive |

---

Made with ❤️ for **Velora Time** — *Where Time Becomes Art*
