# Dual-Mode Design Systems & Product Showcase
> **Independent Concept Case Studies in Systems Architecture, UI/UX, and Marketing Design**

[![GitHub Pages](https://img.shields.io/badge/Demo-GitHub%20Pages-blue?style=flat-square)](https://suhaibshaik2917.github.io/design-systems-portfolio/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)
[![WCAG AA](https://img.shields.io/badge/Accessibility-WCAG%20AA%20Compliant-green?style=flat-square)](#accessibility)

---

## Overview

This repository houses two complete, contrasting multi-format design case studies demonstrating how unified design tokens scale across **Design Systems**, **Product UI/UX**, and **Marketing Design**:

1. **Linear (Developer Systems):** Addressed complex, keyboard-driven information density and autonomous AI agent workflows using a calibrated dark-mode surface ladder (`#08090A` to `#1B1C1E`) and tight typographic tracking.
2. **Duolingo (Consumer Gamification):** Engineered high-emotion retention moments (100-Day Streak celebration) using tactile, extruded 3D light-mode components (`#58CC02` Feather Green) and accessible consumer color tokens.

Across both sets, design tokens are strictly locked and reused between foundational specs, core in-app workflows, and social marketing launch creatives.

---

## Live Previews & Project Structure

The project includes an interactive portal (`index.html`) that allows instant preview of all 6 vector-accurate HTML/CSS prototypes:

```
design-systems-portfolio/
│
├── index.html                                        # Interactive Showcase Portal
│
├── 📁 01. Linear Case Study (B2B Developer Tooling)
│   ├── linear_brand_mini_system_board.html           # Piece 1: Design Systems Foundations (1440 × 900)
│   ├── linear_product_ui_workflow_screen.html        # Piece 2: Cycle 42 & AI Agent Triage UI (1440 × 900)
│   └── linear_feature_announcement_marketing_creative.html # Piece 3: Social Launch Card (1200 × 675)
│
└── 📁 02. Duolingo Case Study (Consumer Gamification)
    ├── duolingo_brand_mini_system_board.html         # Piece 1: Gamified System Foundations (1440 × 900)
    ├── duolingo_core_gamification_ui_screen.html     # Piece 2: 100-Day Streak Milestone UI (1440 × 900)
    └── duolingo_feature_announcement_marketing_creative.html # Piece 3: Habit Engine Social Card (1200 × 675)
```

---

## Design System Tokens & Specifications

### Case Study 01: Linear
* **Canvas Void:** `#08090A` (Achromatic near-black canvas)
* **Surface Ladder:** `#0F1011` (Cards) → `#141516` (Nested items) → `#1B1C1E` (Elevated modals)
* **Primary Accent:** `#5E6AD2` (Base) / `#7170FF` (Active hover & agent pulse)
* **Typography:** `Inter` Display & Body (with `-0.035em` display tracking) + `Berkeley Mono` / `SF Mono`
* **Contrast Rating:** Primary text (`#F7F8F8` on `#08090A`) yields **17.8:1** (WCAG AAA).

### Case Study 02: Duolingo
* **Primary Accent:** `#58CC02` (Feather Green) with `#46A302` (4px 3D extrusion shadow boundary)
* **Surfaces:** `#FFFFFF` (Snow cards) and `#F7F7F7` (Polar background)
* **Gamification Accents:** `#FF9600` (Streak Flame), `#FFC800` (Crowns/XP), `#1CB0F6` (Macaw Blue)
* **Typography:** `Fredoka 700` (Headings) + `Nunito 800` (UI / Buttons)
* **Tactile Physics:** Extruded 3D buttons depress 2px on click with 2px active borders.

---

## Local Development & Viewing

To preview the repository locally, spin up any static web server:

```bash
# Using Python
python -m http.server 8080

# Using Node / npx
npx serve .
```

Open `http://localhost:8080` in your browser.

---

## Disclaimer

*All designs in this repository are independent, self-initiated concepts created strictly for educational and job application portfolio demonstration purposes. They are not commissioned, sponsored, endorsed, or affiliated with Linear Orbit, Inc. or Duolingo, Inc.*
