# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.9.0] - 2027-01-01

### Added
- **Dark Mode**: Added a dark theme with a sun/moon toggle button fixed in the top-right corner. It follows the visitor's system preference by default and remembers their choice once they use the toggle.

### Changed
- Replaced hardcoded light colours in `styles.css` with theme variables so that buttons, overlays, image fades, and the toast adapt to the active theme.

## [0.8.0] - 2026-08-30

### Added
- **Experience**: Added the FelCloud Cloud & DevOps internship (Zuul gating CI on OpenStack, Semaphore UI deployed through a custom Ansible role, and Kodus backed by a self-hosted Qwen2.5-Coder model).

### Changed
- Updated CV (`cv.pdf`).
- **Experience**: Reworded the Mayaseen Travel and Tunisie Telecom entries to match the CV.
- **Projects**: Renamed "Private Cloud & Kubernetes" to "Private Cloud Infrastructure Platform" and rewrote its description to cover the core OpenStack services, Terraform/Heat provisioning, and Helm/Prometheus/Grafana orchestration.
- **Projects**: Rewrote the Grinta and Stratus ML descriptions and aligned their skill tags with the CV.
- Standardised date ranges across the Education, Experience, and Extracurriculars sections on en dashes.

### Removed
- Removed the outdated `cv_v1.pdf` asset.

## [0.7.0] - 2026-07-26

### Added
- **Extracurriculars Section**: Added a section highlighting volunteering experience within IEEE.

## [0.6.1] - 2026-06-25

### Fixed
- Fixed footer display issues by replacing text labels with inline icons for a cleaner look.

## [0.6.0] - 2026-06-25

### Added
- Added contact details to the footer.
- Added an Experience section detailing past internships.

## [0.5.1] - 2026-06-15

### Changed
- Updated CV (`cv.pdf`) and renamed the old cv to `cv_v1.pdf`.

## [0.5.0] - 2026-06-05

### Added
- **Education Section**: Added a new section highlighting the engineering degree at ESPRIT School of Engineering.
- **Projects**: Added the Recynexxus project card.
- **Projects**: Added the Evencia project cards (Desktop and Web).

## [0.4.0] - 2026-06-02

### Added
- **Download CV** button in the hero, serving `assets/cv.pdf` with a download icon.
- Two-column hero layout: bio column with CTAs and stats row, plus an interactive profile card with layered glow effects and floating badges.
- "Open to Opportunities" status badge with animated pulse indicator.
- Decorative ambient background glow blobs behind the hero.
- **Outfit** and **JetBrains Mono** typography via Google Fonts.
- Pointer-tracking border glow on profile, skill category, and project cards (respects `prefers-reduced-motion`).
- Per-category skill tag colors (programming, backend, frontend, database, DevOps) replacing individual neon highlights.
- GitHub repository link for the Grinta project.

### Changed
- Complete visual redesign: light theme with premium cyan and sunset orange accents, replacing the previous dark blue palette.
- Revamped hero section from a single glass card to a split layout with staggered fade-up animations.
- Relocated social links beneath the profile card; updated favicon to a developer emoji.
- Enriched hero copy, statistics row ("3+ Years Coding", "10+ Projects", "Cloud Enthusiast"), and primary CTAs ("View Projects", "Download CV").
- Skill label corrections (`Next.js`, `OpenStack`) and `rel="noopener noreferrer"` on external project links.

## [0.3.0] - 2026-05-28

### Added
- "Grinta" full-stack angular/spring boot project to the portfolio.
- "Private Cloud & Kubernetes" OpenStack and Ansible project card.
- SVG icons for GitHub, LinkedIn, and Live Demo project links.
- GitHub Actions deployment workflow (`deploy.yml`).

### Changed
- Completely revamped the "Languages and Tools" section, separating skills into specific categories (Programming Languages, Backend, Frontend, Databases, DevOps & Infrastructure).
- Applied custom neon glassmorphism highlights for core competencies.
- Enriched project descriptions, skills tags, and added direct external links.

## [0.2.0] - 2026-05-06

### Added
- Lightweight particle/canvas background animation
- Social icon float animation with hover ripple
- Click-to-copy email shortcut with toast confirmation
- External `styles.css` and `main.js` files (moved inline styles/scripts)

### Changed
- Updated site color palette to a dark-blue (60%) / cyan (30%) / orange (10%) scheme
- Refactored inline CSS/JS into separate files and improved accessibility for motion preferences

## [0.1.0] - 2026-01-04

### Added
- Initial portfolio website with glass morphism design
- Animated gradient background
- Social links (GitHub, LinkedIn, Email)
- Responsive design for mobile and tablet devices
- Coming soon badge and under development notice
- Smiley face favicon
