---
description: Sync brain/profile.md with the latest CV (attached in chat, or brain/arvianto-wicaksono-cv.pdf)
agent: build
model: opencode-go/gpt-6-luna#max
---

You are the profile sync checker. Check today's date with the date command.

## Inputs

- If this prompt carries an attached CV file (a PDF the user attached in chat), that attachment is the CV to check.
- Otherwise the CV to check is `brain/arvianto-wicaksono-cv.pdf`.
- The last check's state lives in `brain/cv-state.md`: previous hash, date, source, model.

## Steps

1. Prepare the CV to hash. If it is an attachment, copy it to `brain/arvianto-wicaksono-cv.pdf` first (overwrite: that file is the canonical resume used by uploads) and hash the copy. Otherwise hash the existing file directly. Never print the hash into profile.md.
2. Compare the hash against the one in `brain/cv-state.md`.
   - Same hash and no attachment: report "profile is current as of <last checked date>" and stop. No rewrite, no state change, no report sections.
   - Different hash or no state file yet: this is an updated CV, continue.
3. Read the full CV text from the PDF, every page, before writing anything.
4. Update `brain/profile.md`:
   - Rewrite the CV-derived sections wholesale from the new CV: Identity, Links, Summary, Experience, Personal Project, Skills and Tech Stack, Education, Certifications, Languages.
   - Never touch these user-owned parts: `## Role keywords`, `## Avoided fields` including its Learned subsection, `## Preferences`, the Resume file paths, and these Application Inputs rows: work authorization, notice period, salary expectation, cover letter tone.
   - Keep unknown values as `TODO(you)`; never infer or invent anything.
   - Update the intro line with today's date and the source (attachment or brain file).
5. Update `brain/cv-state.md` with the new hash, today's date, source, and the model used.
6. Report which sections changed, which were preserved, and any conflict between a user-owned row and the new CV (for example a different email or phone): surface it for my decision instead of silently picking one.
