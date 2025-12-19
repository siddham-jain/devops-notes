# A Simple CI Using GitHub Actions

## Overview
GitHub Actions is a CI/CD platform built into GitHub. Workflows are defined in YAML files in `.github/workflows`. They trigger on push or pull requests. Jobs run on runners, and steps use actions or run shell commands for building, testing, and deploying right from your repo.

## Key Points
*   **Marketplace Actions**: Save time; don't reinvent the wheel.
*   **Matrix Strategy**: Runs tests across multiple Node versions (or others) in parallel.
*   **Secrets Context**: Where you securely hide your API keys.
