# Quick Start: Contributing to ImageLab

**New to open source? Start here!** This is a condensed guide to get you contributing fast.

## 🚀 5-Minute Setup

```bash
# 1. Fork the repo on GitHub (click Fork button)

# 2. Clone YOUR fork
git clone https://github.com/YOUR_USERNAME/imagelab.git
cd imagelab

# 3. Set up frontend (if working on UI)
cd imagelab-frontend
cp .env.example .env
npm ci
npm run dev  # Runs on http://localhost:3100

# 4. Set up backend (if working on API/operators)
cd ../imagelab-backend
cp .env.example .env
uv sync --extra dev
uv run uvicorn app.main:app --reload --port 4100  # Runs on http://localhost:4100
```

## 🎯 Find Something to Work On

**Option 1: Browse existing issues**
- Go to: https://github.com/OWNER/imagelab/issues
- Filter by label: `good first issue`
- Comment: "I'd like to work on this!"

**Option 2: Create your own issue**
- Found a bug? [Create a bug report](.github/ISSUE_TEMPLATE/bug_report.md)
- Have an idea? [Create a feature request](.github/ISSUE_TEMPLATE/feature_request.md)

## 💻 Make Your Changes

```bash
# 1. Create a branch (from main)
git checkout -b feat/issue-123-your-feature

# 2. Make your changes
# ... edit files ...

# 3. Test your changes
# Frontend:
cd imagelab-frontend && npm test && npm run lint

# Backend:
cd imagelab-backend && uv run pytest && uv run ruff check .

# 4. Commit with clear message
git add .
git commit -m "feat: add histogram equalization operator

Fixes #123"

# 5. Push to YOUR fork
git push origin feat/issue-123-your-feature
```

## 📤 Submit Your Pull Request

1. **Go to GitHub** - You'll see: "Compare & pull request" button
2. **Fill out the template** - Describe what you did, link the issue
3. **Wait for review** - Maintainers typically respond within 1-3 days
4. **Address feedback** - Make changes if requested
5. **Get merged!** 🎉

## 📋 Pre-Submit Checklist

Before opening your PR, verify:

- [ ] Tests pass locally
- [ ] Linting passes (no errors)
- [ ] Code follows project style
- [ ] Added tests for new features
- [ ] Updated documentation if needed
- [ ] Commit messages are clear
- [ ] PR links to an issue (`Fixes #123`)

## 🛠️ Common Commands

### Frontend
```bash
npm run dev          # Start dev server
npm test             # Run tests
npm run test:watch   # Run tests in watch mode
npm run lint         # Check for linting errors
npm run build        # Build for production
```

### Backend
```bash
uv run uvicorn app.main:app --reload --port 4100  # Start dev server
uv run pytest -v                                   # Run all tests
uv run pytest tests/test_file.py                   # Run specific test
uv run ruff check .                                # Lint
uv run ruff check --fix .                          # Auto-fix linting
uv run ruff format .                               # Format code
```

## 📝 Commit Message Format

Use this format:

```
<type>: <short description>

<longer description (optional)>

Fixes #<issue-number>
```

**Types:**
- `feat:` - New feature
- `fix:` - Bug fix
- `docs:` - Documentation
- `test:` - Adding tests
- `refactor:` - Code cleanup

**Examples:**
```bash
git commit -m "feat: add blur operator"
git commit -m "fix: resolve Safari upload issue

Fixes #456"
git commit -m "docs: update API documentation"
git commit -m "test: add tests for macro validation"
```

## 🔍 Project Structure Quick Reference

```
imagelab/
├── imagelab-frontend/          # React + Blockly UI
│   ├── src/
│   │   ├── components/         # UI components
│   │   ├── blocks/             # Blockly block definitions
│   │   ├── api/                # API client functions
│   │   ├── hooks/              # React hooks
│   │   ├── store/              # Zustand state management
│   │   └── utils/              # Helper functions
│   └── tests/
│
├── imagelab-backend/           # Python FastAPI
│   ├── app/
│   │   ├── routers/            # API endpoints
│   │   ├── operators/          # Image processing operators
│   │   ├── services/           # Business logic
│   │   ├── models/             # Pydantic schemas
│   │   └── utils/              # Helper functions
│   └── tests/
│
└── docs/                       # Jekyll documentation site
```

## 🎨 Adding a New Operator (Common Task)

**Backend (Python):**
```python
# imagelab-backend/app/operators/basic/my_operator.py
import cv2
import numpy as np
from app.operators.base import Operator

class MyOperator(Operator):
    def __init__(self, params: dict):
        super().__init__(params)
        self.param_value = params.get("param_name", default)
    
    def compute(self, image: np.ndarray) -> np.ndarray:
        # Your OpenCV logic here
        result = cv2.someFunction(image, self.param_value)
        return result
```

**Register it:**
```python
# imagelab-backend/app/operators/registry.py
from app.operators.basic.my_operator import MyOperator

OPERATOR_REGISTRY = {
    # ... existing ...
    "basic_my_operator": MyOperator,
}
```

**Frontend (TypeScript):**
```typescript
// imagelab-frontend/src/blocks/basic.ts
Blockly.Blocks['basic_my_operator'] = {
  init: function() {
    this.appendDummyInput()
        .appendField('My Operator')
        .appendField('param')
        .appendField(new Blockly.FieldNumber(5), 'param_name');
    this.setPreviousStatement(true, null);
    this.setNextStatement(true, null);
    this.setColour(160);
    this.setTooltip('Does something cool');
  }
};
```

**Add tests:**
```python
# imagelab-backend/tests/operators/test_my_operator.py
import numpy as np
from app.operators.basic.my_operator import MyOperator

def test_my_operator():
    image = np.zeros((100, 100, 3), dtype=np.uint8)
    operator = MyOperator({"param_name": 5})
    result = operator.compute(image)
    
    assert result is not None
    assert result.shape == image.shape
```

## ❓ Common Questions

**Q: How long until my PR is reviewed?**  
A: Usually 1-3 days. If no response after 7 days, ping maintainers.

**Q: Can I work on multiple issues?**  
A: Yes! But finish one before starting another.

**Q: I made a mistake in my PR. What now?**  
A: No problem! Just push more commits to fix it.

**Q: What if I can't finish my PR?**  
A: Comment on the PR that you're stepping away. Someone else can take over.

**Q: Do I need to know both frontend and backend?**  
A: No! Pick one. Many issues are frontend-only or backend-only.

**Q: How do I tag maintainers?**  
A: Use `@username` in comments. But only for urgent issues - maintainers watch all activity.

## 🆘 Getting Help

**Stuck? Here's what to do:**

1. **Check existing issues/PRs** - Someone may have solved it already
2. **Comment on your PR/issue** - Ask specific questions
3. **Tag maintainers** - For urgent problems (after 7 days with no response)
4. **Be patient** - Maintainers are volunteers or busy humans

## 🏆 After Your First PR

Congratulations! You're now a contributor! 🎉

**What's next?**
1. Find another issue to work on
2. Help review other people's PRs
3. Improve documentation
4. Share ImageLab with others

## 📚 Detailed Guides

Need more details? Check out:
- [Full Contributing Guide](../CONTRIBUTING.md)
- [PR Workflow Guide](PR_WORKFLOW_GUIDE.md)
- [Creating Issues Guide](CREATING_ISSUES_GUIDE.md)
- [Sample Issues](SAMPLE_ISSUES.md)

---

**Welcome to the ImageLab community!** 🚀

We're excited to have you here. Don't be afraid to ask questions and make mistakes - that's how we all learn!

*Last updated: 2024*
