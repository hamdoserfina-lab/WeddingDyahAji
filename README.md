# WeddingDyahAji

A premium wedding invitation website built with vanilla HTML, CSS, and JavaScript, featuring cinematic animations, interactive guest greetings, event details, Google Maps integration, digital gift information, background music, and real-time guest wishes powered by Firebase Firestore.

## ✨ Features

- 💍 Wedding invitation cover with guest-name personalization
- 📝 Guest name support through URL query parameter (`?to=NamaTamu`)
- 🎞️ Cinematic entrance and scroll animations
- ✨ Gold particle animation and confetti effect
- 🎵 Background music with play/pause control
- ⏳ Wedding countdown
- 👰 Bride & Groom profile section
- 📅 Wedding event information
- 📍 Embedded Google Maps location
- 🎁 Digital wedding gift information with copy-to-clipboard
- 💌 RSVP / attendance confirmation
- 💬 Guest wishes stored and displayed in real time with Firebase Firestore
- 📱 Responsive layout for mobile and desktop
- 🌙 Dark luxury visual theme with gold accents
- 🔗 Social media links for the bride and groom

## 🛠️ Tech Stack

### Frontend
- HTML5
- CSS3
- Vanilla JavaScript

### Libraries & Services
- Google Fonts
- Bootstrap Icons
- GSAP
- GSAP ScrollTrigger
- Canvas Confetti
- Firebase Firestore
- Google Maps Embed

## 🧩 Project Structure

```text
WeddingDyahAji/
├── assets/
│   ├── bg-1.jpg
│   ├── bg-2.jpg
│   ├── bride.jpg
│   ├── groom.jpg
│   ├── hero.jpg
│   ├── cover.jpg
│   ├── bri.png
│   ├── dana.png
│   └── music.mp3
├── index.html
├── script.js
├── style.css
└── README.md
```

## 🔥 Firebase Integration

The website uses Firebase Firestore for the guest-wishes section.

Guest submissions contain:
- Guest name
- Attendance status
- Message / wedding wish
- Server timestamp

The website also listens for Firestore updates so newly submitted wishes can appear in the guest-wishes section without manually refreshing the page.

> Firebase configuration and Firestore security rules should be managed carefully when deploying a production website.

## 🎨 UI & Animation

The visual design uses a dark luxury theme with gold accents. Several interactive effects are implemented with JavaScript and CSS, including:

- Animated invitation cover
- GSAP hero and scroll animations
- 3D tilt interaction
- Gold particle effects
- Confetti celebration when opening the invitation
- Glassmorphism-style cards
- Animated background image transitions
- Music-player animation
- Toast notifications

The website also respects the user's `prefers-reduced-motion` setting for the GSAP animation initialization.

## 🌐 Guest Personalization

A guest name can be passed through the URL:

```text
https://your-domain.com/?to=NamaTamu
```

The name is displayed on the invitation cover and automatically populated in the RSVP form.

## 🚀 Run Locally

Because this is a static website, it does not require Node.js or a backend server for the main application.

You can open `index.html` through a local web server, for example with VS Code Live Server.

For Firebase functionality, make sure the Firebase project and Firestore configuration are available and configured correctly.

## 📦 Deployment

The project is structured as a static website and is suitable for static hosting such as GitHub Pages.

## 📌 Project Highlights

This project demonstrates:

- Responsive frontend development without a framework
- Interactive JavaScript features
- Animation and visual effects
- Firebase Firestore integration
- URL-based personalization
- Google Maps integration
- Clipboard API usage
- Static website deployment
- UI/UX focused web development

## 👨‍💻 Author

**Amar**

Built as a practical frontend project focused on creating an elegant, interactive, and responsive digital wedding invitation.
