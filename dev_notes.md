
Prompts
Entry 1 — Fix non-fast-forward
Prompt: “How do I safely resolve ‘non-fast-forward’ on main?”
AI Suggestion:
    git fetch origin; git pull --rebase origin main; resolve; git add; git rebase --continue; git push
My Edits: Used `--autostash` (`git pull --rebase --autostash origin main`) to keep local changes; pushed with `--force-with-lease` instead of `--force`; noted escape hatch `git rebase --abort`; ran `pytest -q` before pushing.

Entry 2 — First push to GitHub
Prompt: “Give me the minimal commands to init, set main, add remote (HTTPS), and push.”
AI Suggestion:
  git init; git add .; git commit -m "Initial commit"; git branch -M main;
  git remote add origin https://github.com/<USER>/<REPO>.git; git push -u origin main
My Edits: Set identity (`git config user.name/email`) to avoid author error; set default branch globally (`git config --global init.defaultBranch main`); used PAT with `repo` scope when prompted.

Entry 3 — Pytest for contribution margin
Prompt: “Write simple pytest tests for calculate_contribution_margin(revenue, variable_costs).”
AI Suggestion: Basic asserts for normal, zero, and float using `math.isclose`.
My Edits: Parametrized tests with `@pytest.mark.parametrize`; changed import to `from src.financial import calculate_contribution_margin`; used absolute tolerance (`abs(...) < 1e-9`); added one negative-input test raising `ValueError`.




Reflection (≈150 words)
This site is optimized to be opened locally in VS Code without build tools or a server. Design favors clarity: a constrained width, strong typographic scale, and a subtle glassy header. Accessibility choices include high-contrast text, large hit targets, focus rings, and semantic structure. Because PPTX rendering depends on online viewers, the projects page ships both an inline `<iframe>` (for environments with preview handlers) and clear download buttons; this protects against blank frames. The CSS is handcrafted for maintainability with variables for color, spacing, radius, and shadows. JavaScript stays minimal, focusing on form validation and a thank‑you redirect to satisfy assignment constraints without server code. Future enhancements could include rendering slide previews to images, a JSON‑driven projects list, and Netlify form handling for real submissions.
