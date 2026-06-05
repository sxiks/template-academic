# template-academic

> A structured starting point for academic projects, technical assignments, and educational deliverables.
> Designed for SENA formation, self-directed learning, and professional portfolio building.

---

## Purpose

This template provides a standardized structure, documentation framework, and development workflow for academic projects. Instead of wasting time on folder organization, you fork this and start building immediately with professional conventions already in place.

**Use this template when you are:**

- Delivering a programming assignment that requires documentation alongside code
- Starting any project that involves use cases, functional requirements, and working source code
- Building a portfolio project that needs professional folder structure
- Working on a solo or small-team academic deliverable

**Do NOT use this template when you are:**

- Building a REST API → use `template-backend-api`
- Building a frontend single-page application → use `template-frontend-app`
- Building a static website → use `template-static-web`
- Working on a database-only project → use `template-database`

---

## Use Cases

| Scenario | Fit |
|---|---|
| SENA programming assignment with documentation requirement | Ideal |
| Individual technical project in any language | Ideal |
| Portfolio project requiring professional structure | Ideal |
| Small group project (2–4 people) | Good |
| Large team project (5+ contributors) | Consider a more specialized template |
| Pure REST API | Use `template-backend-api` |
| Pure database deliverable | Use `template-database` |

---

## Project Structure

```
template-academic/
├── .github/                        # GitHub automation layer
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug-report.md           # Standardized bug report form
│   │   └── feature-request.md      # Standardized feature request form
│   └── workflows/
│       └── ci.yml                  # Continuous integration: runs tests on every push
├── docs/                           # All project documentation (written BEFORE code)
│   ├── architecture.md             # High-level design decisions and system diagram
│   ├── functional-requirements.md  # What the system must do (user-facing behavior)
│   ├── technical-requirements.md   # How it must perform (constraints, security, performance)
│   └── use-cases.md                # Who uses the system and what they need to accomplish
├── examples/                       # Working demonstrations of this template at 3 complexity levels
│   ├── example-01-basic/           # Minimal: README filled, one src file, no tests
│   ├── example-02-intermediate/    # Full docs, multiple modules, basic test suite
│   └── example-03-advanced/        # Complete: docs, modular src, full tests, CI passing
├── src/                            # All source code lives here
├── tests/                          # All test files — mirrors the structure of src/
├── .gitignore                      # Files and directories excluded from version control
├── CHANGELOG.md                    # Chronological record of all significant changes
├── CONTRIBUTING.md                 # How to add code, write docs, and submit changes
├── LICENSE                         # Project license
└── README.md                       # This file
```

---

## Folder Responsibilities

### `docs/` — Think before you build

Documentation is written **before** code, not after. This is the most important convention in this template. Writing requirements forces you to understand what you're building.

| File | When to write | What it contains |
|---|---|---|
| `docs/functional-requirements.md` | Before any code | Numbered list of behaviors the system must have |
| `docs/use-cases.md` | Before any code | Actors, goals, step-by-step flows, edge cases |
| `docs/technical-requirements.md` | During design | Performance targets, security constraints, environment |
| `docs/architecture.md` | During design | Diagram + narrative of how the system is structured |

### `src/` — Where the work happens

All source code lives here. As the project grows, organize by feature or layer:

```
src/
├── models/       # Data structures and entities
├── services/     # Business logic
├── utils/        # Shared helper functions
└── main.py       # Entry point (or index.js, Main.java, etc.)
```

### `tests/` — Mirrors `src/`

Every module in `src/` gets a corresponding test file in `tests/`. This is not optional — it's the habit that separates professional code from hobby code.

```
src/parser.py          →   tests/test_parser.py
src/services/auth.py   →   tests/services/test_auth.py
```

### `examples/` — Learn by reading

Before starting a new project from this template, read the examples. They show you what a real project looks like at each stage of maturity.

### `.github/` — Automation layer

The CI workflow runs your tests automatically on every push. Issue templates standardize how bugs and features are reported, making collaboration cleaner.

---

## Getting Started

### Prerequisites

- Git installed and configured (`git config --global user.name`, `git config --global user.email`)
- Your language runtime (Python 3.x, Node.js, Java JDK, etc.)
- A GitHub account

### Initialize a new project from this template

```bash
# Clone the template locally
git clone https://github.com/sxiks/template-academic.git my-project-name
cd my-project-name

# Disconnect from the template's remote
git remote remove origin

# Connect to your new repository
git remote add origin https://github.com/sxiks/my-project-name.git

# Push your initial structure
git add .
git commit -m "init: initialize project from template-academic"
git push -u origin main
```

### First steps after cloning

1. **Update this README** — replace every bracket placeholder with your project's actual content.
2. **Write requirements first** — open `docs/functional-requirements.md` and list what your system must do.
3. **Define your actors** — open `docs/use-cases.md` and identify who will use the system.
4. **Design the architecture** — sketch your system in `docs/architecture.md` before touching `src/`.
5. **Start coding** — create your entry point in `src/`.
6. **Write your first test** — create a test file in `tests/` as soon as you have one working function.

---

## Examples

### `example-01-basic` — Beginner

**What it demonstrates:** A project in its earliest stage. The README and docs are filled with real content. A single source file exists in `src/`. No tests yet.

**When to reference it:** When you are starting your very first project from this template and need to see what "filled in" looks like.

---

### `example-02-intermediate` — Intermediate

**What it demonstrates:** A project mid-development. All four `docs/` files are written. `src/` has multiple modules with clear separation of concerns. A basic test suite covers the most important functions.

**When to reference it:** When you have more than one source module and need to see how to organize them cleanly.

---

### `example-03-advanced` — Advanced

**What it demonstrates:** A complete, submission-ready project. Full documentation, modular `src/` with proper layer separation, comprehensive test suite, CI pipeline passing on GitHub Actions.

**When to reference it:** Before a major assignment submission, a SENA evaluation, or adding a project to your portfolio.

---

## Development Workflow

### Branch naming convention

```
main         ← stable, always working — never commit directly here
develop      ← integration branch — merge features here first
feature/*    ← new functionality   (e.g., feature/user-authentication)
fix/*        ← bug corrections     (e.g., fix/input-validation-error)
docs/*       ← documentation only  (e.g., docs/update-architecture-diagram)
```

### Commit message convention

Use the **Conventional Commits** format: `type: short imperative description`

```
feat: add user registration with email validation
fix: correct off-by-one error in date parser
docs: update use-cases with admin actor flow
test: add unit tests for authentication service
refactor: extract file reading logic to separate module
chore: update .gitignore for Python virtual environment
```

**Available types:** `feat` · `fix` · `docs` · `test` · `refactor` · `chore` · `style`

### Standard development cycle

```bash
# 1. Start from an up-to-date develop branch
git checkout develop
git pull origin develop

# 2. Create a focused feature branch
git checkout -b feature/my-feature-name

# 3. Work in small, logical commits
git add src/my_module.py
git commit -m "feat: add input validation to registration module"

# 4. Push and open a Pull Request → develop
git push origin feature/my-feature-name
# Then open PR on GitHub: feature/my-feature-name → develop
```

---

## Best Practices

### Documentation

- Write `docs/functional-requirements.md` **before writing any code** — not after delivery.
- Update `docs/` whenever requirements change. A stale document is worse than no document.
- Every public function must have a docstring or JSDoc comment before you move to the next one.

### Testing

- Create the test file for a module **the same day** you create the module.
- Keep `tests/` structurally mirrored to `src/`.
- Run your full test suite locally before every commit — don't let CI be your first test run.
- Aim for at least one test per public function; three is better (happy path, edge case, error case).

### Git

- Commit after every working, meaningful change — not at end of day with everything bundled.
- Never commit directly to `main`.
- Keep pull request descriptions short but informative: what changed and why.

### Code quality

- Follow your language's official style guide (PEP 8 for Python, Airbnb Guide for JavaScript).
- One responsibility per module. If a file grows beyond 200–250 lines, consider splitting it.
- No magic numbers — use named constants.

---

## Scaling Guidelines

| When your project grows with... | Do this |
|---|---|
| More contributors | Expand `CONTRIBUTING.md`; enable branch protection in GitHub Settings |
| More source modules | Add subdirectories inside `src/` (`src/auth/`, `src/database/`, etc.) |
| Environment configuration | Add a `config/` directory and a `.env.example` file |
| External dependencies | Add `requirements.txt` (Python), `package.json` (Node.js), or equivalent |
| Database needs | Add a `data/` or `db/` directory; reference `template-database` for patterns |
| API surface | Consider migrating to `template-backend-api` |
| Automated deployment | Expand `.github/workflows/` with a `cd.yml` deployment pipeline |

---

## Customization Guide

**Add a new documentation file:**

```bash
touch docs/my-new-section.md
# Reference it in docs/architecture.md
# Add a link in this README under the relevant section
```

**Add a new source module:**

```bash
touch src/my_module.py
touch tests/test_my_module.py
# Update "Project Structure" in this README
```

**Enable CI for your language:**

Open `.github/workflows/ci.yml` and configure your test runner:

```yaml
# Python example
- name: Run tests
  run: python -m pytest tests/

# Node.js example
- name: Run tests
  run: npm test

# Java example
- name: Run tests
  run: mvn test
```

---

## Roadmap

- [ ] Create language-specific variants: `template-academic-python`, `template-academic-javascript`
- [ ] Add `config/` directory with `.env.example` template
- [ ] Add Docker support (`Dockerfile`, `.dockerignore`)
- [ ] Add GitHub Action for automated README link validation
- [ ] Create SENA-specific documentation templates aligned with evaluation criteria

---

## References

- [Conventional Commits Specification](https://www.conventionalcommits.org/)
- [Git Flow Branching Model](https://nvie.com/posts/a-successful-git-branching-model/)
- [PEP 8 – Python Style Guide](https://peps.python.org/pep-0008/)
- [GitHub Docs – Creating a Template Repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-template-repository)
- [GitHub Docs – GitHub Actions](https://docs.github.com/en/actions)
- [Write Good Commits – Chris Beams](https://cbea.ms/git-commit/)

---

*Template maintained by Sxik · Part of the proyectos_sena ecosystem.*