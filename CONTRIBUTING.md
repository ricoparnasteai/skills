# Adding a skill

You don't need to be a developer. You can do the whole thing in the GitHub website.

## Quick thinking before you write

Pick one job you do a lot. Write the instructions like you'd brief someone smart who hasn't done it before. One skill = one job. Don't try to boil the ocean.

[IDEAS.md](IDEAS.md) has a pile of starters if that helps.

## Naming

- Folder name and the `name` field have to match
- lowercase, numbers, hyphens. That's it.
- Examples: `client-proposal-writer`, `invoice-quote-drafter`
- No spaces. No CAPS. Keep it under 64 characters.

## The SKILL.md file

Put it here:

```
skills/your-skill-name/SKILL.md
```

Top of the file needs this:

```yaml
---
name: your-skill-name
description: What it does and when to use it.
---
```

Both fields matter. Claude uses the description to decide when to load the skill.

There's a blank template at [templates/skill-template/SKILL.md](templates/skill-template/SKILL.md). Steal it.

## Doing it in the browser

1. Fork this repo (button top right).
2. In your fork, go into `skills`.
3. **Add file** -> **Create new file**.
4. Name it like: `skills/your-skill-name/SKILL.md` (the `/` makes the folder).
5. Paste your skill, commit on a new branch.
6. Open a pull request back here. Title something like `add your-skill-name`.

I'll review it. If something's off I'll leave a note.

## Or with git

```bash
git clone https://github.com/YOUR-USERNAME/skills.git
cd skills
git checkout -b add-your-skill-name
mkdir -p skills/your-skill-name
# write skills/your-skill-name/SKILL.md
git add skills/your-skill-name/SKILL.md
git commit -m "add your-skill-name"
git push -u origin add-your-skill-name
```

Then open the PR on GitHub.

## Good skills usually have

- one clear job
- a decent description
- what to ask the user for
- steps
- a rough output shape
- a tiny example

## Checklist

- [ ] `skills/your-skill-name/SKILL.md`
- [ ] frontmatter has `name` and `description`
- [ ] name matches the folder
- [ ] lowercase + hyphens only
- [ ] instructions + example
- [ ] it's yours to share

Questions? Open a skill request issue or ask in AI Doers.
