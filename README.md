# 💕 Kokoro Auth - Valentine's Day Edition

[![Go Version](https://img.shields.io/badge/Go-1.21+-00ADD8?style=for-the-badge&logo=go&logoColor=white)](https://go.dev/)
[![Fiber](https://img.shields.io/badge/Fiber-v2.52-00ACD7?style=for-the-badge&logo=go&logoColor=white)](https://gofiber.io/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-3.0-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Alpine.js](https://img.shields.io/badge/Alpine.js-3.x-8BC0D0?style=for-the-badge&logo=alpine.js&logoColor=white)](https://alpinejs.dev/)
[![SQLite](https://img.shields.io/badge/SQLite-Pure_Go-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://github.com/glebarez/sqlite)
[![Render](https://img.shields.io/badge/Render-Deployed-46E3B7?style=for-the-badge&logo=render&logoColor=white)](https://render.com/deploy)

> 🌸 Kawaii Japanese Valentine's Day authentication system with floating hearts, falling rose petals, sparkle effects, and immersive romantic atmosphere. Built with Go Fiber + GORM + SQLite + Alpine.js + Tailwind CSS.

## ✨ Features

- 💕 **Kawaii Valentine's Theme** — Floating hearts, rose petals, sparkles
- 🌸 **Japanese Aesthetics** — Soft pink gradients, rounded kawaii fonts
- 💌 **Glassmorphism UI** — Beautiful frosted glass cards with glow effects
- 🎀 **Heartbeat Animations** — Pulsing hearts and bouncy transitions
- ✅ **Real-time Validation** — Async field validation without page reload
- 🔐 **Password Strength Meter** — Visual feedback with kawaii emojis
- 📱 **Auto Phone Formatting** — Smart US phone number formatting
- 🔄 **No Page Refresh** — All errors handled via Alpine.js + Fetch API
- 💾 **Pure Go SQLite** — No CGO required (glebarez/sqlite)
- 🚀 **Deploy Ready** — One-click Render deployment

## 🎨 Visual Effects

| Effect | Description |
|--------|-------------|
| 💕 Floating Hearts | 15 animated hearts with parallax rotation |
| 🌹 Rose Petals | 20 falling petals with varied animation speeds |
| ✦ Sparkles | 25 twinkling stars across the screen |
| 💖 Heartbeat | Pulsing heart animations on key elements |
| 🎀 Bounce-in | Smooth entrance animations for cards |
| ✨ Glass Glow | Breathing glow effect on form cards |

## 🚀 Quick Start

Clone the repository:

```bash
git clone https://github.com/smart-developer1791/go-fiber-auth-kokoro
cd go-fiber-auth-kokoro
```

Install dependencies and run:

```bash
go mod tidy
go run .
```

Open http://localhost:3000 💕

## 🔑 Demo Account

| Field | Value |
|-------|-------|
| Email | `kokoro@valentine.love` |
| Password | `love2024` |
| Phone | `+1 (555) 214-2024` |

## 🛠 Tech Stack

- **Backend:** Go 1.21+, Fiber v2
- **Database:** SQLite (Pure Go, no CGO)
- **ORM:** GORM
- **Frontend:** Alpine.js 3.x, Tailwind CSS
- **Auth:** bcrypt password hashing, cookie sessions
- **Fonts:** M PLUS Rounded 1c, Quicksand

## 📁 Project Structure

```text
go-fiber-auth-kokoro/
├── main.go              # Fiber server, routes, handlers
├── go.mod               # Go module definition
├── render.yaml          # Render deployment config
├── .gitignore           # Git ignore rules
├── README.md            # This file
└── templates/
    ├── login.html       # Login page with kawaii UI
    ├── register.html    # Registration with validation
    └── dashboard.html   # User dashboard
```

## ✅ Validation Features

- **Email:** Format validation + duplicate check
- **Phone:** Auto-formatting + digit count validation
- **Password:** 
  - Minimum 6 characters
  - Must contain letter + number
  - Visual strength meter (Weak → Very Strong)

## 🌐 API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/` | Redirect to login |
| GET | `/login` | Login page |
| POST | `/api/login` | Authenticate user |
| GET | `/register` | Registration page |
| POST | `/api/register` | Create account |
| POST | `/api/validate` | Real-time field validation |
| GET | `/dashboard` | Protected user area |
| POST | `/logout` | End session |

## 💖 Valentine's Day Spirit

This project was created with love for Valentine's Day 2024. The kawaii Japanese aesthetic combines:

- 🌸 **Soft pastel colors** — Pink gradients from rose to sakura
- 💕 **Romantic elements** — Hearts, petals, love symbols
- 🎀 **Cute decorations** — Teddy bears, ribbons, chocolates
- ✨ **Magical atmosphere** — Sparkles, glows, gentle animations

## 🎯 Perfect For

- Learning Go Fiber + GORM
- Valentine's Day themed projects
- Kawaii/Japanese aesthetic templates
- Authentication system reference
- Alpine.js + Tailwind integration examples

---

## Deploy in 10 seconds

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy)
