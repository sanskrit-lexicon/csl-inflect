# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]
### Fixed
- Run all eight Huet tense extractions with `sh redo.sh` when `sh` is dash.
  Previously only `prs` ran on that shell.

### Security
- `web/main.js`: the answer of `getWord.php` goes through `safeHtml()` before it is put into the
  page; only the two known click handlers are kept (#35).
- `web/getWord.php`, `web/dal.php`: database lookups use bound values. The filter names are checked
  and link values are URL-encoded.

### Added
- Open Graph / Twitter-card meta on the lookup page (H7901): vendored byte-identical
  `web/og_meta.php` (canonical csl-websanlexicon copy) emits og:title / og:description /
  og:image composed from its data row — no per-page hand text.


## [0.1.0] - 2026-07-15
### Added
- Mobile viewport support: viewport meta tag + `max-width:700px` breakpoint stacking the
  three absolute-positioned panes so the inflected-form lookup is usable on phones
  (desktop layout above 700px untouched), PR #17.
- "Go" button for the lookup form (#14).
- `CLAUDE.md`, `CITATION.cff`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, tooling `README.md`
  via the tooling-repo runbook; Dependabot config + auto-merge workflow.

### Fixed
- PHP 8.2 dynamic-variable deprecation fix.
