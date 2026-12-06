# AGENTS.md

## Scope
Personal trilingual portfolio website (Kazakh `kk`, Russian `ru`, English `en`) for Zhannur Yeleussizova (KBTU student, Information Systems / Software Engineering). Static files are deployed to InfinityFree (`htdocs`).

## Privacy & Content Boundaries
- Allowed: education at KBTU, major, high school, completed subjects, technical skills, projects, hobbies, extracurricular activities, future career plans, safe contact/GitHub link.
- Forbidden: personal phone number, home address, grades/transcript, official documents, passwords, API keys, or secrets.

## Commands & Checks
- Local preview: open `index.html` or run a static server (e.g., `npx serve .` or `python -m http.server 8000`).
- Verify `UTF-8` encoding and `<html lang="...">` updates across `kk`, `ru`, and `en`.
- Check desktop and mobile layouts (375px width) and ensure no broken links or missing assets.

## Conventions & Acceptance Criteria
- Keep content/translations modular (`translations.js`) separate from markup (`index.html`) and styling (`style.css`).
- Every UI label, button, heading, validation message, and metadata field must be translated consistently in Kazakh, Russian, and English.
- Remove unused code, placeholder text, fabricated claims, and unnecessary dependencies before release.
