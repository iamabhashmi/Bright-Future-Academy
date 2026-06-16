# 🎓 Bright Future Academy

A professional, fully responsive school website built with pure HTML, CSS, and JavaScript — with Firebase Firestore powering the online admission form.

![Status](https://img.shields.io/badge/Status-Live-brightgreen) ![HTML](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white) ![CSS](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white) ![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)

---

## 🌐 Live Demo

👉 [View Live Site](https://iamabhashmi.github.io/bright-future-academy/)

---

## 📸 Preview

| Section | Description |
|---|---|
| Home | Hero with school stats and quick info card |
| About | Mission, values, and achievements |
| Courses | 6 academic programs from Nursery to Matric |
| Teachers | 4 faculty profiles with experience badges |
| Admissions | Firebase-powered online application form |
| Contact | Location, school hours, and contact info |

---

## ✨ Features

- ✅ Fully responsive — mobile, tablet, desktop
- ✅ Online admission form with Firebase backend
- ✅ Smooth scroll navigation
- ✅ Warm green & amber color scheme (professional school identity)
- ✅ Step-by-step admission process guide
- ✅ Course cards with age groups and tags
- ✅ Teacher profiles with experience badges
- ✅ No frameworks — pure HTML/CSS/JS
- ✅ GitHub Pages ready

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Structure |
| CSS3 | Styling & layout |
| JavaScript (ES6) | Form handling |
| Firebase Firestore | Admission data storage |
| Google Fonts | Merriweather + Inter typography |
| GitHub Pages | Free hosting |

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/iamabhashmi/bright-future-academy.git
cd bright-future-academy
```

### 2. Set up Firebase

1. Go to [console.firebase.google.com](https://console.firebase.google.com)
2. Create a new project → Enable Firestore Database
3. Add a web app → copy the config object

### 3. Add Firebase config

Find this in `index.html` and replace with your values:

```javascript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT.appspot.com",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID"
};
```

### 4. Deploy to GitHub Pages

1. Push to GitHub repository
2. Settings → Pages → Deploy from main branch
3. Live at: `yourusername.github.io/bright-future-academy`

---

## 📁 Project Structure

```
bright-future-academy/
│
├── index.html      # Complete website (single file)
└── README.md       # Documentation
```

---

## 🎨 Color Palette

| Color | Hex | Usage |
|---|---|---|
| Forest Green | `#1B5E3B` | Primary color |
| Light Green | `#2E7D52` | Hover states |
| Dark Green | `#0F3D25` | Headings |
| Amber | `#F59E0B` | Accents, highlights |
| Cream | `#FFFBF0` | Background tint |

---

## 📋 Admission Data (Firestore)

Each application saves this data to the `admissions` collection:

```json
{
  "studentName": "Ali Hassan",
  "fatherName": "Hassan Ahmed",
  "class": "Class 6",
  "age": "11",
  "phone": "+92 309 6455356",
  "previousSchool": "City School",
  "notes": "Interested in science group",
  "status": "pending",
  "createdAt": "Firestore Timestamp"
}
```

---

## 🔧 Customization Guide

| What to change | Where to find it |
|---|---|
| School name | Search `Bright Future Academy` → replace all |
| Location | Search `Faisalabad` → replace |
| Phone number | Search `+92 41 1234567` → replace |
| Teacher names | Find `teachers-grid` section |
| Classes offered | Find the `<select id="f-class">` element |
| Colors | Edit `:root` CSS variables at top |
| School hours | Find `hours-table` section |

---

## 👨‍💻 About the Developer

Built by **AB Hashmi** — Founder of [Qubit Agency](https://iamabhashmi.github.io)

We build professional websites, mobile apps, and digital solutions for schools, clinics, and businesses across Pakistan.

- 💬 WhatsApp: +92 309 6455356
- 📧 Email: iamabhashmi@gmail.com

---

## 📄 License

Portfolio demo project by Qubit Agency. Free to use as a reference or starting template.

---

⭐ Found this useful? Give it a star on GitHub!
