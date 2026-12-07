Balaji POS – Smart Business & Inventory Management System

<p align="center">
  <strong>A modern, mobile-friendly Point of Sale and inventory management platform.</strong>
  <br />
  Manage products, billing, stock, suppliers and sales from one application.
</p><p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/TypeScript-6-3178C6?logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Firebase-12-FFCA28?logo=firebase&logoColor=black" />
  <img src="https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white" />
  <img src="https://img.shields.io/badge/PWA-Enabled-5A0FC8?logo=pwa&logoColor=white" />
</p>---

Overview

Balaji POS is a web-based business management application designed to simplify everyday shop operations.

It combines point-of-sale billing, product management, inventory tracking, supplier stock management and sales monitoring in one application.

Built with React, TypeScript and Firebase, the application provides responsive desktop and mobile interfaces, barcode scanning and offline-capable data access.

The goal is to make professional business management software accessible to small and medium-sized businesses without requiring expensive desktop billing software.

Key Features

1. Point of Sale (POS) & Billing

- Fast product search and selection.
- Shopping cart and quantity management.
- Automatic subtotal and total calculations.
- Customer information management.
- Cash, UPI, card and other payment modes.
- Full, partial and credit payment tracking.
- Bill number generation.
- Receipt generation and printing.
- Mobile-friendly billing interface.
- Barcode-based product selection.

2. Product Management

- Add, edit and manage products.
- Product categories and manufacturers.
- SKU and barcode management.
- Purchase price and selling price.
- Maximum Retail Price (MRP).
- GST configuration.
- Product image URLs.
- Supplier information.
- Opening stock management.
- Activate and deactivate products.
- Duplicate SKU and barcode validation.

3. Inventory & Stock Management

- Real-time inventory data access through Firestore.
- Stock-in management.
- Supplier and invoice records.
- Batch-wise stock tracking.
- Manufacturing and expiry dates.
- Stock movement history.
- Low-stock identification.
- Out-of-stock identification.
- Inventory valuation and stock monitoring.

4. Barcode Scanning & Product Lookup

Balaji POS integrates camera-based barcode scanning using ZXing.

Features include:

- Scan product barcodes using a smartphone camera.
- Support for common EAN and UPC barcode formats.
- Search existing shop products using scanned barcodes.
- Retrieve available product information from Open Food Facts.
- Retrieve available product images and manufacturer information.
- Automatically populate product details when information is available.

Product database: "Open Food Facts" (https://world.openfoodfacts.org/)

Product information availability depends on the barcode database.

5. AI-Powered Supplier Invoice Scanning

Balaji POS includes an AI-assisted supplier invoice processing workflow.

Workflow:

1. Upload or capture a supplier invoice.
2. Compress the image for processing.
3. Send the invoice image to the configured AI endpoint.
4. Extract supplier and invoice information.
5. Identify product names, quantities, rates and amounts.
6. Check for duplicate invoices.
7. Match extracted products with existing inventory.
8. Review the extracted information.
9. Save stock-in records and update inventory.

The application uses a Cloudflare Worker proxy to communicate with the configured AI service while keeping the API credential server-side.

6. Dashboard & Sales Analytics

The dashboard provides business information such as:

- Total products.
- Total stock quantity.
- Today's sales.
- Today's bills.
- Outstanding payments.
- Stock valuation.
- Low-stock products.
- Out-of-stock products.
- Recent sales.
- Recent stock purchases.
- Sales performance charts.
- Top-selling products.
- Category-wise sales.
- Product expiry alerts.

7. Offline-Capable Application

Balaji POS uses Firebase Firestore persistent local caching.

The application includes:

- Persistent Firestore local cache.
- Offline access to previously cached data.
- Local persistence of authentication.
- Firestore-supported offline write queuing and synchronization.
- PWA service worker registration.
- Installable application experience.

Note: Offline availability depends on cached data and Firestore-supported operations. First-time data loading, authentication, barcode database lookups and AI invoice processing require network connectivity. Inventory consistency and concurrent offline billing should be validated before production deployment.

8. Progressive Web Application (PWA)

- Installable on supported Android devices and desktops.
- Standalone application experience.
- Service worker registration.
- Automatic service worker updates.
- Application manifest.
- Responsive mobile layout.

---

Technology Stack

Technology| Purpose
React 19| Frontend application
TypeScript| Type-safe development
Vite 8| Development and production builds
Tailwind CSS 4| Styling and responsive UI
Firebase Authentication| User authentication
Cloud Firestore| Database and offline persistence
Firebase Storage| File storage integration
ZXing| Barcode scanning
Open Food Facts API| Barcode product information
Cloudflare Workers| AI API proxy
Lucide React| Icons
React Router| Application navigation
Vite PWA| Progressive Web App support

---

Application Architecture

The application follows a component-based React architecture with separate service modules for business logic and Firebase operations.

Balaji POS
│
├── Authentication
│   ├── Login
│   ├── Signup
│   └── Protected Routes
│
├── Dashboard
│   └── Sales & Inventory Analytics
│
├── Product Management
│   ├── Product Catalog
│   ├── Barcode Lookup
│   └── Product Scanner
│
├── Billing
│   ├── Desktop Billing
│   ├── Mobile Billing
│   ├── Cart Management
│   └── Payment Tracking
│
├── Inventory
│   ├── Stock In
│   ├── Stock History
│   ├── Batch Management
│   └── Stock Movements
│
├── AI Invoice Processing
│   ├── Invoice Extraction
│   ├── Product Matching
│   └── Duplicate Detection
│
└── Firebase Backend
    ├── Authentication
    ├── Firestore
    └── Storage

Firestore Data Organization

The current implementation uses collections including:

Collection| Purpose
"users"| User and shop profiles
"shops"| Shop information
"products"| Product catalog
"bills"| Sales and billing records
"stockIns"| Supplier stock entries
"stockMovements"| Inventory movement history
"productBatches"| Batch-level inventory

Records are associated with a shop identifier to support shop-specific data access.

---

Installation & Setup

Prerequisites

- Node.js (compatible with your installed Vite version).
- npm.
- Firebase project.
- Firebase Authentication and Cloud Firestore enabled.
- A configured Cloudflare Worker for AI invoice processing.

1. Clone the repository

git clone https://github.com/Nandareddy931/balajipos.git

2. Navigate to the project

cd balajipos

3. Install dependencies

npm install

4. Configure environment variables

Create a ".env" file in the project root.

VITE_FIREBASE_API_KEY=your_firebase_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_storage_bucket
VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
VITE_FIREBASE_APP_ID=your_app_id

Replace the example values with your Firebase project configuration.

Security: Never commit real credentials, private API keys or service-account files to GitHub. Configure appropriate Firebase Security Rules before deployment.

5. Start the development server

npm run dev

Open:

http://localhost:5173

6. Build for production

npm run build

7. Preview production build

npm run preview

---

Available Scripts

Command| Description
"npm run dev"| Start development server
"npm run build"| Type-check and build production application
"npm run lint"| Run Oxlint
"npm run preview"| Preview production build

---

Deployment

Balaji POS can be deployed using platforms that support modern Vite applications.

Suggested deployment platforms:

- "Vercel" (https://vercel.com/)
- "Netlify" (https://www.netlify.com/)

Deployment checklist:

1. Connect the GitHub repository.
2. Configure the required environment variables.
3. Set the build command to "npm run build".
4. Set the output directory to "dist".
5. Configure SPA fallback routing.
6. Configure Firebase authorized domains.
7. Verify Firestore Security Rules.
8. Test PWA installation and offline behavior.

---

Project Goals & Future Improvements

The long-term vision is to develop Balaji POS into a universal wholesale and retail business management platform.

Planned improvements include:

- Multi-shop management with independent shop branding.
- Wholesale and retailer workflows.
- Advanced supplier and purchase management.
- Improved offline-first billing and synchronization.
- Reliable inventory conflict resolution.
- Enhanced product image retrieval.
- Advanced financial reports.
- Customer and supplier account management.
- Improved role-based access control.
- Centralized business analytics.

These are development goals and should not be interpreted as completed features.

---

Contributing

Contributions, suggestions and bug reports are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Test the application.
5. Submit a pull request.

---

Developer

Balaji POS

Developed by Nandareddy931

GitHub: "@Nandareddy931" (https://github.com/Nandareddy931)

Repository: "Balaji POS" (https://github.com/Nandareddy931/balajipos)

---

<p align="center">
  <strong>Balaji POS</strong>
  <br />
  Simplifying Billing. Smarter Inventory. Better Business Management.
</p>