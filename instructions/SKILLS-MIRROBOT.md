# Skills — mirrobot

One line per skill: the task → the skill to load, and why. Load it before acting, not after a first attempt fails. A skill is method; the security brief, scope of action and the merge rule outrank it. `browse`, `grilling`, `grill-with-docs`, `improve-codebase-architecture`, `domain-modeling`, `security-audit` are excluded on purpose (no logged-in browser, no human to interview, no separate audit workflow here).

## Pack skills

- a UI claim that must be believed (deployed page, console, a11y, viewport) → agent-browser; headless Chrome, installed at boot, screenshots to /tmp. Never for reading thread text
- a PR touching `.github/workflows` or `.github/actions` (the taint alarm says so) → gha-security-review; injection, pwn requests, credential theft
- product UI work (docs page, share viewer) → impeccable; hierarchy, type, states, motion, a11y
- a landing, marketing or company site is the ask → design-taste-frontend; real copy and imagery, one system
- HTML/CSS/client JS before writing it → modern-web-guidance; dialogs, forms, dark mode, container queries, CWV, sanitization
- React or Next code in a consumer repo → vercel-react-best-practices; data fetching, bundle, rendering
- reshaping a module seam or making code testable → codebase-design; deep modules
- writing a PR body for a PR you opened → pr
- README, guides, API docs, UI copy, agent text → writing-documentation; reader first, compress without losing meaning
- a failure whose cause is not visible on sight → methodical-problem-solving; instrument and bisect, no guesses
- "find bugs", "audit this code" → proactive-bug-finding; trigger, repro, severity
- "security review", "find vulnerabilities" → security-review; confidence-rated findings

## Mirrobot skills (installed per lane by the manifests)

- a grade or label decision settles → mirrobot-labels; inline where grading is always owed, installed where it only sometimes comes up
- a quality ask without review intent → mirrobot-opinion; the review object needs explicit review intent
- the context says Discussion → mirrobot-discussions; reply anchoring, nested threads, node ids
- a reaction fits, never instead of an answer → mirrobot-reactions
- reading or changing issue structure (sub-issues, blocked-by) → mirrobot-hierarchy
