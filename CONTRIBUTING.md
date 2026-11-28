# Contributing to UyOffice Info

Thank you for your interest in contributing to **UyOffice Info** (`office-info-editor`). Contributions that improve OOXML metadata handling, browser compatibility, UX clarity, or documentation are welcome.

## Core Design Principles

1. **100% Client-Side Privacy**: Files must never be uploaded or transmitted to any external server. All ZIP/XML parsing and serialization must run strictly in the browser via JSZip.
2. **Non-Destructive OOXML Editing**: Only update the targeted metadata XML parts (`docProps/core.xml`, `docProps/app.xml`, `docProps/custom.xml`, and related relationships/content types when required). Preserve document body XML, media assets, formatting, and untouched properties intact.
3. **Minimalist UI**: Keep the interface clean and responsive using inline Feather/Lucide-style SVG icons rather than emojis.

## Local Development Setup

Prerequisites: Node.js 18+ and npm.

```bash
git clone https://github.com/wwm100107-creator/office-info-editor.git
cd office-info-editor
npm install
npm run dev
```

Before opening a pull request, verify a clean production build:

```bash
npm run build
npm run preview
```

## Testing Checklist

When modifying OOXML parsing or writing logic, manually test across real files:

- Word (`.docx`, `.docm`, `.dotx`)
- PowerPoint (`.pptx`, `.pptm`, `.ppsx`)
- Excel (`.xlsx`, `.xlsm`)
- Batch editing ("Apply to all files") and ZIP export
- Re-opening exported files in Microsoft Office / LibreOffice to confirm zero corruption warnings

## Submitting a Pull Request

1. Fork the repository and create a feature or fix branch from `main` (e.g., `fix/custom-date-property` or `feat/batch-scrub-preview`).
2. Keep changes focused and atomic. Avoid bundling unrelated refactors.
3. Use clear, concise commit messages describing what changed and why.
4. Open a Pull Request using the PR template and link any related issue.

## Reporting Bugs or Requesting Features

Please use the GitHub Issue templates in `.github/ISSUE_TEMPLATE/` and avoid attaching confidential or sensitive Office documents to public issues—use sanitized sample files instead.

## License

By contributing to this project, you agree that your contributions will be licensed under the [MIT License](LICENSE).
