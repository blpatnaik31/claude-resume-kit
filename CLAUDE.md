# CLAUDE.md — Career Progression

Long-term career development artifacts: skills inventory, portfolio, and interview learnings.

## Key Files
- `Career_Workbook_Master_Lokapati.md` — authoritative resume bullet content; used as KB source by resume-toolkit skill. Read ONCE at session startup.
- `interview_lessons.md` — rejection debrief log (rules R1–R5, D1–D2) + **Interview Prep Checklist (P1–P7)**. Run Checklist before every interview; update rules after each rejection or key interview.
- `AdobeXd/` — portfolio design assets and UI kits
- `Mermaid Diagrams.md` — technical diagrams for portfolio (Edge Device Rhapsody lifecycle, etc.)

## Interview Prep Loop
1. **Before interview:** Run through checklist P1–P7 in `interview_lessons.md`
2. **After rejection:** Add entry to Rejection Log; extract new rule(s); update Recurring Rules table; update checklist if a new prep behavior is needed
3. **Pattern check:** If same rule appears in 2+ rejections, escalate to top of Recurring Rules and add corresponding prep check

## Linked Projects
- Resumes/CLs built from this KB live in `../Applications/output/`
- Skills applied to job search tracked in `../Applications/job_tracker.md`
- Token optimization learnings: `../Applications/session_learnings.md`

## This Folder's Dual Role

This directory serves two distinct purposes — don't conflate them:

1. **Personal KB source** (this file's original purpose): `Career_Workbook_Master_Lokapati.md`, `interview_lessons.md`, `AdobeXd/`, `Mermaid Diagrams.md`. These are read directly by the **`resume-toolkit`** Claude Code plugin (`~/.claude/skills/resume-toolkit`) from the separate `../Applications/` working directory (its own git repo, `blpatnaik31/job-applications`) — that's the live, active resume-generation system. Sensitive files here are gitignored and never pushed.

2. **Local dev checkout of the public `claude-resume-kit` template**: everything under `.claude/skills/`, `resume_builder/`, `knowledge_base/`, `config.md`, `JDs/`, `output/`, `DOCS.md` — merged in from `origin/main` (`blpatnaik31/claude-resume-kit`, a public fork of `ARPeeketi/claude-resume-kit`). This scaffolding is generic/academic-oriented and is **not** used against the Career Workbook above — it's the workspace for developing the public template itself (see `DOCS.md` "Optional Modules" for features backported from `resume-toolkit`'s more mature, PM-specific fork).

If you're generating an actual resume for a job application, use `resume-toolkit` from `../Applications/`, not the skills in this folder.
