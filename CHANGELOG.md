# Changelog

## 1.0.5 — 2026-12-18

- Development and build dependencies moved to fixed releases: `terser` 5.51.4 (CVE-2026-140012).
- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities (previously 1).

## 1.0.4 — 2026-11-04

- Build and publish with patched supported Node.js releases.
- Synchronize distributed bundle version banners with package metadata.

## 1.0.1 (2026-09-28)

- Standardize package documentation, preserve the API reference and upstream attribution, and add Stackline community links.
- Add focused npm discovery keywords and consistent repository metadata.
- Keep runtime behavior and dependency versions unchanged.
- Correct the pinned artifact-upload action commit while preserving the publish.yml workflow and Prod environment.
