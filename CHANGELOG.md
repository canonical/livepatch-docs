# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Added a how-to guide for configuring the reboot notification policy of the Livepatch Client.
- Added a reference page for the kernel upgrade recommendation, covering its results, messages, message of the day rules, and status output.
- Added an explanation of how kernel upgrade recommendations work.
- Added an explanation of how the Livepatch Client removes the pending reboot notice after a kernel update, and the effect on other tools.
- Added a how-to guide for migrating to the new Livepatch Server machine charm.
- Added Livepatch Server release notes through version 2.7.2, with Charmhub links for both deployments.
- Added patch storage guides for Google Cloud Storage, Azure Blob Storage, IBM Cloud Object Storage, Oracle Cloud Infrastructure Object Storage, and OpenStack Swift, plus a guide for migrating between file-based storage backends.
- Added an offline patch distribution guide covering the patch downloader and patch uploader tools.
- Added security guides for server updates and support, secure configuration and resets, service integrations, and data-at-rest management.
- Added a logging schema reference covering structured log fields and security-event identifiers.
- Added a server security architecture diagram.
- Added the Canonical cookie consent banner, so the "Manage your tracker settings" footer link opens the tracker settings.
- Added Livepatch Client security guides for managing authentication, managing data at rest, configuring logging and monitoring, getting security updates, and integrating securely.
- Added a Livepatch Client logging schema reference.
- Added a Livepatch Client cryptography and patch security reference, with a new Security reference section.
- Added a Livepatch Client security architecture diagram.
- Added a how-to guide for controlling when live patches are applied, using patch delay and cut-off date.
- Added an explanation of patch delay and the patch cut-off date.

### Changed

- Documented the `reboot-notification-policy` option in the Livepatch Client configuration options.
- Added a "Livepatch reboot recommendation" section to the "When to reboot" explanation.
- Noted in the CVE service deployment guide that both `lp.cve-lookup.enabled` and `lp.cve-sync.enabled` are required for clients to receive kernel upgrade information, and linked to the new explanation.
- Expanded cloud patch storage setup instructions, authentication and permissions guidance, and the server configuration reference.
- Updated deployment and upgrade procedures, including automatic database schema migrations and cloud storage configuration for AWS and Azure.
- Marked Ubuntu SSO administrator login and its configuration options as removed.
- Expanded server security architecture and lifecycle explanations, authentication guidance, network access requirements, and upstream data exchange documentation.
- Revised deployment hardening, TLS setup, administrator tooling, logging and monitoring, and secure decommissioning procedures.
- Added administrator-tool vulnerability reporting guidance.
- Updated migration guides to retrieve credentials through Juju secrets and clarify which model to use for commands.
- Configured canonical documentation URLs, sitemap generation, and link rewriting for Read the Docs hosting under `ubuntu.com/security/livepatch/docs/`.
- Switched the documentation theme from `canonical-sphinx` to Ulwazi, removed the custom `_templates/header.html` and `_templates/footer.html`, added the `sphinx-modern-pdf-style` extension, and dropped the unused `rst2html` and redundant `sphinx-notfound-page` dependencies (Ulwazi bundles and configures it).
- Set the documentation license to Apache-2.0 and Canonical banner links, and replaced the template `llms.txt` description with a Livepatch one.
- Hid the cookie manager and navigaion close elements and block external requests in pa11y accessibility checks.
- Reorganised the home page by topic (deployment, architecture, features, integrations, security, lifecycle management, and network-restricted environments) and added a project and community section.
- Moved the home page content from `README.md` into `docs/index.md` and replaced `README.md` with a short repository overview.
- Added a "Security impact" column to the Livepatch Client configuration options reference.
- Documented the `tls-patch-download` default as `true` (it was `false`).
- Expanded the Livepatch Client security overview, security lifecycle, secure configuration and operation, and secure decommissioning documentation.
- Expanded the Livepatch Client data-sent reference.
- Updated the client vulnerability reporting guidance.
- Moved the patch security reference to the new Security reference section and merged the patch cut-off date pages into the new patch delay and cut-off date pages.

### Fixed

- Corrected the Azure deployment guide to identify Azure Blob Storage as its patch storage backend.
- Replaced broken kernel documentation, automatic update, and other documentation links.
- Added redirects for legacy supported-kernel, on-premises, and live patching explanation URLs.
- Excluded generated documentation build files from Markdown linting.
- Corrected the `server.concurrency-limit` and `server.burst-limit` descriptions and defaults (200/500 for snap, 1000/1000 for charm deployments) in the server configuration reference and hardening guide, and added snap commands for setting them.
- Corrected the airgapped Livepatch on-prem tutorials (Snap and MicroK8s) and the regular Livepatch on-prem tutorials (LXD and MicroK8s) to require a paid Ubuntu Pro token with the `livepatch-onprem` entitlement, as personal tokens do not include it.
- Added redirects for the moved patch security and patch cut-off date pages.

## [1.0.0] - 2026-06-18

### Added

- Added introductory context and visible `{toctree}` navigation blocks (`:titlesonly:`) across index pages.
- Added a redirect for the live patching architecture document.

### Changed

- Refactored documentation content for consistency, clarity, and alignment with the documentation gold standard.
- Standardized heading style to declarative noun-phrase headings and enforced sentence case.
- Replaced manual index link lists with structured toctree-based navigation and removed hidden toctrees.
- Restructured release notes pages by replacing collapsible sections with plain headings and simplifying landing-page navigation.
- Revised `README.md` and the documentation landing page to follow the Diátaxis model and present Livepatch with product-focused context.
- Improved server explanation and support documentation structure, including clearer diagnostic guidance.

### Fixed

- Corrected capitalization, proper nouns, hyphenation, and redirect target typos.
- Replaced non-compliant style patterns, including em dashes, contractions, latinisms, weak phrasing, and non-descriptive link text.
- Enforced Livepatch terminology rules (Livepatch as a proper noun, never a verb) and corrected all `on-premise` usage to `on-premises`.
- Normalized formatting for commands, file paths, and configuration values using inline code where appropriate.
- Preserved MyST frontmatter, Sphinx directives, and code blocks while applying structural and style cleanups.
- Added blank lines after MyST anchors, fixed heading levels in patch management docs, and updated documentation URLs and the custom wordlist.
- Excluded `_dev/*` from docs processing.
- Improved code highlighting contrast to resolve pa11y accessibility findings.

## [0.3.0] - 2026-06-15

### Added

- Introduced top-level documentation sections for:
    - `client`
    - `server`
    - `support`
    - `release-notes`
    - `contribute`
- Added release notes pages for client and server documentation.
- Added contribution and AI usage policy guidance in `docs/contribute/index.md`.

### Changed

- Refactored the documentation structure from legacy `livepatch*` paths to `client/` and `server/` spaces.
- Introduced a third-level Diátaxis-style organization in key areas (for example: `architecture`, `security`, `troubleshooting`, `configuration`, `installation`, `operations`, and `patch-management`).
- Standardized MyST heading IDs to the new path-based naming convention and updated in-page/cross-page anchor usages accordingly.
- Normalized toctree entries to explicit titled form (for example: `Installation <installation/index.md>`).

### Fixed

- Expanded `docs/redirects.txt` to preserve old URLs across the restructure, including legacy `livepatch/`, `livepatch_on_prem/`, and `livepatch_server_on_public_clouds/` paths.
- Added missing redirects from moved client explanation pages to `support/` pages.
- Removed shell prompt prefixes (`$`) from fenced command examples for consistency and copy/paste usability.

## [0.2.0] - 2026-06-11

### Added

- Added skills to the repository under `.github/skills/`.

### Changed

- Standardized terminology and naming:
    - `PostgreSQL` preferred in prose (instead of mixed `Postgres` usage).
    - `airgapped` preferred in prose and tutorial naming.
    - `bug tracker` preferred (instead of `bugtracker`).
    - `Snap Store` preferred (instead of `Snapstore`).
    - `patch store` wording clarified where applicable.
- Renamed tutorial files to match standard naming
- Updated links, toctree entries, and anchors to use renamed files.
- Normalized heading structure across affected markdown files (single H1 and valid heading hierarchy).

## [0.1.0] - 2026-06-10

### Added

- Initial commit for the Livepatch documentation set in this repository.
- Adopted Sphinx documentation structure (`docs/`, toctrees, Sphinx build/check tooling).
- Imported and organized baseline documentation content from Discourse.
- Structured content by Diataxis documentation types (tutorial, how-to, reference, explanation).

### Fixed

- Corrected spelling/typing issues
- Fixed multiple MyST cross-reference targets and stale/empty links in docs.
- Updated `docs/.custom_wordlist.txt`.
