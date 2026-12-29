## Description

<!-- Provide a brief summary of your changes -->

### What does this PR do?
<!-- Explain what changes you made and why -->

### Related Issues
<!-- Link related issues using keywords -->
Fixes #(issue number)
Closes #(issue number)
Relates to #(issue number)

## Type of Change

Please check the type of change your PR introduces:

- [ ] 🐛 Bug fix (non-breaking change which fixes an issue)
- [ ] ✨ New feature (non-breaking change which adds functionality)
- [ ] 💥 Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] 📝 Documentation update (improvements or additions to documentation)
- [ ] ♻️ Refactoring (code improvements without functional changes)
- [ ] 🧪 Test coverage (adding or improving tests)
- [ ] 🎨 UI/UX improvement

## Component(s) Affected

- [ ] Frontend (React/Blockly)
- [ ] Backend (FastAPI/Python)
- [ ] Documentation
- [ ] CI/CD
- [ ] Other: <!-- specify -->

## How Has This Been Tested?

Please describe the tests you ran to verify your changes:

**Testing steps:**
1. 
2. 
3. 

**Test coverage:**
- [ ] Existing tests pass (`npm test` / `uv run pytest`)
- [ ] New unit tests added
- [ ] Integration tests added
- [ ] Manual testing performed

**Browsers tested (for frontend changes):**
- [ ] Chrome
- [ ] Firefox
- [ ] Safari
- [ ] Edge

## Screenshots/Videos (if applicable)

<!-- Add screenshots or screen recordings for UI changes -->

**Before:**


**After:**


## Pre-commit Checklist

Please confirm you have completed the following:

- [ ] My code follows the project's style guidelines (linting passed)
- [ ] I have performed a self-review of my own code
- [ ] I have commented my code, particularly in hard-to-understand areas
- [ ] I have made corresponding changes to the documentation
- [ ] My changes generate no new warnings or errors
- [ ] I have added tests that prove my fix is effective or that my feature works
- [ ] New and existing unit tests pass locally with my changes
- [ ] Any dependent changes have been merged and published

### For Frontend changes:
- [ ] `npm run lint` passes
- [ ] `npm run test` passes
- [ ] `npm run build` succeeds

### For Backend changes:
- [ ] `uv run ruff check .` passes
- [ ] `uv run ruff format --check .` passes
- [ ] `uv run pytest` passes

## Additional Notes

<!-- Any additional information that reviewers should know -->

---
**Maintainer notes:** 
<!-- This section is for maintainers - contributors can leave it empty -->
- [ ] Ready to merge
- [ ] Needs discussion
- [ ] Requires breaking change announcement
