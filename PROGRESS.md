**Current:** Dev dependency advisories (branch `chore/deps-cross-spawn`) — PR open, awaiting owner review
**Next step:** Owner reviews the PR and the Vercel preview, then merges
**Last session:** 2027-01-01 — cross-spawn 7.1.2 + minimatch/semver patches, lockfile only; typecheck/lint/build/E2E/osv/gitleaks green

## 2026-11-18 — Next.js 16 upgrade

Done:
- Remote moved to github.com/anywecon/anywecon-portfolio
- CLAUDE.md + AGENTS.md added, README rewritten
- Next 15.5.29 → 16.4.6, React 19.3.1, TypeScript 5.9.3, ESLint 10 flat config
- OG image on the Node runtime (static), same look (Noto Sans embedded)
- `output: "standalone"` + `npm run start:standalone` (VPS-ready)
- package.json overrides removed (no longer needed)
- Playwright E2E: desktop + mobile Chromium, 46 tests

Open risks:
- picomatch advisory GHSA-fc5q-39xc-vjpf was withdrawn on 2026-11-18; osv-scanner reports no issues, no ignore file added
- Local Windows: Playwright runs with 1 worker (firewall driver stalls parallel runs)
