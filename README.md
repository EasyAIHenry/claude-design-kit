# Claude design kit

Five Claude Code skills that make Claude design like a designer. Free, MIT, and each one is a plain text file you can read before you use it.

| Skill | Use it when | Page |
|---|---|---|
| `design-system-first` | Building an app or dashboard and you want it consistent | skills/design-system-first |
| `theme-picker` | Starting a landing page from nothing | skills/theme-picker |
| `component-finder` | You need one good piece: pricing table, hero, footer | skills/component-finder |
| `line-art-motion` | You want a clean line drawing that follows the cursor | skills/line-art-motion |
| `de-slop` | The site is built and still looks AI-made | skills/de-slop |

## Install
You need Claude Code. In Terminal:
```
git clone https://github.com/EasyAIHenry/claude-design-kit
mkdir -p ~/.claude/skills
cp -R claude-design-kit/skills/* ~/.claude/skills/
```
Restart Claude Code. Type `/` and the five names appear. For one project only, copy into `your-project/.claude/skills/` instead.

Read each `SKILL.md` first. A skill is instructions that run on your computer, so open it, check what it asks Claude to do, then install.

## Try it
- `Use design-system-first to build a pricing page for [your business].`
- `Use theme-picker for a landing page for [your business].`
- `Use de-slop on this site.`

Made by Henry Chua, Zero Context. MIT licence.

## The guide
[guide/5-free-claude-design-skills-guide.pdf](guide/5-free-claude-design-skills-guide.pdf): what each skill does, with a prompt for each.
