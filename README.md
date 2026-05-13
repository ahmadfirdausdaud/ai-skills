# AI Skills Library

Centralized repository for AI skills synced across all Claude accounts and Cowork instances.

## Structure

```
ai-skills/
├── skills/           # All your skills
├── skill-syncer/     # Meta-skill for managing skill installations
└── .github/          # GitHub workflows and automation
```

## How It Works

1. **Skills are stored in `/skills/`** as individual SKILL.md files
2. **The skill-syncer meta-skill** monitors this repo and helps you:
   - Discover new/updated skills from the repo
   - Install them across your Claude accounts
   - Track versions and improvements
   - Sync changes back to GitHub
3. **All Claude accounts** pull from this central repo

## Getting Started

1. Upload `skill-syncer/SKILL.md` to your Claude account
2. Point it at this GitHub repo URL
3. The meta-skill will guide you through the rest

## Skills

Check the `/skills/` directory for all available skills.
