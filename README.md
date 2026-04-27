<div align="center">

<img src="https://img.shields.io/badge/Status-Frontend%20Prototype-brightgreen?style=for-the-badge&logo=vercel" />
<img src="https://img.shields.io/badge/Platform-Web-blue?style=for-the-badge&logo=html5" />
<img src="https://img.shields.io/badge/Video-Jitsi%20Meet-orange?style=for-the-badge&logo=jitsi" />
<img src="https://img.shields.io/badge/Deployed%20on-Vercel-black?style=for-the-badge&logo=vercel" />

<br/><br/>

# 🌿 ManSathi
### *Accessible Mental Health Support — For Every Student, In Every City*

**[🚀 View Live Prototype](https://mansathi-prototype.vercel.app/)** &nbsp;|&nbsp; **[📂 Source Code](#)** &nbsp;|&nbsp; **[👤 Author](#-author)**

---

> *"Mental health is not a privilege of the metro. ManSathi brings stigma-free, affordable therapy to every student — wherever they are."*

</div>

---

## 📌 Important Note

> **⚠️ This project is a Frontend UI Prototype / MVP.**
> It demonstrates the complete user flow, B2B university integration architecture, and live video session capability.
> Backend databases, authentication systems, and machine learning features are fully scoped and mapped for future development iterations.

---

## 📖 What is ManSathi?

**ManSathi** *(Man = Mind, Sathi = Companion in Hindi/Punjabi)* is a full-stack teletherapy platform engineered to make mental health support **accessible**, **affordable**, and **culturally resonant** for university students and young adults across India.

The platform is laser-focused on a critical underserved segment:

| Problem | Reality in India |
|---|---|
| 🏙️ Location Barrier | Quality therapists are concentrated in Tier-1 cities |
| 💸 Cost Barrier | Average therapy session costs ₹1,500–₹3,000 — unaffordable for most students |
| 🤫 Stigma Barrier | Social shame prevents students from seeking in-person help |
| 🗣️ Language Barrier | Students struggle to express deep emotions in a non-native language |

**ManSathi is built to eliminate all four.**

---

## ✨ Core Features

### 👤 For Students

| Feature | Description |
|---|---|
| 🔁 **Continuous Care Protocol** | Book the *same* therapist every time — build trust, build a bond, build progress |
| 🆓 **Free Compatibility Call** | A no-cost 15-minute intro video call before committing to any session |
| 💚 **Extreme Affordability** | Therapy priced at ₹300–₹600 per session — no financial trade-offs |
| 🗣️ **Regional Language Support** | Sessions available in Hindi, Punjabi, and other vernacular languages |
| 🔒 **Private & Stigma-Free** | 100% online, anonymous intake, accessible from any smartphone |
| 🎥 **Live Video Sessions** | Instant, secure video rooms powered by Jitsi Meet API |

### 🏛️ For Universities (B2B)

| Feature | Description |
|---|---|
| 🏫 **Campus Wellness Portal** | A dedicated admin dashboard for university wellness coordinators |
| 📊 **Overflow Management** | Serves as a reliable valve when internal counselors are overwhelmed |
| 📈 **Utilization Analytics** | Anonymized usage data to help universities understand student mental health trends |
| ⚡ **Instant Deployment** | Embed within an existing university portal — minimal IT overhead |

---

## 🛠️ Tech Stack

### Prototype Phase
```
├── Frontend     →  HTML5, Vanilla JavaScript
├── Styling      →  CSS3 (Custom Glassmorphism UI, Keyframe Animations)
├── Video        →  Jitsi Meet External API
└── Deployment   →  Vercel (Zero-config CI/CD)
```

### Planned Production Stack
```
├── Frontend     →  Next.js 14 (App Router)
├── Backend      →  Node.js + Express / FastAPI (ML services)
├── Database     →  PostgreSQL + Redis (session caching)
├── Video        →  Twilio / AWS Chime (HIPAA-compliant)
├── Auth         →  OAuth 2.0 + JWT
├── ML           →  Python (scikit-learn / TensorFlow)
└── Infra        →  AWS (EC2, RDS, S3) / Docker + Kubernetes
```

---

## 🚀 Getting Started

```bash
# 1. Clone the repository
git clone https://github.com/yourusername/mansathi.git

# 2. Navigate to the project directory
cd mansathi

# 3. Open in browser — no build step required!
open index.html
```

> **Zero dependencies. Zero build tools. Just open and explore.**

---

## 🗺️ Project Architecture

```
mansathi/
│
├── index.html              # Landing page & hero section
├── booking.html            # Therapist discovery & booking flow
├── video-room.html         # Live Jitsi Meet session room
├── university-portal.html  # B2B campus wellness dashboard
│
├── css/
│   ├── main.css            # Global styles & glassmorphism theme
│   ├── animations.css      # Keyframe animations
│   └── responsive.css      # Mobile-first breakpoints
│
├── js/
│   ├── booking.js          # Booking logic & UI interactions
│   └── video.js            # Jitsi Meet API integration
│
└── assets/
    └── ...                 # Icons, illustrations, images
```

---

## 🔮 Roadmap & Future Scope

### 🔴 Phase 1 — Current (Prototype)
- [x] Complete UI/UX flow for student onboarding
- [x] Therapist discovery and booking interface
- [x] Live video room via Jitsi Meet
- [x] University wellness portal mockup

### 🟡 Phase 2 — Near-Term (Backend MVP)
- [ ] User authentication & secure profile storage
- [ ] Therapist database with real-time availability
- [ ] Payment gateway integration (Razorpay / UPI)
- [ ] Session history & continuous care tracking

### 🟢 Phase 3 — Scale (Full Production)
- [ ] **ML Matching Algorithm** — Match students to therapists using intake quiz data and historical success metrics
- [ ] **DPDP / HIPAA Compliance** — Encrypted video routing via AWS Chime or Twilio
- [ ] **Mood Journaling Module** — Between-session check-ins with sentiment analysis
- [ ] **Crisis Escalation Flow** — Automated routing to emergency counselors
- [ ] **University Analytics Dashboard** — Anonymized, aggregated wellness insights

---

## 💡 Why ManSathi Stands Out

```
Traditional Therapy          ManSathi
─────────────────────────    ──────────────────────────
₹1,500–₹3,000/session   →   ₹300–₹600/session
Hindi metro cities only  →   Anywhere in India
English-dominant         →   Hindi, Punjabi & more
New therapist each time  →   Same therapist, always
Long waitlists           →   Book in minutes
Stigma of walking in     →   Completely private & online
```

---

## 👨‍💻 Author

<div align="center">

**Gurdarshan Singh**
*Roll Number: 102303217*

Built with 💚 to make mental health support a right — not a privilege.

</div>

---

<div align="center">

**[🚀 Live Demo](https://mansathi-prototype.vercel.app/)** &nbsp;•&nbsp; Made with ❤️ for students everywhere

*If this project resonates with you, consider giving it a ⭐ on GitHub!*

</div>
