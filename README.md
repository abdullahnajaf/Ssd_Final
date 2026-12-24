# Ssd_Final — Secure Software Development with CI/CD

A secure software development (SSD) project demonstrating how a small Python application can be **built, tested, and deployed through an automated Jenkins CI/CD pipeline**.

The focus of this project is the development process: automated testing before deployment, repeatable builds, and keeping credentials out of the source code.

## 🔐 Security & quality practices demonstrated
- **Automated unit testing** — tests run in the pipeline before the build/deploy stages, so broken code is caught early.
- **No hard-coded secrets** — the Jenkins pipeline references a stored credential (`credentialsId: 'github-token'`) instead of embedding a token in the code.
- **Repeatable, automated process** — every run follows the same clone → install → test → build → deploy steps, reducing manual errors.
- **Minimal dependencies** — the only dependency is `pytest`, keeping the attack surface small.

## 🛠️ Tech stack
- **Python** — application and tests
- **pytest / unittest** — unit testing
- **Jenkins** — CI/CD pipeline (`Jenkinsfile`, Windows agent)
- **Git & GitHub** — version control and source hosting

## 📁 Project structure
```text
Ssd_Final/
├── app.py             # Application code (add function)
├── test_app.py        # Unit tests
├── requirements.txt   # Python dependencies (pytest)
├── Jenkinsfile        # Jenkins CI/CD pipeline definition
├── .gitignore         # Excludes caches, venvs, .env and key files
└── SECURITY.md        # Security policy & vulnerability reporting
```

## ▶️ Run locally
```bash
# Clone the repository
git clone https://github.com/abdullahnajaf/Ssd_Final.git
cd Ssd_Final

# Install dependencies
pip install -r requirements.txt

# Run the tests
pytest test_app.py
```

## 🚀 CI/CD pipeline
The `Jenkinsfile` defines a declarative pipeline with these stages:

| Stage | What it does |
|---|---|
| Clone Repository | Checks out the `main` branch from GitHub using stored Jenkins credentials |
| Install Dependencies | Verifies the Python version and installs packages from `requirements.txt` |
| Run Unit Tests | Runs `pytest test_app.py` |
| Build Application | Copies the application into a `build/` directory |
| Deploy Application | Simulates deployment by copying the build output to `C:\deployment` |

The pipeline reports success or failure at the end of each run.

## 🎯 What I learned
- How to structure a Jenkins declarative pipeline
- How automated tests act as a quality and security gate before deployment
- How to reference credentials securely instead of hard-coding secrets
- How CI/CD makes builds consistent and repeatable

## 🔭 Future improvements
- Add static analysis / SAST (e.g. Bandit) as a pipeline stage
- Add dependency vulnerability scanning
- Enable branch protection and required status checks on `main`

---

Built as part of my secure software development coursework and my journey into cybersecurity. See my profile: [@abdullahnajaf](https://github.com/abdullahnajaf)
