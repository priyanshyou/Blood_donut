# 🩸 Blood Point — Blood Bank Android App

<p align="center">
  <img src="spalsh.png" alt="Blood Point Splash Screen" width="120"/>
</p>

<p align="center">
  <b>Connecting blood donors with recipients — fast, simple, and life-saving.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Android-green?style=for-the-badge&logo=android" />
  <img src="https://img.shields.io/badge/Firebase-Enabled-orange?style=for-the-badge&logo=firebase" />
  <img src="https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge" />
  <img src="https://img.shields.io/badge/License-GPL--3.0-blue?style=for-the-badge" />
</p>

---

## 📖 About

**Blood Point** is an Android application designed to bridge the gap between blood donors and those in urgent need. Whether you're in a metro city or a rural area, Blood Point makes it easy to find a compatible donor, check blood availability, and contact someone in minutes — not hours.

This app was built to solve a real, life-critical problem: **finding blood during emergencies is slow and stressful**. Blood Point digitizes this process with real-time data, location-based search, and a simple UI anyone can use.

---

## ✨ Features

| Feature | Description |
|---|---|
| 🔐 **User Auth** | Secure login & sign-up via Firebase Authentication |
| 🗄️ **Donor Database** | Real-time donor registry with blood group filtering |
| 📍 **Nearby Hospitals** | Google Maps integration to find the closest blood bank/hospital |
| 🔍 **Smart Search** | Filter donors by blood group, location, and availability |
| 🏆 **Achievements & Rewards** | Gamified donation tracking to encourage repeat donors |
| 🛡️ **Admin Panel** | Web-based admin dashboard to manage users and donation records |
| 📊 **Analytics** | Firebase-backed real-time donation stats and activity logs |

---

## 🛠️ Tech Stack

- **Android Studio** — IDE & build toolchain
- **Java / Android SDK** — Core app development (API 17–28)
- **Firebase Realtime Database** — Live donor data sync
- **Firebase Authentication** — Secure user management
- **Firebase Cloud Functions** — Server-side logic (Node.js)
- **Google Maps API** — Location-based hospital/donor discovery
- **React + TypeScript + Vite** — Web admin panel (`web-admin/`)

---

## 📱 Screenshots

<p>
  <img src="spalsh.png" alt="Splash" width="100" height="200" />
  <img src="bloodbank2.png" alt="Home" width="100" height="200" />
  <img src="bloodbank6.png" alt="Search" width="100" height="200" />
  <img src="bloodbank3.png" alt="Donor List" width="100" height="200" />
  <img src="bloodbank4.png" alt="Profile" width="100" height="200" />
  <img src="bloodbank1.png" alt="Map" width="100" height="200" />
  <img src="bloodbank5.png" alt="Rewards" width="100" height="200" />
</p>

---

## 🚀 Getting Started

### Install the APK (Android)

1. On your Android device, open Chrome and navigate to:
   ```
   https://github.com/imShakil/BloodBank/releases/latest/download/blood-point.apk
   ```
2. Download and install the APK.
3. Open the app, create an account, and start connecting.

> ⚠️ Requires **Android 4.0 (ICS) or later**.

---

### Run Locally (Admin Panel)

```bash
# 1. Install dependencies for the web admin panel
cd web-admin
npm install

# 2. Set up your Firebase config in src/firebase.ts

# 3. Start the dev server
npm run dev
```

```bash
# Deploy Firebase Cloud Functions
cd functions
npm install
firebase deploy --only functions
```

---

## 🗃️ Database

The app uses **Firebase Realtime Database** with structured rules defined in `database.rules.json`.

For a full database schema and sample snapshots, see the [Database Wiki](https://github.com/imShakil/BloodBank/wiki/Database-Snapshots).

To customize the database URL and package name for your own deployment, watch this guide:  
📹 [How to change Database link & Package Name](https://www.youtube.com/watch?v=nAzAo7shGKQ)

---

## 📁 Project Structure

```
BloodBank/
├── functions/          # Firebase Cloud Functions (Node.js)
│   └── index.js
├── web-admin/          # Admin dashboard (React + TypeScript + Vite)
│   ├── src/
│   │   ├── pages/      # Dashboard, Donors, Requests pages
│   │   ├── components/ # Reusable UI components
│   │   ├── services/   # Firebase service layer
│   │   └── auth/       # Auth context & guards
│   └── vite.config.ts
├── scripts/            # Test data generation & import scripts
├── database.rules.json # Firebase security rules
├── firebase.json       # Firebase project config
└── README.md
```

---

## 🤝 Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) and our [Code of Conduct](CODE_OF_CONDUCT.md) before submitting a PR.

1. Fork the repository
2. Create your feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m 'Add your feature'`
4. Push and open a Pull Request

---

## 📄 License

This project is licensed under the **GNU General Public License v3.0** — see [LICENSE](LICENSE) for details.

---

<p align="center">Made with ❤️ to save lives | <b>Blood Point</b></p>
