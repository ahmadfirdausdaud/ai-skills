# AI Skills Library - Setup Guide

Complete guide to setting up your centralized AI skills library across all Claude accounts.

## Overview

This repository is your single source of truth for all AI skills. Once set up, you can:
- **Manage skills** from one central location
- **Sync across accounts** (web, mobile, desktop, Cowork)
- **Track improvements** as skills evolve
- **Share and discover** new skills easily
- **Version control** your entire skills library

## Prerequisites

- GitHub account with push access to this repo
- Access to your Claude account(s)
- 15-20 minutes for initial setup

## Step-by-Step Setup

### Step 1: Install the Skill Syncer (5 minutes)

The Skill Syncer is your main management tool. It helps you discover, install, and track all your skills.

1. Go to **Claude Settings → Capabilities**
2. Click **"Install from GitHub"** or **"Upload Skill"**
3. Copy the contents of `SKILL-SYNCER.md` from this repo
4. Paste it into Claude
5. Name it: "Skill Syncer"

### Step 2: Install Your First Skill (5 minutes)

Let's start with the Task Observer - the self-improving meta-skill:

1. In any Claude chat, invoke the Skill Syncer:
   ```
   "Show me all available skills in my ai-skills repository"
   ```
2. It will list available skills, including "task-observer"
3. Ask:
   ```
   "Help me install the task-observer skill"
   ```
4. Follow the installation instructions
5. Go to **Claude Settings → Capabilities** and install the skill

### Step 3: Set Up the Task Observer (5 minutes)

Once installed, the Task Observer needs configuration:

1. Open Claude Cowork (recommended for full functionality)
2. Select a **shared folder** to store observations
   - New folder: Create `Claude-Skills` in your preferred location
   - Existing folder: Can use any folder (observations go in subdirectories)
3. Start a task and mention: "Monitor this task with the task-observer"
4. The skill will activate and start logging in the background

### Step 4: Configure Cross-Account Sync (Optional but Recommended)

To automatically load your skills across all Claude instances:

1. Create or open your `CLAUDE.md` file in your Claude account
2. Add this section:
   ```markdown
   ## Skills Setup
   
   Always load these skills at the start of task-oriented sessions:
   - Skill Syncer: Use to discover and manage skills from the ai-skills repo
   - Task Observer: Monitor work patterns and suggest skill improvements
   ```
3. Save and this will auto-load these skills in future sessions

## What Gets Stored Where

### In This Repository
- `/skills/` - All your skill definitions (SKILL.md files)
- `MANIFEST.md` - Metadata and version info for each skill
- `SKILL-SYNCER.md` - The skill management meta-skill itself

### In Your Claude Account
- **Settings → Capabilities** - Installed skills (uploaded SKILL.md files)
- **CLAUDE.md** - Your account preferences and auto-loaded skills
- **Cowork shared folder** - Task observations and improvement suggestions

### In Your Local File System
- `skill-observations/` - Logs from the Task Observer
- `skill-updates/` - Staged improvements awaiting your review

## Common Workflows

### Adding a New Skill to Your Library

1. Create the skill (or copy from an external source)
2. Save as `skills/my-skill-name.md` in this repo
3. Update `MANIFEST.md` with the skill's metadata
4. Commit and push to GitHub:
   ```bash
   git add .
   git commit -m "Add skill: my-skill-name"
   git push
   ```
5. Use Skill Syncer to install across your accounts

### Updating an Existing Skill

1. Edit the skill file in `/skills/`
2. Update version number in `MANIFEST.md`
3. Commit and push:
   ```bash
   git commit -m "Update skill: skill-name to v1.2.0"
   git push
   ```
4. Skill Syncer will detect the update and suggest installation

### Syncing Improvements Back to GitHub

1. Make improvements to a skill in Claude
2. Export the improved skill
3. Ask Skill Syncer: "Create a pull request with my improvements to [skill]"
4. Review the PR on GitHub and merge when ready

## Troubleshooting

### "Skill Syncer not loading automatically"
- Ensure you've added it to your CLAUDE.md file
- Check that your Claude account is properly configured
- Try manually loading: "Load the Skill Syncer skill"

### "Can't find skills in the repo"
- Verify the repo URL is correct: https://github.com/ahmadfirdausdaud/ai-skills
- Check that skills are in the `/skills/` directory
- Ensure MANIFEST.md is up to date

### "Skills not syncing across accounts"
- Each Claude instance needs the skill installed separately
- Web, mobile, and desktop are different installations
- Cowork requires shared folder setup for full functionality

## Next Steps

1. ✅ Fork/clone this repo (if not already done)
2. ✅ Install the Skill Syncer
3. ✅ Install the Task Observer
4. ✅ Start a Cowork session to test the observer
5. 📋 Let the observer monitor your work for a few sessions
6. 📝 Review suggestions and create new skills as identified
7. 🔄 Build feedback loop: work → observe → improve → sync

## Tips for Success

- **Start small**: Install 2-3 foundational skills before expanding
- **Regular reviews**: Check the Skill Syncer weekly for improvements and new skills
- **Share learnings**: Document what works and add new skills regularly
- **Version control**: Always update MANIFEST.md when changing skills
- **Backup**: Your complete skills library is in git; you won't lose anything

## Support

- **GitHub Issues**: Report bugs or suggest improvements
- **Discussions**: Share skills and learnings with others
- **Pull Requests**: Contribute improvements to the library

---

**Happy skill-building! 🚀**
