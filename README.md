# Taste-It — Bangladesh Food Delivery Marketplace

**Tagline:** Delicious Food, Delivered to You. (`সুস্বাদু খাবার, আপনার দোরগোড়ায়।`)

Taste-It is a bilingual (**Bangla default + English**), mobile-first food delivery marketplace tailored for **Bangladesh**, featuring BDT (`৳`) pricing, Bangladeshi mobile validation (`01XXXXXXXXX`), Division/District/Upazila delivery addressing, Cash on Delivery (COD), a Customer storefront, a Restaurant Partner portal, and a single-owner Super Admin dashboard.

---

## Tech Stack

- **Frontend:** React 19, TypeScript, Tailwind CSS v4, Lucide Icons, Motion
- **Backend / Cloud:** Firebase Authentication, Cloud Firestore, Firebase Storage
- **Hosting:** GitHub + Vercel (Static SPA with `vercel.json` rewrites)

---

## 1. Local Setup

```bash
npm install
cp .env.example .env
npm run dev
```

Without a valid `.env` Firebase configuration, Taste-It runs in **Preview Mode** using sample Bangladeshi restaurants and dishes so you can explore the full UI without pretending Firebase is connected.

---

## 2. Firebase Setup Instructions

1. Go to [Firebase Console](https://console.firebase.google.com/) and create a new project (e.g., `taste-it-bd`).
2. **Register Web App:**
   - Click **Add app → Web (`</>`)**, copy the config keys into `.env`:
     - `VITE_FIREBASE_API_KEY`
     - `VITE_FIREBASE_AUTH_DOMAIN`
     - `VITE_FIREBASE_PROJECT_ID`
     - `VITE_FIREBASE_STORAGE_BUCKET`
     - `VITE_FIREBASE_MESSAGING_SENDER_ID`
     - `VITE_FIREBASE_APP_ID`
3. **Enable Authentication:**
   - In Firebase Console → **Authentication → Sign-in method**, enable:
     - **Email/Password** (for customer & restaurant accounts)
     - **Google** (recommended for verified Super Admin Gmail login)
4. **Create Cloud Firestore Database:**
   - Go to **Firestore Database → Create database** (choose `asia-southeast1` Singapore for lowest latency in Bangladesh).
5. **Create Firebase Storage:**
   - Go to **Storage → Get started** to enable uploading restaurant banners and food photos.
6. **Configure Single Super Admin Email (CRITICAL SECURITY STEP):**
   - Set `VITE_ADMIN_EMAIL` in `.env` to the website owner's exact Gmail address.
   - Open `firestore.rules` and `storage.rules` and replace `'OWNER_ADMIN_GMAIL_HERE@gmail.com'` with the **exact same Gmail address**.
   - Never allow public Admin registration; `firestore.rules` enforces `request.auth.token.email_verified == true` and matches that single email server-side.
7. **Deploy Security Rules:**
   ```bash
   npm install -g firebase-tools
   firebase login
   firebase init firestore storage
   firebase deploy --only firestore:rules,storage
   ```

---

## 3. GitHub & Vercel Deployment

1. Push this repository to GitHub (`.env` is gitignored — never commit secrets).
2. Go to [Vercel](https://vercel.com/new) and import your GitHub repository.
3. Framework Preset: **Vite** (`npm run build`, output directory `dist`).
4. Add all `VITE_FIREBASE_*` variables and `VITE_ADMIN_EMAIL` under **Project Settings → Environment Variables**.
5. Deploy! Once deployed, add your Vercel production domain (e.g., `taste-it.vercel.app`) to **Firebase Console → Authentication → Settings → Authorized domains**.
