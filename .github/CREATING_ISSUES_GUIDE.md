# Guide to Creating Issues in ImageLab

This guide helps you create effective issues that will get attention and be resolved quickly.

## Before Creating an Issue

1. **Search existing issues** to avoid duplicates
2. **Check if it's already fixed** in the main branch
3. **Gather all necessary information** (steps to reproduce, screenshots, environment details)

## Types of Issues You Can Create

### 1. Bug Reports

**When to use:** Something is broken or not working as expected.

**Example:**
```
Title: [Bug] Image preview not updating after pipeline execution

Body:
## Describe the bug
After clicking "Run Pipeline", the image preview shows the loading spinner but never updates with the processed image.

## To Reproduce
1. Open ImageLab frontend
2. Upload an image (JPG, 2MB)
3. Add a "Gaussian Blur" block with radius=5
4. Click "Run Pipeline"
5. Observe that spinner keeps spinning

## Expected behavior
The preview should show the blurred image within 2-3 seconds.

## Actual behavior
The loading spinner never stops, and the image doesn't update.

## Environment
- OS: macOS 14.2
- Browser: Chrome 120.0.6099.129
- Frontend: Running locally on port 3100
- Backend: Running locally on port 4100
- Node.js: v18.19.0
- Python: 3.12.1

## Console Errors
```
Failed to load resource: net::ERR_CONNECTION_REFUSED
POST http://localhost:4100/api/v1/pipeline/executions 500 (Internal Server Error)
```

## Additional context
This started happening after updating opencv-python from 4.8 to 4.9.

Labels: bug, frontend, backend
```

### 2. Feature Requests

**When to use:** You want a new capability or improvement.

**Example:**
```
Title: [Feature] Add histogram equalization operator

Body:
## Is your feature request related to a problem?
When working with low-contrast images, it's difficult to see details. Currently, there's no built-in way to enhance contrast using histogram equalization.

## Describe the solution you'd like
Add a new operator under the "Augmentation" or "Transformation" category called "Histogram Equalization" that applies OpenCV's cv2.equalizeHist() function.

## Which component does this affect?
- [x] Backend (FastAPI/Python)
- [x] Frontend (React/Blockly UI)
- [ ] Documentation

## Use case
This would be useful for:
- Enhancing medical images (X-rays, CT scans)
- Improving visibility in low-light photos
- Preprocessing images before detection/recognition

## Implementation suggestions
Backend:
- Create `HistogramEqualizationOperator` in `app/operators/augmentation/`
- Support both grayscale and color (convert to YUV, equalize Y channel, convert back)

Frontend:
- Add block definition in `src/blocks/augmentation.ts`
- Add color space parameter (dropdown: "grayscale" or "color")

## Additional context
OpenCV docs: https://docs.opencv.org/4.x/d5/daf/tutorial_py_histogram_equalization.html

Labels: enhancement, feature, frontend, backend, good first issue
```

### 3. Documentation Improvements

**Example:**
```
Title: [Docs] Add API rate limiting documentation

Body:
The backend implements rate limiting on the `/api/share/` endpoints, but this isn't documented anywhere. Users should know:
- What the limits are (requests per minute)
- What happens when exceeded
- How to handle 429 responses

Suggested location: Create a new "API Reference" section in the main docs/ site.

Labels: documentation, good first issue
```

### 4. Good First Issues (For Maintainers)

**Example:**
```
Title: [Good First Issue] Add tests for macro validation

Body:
## Description
The macro validation logic in `imagelab-frontend/src/utils/macro.ts` has several utility functions that don't have test coverage:
- `isMacroBlock()`
- `extractMacroGraph()`
- `validateMacroConnections()`

## Task
Write Vitest tests for these functions in `imagelab-frontend/src/utils/__tests__/macro.test.ts`

## Acceptance Criteria
- [ ] Test coverage for all three functions
- [ ] Happy path and edge cases covered
- [ ] Tests pass locally with `npm test`

## Resources
- Existing test example: `src/utils/__tests__/imageData.test.ts`
- Vitest docs: https://vitest.dev/

## Estimated Effort
Small (1-2 hours)

Labels: good first issue, testing, frontend, help wanted
```

## Labeling Your Issues

Apply appropriate labels to help categorize:

| Label | When to Use |
|-------|-------------|
| `bug` | Something is broken |
| `enhancement` | Improvement to existing feature |
| `feature` | Brand new feature |
| `documentation` | Docs updates |
| `frontend` | Affects React/Blockly UI |
| `backend` | Affects FastAPI/Python |
| `good first issue` | Easy for newcomers |
| `help wanted` | Maintainers need community help |

## Tagging Maintainers

Only tag maintainers (@username) if:
- It's a **critical bug** (security, data loss, production down)
- Your **PR has been open for 7+ days** without review
- You need **architectural guidance** before starting work

For regular issues, maintainers monitor everything and will respond within a few days.

## Example Workflow

Here's a complete contribution flow:

```bash
# Step 1: Find or create an issue
# Browse issues at: https://github.com/your-org/imagelab/issues
# Look for "good first issue" label

# Step 2: Comment to claim it
# "I'd like to work on this! I'll submit a PR by Friday."

# Step 3: Fork and clone
git clone https://github.com/YOUR_USERNAME/imagelab.git
cd imagelab

# Step 4: Create branch (name it after the issue)
git checkout -b fix/issue-123-preview-update

# Step 5: Make changes and test
cd imagelab-frontend
npm test
npm run lint

# Step 6: Commit with conventional commit format
git add .
git commit -m "fix: resolve image preview update issue

Fixes #123

- Updated pipeline store to trigger re-render
- Added loading state management
- Added tests for preview update logic"

# Step 7: Push and open PR
git push origin fix/issue-123-preview-update
# Then open PR on GitHub and fill out the template

# Step 8: Link the PR to the issue
# In the PR description, write: "Fixes #123"
# GitHub will auto-close the issue when the PR is merged

# Step 9: Address review feedback
# Make changes based on reviewer comments
git add .
git commit -m "refactor: address review feedback"
git push origin fix/issue-123-preview-update

# Step 10: Celebrate! 🎉
# Once merged, you're an ImageLab contributor!
```

## Tips for Getting Your Issue Addressed Quickly

1. **Be specific** - Vague issues take longer to understand
2. **Include reproduction steps** - If maintainers can't reproduce it, they can't fix it
3. **Provide context** - Why is this important? Who does it affect?
4. **Be respectful** - Maintainers are volunteers (or busy humans)
5. **Follow up** - If asked for more info, respond promptly
6. **Consider submitting a PR** - The fastest way to get a fix is to submit one yourself!

## What Happens After You Create an Issue?

1. **Triage** - A maintainer will label and prioritize your issue
2. **Discussion** - Maintainers may ask clarifying questions
3. **Assignment** - Either you or someone else will be assigned
4. **Implementation** - Work happens (could be you!)
5. **Review** - PR is reviewed and merged
6. **Closure** - Issue is closed and linked to the fix

## Need Help?

- **Stuck on something?** Comment in the issue you're working on
- **Not sure if something is a bug?** Create an issue anyway - we'll help figure it out
- **Want to contribute but don't know where to start?** Look for issues with the `good first issue` label

Happy contributing! 🚀
