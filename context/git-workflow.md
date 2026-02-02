# Git Workflow

## Branch Naming

Use the pattern: `users/<username>/<short-description>`

Examples:
- `users/stellaraccident/add-simde-third-party`
- `users/stellaraccident/fix-cmake-detection`
- `users/lpromber/database-schema-design`

## Creating a Branch and Committing

```bash
# Create and switch to a new branch
cd /develop/therock
git checkout -b users/<username>/<description>

# Stage changes
git add <files>

# Create commit with structured message and Claude Code footer
git commit -m "$(cat <<'EOF'
<Short summary line>

<Detailed description of what changed and why>

Changes:
- Bullet point list of key changes
- Another change

Additional context or testing notes.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

Co-Authored-By: Claude <noreply@anthropic.com>
EOF
)"

# Verify commit
git log -1 --stat
```

## Commit Message Best Practices

- First line: Short summary (50-72 chars)
- Blank line after summary
- Detailed description explaining what and why
- Include "Changes:" section with bullet points for key modifications
- Add testing/verification notes
- Always include the Claude Code footer (emoji + link + Co-Authored-By)
- GitHub issue references should use short form #NNNN instead of full URLs

## Git Safety Protocol

- NEVER update the git config
- NEVER run destructive git commands (push --force, reset --hard, checkout ., restore ., clean -f, branch -D) unless the user explicitly requests these actions
- NEVER skip hooks (--no-verify, --no-gpg-sign, etc) unless the user explicitly requests it
- NEVER run force push to main/master, warn the user if they request it
- CRITICAL: Always create NEW commits rather than amending, unless the user explicitly requests a git amend
- When staging files, prefer adding specific files by name rather than using "git add -A" or "git add ."
- NEVER commit changes unless the user explicitly asks you to
- NEVER do `git push` without explicit authorization
- Do not amend commits without explicit authorization
- If asked to commit, ALWAYS double check that you are committing to a branch named users/lpromber/<short-description>

## Submodules

- Git submodules are used extensively in TheRock
- When editing build configs, check both source tree and build tree caches

## Review Workflow

We work in commit stacks. Claude commits incrementally with WIP commits, user reviews, we iterate, then squash to PR at milestones.

### Two Review Modes

| Mode | When | Diff |
|------|------|------|
| **Incremental** | After each Claude batch | HEAD~1..HEAD (or HEAD~N) |
| **Milestone** | Before PR/squash | main..HEAD |

Incremental is the hot path—zero friction for "what did Claude just do."

### Commands

```bash
# Stage changes and open in VSCode
/stage-review [repo]

# Just open diffs in VSCode (no commit)
/vscode-diff [repo] [N]

# Find and fix RVW comments
/process-review [repo]

# Full milestone review before PR
/prep-pr [repo]
```

### Review Comment Format

Add comments inline using `RVW:` or `RVWY:` prefix:

| Marker | Meaning |
|--------|---------|
| `RVW:` | Discuss - Claude proposes fix, waits for confirmation |
| `RVWY:` | YOLO - Claude makes the fix without asking |

```python
# RVW: This logic seems backwards - let's discuss
# RVWY: Add error handling here
```
```cpp
// RVW: Should this handle the null case?
// RVWY: Rename this variable to be clearer
```

Then run `/process-review` to address them.

### Typical Flow

```
Claude: [makes changes]
Claude: "Ready for review?"

You: /stage-review
[Diff views open in new VSCode window, you add RVW: comments]

You: /process-review
Claude: [shows each comment, proposes fix, waits for confirmation]
Claude: [fixes, removes RVW marker, commits]

You: /prep-pr
[Full diff review since main in new window]
```

### VSCode Integration

Uses the `stella-ide-mcp` VSCode extension for direct diff view control.

**Setup:**
1. Symlink extension: `ln -s /path/to/vscode-plugins/stella-ide-mcp ~/.vscode-server/extensions/stella-ide-mcp`
2. Reload VSCode
3. Add MCP server: `claude mcp add --transport sse vscode http://127.0.0.1:3742/sse`

**MCP Tools:**
- `mcp__vscode__openFile` - Open file at line
- `mcp__vscode__openDiff` - Open diff view vs git ref
- `mcp__vscode__openChangedFiles` - Open all changed files as diffs (with `newWindow` option)
