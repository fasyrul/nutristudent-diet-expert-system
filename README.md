<div align="center">

# 🥗 NutriStudent — Rule-Based Diet Expert System

[![React](https://img.shields.io/badge/React%2019-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev)
[![TailwindCSS](https://img.shields.io/badge/TailwindCSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com)
[![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

*Intelligent rule-based dietary planning web app built for university students.*

</div>

## 🧠 Overview

**NutriStudent** is a forward-chaining **rule-based expert system** designed to recommend realistic meal and diet plans tailored to university student life. Rather than using generic calorie calculators, it evaluates lifestyle constraints — BMI category, fitness goal, budget level, cooking facility access (`No Kitchen`, `Shared Kitchen`, `Full Kitchen`), stress level, exercise frequency, dietary restrictions, and health conditions — through a structured, auditable **150+ IF-THEN rule base**.

## ✨ Features

- **Automated Rule Generation & Pruning (`src/rules/`):**
  - Programmatically builds prioritized IF-THEN rules (`generator.js`) and prunes redundant/no-op rules (`rules.generated.pruned.js`).
  - Includes rule-dependency and coverage analysis scripts (`scripts/analyze_rules.cjs`, `src/rules/reports/dependency_report.json`) plus human-readable `IF ... THEN ...` exports (`all_rules_if_then.txt`).
- **Personalized Diet Assessment:** Captures BMI, goals (`Lose`, `Maintain`, `Gain`), budget, kitchen access, dietary restrictions (`Vegan`, `Vegetarian`, `Allergy`), and health advisories (`High BP`, `High Cholesterol`).
- **Admin & Data Collection Tools:** Stores session history locally, supports CSV import (`test_import.csv`) and one-click CSV dataset export for evaluation.

## 🚀 Run Locally

**Prerequisites:** Node.js 18+

```bash
# 1. Install dependencies
npm install

# 2. (Optional) Configure environment variables for AI recipe features
cp .env.example .env

# 3. Start the development server
npm run dev
```

## 📁 Project Structure

```text
├── src/
│   ├── App.jsx                        # Main interactive UI, inference flow & admin panel
│   └── rules/
│       ├── generator.js               # Rule generator with human-readable condition formatter
│       ├── rules.generated.pruned.js  # Pruned production rule set
│       ├── all_rules_if_then.txt      # Exported human-readable IF-THEN rules
│       └── reports/                   # Dependency & redundancy analysis reports
└── scripts/
    ├── analyze_rules.cjs              # Rule dependency analyzer
    ├── generate_rule_list.cjs         # Rule builder CLI
    └── format_rules_to_if_then.cjs    # Human-readable rule exporter
```
