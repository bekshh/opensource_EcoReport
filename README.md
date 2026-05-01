# 🌿 EcoReport

> An open-source platform for citizens to report environmental violations — pinned on a public map for everyone to see and act on.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![DPG Aligned](https://img.shields.io/badge/DPG-Aligned-brightgreen)](https://digitalpublicgoods.net/)
[![SDG 13](https://img.shields.io/badge/SDG-13%20Climate%20Action-3f7e44)](https://sdgs.un.org/goals/goal13)
[![SDG 15](https://img.shields.io/badge/SDG-15%20Life%20on%20Land-56c02b)](https://sdgs.un.org/goals/goal15)

---

## 📌 What is EcoReport?

EcoReport is a free, open-source web application that allows citizens to report environmental violations such as illegal dumping, water contamination, industrial discharge, and air pollution. Reports are visualized on a public map, creating transparency and enabling communities and authorities to take action.

**No registration required. No data sold. No vendor lock-in.**

---

## ❓ Problem & Solution

### The Problem
In many countries, especially in Central Asia, there is no accessible, citizen-friendly tool to document and report environmental violations. Complaints get lost, data is never aggregated, and polluters face no accountability.

### Our Solution
EcoReport provides:
- A simple form to submit reports with type, location, severity, and photos
- A public map showing all active and resolved incidents
- Open data access so NGOs, journalists, and governments can use the information
- Self-hosted option so communities control their own data

---

## 🎯 SDG Alignment

| Goal | Connection |
|------|-----------|
| **SDG 13 — Climate Action** | Documents emissions and environmental violations, contributing to climate accountability |
| **SDG 15 — Life on Land** | Protects ecosystems from illegal dumping and pollution, preserving biodiversity |
| **SDG 3 — Good Health** | Reducing pollutants protects community health |

---

## 🏗️ DPG Justification

EcoReport meets Digital Public Goods criteria:

- ✅ **Open Source** — MIT License, full source on GitHub
- ✅ **Open Data** — All reports are publicly accessible via API
- ✅ **No harmful content** — Focused on environmental protection
- ✅ **Data privacy** — Anonymous reporting, no personal data required
- ✅ **Relevance to SDGs** — Directly addresses SDG 13, 15, and 3

---

## 🚀 How to Use

### Try the Prototype
Open `index.html` in any modern browser. No build step required.

### Run Locally
```bash
git clone https://github.com/your-org/ecoreport.git
cd ecoreport
# Open index.html in browser, or serve with:
npx serve .
```

### Self-Hosted (Coming Soon)
Docker support is planned for v0.2. You will be able to deploy your own instance with:
```bash
docker-compose up
```

---

## 🗂️ Project Structure

```
ecoreport/
├── index.html          # Main web application
├── README.md           # This file
├── LICENSE             # MIT License
├── CONTRIBUTING.md     # How to contribute
├── CODE_OF_CONDUCT.md  # Community standards
├── .github/
│   ├── dependabot.yml  # Automated dependency updates
│   └── ISSUE_TEMPLATE/ # Bug report & feature request templates
├── docs/
│   └── api.md          # API documentation (planned)
└── assets/
    ├── css/            # Stylesheets
    └── js/             # JavaScript modules
```

---

## 🤝 How to Contribute

We welcome contributions from everyone! See [CONTRIBUTING.md](CONTRIBUTING.md) for full details.

**Quick start:**
1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Make your changes and commit: `git commit -m "Add: your feature"`
4. Push to your fork: `git push origin feature/your-feature`
5. Open a Pull Request

**Good first issues:** Look for issues labeled `good first issue` or `help wanted`.

---

## ⚖️ License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

MIT was chosen because it is:
- Permissive — allows free use, modification, and distribution
- Compatible with DPG requirements
- Widely recognized and trusted in the open-source community

---

## 👥 Team Members & Roles

| Name | Role |
|------|------|
| Bexultan | Project Lead, Frontend Development |
| Bexultan | UI/UX Design, Prototyping |
| Bexultan | Documentation, DPG Research |
| Bexultn | Backend Architecture (planned) |

---

## 🤖 AI Usage Disclosure

AI tool (Claude) were used for:
- Creating architecture of project
- README structure and cool features:D
- SWOT analysis brainstorming



---

## 📊 SWOT Analysis

| | Strengths | Weaknesses |
|--|-----------|------------|
| **Internal** | Free, open-source, privacy-respecting, self-hosted | No mobile app yet, no AI analysis, small team |

| | Opportunities | Threats |
|--|---------------|---------|
| **External** | Integration with OpenStreetMap, WHO data, NGO partnerships | Low citizen adoption, platform fatigue, competitors with larger budgets |

---

*Built with 💚 for the planet. Open source forever.*
