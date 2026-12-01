# Changelog

All notable changes to zoteamo. Every commit to `main` is a release, written by
`npm run ship` ([Semantic Versioning](https://semver.org/), [Conventional Commits](https://www.conventionalcommits.org/)).

## [1.0.2] - 2026-12-01

- **chore:** move AWS account IDs out of the repo and extend tests

## [1.0.1] - 2026-10-07

- **docs:** record follow-ups deferred from review

## [1.0.0] - 2026-10-07

- **feat:** launch zoteamo

## [0.16.6] - 2026-10-07

- **chore(infra):** add a script that stores the AWS key in Cloudflare

## [0.16.5] - 2026-10-07

- **docs:** add deployment and smoke test instructions

## [0.16.4] - 2026-10-07

- **fix(infra):** skip reserved concurrency on new AWS accounts

## [0.16.3] - 2026-10-07

- **fix(site):** load site data from JS so Pages can bundle Functions

## [0.16.2] - 2026-10-07

- **chore:** point wrangler at the production D1 database

## [0.16.1] - 2026-10-06

- **fix:** accept same-site form posts and harden pre-deploy edges

## [0.16.0] - 2026-10-06

- **feat(infra):** add Lambda templates, deploy scripts and cost guardrails

## [0.15.0] - 2026-10-06

- **feat(format):** add the citeproc-js formatter Lambda

## [0.14.0] - 2026-10-06

- **feat(site):** add copy buttons, live style switching and the a11y audit

## [0.13.0] - 2026-10-06

- **feat(exports):** export lists as BibTeX, RIS and plain text

## [0.12.0] - 2026-10-06

- **feat(items):** edit citations by hand and retry failed lookups

## [0.11.0] - 2026-10-06

- **feat(items):** add voting, status, deletion and list settings

## [0.10.0] - 2026-10-06

- **feat(items):** add items by link or identifier

## [0.9.0] - 2026-10-06

- **feat(items):** add lookup cache and citation pipeline

## [0.8.0] - 2026-10-06

- **feat(lambda):** add SigV4-signed client for the Function URLs

## [0.7.0] - 2026-10-06

- **feat(lists):** show items by status with switchable citation styles

## [0.6.0] - 2026-10-06

- **feat(lists):** create lists with secret edit and view links

## [0.5.0] - 2026-10-06

- **feat(items):** add citation HTML sanitizer and COinS rebuilder

## [0.4.0] - 2026-10-06

- **feat(items):** detect URLs, DOIs, ISBNs, PMIDs and arXiv IDs

## [0.3.0] - 2026-10-06

- **feat(functions):** add HTML escaping, page layout and security middleware

## [0.2.0] - 2026-10-06

- **feat(site):** add static home, about and 404 pages

## [0.1.3] - 2026-10-06

- **chore:** add Vitest, D1 schema and HTTP helpers

## [0.1.2] - 2026-10-06

- **docs:** add implementation plan

## [0.1.1] - 2026-10-06

- **docs:** add commands and architecture map to CLAUDE.md

## [0.1.0] - 2026-10-06

- **chore:** set up project with design spec and release tooling
