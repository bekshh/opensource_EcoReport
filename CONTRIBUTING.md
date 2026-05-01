# Contributing to EcoReport 🌿

Thank you for your interest in contributing to EcoReport! Every contribution — big or small — helps protect our planet.

---

## 📋 Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How Can I Contribute?](#how-can-i-contribute)
- [Development Workflow](#development-workflow)
- [Commit Message Guidelines](#commit-message-guidelines)
- [Pull Request Process](#pull-request-process)

---

## 🤝 Code of Conduct

By participating in this project, you agree to our [Code of Conduct](CODE_OF_CONDUCT.md). Please be respectful and constructive.

---

## 💡 How Can I Contribute?

### 🐛 Reporting Bugs
- Check if the issue already exists in [GitHub Issues](../../issues)
- Use the Bug Report template
- Include steps to reproduce, expected vs actual behavior, and screenshots if possible

### ✨ Suggesting Features
- Open a Feature Request issue
- Explain the problem your idea solves
- Connect it to SDG relevance if applicable

### 💻 Code Contributions
- Frontend improvements (HTML/CSS/JS)
- Map functionality
- API integration
- Documentation

### 🌍 Translations
- Help translate the interface into local languages
- Create a folder `locales/[lang-code]/` with translated strings

---

## 🔧 Development Workflow

```bash
# 1. Fork the repository on GitHub

# 2. Clone your fork
git clone https://github.com/YOUR-USERNAME/ecoreport.git
cd ecoreport

# 3. Create a branch
git checkout -b feature/your-feature-name
# or
git checkout -b fix/bug-description

# 4. Make your changes

# 5. Test in browser
open index.html

# 6. Commit your changes
git add .
git commit -m "feat: add map filter by violation type"

# 7. Push to your fork
git push origin feature/your-feature-name

# 8. Open a Pull Request on GitHub
```

---

## 📝 Commit Message Guidelines

We follow the **Conventional Commits** format:

```
type: short description

[optional body]
[optional footer]
```

**Types:**
- `feat` — new feature
- `fix` — bug fix
- `docs` — documentation only
- `style` — formatting, no logic change
- `refactor` — code restructure
- `test` — adding tests
- `chore` — build tools, dependencies

**Examples:**
```
feat: add photo upload to report form
fix: map pins not showing on mobile
docs: update installation instructions
```

---

## ✅ Pull Request Process

1. Ensure your PR has a clear title and description
2. Link to the related issue: `Closes #123`
3. At least one maintainer must approve before merging
4. All CI checks must pass
5. Keep PRs focused — one feature or fix per PR

---

## 🏷️ Issue Labels

| Label | Description |
|-------|-------------|
| `good first issue` | Great for newcomers |
| `help wanted` | Extra attention needed |
| `bug` | Something is broken |
| `enhancement` | New feature request |
| `documentation` | Docs improvement |
| `sdg-alignment` | Related to SDG goals |

---

*Thank you for helping EcoReport grow. Together we make a difference. 🌍*
