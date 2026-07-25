# devops-project3
# DevOps Project 3 — CI/CD Pipeline Basics

![CI Pipeline](https://github.com/codewithbilal0/devops-project3/actions/workflows/ci.yml/badge.svg)

A simple Python project demonstrating a working **CI/CD pipeline** built with **GitHub Actions**. Every time code is pushed to `main`, the pipeline automatically builds the project and runs automated tests — no manual steps required.

## 📌 What This Project Does

This repo contains a small Python app with two functions (`add` and `multiply`), along with automated tests to verify they work correctly. The real focus of this project isn't the app itself — it's the **automation pipeline** wrapped around it.

## ⚙️ What Happens on Every Push

```
git push  →  GitHub Actions triggers  →  Install dependencies  →  Run tests  →  ✅ Pass / ❌ Fail
```

1. **Checkout** — GitHub pulls the latest code onto a fresh virtual machine
2. **Setup** — Installs Python 3.11
3. **Install** — Installs `pytest` for testing
4. **Test** — Runs all tests in `test_app.py`
5. **Result** — Green checkmark if all tests pass, red X if anything breaks

## 📂 Project Structure

```
devops-project3/
├── app.py                        # Core application logic
├── test_app.py                   # Automated tests
├── .github/
│   └── workflows/
│       └── ci.yml                # CI/CD pipeline configuration
└── README.md
```

## 🛠️ Tech Used

- **Python 3.11**
- **pytest** for testing
- **GitHub Actions** for CI/CD automation

## 🎯 Key Concept Demonstrated

**Continuous Integration (CI):** Automatically verifying that new code doesn't break existing functionality — without a human needing to manually run tests every time.

## 🚀 Run It Locally

```bash
git clone https://github.com/codewithbilal0/devops-project3.git
cd devops-project3
pip install pytest
pytest test_app.py -v
```

---

Built as part of the **DevOps Industrial Training Kit** — DecodeLabs, Batch 2026.
