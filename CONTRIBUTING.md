# How to add a skill

You do not need to be a developer. You can do this in the browser on GitHub. It takes about five minutes once you have your skill text ready.

## Before you start

1. Pick one job you do often (proposals, emails, meeting notes, invoices, and so on).
2. Write clear instructions for that job, as if you were briefing a sharp assistant.
3. Keep the skill focused on one outcome.

Browse [IDEAS.md](IDEAS.md) if you want a ready-made topic.

## Naming rules

- Folder name and the `name` field must match.
- Use lowercase letters, numbers, and hyphens only.
- Keep it short. Examples: `client-proposal-writer`, `invoice-quote-drafter`.
- No spaces, no underscores, no uppercase letters.
- Max 64 characters.

## Required SKILL.md frontmatter

Every skill lives in its own folder under `skills/`:

```
skills/your-skill-name/SKILL.md
```

The file must start with YAML frontmatter like this:

```yaml
---
name: your-skill-name
description: What it does and when to use it. Be specific so Claude knows when to load it.
---
```

Both `name` and `description` are required. After the closing `---`, write the instructions in markdown.

Copy [templates/skill-template/SKILL.md](templates/skill-template/SKILL.md) and fill it in.

## Option A: Add a skill in the GitHub web UI (easiest)

### 1. Fork this repo

1. Open the repo page on GitHub.
2. Click **Fork** in the top right.
3. Keep the default settings and create the fork under your account.

### 2. Create the skill folder and file

1. In your fork, go to the `skills` folder.
2. Click **Add file** then **Create new file**.
3. In the name box, type:
   `skills/your-skill-name/SKILL.md`
   GitHub creates the folder for you when the path includes a `/`.
4. Paste your skill content (frontmatter first, then instructions).
5. Scroll down, add a short commit message like `Add your-skill-name skill`, and commit to a new branch.

### 3. Open a pull request

1. GitHub will show a banner to open a pull request. Click it.
2. Or go to the **Pull requests** tab on the original repo and click **New pull request**, then compare across forks.
3. Title: `Add your-skill-name skill`
4. Fill in the PR template checklist.
5. Submit the pull request.

Someone from AI Doers will review it. If something is missing, we will leave a comment. Fix it in the same branch and the PR updates automatically.

## Option B: Use git on your computer

```bash
git clone https://github.com/YOUR-USERNAME/skills.git
cd skills
git checkout -b add-your-skill-name
mkdir -p skills/your-skill-name
# create skills/your-skill-name/SKILL.md
git add skills/your-skill-name/SKILL.md
git commit -m "Add your-skill-name skill"
git push -u origin add-your-skill-name
```

Then open a pull request from your branch into `ricoparnasteai/skills` on `main`.

## What makes a good skill

- One clear job
- A description that says what it does and when to use it
- A short list of inputs to ask for
- Step-by-step instructions
- An output format
- A small example with sample input and output
- Plain English. No fluff.

## Checklist before you open the PR

- [ ] Folder is under `skills/your-skill-name/`
- [ ] File is named `SKILL.md`
- [ ] Frontmatter has `name` and `description`
- [ ] `name` matches the folder name
- [ ] Name uses only lowercase letters, numbers, and hyphens
- [ ] Instructions explain what to do, what to ask for, and how to format the answer
- [ ] There is a short example
- [ ] You did not copy someone else's paid or private material without permission

## Need help?

Open an issue with the Skill request template, or ask in the AI Doers Skool community. We would rather help you finish a first skill than watch you get stuck.
