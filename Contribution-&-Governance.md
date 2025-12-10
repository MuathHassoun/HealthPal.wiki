# Contribution & Governance

This page defines the guidelines for contributing to the HealthPal project, maintaining code quality, and managing the wiki documentation. Adherence to these standards is mandatory for all core and contributing developers.

---

## 1. Contribution Workflow

All new features, bug fixes, and documentation updates must follow this standard workflow:

1. **Issue Creation:** Before starting work, open a corresponding Issue in the GitHub repository to describe the work.

2. **Branching:** Create a new branch from the latest `develop` branch. Use a descriptive naming convention (e.g., `feature/patient-filtering` or `fix/404-api-error`).

3. **Code and Test:** Implement the feature or fix and write corresponding unit and integration tests. Ensure all existing tests pass locally.

4. **Code Review (Pull Request):** Submit a Pull Request (PR) targeting the `develop` branch.
   - The PR description must link back to the original GitHub Issue.
   - Require at least one approval from a core maintainer before merging.

5. **Merge:** Once approved, the maintainer will merge the changes into `develop`. Releases to production are managed separately from `develop` into `main`.

---

## 2. Code Quality and Standards

We enforce strict quality standards using automated tools to ensure consistency and prevent defects.

### Linting and Formatting

- **ESLint:** Used for static analysis to enforce coding conventions and catch errors in both frontend and backend JavaScript/TypeScript files.

- **Prettier:** Used for automatic code formatting to ensure uniform indentation, spacing, and styling across the entire project.

- **Enforcement:** The CI pipeline will fail if linting or formatting checks do not pass. Developers must run `npm run format` locally before submitting a PR.

### Documentation

All complex functions, models, and classes must be documented using JSDoc standards. API endpoints must be kept current in the API Reference (Backend) wiki page.

### Testing Coverage

New features must include tests, aiming for a minimum of 80% statement coverage on the backend API logic.

---

## 3. Wiki and Documentation Maintenance

This wiki is treated as a critical part of the project and must be maintained with the same rigor as the code.

- **Accuracy:** If a change in the code (e.g., modifying an API endpoint or adding a new environment variable) requires a change in the documentation, the documentation update must be included in the same PR.

- **Style:** Maintain professional tone, use clear section headers, and ensure all internal links are functional.

- **Updates:** The Change Log / Version History section must be updated with every major feature release.

---

## 4. Change Log and Version History

This log tracks significant milestones, features, and breaking changes.

| Version | Date | Key Changes and Features | Affects |
|---------|------|--------------------------|---------|
| v1.0.0 | Dec 2025 | Initial release. Core features: Patient/Consultation management, JWT Auth, SQLite/MySQL support. | Full Stack |
| v1.0.1 | Jan 2026 | Bug fix: Corrected CORS configuration for staging environment. | Backend API |
| v1.1.0 | Feb 2026 | Feature: Added `doctors` table and Doctor-Consultation foreign key. Improved `useAuth` hook. | DB/Backend/Frontend |