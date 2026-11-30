# SaleSight: See What's Selling Next

SaleSight is an Android app that helps small sellers manage product stock and **predict sales with a machine learning model**. Sellers record products and stock movements, then get a sales forecast for any product with one tap.

<p align="center"><img src="app/src/main/res/drawable/salesight_logo.png" width="160" /></p>

## Features

| Screen | What it does |
|---|---|
| **Home** | Product list with add, edit and stock in/out actions |
| **Product form** | Name, listed price, discounted price, stock and promo status |
| **Prediction** | Pick a product, send its features to the ML API, and see the predicted sales |
| **Stock history** | Incoming and outgoing stock log with filters (today, 7 days, 30 days; in, out or all) |
| **Statistics** | Total products and stock, best seller, lowest stock, active promos and average price |
| **Profile** | Edit profile, change profile photo (stored as Base64 in Firestore) and password, and log out |
| **Auth** | Register and login with hashed passwords and a persistent session |

## How the Prediction Works

```
Product (Firestore)
   │  listed_price, discounted_price, price_gap, stok, promo_aktif
   ▼
Retrofit  ──POST /predict──▶  ML model API (Hugging Face Spaces)
   ▲                                   │
   └──────── prediksi_penjualan ◀──────┘
```

While a request is running, the app starts a **foreground service** and shows a notification. It sends another notification when the result arrives (with runtime notification permission on Android 13+).

## Tech Stack

| Layer | Tools |
|---|---|
| Language and UI | Kotlin, XML layouts, Material Components, Navigation Component, RecyclerView, SplashScreen API |
| Architecture | MVVM (ViewModel + Repository) |
| Backend | Firebase Firestore (`users`, `products`, `stock_history`) |
| Networking | Retrofit + Gson |
| ML inference | REST API on Hugging Face Spaces (free tier: the Space sleeps when idle, so the first request after a while may be slow) |
| Build | Gradle (Kotlin DSL); minSdk 24, targetSdk 36 |

## Project Structure

```
app/src/main/java/com/example/project_map/
├── viewmodel/            # HomeViewModel, RiwayatViewModel, ProfileViewModel
├── repository/           # HomeRepository, RiwayatRepository, ProfileRepository, filters
├── ApiClient.kt          # Retrofit client for the prediction API
├── ApiService.kt         # POST /predict
├── PredictionService.kt  # Foreground service + notifications
├── FirestoreService.kt   # Firestore CRUD for products and stock history
├── *Activity.kt          # Splash, Login, Register, Main
└── *Fragment.kt          # Home, ProdukForm, Prediksi, Riwayat, Statistik, Profil
```

## Getting Started

1. Clone this repository and open it in **Android Studio**.
2. Create a Firebase project, enable **Firestore**, and replace `app/google-services.json` with your own.
3. Sync Gradle and run the app on an emulator or device (Android 7.0+).

## Team

Built as a four-person team project, originally hosted in [Jopras21/Project_MAP](https://github.com/Jopras21/Project_MAP).

**Kellen Valerie** ([@kuromeyy](https://github.com/kuromeyy)) developed the app end-to-end: UI, authentication, Firebase integration, ML prediction and the MVVM refactor.
