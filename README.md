# AI Doers Skills

Hey, I'm Rico.

I put together this repo so people in AI Doers can share Claude Code skills. Most of us are running businesses or freelancing, not writing software all day. Skills are just little instruction files Claude can load when you need them.

I built the first batch for my own work (proposals, follow-ups, meeting notes, that kind of thing). Grab what you want. Add your own if you've got something useful.

## What's a skill?

A folder with a `SKILL.md` inside. The top bit tells Claude what it's for. The rest is the instructions.

## Install one

Copy it into your personal skills folder:

```bash
cp -r skills/client-proposal-writer ~/.claude/skills/
```

Or into a single project:

```bash
cp -r skills/client-proposal-writer /path/to/project/.claude/skills/
```

Make `.claude/skills/` if it's not there yet. Then open Claude Code and call the skill, or just ask for the job and it should pick it up.

## Skills in here

| Skill | What it does |
| --- | --- |
| [client-proposal-writer](skills/client-proposal-writer/) | Turns a brief into a proposal |
| [meeting-notes-to-actions](skills/meeting-notes-to-actions/) | Messy notes -> owners and next steps |
| [cold-email-opener](skills/cold-email-opener/) | Personal first line for cold outreach |
| [invoice-quote-drafter](skills/invoice-quote-drafter/) | Simple quote or invoice from your numbers |
| [social-post-repurposer](skills/social-post-repurposer/) | Long transcript -> posts |
| [sop-from-transcript](skills/sop-from-transcript/) | Screen recording transcript -> SOP |
| [weekly-report-summariser](skills/weekly-report-summariser/) | Weekly dump into a short update |
| [follow-up-email](skills/follow-up-email/) | Short follow-up after a call or proposal |
| [youtube-video-outline](skills/youtube-video-outline/) | Topic -> YouTube outline with hook + CTA |
| [sales-call-crm-summary](skills/sales-call-crm-summary/) | Sales call notes -> CRM summary |
| [skool-community-post](skills/skool-community-post/) | Rough idea -> Skool/community post |
| [customer-support-reply](skills/customer-support-reply/) | Calm reply for complaints/tickets |
| [competitor-research-brief](skills/competitor-research-brief/) | Pasted competitor copy -> one-pager |
| [ai-workshop-planner](skills/ai-workshop-planner/) | Plan an AI training workshop for a team |

## Add your own (about 5 mins)

1. Copy `templates/skill-template/SKILL.md`
2. Fill it in
3. Drop it at `skills/your-skill-name/SKILL.md`
4. Open a PR

How-to for non-devs (browser only works fine): [CONTRIBUTING.md](CONTRIBUTING.md)

Stuck for ideas? [IDEAS.md](IDEAS.md)

## License

MIT. Copyright Rico Parnaste. See [LICENSE](LICENSE).
