# claude-skills

Personal [Claude](https://claude.ai) skills. Each folder is one skill with a `SKILL.md`.

| Skill | What it does |
|---|---|
| [slide-study-notes](slide-study-notes/SKILL.md) | Turn lecture slides (PDF/PPTX) into a bilingual (繁中＋English terms) study-notes web artifact with original slide images, plain-language explanations and worked examples. |

## Install

Clone the repo first:

```bash
git clone https://github.com/timmyBeef/claude-skills.git
cd claude-skills
```

### Claude Code

Skills live in `~/.claude/skills/` (all projects) or `.claude/skills/` inside a project (that project only).

```bash
# All projects — symlink so `git pull` keeps the skill up to date
mkdir -p ~/.claude/skills
ln -s "$PWD/slide-study-notes" ~/.claude/skills/slide-study-notes

# Or one project only — copy into that project
mkdir -p /path/to/project/.claude/skills
cp -R slide-study-notes /path/to/project/.claude/skills/
```

Start a new Claude Code session (skills load at startup). Claude picks the skill up on its own when the task matches, or you can ask for it by name.

### claude.ai / Claude Desktop

Zip the skill folder (the folder itself must be at the top of the zip):

```bash
zip -r slide-study-notes.zip slide-study-notes
```

Then upload the zip under **Settings → Capabilities → Skills**, and make sure the skill is toggled on.

### Requirements

`slide-study-notes` reads PDFs with [Poppler](https://poppler.freedesktop.org/) (`pdftotext`, `pdftoppm`, `pdfimages`) and crops images with Python [Pillow](https://pypi.org/project/pillow/). On claude.ai these are already in the sandbox; for Claude Code install them locally:

```bash
brew install poppler          # macOS  (Debian/Ubuntu: sudo apt install poppler-utils)
pip install pillow
```

### Update

```bash
git pull   # symlinked installs update immediately; re-copy or re-zip otherwise
```
