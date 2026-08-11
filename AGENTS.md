# Contributor context — Privacy Policy

## Scope
This repository hosts a reusable privacy-policy template for websites and apps. `PRIVACY_POLICY.md` is the canonical policy text; `index.html` is only the GitHub Pages entry point.

## Maintenance rules
- Do not claim a data practice, contact method, retention period, or compliance status unless it is true for every covered service.
- The policy covers every website and app Qwik.tools publishes without individually listing products. Add a supplemental notice when a product's practices differ.
- Keep `README.md` and the hosted entry point accurate when policy publication changes.

## Deployment and verification
GitHub Pages serves the repository root on `main`. For documentation-only edits, inspect `git diff --check`; for HTML edits, also parse `index.html` with Python's `html.parser`.
