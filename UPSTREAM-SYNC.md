# Upstream Sync Tracking

This workspace is forked from: https://github.com/stellaraccident/claude-rocm-workspace

## Last Sync

**Date**: 2026-02-02
**Commit**: (initial consolidation)
**Action**: Consolidated content from multiple sources and split into modular context/ files

## Sync Notes

### Content Sources Merged
- stellaraccident's workspace CLAUDE.md (workflow, git, review process)
- lpromber's Cursor agents.md (working style, preferences, TheRock context)
- TheRock3/CLAUDE.md (build commands, component targets) [commit 2d7e2a068b0ce1938eb19c60bc6412d88019edf8, Date: Mon Feb 2 13:11:12 2026 +010]

### Files Created
**Context directory** (`context/`):
- `therock-project-context.md` - Project overview, RFCs, CI/CD focus
- `therock-build-guide.md` - Build commands, targets, development patterns
- `code-style.md` - Python, CMake, YAML, GitHub Actions standards
- `git-workflow.md` - Branch naming, commits, review workflow, VSCode integration
- `communication-preferences.md` - Working style, policies, agent dispatch
- `dependency-management.md` - Python, containers, CMake dependencies

**Root files**:
- `agents.md` - Streamlined for Cursor (.cursorrules symlink), references context/
- `agents.md.original` - Original from .cursor/agents.md for comparison
- `UPSTREAM-SYNC.md` - This file

**Agent definitions**:
- `.claude/agents/db.md` - Database expert for CI/CD data modeling

### Major Additions to communication-preferences.md
- Agent dispatch policy (Claude Code multi-agent vs Cursor serialized)
- Getting started checklist
- Handoff between tools workflow
- Security & credentials guidelines
- Task tracking with ACTIVE-TASKS.md
- Session notes documentation (claude/cursor suffix)
- Implementation policies (never build/commit/push without asking)

### Key Customizations
- All paths updated for lpromber's environment
- Branch naming: `users/lpromber/<description>`
- agents.md has base path note for .cursorrules symlink
- Removed aggressive/redundant notes
- Added lpromber-specific workflows

## Merge Strategy

When stellaraccident pushes updates:

1. Fetch and check diff:
   ```bash
   git fetch upstream
   git diff upstream/main
   ```

2. Review changes and manually update relevant context files:
   - New build patterns → context/therock-build-guide.md
   - Style changes → context/code-style.md
   - Workflow updates → context/git-workflow.md
   - Etc.

3. Document merge in this file with date and changes

4. Skip changes that are specific to stellaraccident's setup

## Context File Mapping

When upstream updates affect:

| Upstream File | Update These Files |
|---------------|-------------------|
| CLAUDE.md (workflow) | context/git-workflow.md, context/communication-preferences.md |
| CLAUDE.md (build) | context/therock-build-guide.md (but prefer TheRock3/CLAUDE.md) |
| PYTHON-STYLE-GUIDE.md | PYTHON-STYLE-GUIDE.md (direct copy) |
| directory-map.md | directory-map.md (but customize paths) |
| .claude/agents/ | .claude/agents/ (agent definitions) |

## Notes

- TheRock build guide comes from TheRock3/CLAUDE.md (gets upstream ROCm updates)
- Workspace context/ files are customized for lpromber's preferences
- Manual merges are acceptable since upstream updates are infrequent
