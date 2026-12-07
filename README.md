# 🔍 DMC AI Verifier — BMW Innovation Challenge (Hackathon)

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?logo=pydantic&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Tests](https://img.shields.io/badge/tests-160%2B%20backend%20%7C%2050%2B%20frontend-success)

A workstation that **scans a printed Data Matrix Code (DMC) on a car part and checks it against BMW's part-marking rules** — in the browser, with a camera, in real time.

For every scan it answers **VALID** or **INVALID**, names the first failing field in a plain sentence, draws the damage onto the picture, suggests a repair, and plays a tone so the operator never has to look at the screen.

> 🔒 Team hackathon project — the source code is private. This page shows what was built and my part in it.
> More projects with demo videos: **[khanportfolio.github.io](https://khanportfolio.github.io)**

---

## 📸 Screenshots

| Scan, type or upload a code | Scan archive with verdicts |
|---|---|
| ![Scan screen](images/scan.png) | ![Scanned codes](images/scanned-codes.png) |

## ✨ What it does

- **Live camera scan** — the browser streams frames over WebSocket; the verdict and an annotated preview come back instantly. VALID plays a high tone, INVALID a low one.
- **Rule engine** — every code is checked against versioned *codebooks* (layout profiles) covering **26 real code layouts**.
- **Damage annotation** — failed modules are marked on the symbol, in the style of an **ISO 29158** quality report.
- **Self-healing repair suggestions** — for codes damaged by up to **~30 %**, the engine proposes the corrected text for the operator to confirm (it never marks a code valid on its own).
- **Bulk check, inspection history, CSV export, stats** — pass rate and daily trend from stored inspections.
- **Users & admin** — operator vs. staff roles, CSRF protection, signed-in sessions for the API.

## 🏗️ Architecture

Three independent packages, each tested on its own, with a strict one-way dependency:

```
┌──────────────────────────────┐
│ Workstation  (FastAPI, SQL)  │  web app · camera stream · history · users
└──────────────┬───────────────┘
               ▼
┌──────────────────────────────┐
│ Scanner  (image decoding)    │  photo → text → verdict → annotated symbol
└──────────────┬───────────────┘
               ▼
┌──────────────────────────────┐
│ Engine   (pure rules)        │  string + codebook → VALID / INVALID + reason
└──────────────────────────────┘
```

The engine knows nothing about images, databases or the web — so any layer can be reused without the ones above it.

## 👤 My part

- **Rule validation engine** for the 26 code layouts (versioned codebooks, schema-validated on load)
- **Self-healing auto-correction** for damaged codes (up to ~30 %)
- **Camera scanning reliability** — automatic symbol localisation and ISO 29158-style defect visualisation
- **Testing** — the project is covered by **160+ backend and 50+ frontend automated tests**

## 🧰 Stack

Python · FastAPI · Pydantic · SQLModel · SQLite/PostgreSQL · WebSocket · Pillow · NumPy · TypeScript · Ruff · uv
