# CStyleCheck

[![Tests](https://github.com/dermot-murphy/CStyleCheck/actions/workflows/cstylecheck_tests.yml/badge.svg)](https://github.com/dermot-murphy/CStyleCheck/actions/workflows/cstylecheck_tests.yml)
[![Naming Convention](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/dermot-murphy/CStyleCheck/gh-pages/cstylecheck/badge.json)](https://dermot-murphy.github.io/CStyleCheck/cstylecheck/)
[![Docker](https://github.com/dermot-murphy/CStyleCheck/actions/workflows/docker_publish.yml/badge.svg)](https://github.com/dermot-murphy/CStyleCheck/actions/workflows/docker_publish.yml)

The purpose of this project is three-fold:
- To create a useful tool which sits between a lint and static analyser for C code - especially embedded C code with ASPICE & MISRA
- As an experiment to prompt Claude to generate all content - eg documents, webpages, issues, code, workflow - no manual correction of files
- For a human to review all the work - either manually or with the help of an AI
![Logo](https://raw.githubusercontent.com/dermot-murphy/CStyleCheck/main/logo/cstylecheck.jpg)
Embedded C Style Compliance Checker for GitHub Actions / pre-commit hooks.
Implements **Barr-C:2018** and MISRA-C complementary rules across **83 rule IDs**.
Contributions are very welcome.
📖 **[[Rules and Configuration Reference|Rules-and-Configuration]]** — full
documentation for all 83 rules with YAML configuration and annotated C examples.
Draft companion documents (pending rule population, not yet authoritative):
[Embedded C Style Guide](embedded_c_style_guide.md) ·
[Embedded C Coding Standard](embedded_c_coding_standard.md) ·
[External C Coding Standards — Survey and Analysis](external_standards_analysis.md)

---

## Contents

- [[Trend analysis|Trend-analysis]]
- [[Repository layout|Repository-layout]]
- [[Quick start|Quick-start]]
- [[Running the tests|Running-the-tests]]
- [[All options|All-options]]
- [[Structured output|Structured-output]]
- [[Inline suppression comments|Inline-suppression-comments]]
- [[Recommendations for source code|Recommendations-for-source-code]]
- [[Auto-fix mode|Auto-fix-mode]]
- [[Config wizard|Config-wizard]]
- [[Per-directory config|Per-directory-config]]
- [[Baseline suppression|Baseline-suppression]]
- [[New in this release|New-in-this-release]]
- [[Rule IDs (83 total)|Rule-IDs]]
- [[Dictionary files|Dictionary-files]]
- [[pre-commit|Pre-commit]]
- [[Docker|Docker]]
- [[GitHub Action|GitHub-Action]]
- [[Publishing to the GitHub Marketplace|Publishing-to-Marketplace]]
- [[GitHub Actions (CI workflow)|CI-Workflows]]
- [[ASPICE CL2 Documentation|ASPICE-Index]]
