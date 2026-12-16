<h1 align="center">✅ Habit Tracker</h1>

<p align="center">
  <strong>Full-featured React + Vite + Supabase PWA for daily habit check-ins, streaks, goals, and analytics</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-19.2-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React 19">
  <img src="https://img.shields.io/badge/Vite-7.3-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite 7">
  <img src="https://img.shields.io/badge/Backend-Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white" alt="Supabase">
  <img src="https://img.shields.io/badge/PWA-Enabled-5A0FC8?style=flat-square" alt="PWA">
</p>

> **In Simple Terms:** **Habit Tracker** helps you stay consistent day after day. It gives you a daily check-in screen, a monthly habit grid, goal targets, and visual progress charts—installable as a PWA on phone or desktop and backed by Supabase so your habit history syncs safely.

---

## 🖼️ Screenshots

<table>
  <tr>
    <td align="center"><img src="docs/assets/laptop.png" width="380" alt="Desktop Dashboard"/><br/><sub><b>Desktop Overview</b></sub></td>
    <td align="center"><img src="docs/assets/laptop2.png" width="380" alt="Desktop Tracker Grid"/><br/><sub><b>Tracker Grid &amp; Analytics</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/assets/phone1.jpeg" width="220" alt="Mobile View 1"/><br/><sub><b>Mobile Check-In</b></sub></td>
    <td align="center"><img src="docs/assets/phjone2.jpeg" width="220" alt="Mobile View 2"/><br/><sub><b>Mobile Progress</b></sub></td>
  </tr>
</table>

---

## ✨ Features

| View | Component | What It Does |
| :--- | :--- | :--- |
| 📝 **Daily Check-In** | `DailyCheckin.jsx` | Fast daily habit toggling |
| 🟩 **Tracker Grid** | `TrackerGrid.jsx` | Monthly visual grid of completed habits |
| ⚙️ **Habit Manager** | `HabitManager.jsx`, `HabitMaster.jsx` | Create, edit, and organize habits |
| 🎯 **Goals** | `Goals.jsx` | Define targets &amp; milestones |
| 📈 **Progress Charts** | `Progress.jsx` | Recharts visualizations &amp; completion trends |
| 📱 **Installable PWA** | `vite-plugin-pwa` | Works smoothly on desktop &amp; mobile |

---

## 📁 Project Structure

```text
habit_tracking/
├── index.html
├── package.json
├── vite.config.js          # Vite + vite-plugin-pwa configuration
├── public/
├── docs/assets/            # Desktop &amp; mobile screenshots
└── src/
    ├── App.jsx, App.css, index.css, main.jsx
    ├── lib/
    │   ├── supabase.js     # Supabase client initialization
    │   └── schema.js       # Data schema definitions
    └── components/
        ├── DailyCheckin.jsx / .css
        ├── TrackerGrid.jsx / .css
        ├── HabitManager.jsx / .css
        ├── HabitMaster.jsx / .css
        ├── Goals.jsx / .css
        └── Progress.jsx / .css
```

---

## 🚀 Setup & Run

```bash
git clone https://github.com/princewithwifi/habit_tracking.git
cd habit_tracking
npm install
```

Create a `.env` file with your Supabase URL and anon key, then run:

```bash
npm run dev
```

Production build:

```bash
npm run build
npm run preview
```

---

<p align="center">Built by <a href="https://github.com/princewithwifi">princewithwifi</a></p>
