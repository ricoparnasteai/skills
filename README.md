# AI Doers Skills

Hey, I am Rico.

This is a shared library of Claude Code skills for the AI Doers community. We are business owners and freelancers who use Claude Code to get real work done. Skills are small instruction packs Claude can load when you need them.

Anyone in the community can add a skill. You do not need to be a developer. If you can write clear steps for a job you already do, you can contribute.

## What is a skill?

A skill is a folder with a `SKILL.md` file. That file tells Claude what the skill is for and how to run it. When the job matches, Claude follows those instructions.

## How to install a skill

### For yourself (all projects)

Copy a skill folder into your Claude skills directory:

```bash
cp -r skills/client-proposal-writer ~/.claude/skills/
```

Or download the folder from GitHub and place it in `~/.claude/skills/`.

### For one project only

Copy the folder into that project's skills directory:

```bash
cp -r skills/client-proposal-writer /path/to/your-project/.claude/skills/
```

Create `.claude/skills/` in the project if it does not exist yet.

After that, open Claude Code and use the skill by name, or let Claude pick it up from the description when your request matches.

## Included skills

| Skill | What it does |
| --- | --- |
| [client-proposal-writer](skills/client-proposal-writer/) | Turns a client brief into a clear proposal |
| [meeting-notes-to-actions](skills/meeting-notes-to-actions/) | Turns messy notes into owners, due dates, and next steps |
| [cold-email-opener](skills/cold-email-opener/) | Writes a personal first line for cold outreach |
| [invoice-quote-drafter](skills/invoice-quote-drafter/) | Drafts a simple quote or invoice from your numbers |
| [social-post-repurposer](skills/social-post-repurposer/) | Turns a long video transcript into platform-ready posts |
| [sop-from-transcript](skills/sop-from-transcript/) | Builds an SOP from a screen recording transcript |
| [weekly-report-summariser](skills/weekly-report-summariser/) | Compresses a weekly dump into a short status report |
| [follow-up-email](skills/follow-up-email/) | Writes a short, clear follow-up after a call or proposal |
| [youtube-video-outline](skills/youtube-video-outline/) | Turns a topic into a YouTube outline with hook and CTA |
| [sales-call-crm-summary](skills/sales-call-crm-summary/) | Turns sales call notes into a CRM-ready summary |
| [skool-community-post](skills/skool-community-post/) | Writes a clear Skool or community post from a rough idea |
| [customer-support-reply](skills/customer-support-reply/) | Drafts a calm support reply for complaints and tickets |
| [competitor-research-brief](skills/competitor-research-brief/) | Builds a one-page competitor brief from pasted copy |
| [ai-workshop-planner](skills/ai-workshop-planner/) | Plans an AI training workshop agenda for a company team |

## Add your own skill in 5 minutes

1. Copy [templates/skill-template/SKILL.md](templates/skill-template/SKILL.md).
2. Fill in the name, description, and instructions.
3. Put it in `skills/your-skill-name/SKILL.md`.
4. Open a pull request.

Full beginner steps (including the GitHub website only path) are in [CONTRIBUTING.md](CONTRIBUTING.md).

Need a topic? See [IDEAS.md](IDEAS.md).

## License

MIT. Copyright Rico Parnaste. See [LICENSE](LICENSE).

Built for AI Doers.
