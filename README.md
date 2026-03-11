# FoodBridge – Smart Food Donation Platform 🍱

FoodBridge is a full-stack web application that connects food donors with NGOs and individuals to reduce food waste and improve food accessibility.

The platform allows restaurants, event organizers, and households to donate surplus food while enabling nearby recipients to claim donations in real time.

🌐 Live Demo: https://your-project-name.vercel.app
---

# 🚀 Features

* 🔐 **User Authentication**

  * Signup and login functionality
  * Secure authentication using Firebase

* 🍱 **Food Donation Posting**

  * Donors can post available food with details
  * Location and description of the donation

* 🙋 **Claim Donations**

  * Users or organizations can claim available food donations

* 📊 **User Dashboard**

  * Track your donations
  * View claimed donations

* 👤 **Profile Setup**

  * Users can complete their profile information

* 📱 **Responsive UI**

  * Clean and modern interface
  * Works on desktop and mobile

---

# 🛠️ Tech Stack

**Frontend**

* React
* Vite
* Tailwind CSS

**Backend / Services**

* Firebase Authentication
* Firebase Database / Firestore

**Other Tools**

* ESLint
* PostCSS
* Vercel (Deployment)

---

# 📂 Project Structure

```
FoodBridge
│
├── public/               # Static assets
├── src/
│   ├── assets/           # Images and animations
│   ├── components/       # Reusable UI components
│   ├── context/          # Authentication context
│   ├── pages/            # Application pages
│   ├── routes/           # App routing
│   ├── firebase.js       # Firebase configuration
│   ├── App.jsx           # Main App component
│   └── main.jsx          # Entry point
│
├── index.html
├── package.json
└── tailwind.config.js
```

---

# ⚙️ Installation & Setup

1️⃣ Clone the repository

```bash
git clone https://github.com/your-username/foodbridge.git
```

2️⃣ Navigate into the project

```bash
cd foodbridge
```

3️⃣ Install dependencies

```bash
npm install
```

4️⃣ Start the development server

```bash
npm run dev
```

The project will run on:

```
http://localhost:5173
```

---

# 🔥 Firebase Setup

To run the project properly, you need to configure Firebase.

1. Create a Firebase project
2. Enable **Authentication**
3. Enable **Firestore Database**
4. Add your Firebase config inside:

```
src/firebase.js
```

Example:

```javascript
const firebaseConfig = {
  apiKey: "AIzaSyCxbukYxkdDDLpdpZetT_TNfPq_z9fnT9w",
  authDomain: "foodbridge-67a75.firebaseapp.com",
  projectId: "foodbridge-67a75",
  storageBucket: "foodbridge-67a75.firebasestorage.app",
  messagingSenderId: "245061558653",
  appId: "1:245061558653:web:91beb75e1c39303b32ec14",
  measurementId: "G-WJMSHM5HEF"
};
```

---

# 🌍 Deployment

This project can be deployed using:

* Vercel
* Netlify
* Firebase Hosting

Example using Vercel:

```bash
npm install -g vercel
vercel
```

---

# 🎯 Future Improvements

* Real-time donation tracking
* Map integration for nearby donations
* Notification system
* Admin moderation panel
* NGO verification system

---

# 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a new branch

```
git checkout -b feature-name
```

3. Commit your changes

```
git commit -m "Added new feature"
```

4. Push and create a Pull Request

---



# ❤️ Acknowledgements

This project aims to help communities by **reducing food waste and supporting people in need**. Every small contribution can make a big difference.

