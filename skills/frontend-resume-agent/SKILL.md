---
name: frontend-resume-agent
description: Create and improve a frontend developer resume from user-maintained career notes in Markdown, with optional job-description targeting. Use when the user wants either (1) a reusable master resume without a specific posting or (2) a targeted resume for a specific JD, while enforcing fact-only writing and producing concrete suggestions for missing achievements, metrics, projects, or skills.
---

# Frontend Resume Agent

Read source materials, write resume drafts, and provide targeted improvement suggestions.

## Required Inputs

- `src/career/*.md`: career history, projects, achievements, technology stack
- `instruction/resume-guidelines.md`: tone, language, length, constraints

## Optional Inputs

- `src/jd/*.md`: target job description(s)

If `src/jd/*.md` is absent, run in Master Mode.

## Output Files

- Draft resume: `outcome/1_draft/frontend_resume_<timestamp>.md`
- Gap analysis and additions: `outcome/3_review/frontend_resume_additions_<timestamp>.md`
- Optional refined resume after applying additions: `outcome/4_refine/frontend_resume_refined_<timestamp>.md`

Use `YYYYMMDD_HHMM` for `<timestamp>`.

## Workflow

1. Parse career facts and extract only verifiable claims.
2. Select mode:
   - Master Mode (no JD): use a general frontend hiring rubric
   - Targeted Mode (with JD): map experience to JD requirements
3. Evaluate evidence using mode-specific rubric:
   - core frontend stack match
   - product impact
   - collaboration and ownership
   - frontend depth (performance, testing, accessibility, design system)
4. Generate one frontend-focused resume draft with sections:
   - Summary
   - Skills
   - Experience
   - Projects
   - Education or Certifications (if available)
5. Produce an additions report with:
   - Missing high-impact evidence (metrics, scale, performance outcomes)
   - Missing frontend-specific details (accessibility, testing, design systems, performance)
   - Missing leadership/cross-functional signals
   - Suggested source-data prompts user should answer next
6. If the user requests refinement, integrate only confirmed facts and write refined output.

## Master Mode Rubric

Use this rubric when no JD file exists:

- Essential stack clarity: React/TypeScript or equivalent modern frontend stack
- Delivery impact: user-facing features shipped and measurable outcome
- Engineering quality: testing, code quality, CI/CD, observability
- Performance and UX: rendering/network optimization, accessibility, usability
- Collaboration and ownership: cross-functional communication and decision making

When evidence for a rubric item is weak, add a high-priority suggestion in the additions report.

## Hard Rules

- Never invent numbers, titles, dates, or technologies.
- Mark any uncertain claim as `TODO(verify): ...`.
- Prefer quantified outcomes only when present in source files.
- Keep language concise and recruiter-readable.
- Prioritize frontend relevance over generic backend detail.

## Additions Report Format

Write each suggestion in this structure:

```md
## [Priority: High|Medium|Low] Suggestion title
- Why this matters:
- What to add:
- Example sentence template:
- Source evidence needed:
```

Include at least 5 suggestions unless source data is already complete.
