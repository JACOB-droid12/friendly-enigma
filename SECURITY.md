# Security Policy

## Supported branch

Security fixes are applied to the `main` branch.

## Reporting a vulnerability

Use [GitHub private vulnerability reporting](https://github.com/JACOB-droid12/interpolation-workbench/security/advisories/new) to submit a report through GitHub Security Advisories. Please keep vulnerability details out of public issues. We aim to acknowledge reports within 72 hours.

## Security posture

- The backend uses Pydantic v2 schemas to validate `method_options` and enforce bounds on numerical inputs and controls.
- The backend parses and validates mathematical expressions through `/api/validate-function` using an allowlist. The endpoint supports mathematical expressions only and does not provide arbitrary code execution as a feature.
- The backend determines numerical precision and returns warnings for numerical conditions it detects.
- The Vercel serverless deployment excludes local caches and build artifacts through `.vercelignore`.
