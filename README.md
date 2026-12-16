# ShopEZ

A React Native (Expo) and Firebase mobile shopping app for browsing products from the Fake Store API, filtering by category, and managing a synced shopping cart.

![React Native](https://img.shields.io/badge/React_Native-0.81-61DAFB?style=flat-square&logo=react&logoColor=black)
![Expo](https://img.shields.io/badge/Expo-SDK_54-000020?style=flat-square&logo=expo&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Auth_%26_Realtime_DB-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![API](https://img.shields.io/badge/API-Fake_Store_API-009688?style=flat-square)

## Overview

Built for a University of Johannesburg Development Software Semester Test 2 assessment, ShopEZ demonstrates a mobile e-commerce workflow with Firebase Authentication, product browsing from the [Fake Store API](https://fakestoreapi.com/), category filtering, product detail views, and a per-user shopping cart persisted in Firebase Realtime Database with `AsyncStorage` offline caching.

> **Repository Note:** This repository currently holds the Expo project scaffold, the [Semester Test 2 submission report](docs/223003057_SemesterTest2.docx), and screenshots captured from the running Expo Go build. The screen implementation files and `firebaseConfig.js` were not included in the original upload.

## Features (Demonstrated in App Build)

- **User Authentication**: Email/password sign-up, login, persistent sessions, and logout via Firebase Authentication.
- **Product Catalog**: Fetches and lists products with images, titles, and prices from the Fake Store API.
- **Category Filtering**: Filter chips (`All`, `Electronics`, `Jewelery`, `Men's Clothing`, etc.) to narrow the catalog.
- **Product Details**: Full product description, category label, quantity selector (`-` / `+`), and `Add to Cart` action.
- **Shopping Cart**: Live cart badge counter, per-item quantity adjustments, item removal, per-item subtotals, and running order total synced to Firebase Realtime Database with local `AsyncStorage` fallback.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Mobile Framework | React Native, Expo |
| Navigation | React Navigation (Stack Navigator) |
| Backend & Auth | Firebase Authentication, Firebase Realtime Database |
| Offline Storage | `@react-native-async-storage/async-storage` |
| Product Data | Fake Store API (`https://fakestoreapi.com`) |

## Screenshots

Captured from the app running on Expo Go:

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/product-catalog.jpg" alt="Product Catalog" width="250" /><br /><sub>Product Catalog</sub></td>
    <td align="center"><img src="docs/screenshots/category-filter.jpg" alt="Category Filter" width="250" /><br /><sub>Category Filter</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/product-detail.jpg" alt="Product Detail" width="250" /><br /><sub>Product Detail</sub></td>
    <td align="center"><img src="docs/screenshots/shopping-cart.jpg" alt="Shopping Cart" width="250" /><br /><sub>Shopping Cart</sub></td>
  </tr>
</table>

## Getting Started

### Prerequisites

- Node.js 18+
- [Expo Go](https://expo.dev/go) on Android or iOS

### Run the Expo Scaffold

```bash
git clone https://github.com/siba18k/ShopEz.git
cd ShopEz
npm install
npx expo start
```

> To run the full shopping experience locally, restore the screen modules and add a `firebaseConfig.js` with Email/Password Auth and Realtime Database enabled in your Firebase project.

## Documentation

- [Semester Test 2 Report (DOCX)](docs/223003057_SemesterTest2.docx)

## Author

**Sibahle Dube** · [GitHub](https://github.com/siba18k) · [LinkedIn](https://www.linkedin.com/in/sibahle-dube-6553a8338/)
