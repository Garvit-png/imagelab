# Sample Issues to Create for ImageLab

These are ready-to-use issues you can create to help build community contributions. Copy and paste them into GitHub issues.

## Good First Issues

### 1. Add Loading State for Batch Job Downloads

**Title:** `[Good First Issue] Add loading indicator for batch job ZIP download`

**Body:**
```markdown
## Description
When users click the "Download ZIP" button for batch job results, there's no visual feedback while the ZIP is being prepared. Users might click multiple times thinking it didn't work.

## Task
Add a loading state to the download button in `imagelab-frontend/src/components/BatchJobResults.tsx` (or wherever batch UI lives).

## Acceptance Criteria
- [ ] Button shows loading spinner while ZIP is being generated
- [ ] Button is disabled during download
- [ ] User sees "Downloading..." text
- [ ] Button returns to normal state after download completes or fails

## Implementation Hints
1. Add a `useState` hook for loading state
2. Set loading to true when download starts
3. Use the button's disabled prop
4. Show spinner icon (Lucide React has `Loader2`)

## Estimated Effort
Small (1-2 hours)

## Resources
- Lucide React icons: https://lucide.dev/
- React useState docs: https://react.dev/reference/react/useState

**Labels:** `good first issue`, `frontend`, `enhancement`, `help wanted`
```

---

### 2. Add Python Type Hints to Legacy Operators

**Title:** `[Good First Issue] Add type hints to basic operators`

**Body:**
```markdown
## Description
Some operators in `imagelab-backend/app/operators/basic/` are missing complete type hints. This makes the code harder to understand and prevents static type checkers from catching bugs.

## Task
Add full type hints to operators in `app/operators/basic/`:
- `readimage.py`
- `writeimage.py`
- Any others missing hints

## Acceptance Criteria
- [ ] All function parameters have type hints
- [ ] All return types are annotated
- [ ] `ruff check` passes without type-related warnings
- [ ] No runtime behavior changes

## Example
**Before:**
```python
def compute(self, image):
    return cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
```

**After:**
```python
def compute(self, image: np.ndarray) -> np.ndarray:
    return cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
```

## Estimated Effort
Small (1-2 hours)

## Resources
- Python type hints: https://docs.python.org/3/library/typing.html
- NumPy typing: https://numpy.org/devdocs/reference/typing.html

**Labels:** `good first issue`, `backend`, `enhancement`, `help wanted`
```

---

### 3. Add Keyboard Shortcut Documentation

**Title:** `[Good First Issue] Document keyboard shortcuts in help modal`

**Body:**
```markdown
## Description
The frontend has keyboard shortcuts (Cmd/Ctrl+S to save, etc.) but they're not documented anywhere. Users don't know they exist!

## Task
Add a "Keyboard Shortcuts" section to the help modal or create a new shortcuts modal.

## Current Shortcuts (from `src/hooks/useKeyboardShortcuts.ts`)
- `Cmd/Ctrl + S` - Save workspace
- `Cmd/Ctrl + R` - Run pipeline
- `Cmd/Ctrl + Z` - Undo
- `Cmd/Ctrl + Shift + Z` - Redo
- `Delete` - Delete selected block

## Acceptance Criteria
- [ ] Shortcuts are documented in the UI
- [ ] Modal/section is accessible from the navbar
- [ ] Shows platform-specific keys (Cmd on Mac, Ctrl on Windows/Linux)
- [ ] Design matches existing modal styles

## Estimated Effort
Medium (2-4 hours)

## Resources
- Existing modals: `src/components/modals/`
- Hook implementation: `src/hooks/useKeyboardShortcuts.ts`

**Labels:** `good first issue`, `frontend`, `documentation`, `enhancement`, `help wanted`
```

---

### 4. Add Tests for Image Utility Functions

**Title:** `[Good First Issue] Add Vitest tests for image utility functions`

**Body:**
```markdown
## Description
The image utility functions in `imagelab-frontend/src/utils/imageData.ts` have no test coverage. We should add tests to prevent regressions.

## Task
Create `imagelab-frontend/src/utils/__tests__/imageData.test.ts` with tests for:
- `dataURLToBlob()`
- `blobToDataURL()`
- `resizeImage()`
- `calculateImageDiff()` (if it exists)

## Acceptance Criteria
- [ ] At least 80% test coverage for `imageData.ts`
- [ ] Happy path and edge cases covered
- [ ] Tests use Vitest and @testing-library/react
- [ ] `npm test` passes

## Example Test Structure
```typescript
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

    it('throws on invalid data URL', () => {
      expect(() => dataURLToBlob('not-a-data-url')).toThrow();
    });
  });
});
```

## Estimated Effort
Medium (2-4 hours)

**Labels:** `good first issue`, `frontend`, `testing`, `help wanted`
```

---

## Enhancement Issues

### 5. Add Dark Mode for Blockly Workspace

**Title:** `[Feature] Implement dark mode support for Blockly workspace`

**Body:**
```markdown
## Is your feature request related to a problem?
The app has dark mode for the UI, but the Blockly workspace always has a light background. This creates a jarring contrast in dark mode.

## Describe the solution you'd like
Apply a dark theme to the Blockly workspace when dark mode is enabled.

## Which component does this affect?
- [x] Frontend (React/Blockly UI)

## Use case
Users working in dark mode want the entire interface to be dark for consistency and eye comfort.

## Implementation suggestions
1. Check `src/blocks/theme.ts` for existing Blockly theme
2. Create a dark variant with:
   - Dark background color
   - Light text colors
   - Adjusted block colors for dark background
3. Toggle theme in `src/hooks/useDarkMode.ts` or `src/blockly-setup.ts`
4. Use Blockly's `workspace.setTheme()` API

## Resources
- Blockly theming docs: https://developers.google.com/blockly/guides/configure/web/themes
- Current theme: `src/blocks/theme.ts`

## Additional context
Some blocks might need color adjustments to maintain readability on dark backgrounds.

**Labels:** `enhancement`, `frontend`, `help wanted`
```

---

### 6. Add Pipeline Execution History

**Title:** `[Feature] Add execution history to track past pipeline runs`

**Body:**
```markdown
## Is your feature request related to a problem?
When experimenting with different parameters, users lose track of what they've tried. There's no way to see previous pipeline results without re-running.

## Describe the solution you'd like
Add a "History" panel that shows:
- Thumbnail of input image
- Pipeline configuration (or hash)
- Result thumbnail
- Execution time
- Timestamp
- Ability to click to restore that configuration

## Which component does this affect?
- [x] Frontend (React/Blockly UI)
- [ ] Backend (FastAPI/Python) - optional for persistence

## Use case
- A/B testing different blur radii
- Comparing threshold values
- Reverting to a previous pipeline
- Sharing "this worked" configurations

## Implementation suggestions
**MVP (frontend only):**
1. Create history store in Zustand
2. Save execution results to history (limit to last 20)
3. Add sidebar panel with thumbnails
4. Click thumbnail to restore workspace + image

**Future enhancement:**
- Persist history to localStorage
- Backend API for cross-device sync
- Export/import history

## Additional context
Similar to Photoshop's History panel or browser history.

**Labels:** `enhancement`, `feature`, `frontend`
```

---

## Bug Issues

### 7. Safari Image Upload Bug

**Title:** `[Bug] Image upload fails on Safari with large files`

**Body:**
```markdown
## Describe the bug
Uploading images larger than 5MB on Safari results in a "Failed to process image" error. Works fine on Chrome and Firefox.

## To Reproduce
1. Open ImageLab in Safari 17
2. Try to upload a 6MB JPEG
3. See error message

## Expected behavior
Image should upload successfully like on other browsers.

## Actual behavior
Error: "Failed to process image" appears immediately.

## Environment
- OS: macOS 14.2
- Browser: Safari 17.2
- Frontend: Production (imagelab.example.com)
- Backend: Production

## Console Errors
```
TypeError: Failed to fetch
    at uploadImage (api.ts:45)
```

## Additional context
Might be related to Safari's stricter CORS or Content-Type handling.

**Labels:** `bug`, `frontend`, `browser-specific`
```

---

### 8. Memory Leak in Pipeline Executor

**Title:** `[Bug] Memory leak when running pipelines repeatedly`

**Body:**
```markdown
## Describe the bug
After running pipelines 20-30 times, the browser tab becomes slow and eventually crashes. Memory usage grows from ~100MB to >2GB.

## To Reproduce
1. Load a 2MB image
2. Create a pipeline with 5-6 operators
3. Click "Run Pipeline" repeatedly (30+ times)
4. Check browser task manager - memory keeps growing
5. Eventually tab crashes

## Expected behavior
Memory should be garbage collected between runs.

## Actual behavior
Memory accumulates indefinitely.

## Environment
- OS: Windows 11
- Browser: Chrome 120.0.6099.129
- Frontend: Running locally on port 3100
- RAM usage: Grows from 100MB to 2GB+

## Additional context
Likely related to:
- Base64 image strings not being freed
- Canvas contexts not disposed
- Event listeners not cleaned up

Potential fix locations:
- `src/hooks/usePipelineRun.ts`
- `src/store/pipelineStore.ts`
- `src/utils/imageData.ts`

**Labels:** `bug`, `frontend`, `performance`, `help wanted`
```

---

## How to Use These

1. **Copy the markdown** from any issue above
2. **Go to** https://github.com/YOUR_USERNAME/imagelab/issues/new
3. **Paste** the content
4. **Add labels** as indicated
5. **Submit** the issue

For "Good First Issues", consider:
- Assigning yourself if you want to work on it
- Leaving unassigned if you want others to take it
- Adding more implementation hints if needed

## Tips for Creating More Issues

1. **Grep the codebase** for `// TODO:` or `// FIXME:` comments
2. **Check test coverage** - untested code = good first issue opportunities
3. **Review recent PRs** - often reveal missing documentation or follow-up work
4. **Use the app** - dogfooding reveals UX issues
5. **Check dependency updates** - outdated deps = maintenance issues

Happy issue hunting! 🎯
