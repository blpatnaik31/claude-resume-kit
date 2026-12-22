# claude-resume-kit

Public fork of `ARPeeketi/claude-resume-kit`: a LaTeX resume and cover letter toolkit, plus some career notes and portfolio assets.

## Two roles: don't mix them
1. **The template** (`.claude/skills/`, `resume_builder/`, `knowledge_base/`, `config.md`, `JDs/`, `output/`, `DOCS.md`):
   develop it here. It is not the author's live resume workflow, which runs outside this repo.
2. **Career notes and assets** (`AdobeXd/`, `Mermaid Diagrams.md`, `mermaid-kb/`). The career workbook and
   interview lessons named in `.gitignore` are local-only.

## Read first
- `README.md`, then `DOCS.md` for the workflow and optional modules.
- `resume_builder/reference/` for the rules the skills follow.
- `.claude/skills/<name>/SKILL.md` for the one skill you are changing.

## Check
- `python3 resume_builder/helpers/char_count.py --help`: bullet length counter.
- Compiling the `.tex` output needs a LaTeX install; none was found on the machine used to write this.

## Rules
- This repo is public. No personal details, private documents, employer material or names of private projects in any file or commit message.
- Keep `config.md` as placeholders.
- Examples use the fictional researcher already in `resume_builder/examples/`.
- Never invent achievements or metrics in generated text.
- Compiled PDFs under `output/` are gitignored.

## Git
- Run `git fetch` first and branch from `origin/main`.
- Stage files by name, never `git add -A`; check `git status` for personal files before committing.
- Commit, push, open a PR or merge only when asked. Open PRs against this fork, not the upstream repo.

## Keep sessions small
- One skill or feature per session.
- Don't open the PDFs, `.xd` files or large diagram files unless the task needs them.
