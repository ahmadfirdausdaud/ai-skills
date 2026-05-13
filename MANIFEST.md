# Skills Manifest

This file tracks all available skills in the repository, their versions, and metadata.

## Skills

### task-observer
- **File**: `skills/task-observer.md`
- **Version**: 1.0.0
- **Last Updated**: 2026-05-13
- **Description**: Self-improving meta-skill that monitors your work and suggests new skill creation and improvements
- **Category**: Meta-skill / Productivity
- **Requirements**: 
  - Claude Cowork (recommended for full functionality)
  - Shared folder access
  - Task-oriented workflows
- **Installation**: Upload `skills/task-observer.md` to Claude Settings → Capabilities
- **Status**: Active
- **Source**: https://github.com/rebelytics/one-skill-to-rule-them-all

---

## How to Add a New Skill

1. Create a new file in `/skills/` named `skill-name.md`
2. Copy the SKILL.md content from the skill's source
3. Add an entry to this manifest with:
   - File path
   - Version
   - Description
   - Category
   - Requirements
   - Installation instructions
   - Status (Active/Experimental/Deprecated)
   - Source link

4. Commit and push to GitHub
5. Use the Skill Syncer to install across your accounts

## Categories

- **Meta-skills**: Skills that manage or improve other skills
- **Productivity**: General workflow and task management
- **Development**: Code, debugging, and technical skills
- **Research**: Analysis, learning, and knowledge work
- **Creative**: Writing, design, and creative work
- **Integration**: Skills that connect with external tools

## Status Definitions

- **Active**: Mature, tested, ready for daily use
- **Experimental**: New or still being refined
- **Deprecated**: Deprecated, consider alternatives
- **Archived**: No longer maintained
