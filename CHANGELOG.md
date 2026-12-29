# Changelog

All notable changes to this project will be documented in this file.

The format is based on Keep a Changelog (https://keepachangelog.com/en/1.1.0/), and this project adheres to Semantic Versioning (https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Security
- Pin third-party GitHub Actions to full commit SHAs, add weekly Dependabot updates for github-actions, and set least-privilege workflow permissions (WO-2026-12-29-01 M-04).

### Added
- Reference CycloneDX 1.7 Cryptographic Bills of Materials for six common stacks (nginx, openssl, OpenJDK, python-venv, go-binary, node-app).
- Schema-validation script and CI workflow.
- Methodology, limitations, and architecture documentation.
