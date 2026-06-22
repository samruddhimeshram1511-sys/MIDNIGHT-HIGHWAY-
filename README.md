# 🏍️ Midnight Highway

**An immersive, high-performance motorcycle racing simulation set under a neon-soaked, starry night sky.**

Midnight Highway puts you in the saddle of a 399cc inline-four ZX-4R-class superbike, tearing down an endless highway through a glowing nightscape. Weave through traffic, chase your high score, and feel every gear shift through live, synthesized engine audio and a dynamic camera that tracks your every move.

🎮 **[Play it live](https://midnight-highway-68982768919.asia-southeast1.run.app/)**

---

## ✨ Features

- 🌃 **Neon Night-City Atmosphere** — Ride through a stylized, glowing cityscape under a starry sky, full of mood lighting and atmosphere.
- 🏍️ **Realistic Bike Simulation** — Modeled after a 399cc inline four-cylinder superbike, with handling that rewards precision riding.
- 🔊 **Live Engine Audio Synthesis** — Engine sound isn't a static loop — it's synthesized in real time based on speed, RPM, and throttle input.
- 🎥 **Dynamic Follower-Camera Tracking** — A smooth, reactive "lightwave" camera system that follows your bike through every swerve and burst of speed.
- 🚦 **Endless Traffic Dodging** — Procedurally encountered traffic forces constant reflexive decision-making — no two runs play the same.
- 🏆 **Live Leaderboards** — Compete for the top spot and chase your personal best.
- 🤖 **Gemini-Powered Backend** — Integrates Google's Gemini API for AI-driven features running server-side.
- ⚡ **Built for Speed** — Powered by Vite + React 19 for a snappy, modern web experience with smooth 60fps gameplay.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Framework | [React 19](https://react.dev/) |
| Build Tool | [Vite 6](https://vitejs.dev/) |
| Language | [TypeScript](https://www.typescriptlang.org/) |
| Styling | [Tailwind CSS 4](https://tailwindcss.com/) |
| Animation | [Motion](https://motion.dev/) (formerly Framer Motion) |
| Icons | [lucide-react](https://lucide.dev/) |
| AI / Backend Intelligence | [Google Gemini API](https://ai.google.dev/) (`@google/genai`) |
| Server | [Express](https://expressjs.com/) |
| Hosting | Google Cloud Run (via Google AI Studio) |
| Package Manager | [pnpm](https://pnpm.io/) |

This project was scaffolded from the [`google-gemini/aistudio-repository-template`](https://github.com/google-gemini/aistudio-repository-template) and built using **Google AI Studio**.

---

## 📂 Project Structure

```
MIDNIGHT-HIGHWAY-/
├── assets/.aistudio/      # AI Studio project configuration & assets
├── src/                   # Application source code (game logic, UI, components)
├── .env.example           # Template for required environment variables
├── .gitignore
├── index.html             # App entry point
├── metadata.json          # AI Studio app metadata & capability declarations
├── package.json           # Dependencies and scripts
├── pnpm-lock.yaml         # Locked dependency tree
├── tsconfig.json          # TypeScript configuration
└── vite.config.ts         # Vite build configuration
```

---

## 🎯 How to Play

1. Open the [(https://midnight-highway-68982768919.asia-southeast1.run.app/).
2. Use the on-screen / keyboard controls to accelerate, brake, and steer.
3. Dodge oncoming and surrounding traffic to stay alive.
4. Rack up distance and speed to climb the leaderboard.
5. Beat your high score — and everyone else's.

---

## 🙌 Acknowledgements

- Built with [Google AI Studio](https://aistudio.google.com/)
- Powered by the [Gemini API](https://ai.google.dev/)
- Scaffolded from [google-gemini/aistudio-repository-template](https://github.com/google-gemini/aistudio-repository-template)

---

<p align="center">
  <i>Rev your engine. Hit the highway. Chase the night.</i> 🌌
</p>
