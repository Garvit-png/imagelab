# Contributing to ImageLab

Thank you for your interest in contributing to ImageLab! This guide will help you get started.

## Getting Started

1. **Fork** the repository on GitHub.
2. **Clone** your fork locally:
   ```bash
   git clone https://github.com/<your-username>/imagelab.git
   cd imagelab
   ```
3. **Create a branch** for your work:
   ```bash
   git checkout -b feature/your-feature-name
   ```

## Development Setup

ImageLab has two sub-projects. Depending on what you are working on, you may need to set up one or both of them.

### Frontend

The React + Vite frontend.

```bash
cd imagelab-frontend
cp .env.example .env
npm ci
npm run dev
```

The frontend development server runs on port **3100**.

### Backend

The Python FastAPI backend that provides image processing services.

```bash
cd imagelab-backend
cp .env.example .env
uv sync --extra dev
uv run uvicorn app.main:app --reload --port 4100
```

The backend API runs on port **4100**. Run backend commands from `imagelab-backend/`: the Alembic configuration and batch job directory are resolved relative to that directory.

## Development Workflow

### Making Changes

1. **Make your changes** in the appropriate sub-project (frontend/backend)
2. **Test your changes** thoroughly with both unit tests and manual testing
3. **Lint your code** to ensure it follows the project style guidelines
4. **Write clear commit messages** following conventional commits format:
   - `feat: add new blur operator`
   - `fix: resolve image upload error on Safari`
   - `docs: update API documentation`
   - `refactor: simplify pipeline executor logic`
   - `test: add tests for macro functionality`

### Submitting a Pull Request

1. **Push your branch** to your fork:
   ```bash
   git push origin feature/your-feature-name
   ```

2. **Open a Pull Request** against the `main` branch on GitHub

3. **Fill out the PR template** completely:
   - Describe what your PR does
   - Link related issues using `Fixes #123` or `Closes #456`
   - Add screenshots for UI changes
   - Confirm all checklist items

4. **Tag maintainers** (if needed) for review - maintainers will typically review within a few days

5. **Address feedback** from reviewers promptly

6. Once approved, a maintainer will **merge your PR**

### Pre-Commit Checklist

Before pushing your changes, run:

```bash
# Frontend
cd imagelab-frontend
npm run lint
npx prettier --check "src/**/*.{ts,tsx,js,jsx,json,css}"
npm test

# Backend
cd imagelab-backend
uv run ruff check .
uv run ruff format --check .
uv run pytest
```

## Code Style

- **JavaScript/TypeScript:** We use ESLint and Prettier for linting and formatting. Run `npm run lint` where available to check your code.
- **Testing:** The frontend uses Vitest for unit testing (`imagelab-frontend/`); the backend uses pytest (`imagelab-backend/`).
- **Python:** Follow PEP 8 conventions for backend code.

## Community Guidelines

We are committed to providing a welcoming and inclusive environment for all contributors. Please:

- Be respectful and considerate in all interactions
- Provide constructive feedback
- Focus on what is best for the community and the project
- Show empathy towards other community members

## Reporting Bugs / Requesting Features

We use GitHub issue templates to track bugs and feature requests. When opening a new issue, please select the appropriate template:

- **Bug Report** -- for reporting bugs or unexpected behavior
- **Feature Request** -- for suggesting new features or improvements

Fill out the template as completely as possible to help us understand and address the issue.

### Creating Issues

Before creating a new issue:

1. **Search existing issues** to avoid duplicates
2. **Choose the right template** (Bug Report or Feature Request)
3. **Provide clear details**:
   - For bugs: steps to reproduce, expected vs actual behavior, screenshots if applicable
   - For features: use case, proposed solution, and any alternatives considered
4. **Add appropriate labels** to help categorize the issue:
   - `bug` -- Something isn't working
   - `feature` -- New feature or request
   - `enhancement` -- Improvement to existing functionality
   - `documentation` -- Documentation improvements
   - `good first issue` -- Good for newcomers
   - `help wanted` -- Extra attention is needed
   - `frontend` -- Frontend-related changes
   - `backend` -- Backend-related changes

### Tagging Maintainers

For urgent issues or when you need maintainer input, you can tag the maintainers using `@username` in your issue or pull request. However, please use this sparingly and only when necessary:

- **Critical bugs** affecting production or causing data loss
- **Security vulnerabilities** (please also email directly for sensitive issues)
- **Pull requests ready for review** that have been open for more than a week
- **Clarification needed** on project direction or architecture decisions

The maintainers monitor all issues and pull requests regularly, so most of the time tagging is not necessary.

## Finding Issues to Work On

### Good First Issues

Look for issues labeled `good first issue` - these are specifically curated for newcomers and typically involve:
- Documentation improvements
- Adding test coverage
- Small bug fixes
- UI/UX enhancements

### Help Wanted

Issues labeled `help wanted` are ready to be worked on and the maintainers would appreciate community contributions.

### Before Starting Work

1. **Comment on the issue** to let others know you're working on it
2. **Ask questions** if anything is unclear
3. **Wait for confirmation** from maintainers on larger features to ensure it aligns with project goals

## Example Contribution Flow

Here's a complete example of contributing a bug fix:

```bash
# 1. Fork and clone the repo
git clone https://github.com/<your-username>/imagelab.git
cd imagelab

# 2. Create a branch
git checkout -b fix/image-preview-safari-issue

# 3. Make your changes
# ... edit files ...

# 4. Test your changes
cd imagelab-frontend
npm test
npm run lint

# 5. Commit with clear message
git add .
git commit -m "fix: resolve image preview rendering issue on Safari"

# 6. Push to your fork
git push origin fix/image-preview-safari-issue

# 7. Open a PR on GitHub
# - Fill out the PR template
# - Link the related issue: "Fixes #123"
# - Tag maintainers if needed
```

## Getting Help

If you need help:
- **Check existing issues** and PR discussions
- **Ask in the issue** you're working on
- **Tag maintainers** for guidance on complex problems
- **Be patient** - maintainers review contributions regularly

## Recognition

All contributors will be recognized in our project. Significant contributions may result in being added as a project collaborator with triage permissions.

## License

By contributing to ImageLab, you agree that your contributions will be licensed under the [Apache License 2.0](LICENSE).