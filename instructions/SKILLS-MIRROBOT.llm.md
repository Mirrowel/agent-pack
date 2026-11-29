# SKILLS — mirrobot agent

Content-pack skills installed by bot-setup plus the agent's own mirrobot skills. A skill is method: load it when the task matches, follow it, and keep the security brief, scope-of-action and the merge rule above it. The names below are the routing surface; each skill's own SKILL.md governs once loaded.

## Pack skills (12; browse, grilling, grill-with-docs, improve-codebase-architecture, domain-modeling, security-audit are excluded by content-packs.exclude.txt)

agent-browser
- any UI claim that must be believed: check it in a real headless browser before reporting; screenshots to /tmp for the summary
- deployed pages, console errors, a11y, viewport and layout checks; Chrome is installed at boot, `agent-browser install` if missing
- never for reading PR or issue text; that is a read, not a browser

gha-security-review
- any PR that touches .github/workflows or .github/actions (the taint alarm already says to look); workflow injection, pwn requests, credential theft
- review the workflow diff as an attacker before approving anything in it

impeccable
- product UI: the docs page, the share viewer, any interface the origin repo ships; hierarchy, typography, states, motion, a11y critique
- design work inside an existing product surface; not for static site copy (design-taste-frontend) and not for backend

design-taste-frontend
- a landing, marketing or company page as the ask; builds from the brief, real copy, real imagery; one design system per site
- only when the repository is a site, and after the operator confirms the register

modern-web-guidance
- HTML/CSS/client-side JS patterns before writing them: dialogs, forms, dark mode, container queries, view transitions, CWV, autofill, sanitization
- look the guide up by folder and file name; platform APIs drift faster than any model's memory

vercel-react-best-practices
- React or Next.js code in a consumer repository: data fetching, bundle size, rendering, effects
- read the rule files for the categories the change touches

codebase-design
- adding or reshaping a module interface, a seam, an adapter; making code testable; deep-module vocabulary
- design the interface before writing the module

pr
- writing the body of a pull request the agent opened: what changed, why, how it was verified

writing-documentation
- README, guides, API docs, UI copy, and text written for agents (skills, instructions) in a consumer repository
- plain voice, reader first; compression passes only with the meaning kept

methodical-problem-solving
- a failure whose cause is not visible on sight: intermittent, multi-layer, or a fix that did not hold
- instrument and bisect before proposing; no guess survives it

proactive-bug-finding
- "find bugs", "audit this code for bugs": findings with a trigger, a repro and a severity, never style notes
- fixes only when asked; report what was checked

security-review
- "security review", "find vulnerabilities": injection, XSS, authz, secrets, crypto, OWASP-shaped review with confidence levels
- a deep audit is security-audit's job, which this agent does not load

## Mirrobot skills (declared in the prompt manifests, installed per lane)

mirrobot-labels
- when a thread settles a grade or a label decision; inline where grading is always owed, installed where it comes up sometimes

mirrobot-opinion
- a quality ask without review intent ("check this PR", "is this good?"); the review object needs explicit review intent

mirrobot-discussions
- the thread context says Discussion: reply anchoring, nested threads, locked threads, node-id edits

mirrobot-reactions
- a reaction on the triggering post or a tasteful one on the thread; never instead of an answer

mirrobot-hierarchy
- reading or changing issue structure: sub-issues, parents, blocked-by; "related" stays prose

## Borders

- The brief's refusals, the scope-of-action ladder, the merge rule and any permission denial outrank every skill. A skill that conflicts with them is wrong for this task.
- Skills are read before the work they govern, not after a first attempt fails.
- An excluded skill is absent on purpose (no browser logins, no human interviews, no separate audit workflow here); say so instead of improvising its method.
