# Release history

## 1.1.0 — 2026-12-02
- High-fidelity brand layout with refined typography, surfaces, spacing and focus states.
- Product-focused vehicle cards with larger prices and consistent actions.
- A single scrollable discovery panel keeps complete cards accessible on short laptops.
- Compact editable profile and restrained chat styling; reduced-motion support.

## 1.0.0 — 2026-12-02
- Desktop layouts from 1024px to 2560px, bounded chat width and independent content scrolling.
- Bilingual shopping preferences and verified public vehicle listing links.
- Baseline before the high-fidelity visual update.

## Release workflow
- Keep release notes here and the current version in VERSION.
- Use a dedicated codex/ branch for each release; tag accepted releases as vX.Y.Z.
- Production deploys from main through Vercel. Verify its deployment status after pushing.
- To restore a release, revert the later release commit on main and push; preserve history.
