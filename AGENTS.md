# AGENTS.md — OutroHome for YouTube™ (Chromium MV3)

Lightweight Chromium Manifest V3 extension that returns finished YouTube™ watch pages to Home with zero telemetry and fail-safe playback guards.

## Core Engineering & Governance Rules (Mandatory)

- **Zero-PII Hygiene:** Never commit Personal Identifying Information (PII) in source code, comments, docs, test fixtures, screenshots/image metadata, build artifacts, or commit messages. This includes personal legal names, personal emails, street addresses, phone numbers, local OS usernames or home-directory paths, personal analytics/account IDs, or secrets/tokens.
- **Commit Identity:** Use a neutral contributor name and a GitHub `noreply` email (e.g. `Crispvane Labs Contributors <contributors@users.noreply.github.com>`).
- **Minimal Permissions & Dependencies:** Keep runtime dependencies minimal or zero where possible; request only the narrowest permissions required for the single stated purpose.
- **Security & CI Hygiene:** Pin third-party GitHub Actions to full commit SHAs, keep secrets out of version control, and never add telemetry or tracking.
- **Documentation Integrity:** Preserve existing comments, docstrings, and licence headers unrelated to your change.
- **Before Opening a PR:** Run the repository's verification commands below and confirm a clean `git status` with no untracked build/test artifacts.

## Commands

```bash
npm test             # Runs Node 22 native test suite (tests/guard-logic.test.js)
npm run package      # Packages extension via scripts/package.py
npm run icons        # Regenerates icons via scripts/generate_icons.py
npm run store-assets # Regenerates store assets via scripts/generate_store_assets.py
```

## Repository-Specific Guidelines

- Keep runtime code zero-dependency vanilla JavaScript and preserve minimal MV3 `storage`-only permissions.
- Preserve fail-safe guard priority order and add unit tests in `tests/` for any logic change.
- Ensure commits pass the repository's Zero-PII, commit email, secret, and size audit workflows.
