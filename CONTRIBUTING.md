# Contributing to Student Toolkit BD

Thank you for helping make Student Toolkit BD more useful for students. Contributions of all sizes are welcome.

## Before you start

- Check existing [issues](https://github.com/mhsupto7860/student-toolkit-bd-/issues) to avoid duplicate work.
- For a significant change, open an issue first so the scope can be discussed.
- Keep the project lightweight: the app is intentionally built with plain HTML, CSS and JavaScript.
- Do not add paid services, secrets, tracking scripts or unnecessary third-party dependencies.

## Suggested workflow

1. Fork the repository.
2. Create a focused branch, such as `fix/attendance-rounding` or `feature/export-notes`.
3. Make your change in small, understandable commits.
4. Test the change using a modern browser.
5. Open a pull request and explain the problem, solution and testing performed.

## Test checklist

Before submitting a pull request, please verify:

- The app loads without JavaScript errors.
- The relevant feature works in both Bangla and English.
- The interface remains usable on mobile, tablet and desktop widths.
- Calculations handle empty values, invalid input and boundary cases.
- Existing locally saved tasks, notes and exam dates remain intact.
- Keyboard focus remains visible and controls have clear labels.
- No API key, token, password or private user data is committed.

## Code guidelines

- Prefer readable, descriptive variable and function names.
- Keep the app framework-free unless a change has been discussed and approved.
- Escape user-provided text before inserting it into HTML.
- Validate user input before calculations or saving data.
- Keep personal data in browser storage; do not introduce server uploads without a clear privacy review.
- Update README or other documentation when behaviour or setup instructions change.

## Pull requests

A good pull request should:

- Have one clear purpose.
- Include a concise summary of the change.
- Link the related issue, if one exists.
- List the manual tests performed.
- Mention known limitations or follow-up work.

By participating, you agree to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

Thank you for contributing! 💜
