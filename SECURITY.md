# Security Policy

## Supported version

Security fixes are targeted at the latest version available on the `main` branch.

## Reporting a vulnerability

Please do not publish passwords, access tokens, personal information or exploitable security details in a public issue.

For a potentially sensitive vulnerability, use GitHub's **Private vulnerability reporting** feature if it is enabled for this repository. Otherwise, contact the repository owner through the contact options on the GitHub profile and share only the minimum details needed to start a private conversation.

When reporting, include:

- A short description of the issue and its possible impact.
- The affected page, browser or component.
- Reproduction steps or a minimal proof of concept.
- Any suggested mitigation, if known.

Please allow reasonable time for investigation and a fix before sharing vulnerability details publicly.

## Privacy and project architecture

Student Toolkit BD is a static, client-side application. Tasks, notes, theme/language preferences and the exam date are stored in browser `localStorage`; the project does not intentionally upload this data to a project server.

This does not make shared or compromised devices safe for sensitive information. Users should avoid storing confidential personal data in the app.
