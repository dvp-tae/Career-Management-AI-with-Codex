# Run Prompt

Use `frontend-resume-agent` and do the following:

1. Read `src/career/*.md` and `instruction/resume-guidelines.md`.
2. If `src/jd/*.md` exists, run in Targeted Mode. If not, run in Master Mode.
3. Generate a frontend developer resume draft and save it to `outcome/1_draft/`.
4. Analyze missing content and save actionable additions to `outcome/3_review/`.
5. If enough verified facts exist, generate a refined version in `outcome/4_refine/`.

Never invent metrics or experience. Mark uncertain points with `TODO(verify)`.
