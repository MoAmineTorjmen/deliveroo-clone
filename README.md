<div>
  <img src="./assets/coverApp.png" alt="App brand icon" />
</div>

<br>

### 📲 About
This is a small Deliveroo-like food delivery app built with Expo and React Native. It uses Sanity.io as a headless CMS for restaurants, categories, and dishes, with Redux Toolkit for client state and React Navigation for screen navigation.

### 👀 Preview
[![runs with Expo Go](https://img.shields.io/badge/Runs%20with%20Expo%20Go-4630EB.svg?style=flat-square&logo=EXPO&labelColor=f3f3f3&logoColor=000)](https://expo.dev/@torjmen/deliveroo-clone)

### ⚙️ Tech Stack
- Expo + React Native
- React Navigation (native stack)
- Redux Toolkit + React Redux
- Sanity.io (content backend)
- React Native Maps

### 🧭 App Structure
- `App.js`: App entry, navigation stack and Redux provider
- `Screens/`: Main screens and UI components
- `featurs/`: Redux slices (`basketSlice`, `restaurantSlice`)
- `store.js`: Redux store configuration
- `sanity/`: Sanity Studio project and schemas
- `sanity.js`: Sanity client configuration

### 🚀 Getting Started
1) Install prerequisites
```bash
npm i -g expo-cli @sanity/cli
```

2) Install dependencies
```bash
npm install
```

3) Start the mobile app
```bash
npx expo start
```

4) Start the Sanity Studio (in another terminal)
```bash
cd sanity
sanity start
```

Read more in `docs/SANITY.md`.

### 📸 Screenshots
<p>
  <img src="./assets/demoGif.gif" width="250">
  <img src="./assets/phone1.png" width="275">
  <img src="./assets/phone2.png" width="275">
</p>
<p>
  <img src="./assets/phone3.png" width="275">
  <img src="./assets/phone4.png" width="275">
</p>

### 🧰 Development
- App config in `app.json`
- Expo SDK ~47, React Native 0.70, React 18
- See `docs/STATE.md` for Redux slices, actions and selectors

### 📝 Notes
- iOS Expo Go QR preview may be restricted by Apple; use screenshots above if needed
- Replace the Sanity `projectId` and dataset in `sanity.js` for your own project

### 🤝 Contact
- LinkedIn: https://www.linkedin.com/in/torjmen-med-amine-562770176/
- Facebook: https://www.facebook.com/TorjmenMedAmine/
