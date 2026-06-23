# Contributing to Project

Thank you for considering contributing to this project! We welcome contributions from the community and appreciate your help in making the project better.

## Table of Contents

- [Getting Started](#getting-started)
- [Development Environment Setup](#development-environment-setup)
- [Coding Standards](#coding-standards)
- [Testing](#testing)
- [Submitting a Pull Request](#submitting-a-pull-request)
- [Code of Conduct](#code-of-conduct)

## Getting Started

1. **Fork the repository** – Click the "Fork" button at the top right of the repository page.
2. **Clone your fork** –
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   cd <repo-name>
   ```
3. **Create a new branch** – Use a descriptive name, e.g., `feature/add-awesome-feature` or `bugfix/fix-typo`.
   ```bash
   git checkout -b your-branch-name
   ```

## Development Environment Setup

### Prerequisites
- **Python** >= 3.9 (or the version specified in `pyproject.toml`/`requirements.txt`).
- **Git** – for version control.
- **Node.js** (if the project includes a frontend) – version specified in `.nvmrc`.
- **Docker** (optional) – for containerised development.

### Installation Steps
1. **Create a virtual environment** (recommended):
   ```bash
   python -m venv .venv
   source .venv/bin/activate   # On Windows use `.venv\Scripts\activate`
   ```
2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   # or, if using Poetry
   poetry install
   ```
3. **Set up pre‑commit hooks** (ensures code style and linting before each commit):
   ```bash
   pip install pre-commit
   pre-commit install
   ```
4. **(Optional) Run the development Docker container**:
   ```bash
   docker compose up -d --build
   ```

## Coding Standards

- Follow **PEP 8** for Python code. Use tools like `flake8` or `ruff` to check style.
- Use **type hints** throughout the codebase.
- Write **docstrings** following the NumPy or Google style.
- Keep line length to **79 characters** (or as configured in `.editorconfig`).
- Run `black` (or the configured formatter) before committing.
- For JavaScript/TypeScript, follow the project's ESLint configuration.

## Testing

- All new features must include **unit tests** and achieve **≥ 80 % coverage**.
- Run tests locally with:
  ```bash
  pytest
  ```
- To check coverage:
  ```bash
  pytest --cov=your_package
  ```
- CI will automatically run the test suite on each PR.

## Submitting a Pull Request

1. **Push your branch** to your fork:
   ```bash
   git push origin your-branch-name
   ```
2. Open a **Pull Request** (PR) on the original repository.
3. Fill out the PR template:
   - **Description** – What does this PR do?
   - **Related Issue** – Link to any issue it resolves.
   - **Testing** – How did you test your changes?
4. Ensure that all **checks pass** (linting, tests, CI).
5. Request reviews from maintainers or the community.
6. Address any review feedback and push additional commits.
7. Once approved, the maintainer will merge the PR.

## Code of Conduct

Please note that this project adheres to a [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code.

---

*Happy coding!*