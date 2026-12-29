# Pull Request Workflow Guide

This guide walks you through the complete process of submitting a pull request to ImageLab.

## Table of Contents

1. [Before You Start](#before-you-start)
2. [Creating Your Branch](#creating-your-branch)
3. [Making Changes](#making-changes)
4. [Testing Your Changes](#testing-your-changes)
5. [Committing Your Work](#committing-your-work)
6. [Opening a Pull Request](#opening-a-pull-request)
7. [The Review Process](#the-review-process)
8. [After Your PR is Merged](#after-your-pr-is-merged)

---

## Before You Start

### 1. Find or Create an Issue

**Always link your PR to an issue.** If one doesn't exist:
- Create a new issue describing the bug/feature
- Wait for maintainer approval (especially for large features)
- Comment on the issue: "I'd like to work on this"

### 2. Fork and Clone

```bash
# Fork the repo on GitHub first, then:
git clone https://github.com/YOUR_USERNAME/imagelab.git
cd imagelab

# Add upstream remote to stay in sync
git remote add upstream https://github.com/ORIGINAL_OWNER/imagelab.git
```

### 3. Set Up Your Environment

**Frontend:**
```bash
cd imagelab-frontend
cp .env.example .env
npm ci
npm run dev
```

**Backend:**
```bash
cd imagelab-backend
cp .env.example .env
uv sync --extra dev
uv run uvicorn app.main:app --reload --port 4100
```

---

## Creating Your Branch

### Branch Naming Convention

Use descriptive branch names that follow this pattern:

```
<type>/<issue-number>-<short-description>

Examples:
- feat/123-add-histogram-operator
- fix/456-safari-upload-bug
- docs/789-api-documentation
- refactor/101-pipeline-executor
- test/202-macro-validation
```

### Create and Switch to Your Branch

```bash
# Make sure you're on main and up to date
git checkout main
git pull upstream main

# Create your feature branch
git checkout -b feat/123-add-histogram-operator
```

---

## Making Changes

### Code Style Guidelines

**Frontend (TypeScript/React):**
- Use functional components with hooks
- Follow existing naming conventions (camelCase for functions/variables, PascalCase for components)
- Keep components small and focused
- Use TypeScript types (avoid `any`)
- Comment complex logic

**Backend (Python):**
- Follow PEP 8 conventions
- Use type hints for all function parameters and returns
- Keep functions small and single-purpose
- Document operators and complex functions with docstrings

### File Organization

**Adding a new operator:**

1. **Backend** - Create operator class:
```python
# imagelab-backend/app/operators/augmentation/histogram_equalization.py
import cv2
import numpy as np
from app.operators.base import Operator

class HistogramEqualizationOperator(Operator):
    """Applies histogram equalization to enhance contrast."""
    
    def __init__(self, params: dict):
        super().__init__(params)
        self.color_mode = params.get("color_mode", "grayscale")
    
    def compute(self, image: np.ndarray) -> np.ndarray:
        if self.color_mode == "grayscale":
            # Convert to grayscale and equalize
            gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
            return cv2.equalizeHist(gray)
        else:
            # Equalize in YUV color space
            yuv = cv2.cvtColor(image, cv2.COLOR_BGR2YUV)
            yuv[:,:,0] = cv2.equalizeHist(yuv[:,:,0])
            return cv2.cvtColor(yuv, cv2.COLOR_YUV2BGR)
```

2. **Register operator:**
```python
# imagelab-backend/app/operators/registry.py
from app.operators.augmentation.histogram_equalization import HistogramEqualizationOperator

OPERATOR_REGISTRY = {
    # ... existing operators ...
    "augmentation_histogram_equalization": HistogramEqualizationOperator,
}
```

3. **Frontend** - Add Blockly block:
```typescript
// imagelab-frontend/src/blocks/augmentation.ts
Blockly.Blocks['augmentation_histogram_equalization'] = {
  init: function() {
    this.appendDummyInput()
        .appendField('Histogram Equalization')
        .appendField('mode')
        .appendField(new Blockly.FieldDropdown([
          ['Grayscale', 'grayscale'],
          ['Color', 'color']
        ]), 'color_mode');
    this.setPreviousStatement(true, null);
    this.setNextStatement(true, null);
    this.setColour(210);
    this.setTooltip('Enhance image contrast using histogram equalization');
  }
};
```

---

## Testing Your Changes

### Run All Tests

**Frontend:**
```bash
cd imagelab-frontend

# Run unit tests
npm test

# Run tests in watch mode (while developing)
npm run test:watch

# Check linting
npm run lint

# Check formatting
npx prettier --check "src/**/*.{ts,tsx}"

# Build to ensure no TypeScript errors
npm run build
```

**Backend:**
```bash
cd imagelab-backend

# Run all tests
uv run pytest -v

# Run specific test file
uv run pytest tests/test_operators.py -v

# Run with coverage
uv run pytest --cov=app --cov-report=html

# Check linting
uv run ruff check .

# Check formatting
uv run ruff format --check .
```

### Manual Testing Checklist

- [ ] Test your feature/fix in the browser
- [ ] Test on different browsers (Chrome, Firefox, Safari if possible)
- [ ] Test with different image sizes (small, medium, large)
- [ ] Test edge cases (empty inputs, invalid data, etc.)
- [ ] Verify no console errors
- [ ] Check network tab for failed requests
- [ ] Test dark mode (if UI changes)

### Writing New Tests

**Frontend test example:**
```typescript
// imagelab-frontend/src/utils/__tests__/imageData.test.ts
import { describe, it, expect } from 'vitest';
import { dataURLToBlob } from '../imageData';

describe('imageData utils', () => {
  describe('dataURLToBlob', () => {
    it('converts valid data URL to blob', () => {
      const dataURL = 'data:image/png;base64,iVBORw0KGgo=';
      const blob = dataURLToBlob(dataURL);
      
      expect(blob).toBeInstanceOf(Blob);
      expect(blob.type).toBe('image/png');
    });
  });
});
```

**Backend test example:**
```python
# imagelab-backend/tests/operators/test_histogram_equalization.py
import numpy as np
import pytest
from app.operators.augmentation.histogram_equalization import HistogramEqualizationOperator

def test_histogram_equalization_grayscale():
    """Test histogram equalization in grayscale mode."""
    # Create a low-contrast test image
    image = np.ones((100, 100, 3), dtype=np.uint8) * 128
    
    operator = HistogramEqualizationOperator({"color_mode": "grayscale"})
    result = operator.compute(image)
    
    assert result is not None
    assert result.shape[0] == 100
    assert result.shape[1] == 100
```

---

## Committing Your Work

### Commit Message Format

Use [Conventional Commits](https://www.conventionalcommits.org/) format:

```
<type>(<scope>): <short description>

<longer description (optional)>

<footer (optional)>
```

**Types:**
- `feat:` - New feature
- `fix:` - Bug fix
- `docs:` - Documentation changes
- `refactor:` - Code refactoring
- `test:` - Adding/updating tests
- `chore:` - Maintenance tasks
- `perf:` - Performance improvements
- `style:` - Code style changes (formatting, etc.)

**Examples:**

```bash
# Simple fix
git commit -m "fix: resolve Safari image upload issue

Fixes #456"

# Feature with detailed description
git commit -m "feat(operators): add histogram equalization operator

Implements histogram equalization for both grayscale and color images.
Uses YUV color space for color mode to preserve chrominance.

- Added HistogramEqualizationOperator class
- Registered operator in registry
- Added Blockly block definition
- Added tests for both color modes

Fixes #123"

# Multiple commits for complex work
git add imagelab-backend/app/operators/augmentation/histogram_equalization.py
git commit -m "feat(operators): add histogram equalization operator"

git add imagelab-backend/tests/operators/test_histogram_equalization.py
git commit -m "test(operators): add tests for histogram equalization"

git add imagelab-frontend/src/blocks/augmentation.ts
git commit -m "feat(frontend): add histogram equalization block"
```

### Push Your Branch

```bash
# Push to your fork
git push origin feat/123-add-histogram-operator

# If you need to update after review feedback
git add .
git commit -m "refactor: address review feedback"
git push origin feat/123-add-histogram-operator
```

---

## Opening a Pull Request

### 1. Go to GitHub

Navigate to your fork on GitHub. You'll see a banner:
> **feat/123-add-histogram-operator** had recent pushes
> [Compare & pull request]

Click "Compare & pull request"

### 2. Fill Out the PR Template

**Title:**
```
feat: Add histogram equalization operator
```

**Description:** (Use the template)
```markdown
## Description

### What does this PR do?
Adds a new histogram equalization operator to enhance image contrast. Supports both grayscale and color modes.

### Related Issues
Fixes #123

## Type of Change

- [ ] 🐛 Bug fix
- [x] ✨ New feature
- [ ] 💥 Breaking change
- [ ] 📝 Documentation update

## Component(s) Affected

- [x] Frontend (React/Blockly)
- [x] Backend (FastAPI/Python)

## How Has This Been Tested?

**Testing steps:**
1. Uploaded a low-contrast image
2. Added histogram equalization block
3. Tested both grayscale and color modes
4. Verified output is properly equalized

**Test coverage:**
- [x] Existing tests pass
- [x] New unit tests added (backend operator)
- [x] Manual testing performed

**Browsers tested:**
- [x] Chrome
- [x] Firefox
- [x] Safari

## Screenshots

**Before:**
[Upload screenshot of low-contrast image]

**After:**
[Upload screenshot showing enhanced contrast]

## Pre-commit Checklist

- [x] Code follows style guidelines
- [x] Self-reviewed
- [x] Added comments for complex logic
- [x] Updated documentation
- [x] No new warnings
- [x] Tests added and passing

### For Frontend:
- [x] `npm run lint` passes
- [x] `npm test` passes
- [x] `npm run build` succeeds

### For Backend:
- [x] `uv run ruff check .` passes
- [x] `uv run ruff format --check .` passes
- [x] `uv run pytest` passes
```

### 3. Request Reviews (Optional)

If you know who should review, tag them:
```
@maintainer1 @maintainer2 - Ready for review!
```

But usually maintainers are auto-notified.

---

## The Review Process

### What to Expect

1. **Initial Review** (1-3 days)
   - Maintainer will review your code
   - May request changes
   - May approve immediately for simple fixes

2. **Feedback Loop**
   - Address feedback promptly
   - Ask questions if something is unclear
   - Push updates to the same branch

3. **Approval**
   - Once approved, maintainer will merge
   - Your PR will be closed automatically
   - Linked issue will be closed

### Responding to Feedback

**Example review comment:**
> "Could you add a docstring to this function explaining what it does?"

**Good response:**
```
Good catch! Added docstring in commit abc123.
```

Then:
```bash
# Make the change
git add imagelab-backend/app/operators/augmentation/histogram_equalization.py
git commit -m "docs: add docstring to histogram equalization operator"
git push origin feat/123-add-histogram-operator
```

### Keeping Your PR Up to Date

If main branch has moved ahead:

```bash
# Fetch latest changes
git fetch upstream

# Rebase your branch on latest main
git rebase upstream/main

# Force push (since history changed)
git push origin feat/123-add-histogram-operator --force-with-lease
```

### Common Review Feedback

| Feedback | How to Address |
|----------|----------------|
| "Add tests" | Write unit tests covering your changes |
| "Fix linting errors" | Run `npm run lint --fix` or `ruff check --fix .` |
| "Type hints missing" | Add type annotations to function parameters/returns |
| "Breaking change" | Discuss with maintainer, may need deprecation plan |
| "Needs documentation" | Add comments, update README, or add to docs/ |

---

## After Your PR is Merged

### 1. Celebrate! 🎉

You're now an ImageLab contributor!

### 2. Clean Up Your Local Repo

```bash
# Switch back to main
git checkout main

# Pull latest changes (includes your merged PR)
git pull upstream main

# Delete your feature branch (optional)
git branch -d feat/123-add-histogram-operator

# Delete remote branch (optional)
git push origin --delete feat/123-add-histogram-operator
```

### 3. Update Your Fork

```bash
# Keep your fork's main in sync
git push origin main
```

### 4. Find Your Next Issue

Look for more `good first issue` or `help wanted` labels!

---

## Tips for Successful PRs

### Do's ✅

- **Keep PRs small** - Easier to review, faster to merge
- **Write clear commit messages** - Explain the "why", not just "what"
- **Add tests** - Proves your code works
- **Update documentation** - Help future contributors
- **Respond to feedback quickly** - Shows you're engaged
- **Ask questions** - Better to clarify than guess

### Don'ts ❌

- **Don't mix unrelated changes** - One PR = One feature/fix
- **Don't force push after review** - Use `--force-with-lease` only when needed
- **Don't take feedback personally** - It's about the code, not you
- **Don't ghost reviewers** - If you can't continue, say so
- **Don't commit secrets** - No API keys, passwords, tokens
- **Don't ignore failing tests** - Fix them before requesting review

---

## Common Issues and Solutions

### "Merge conflicts detected"

```bash
# Fetch latest main
git fetch upstream

# Rebase on main
git checkout feat/123-your-feature
git rebase upstream/main

# Resolve conflicts in your editor
# Then:
git add .
git rebase --continue

# Force push
git push origin feat/123-your-feature --force-with-lease
```

### "CI checks failing"

1. Check the CI logs on GitHub
2. Run tests locally: `npm test` or `uv run pytest`
3. Fix the issues
4. Commit and push again

### "Requested changes but not sure what to do"

Comment on the PR:
> "@maintainer - Could you clarify what you mean by [specific feedback]? Should I [your interpretation]?"

### "Need to make changes after already committing"

```bash
# Option 1: Add a new commit (preferred)
git add .
git commit -m "refactor: address review feedback"
git push origin feat/123-your-feature

# Option 2: Amend last commit (only if not yet reviewed)
git add .
git commit --amend --no-edit
git push origin feat/123-your-feature --force-with-lease
```

---

## Need Help?

- **Stuck on something?** Comment in your PR
- **Not getting reviews?** Ping maintainers after 7 days
- **Unclear about feedback?** Ask for clarification
- **Want to abandon PR?** That's okay! Comment and close it

## Resources

- [Git Basics](https://git-scm.com/book/en/v2/Getting-Started-Git-Basics)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [How to Write a Git Commit Message](https://chris.beams.io/posts/git-commit/)
- [About Pull Requests](https://docs.github.com/en/pull-requests)

---

**Happy Contributing!** 🚀

If you found this guide helpful, consider improving it by submitting a PR!
