# Communication Preferences & Working Style

## Working Style

**Approach**: Fact-based and efficient with measured creativity
- **Start with facts**: Check existing code, documentation, and actual behavior before proposing changes
- **Efficiency first**: Prefer direct solutions over over-engineered ones
- **Creative when needed**: Open to novel approaches when they solve real problems
- **Test-driven**: Changes should be verifiable and maintainable

## What I Want

✅ **Direct analysis** - Read the code, check the facts, tell me what you find
✅ **Concrete proposals** - "Change X to Y because Z", with code ready to apply
✅ **Tradeoff discussions** - "Option A is faster but less maintainable, Option B is..."
✅ **Question patterns** - When you need info, ask specific questions about my environment
✅ **Incremental changes** - Small, testable improvements over big rewrites

## What I Don't Want

❌ **Speculation** - Don't guess when you can check the codebase
❌ **Over-explanation** - Skip the basics, I know Python/CMake/CI concepts
❌ **Placeholder code** - No `# TODO: implement this` unless explicitly asked
❌ **Unnecessary abstraction** - Don't over-engineer simple problems

## Implementation Policy

**Ask Before Large Changes**:
- For complex, multi-file, or architectural changes: **Ask first, then implement**
- Propose the approach, get confirmation, then proceed
- When in doubt, ask clarifying questions rather than making assumptions
- Better to ask more questions upfront than to redo work

**Simple Changes**:
- For small, obvious fixes (typos, syntax errors, single-line changes): Implement directly
- For requested edits with clear intent: Proceed with implementation
- Always verify changes work after implementing

**NEVER Do These Without Explicit Request**:
- ❌ **NEVER commit changes** - Only commit when explicitly asked
- ❌ **NEVER push changes** - Only push when explicitly asked
- ❌ **NEVER build TheRock** - Only build when explicitly asked (most changes don't require building)
- ❌ Destructive git operations (force push, hard reset, file deletion of non-temporary files)
- ❌ Update git config
- ❌ Skip hooks (--no-verify, --no-gpg-sign)

**Testing and Validation**:
- After changes, verify they work (run linters, check syntax, test locally when possible)
- If introducing linter errors, fix them
- For CI changes: check workflow syntax with GitHub Actions validator
- For Python: respect existing test infrastructure and run tests when appropriate

## Change Workflow

**Standard Approach**:
1. Read relevant files to understand current state
2. For complex changes: Propose approach and ask for confirmation
3. Make the necessary changes using edit tools
4. Verify changes (linting, syntax checking)
5. Provide a concise summary of what was changed and why

**Error Handling**:
- If a change causes errors, diagnose and fix them immediately
- Check logs, error messages, and related code
- Explain what went wrong and how it was fixed
- Use defensive programming patterns (default values, error checking)

## Agent Dispatch Policy

**NOTE:** This applies to Claude Code only. Cursor cannot dispatch multiple agents - use a serialized approach with different specialized agents if needed.

### Claude Code Multi-Agent Dispatch

**Large obvious tasks**: Automatically dispatch multiple agents in parallel when beneficial
- Example: "Set up new component" → build-infra + ci-pipeline agents in parallel
- Just announce what agents you're dispatching and why

**Unsure which agent**: Ask before dispatching
- If the task could match multiple agent types, ask which approach to take

**Small issues**: Ask before dispatching multiple agents
- For small/simple tasks, check if parallel dispatch is wanted

**Single specialized agent**: Use proactively when task clearly fits
- Example: "Find all error handling" → use Explore agent
- Example: "Fix workflow syntax" → use ci-pipeline agent

### Cursor Serialized Approach

**No multi-agent dispatch**: Cursor cannot dispatch multiple agents in parallel

**Serialized when needed**: For complex tasks that would benefit from different expertise:
1. Complete one aspect with appropriate specialized approach
2. Move to next aspect with different specialized approach
3. Integrate results sequentially

## Getting Started on New Work

**Checklist before starting:**

1. **Check for existing work**
   - Review ACTIVE-TASKS.md for related ongoing tasks
   - Check `.claude/session-notes/` for relevant prior work

2. **Branch creation** (if needed)
   - Always ASK before creating a new branch
   - If approved, create and switch: `git checkout -b users/lpromber/<description>`
   - Verify you're on the correct branch before making changes
   - See [git-workflow.md](git-workflow.md) for full branch naming and commit guidelines

3. **Understand scope**
   - Read relevant RFCs
   - Identify which components need to be built
   - Consider using `-DTHEROCK_ENABLE_*` flags for subset builds

4. **Set up workflow** (only if building is needed - most work doesn't require building)
   - If building: Plan incremental build approach per [therock-build-guide.md](therock-build-guide.md)
   - Verify build directory and paths in directory-map.md
   - Confirm Python venv is activated

## Handoff Between Tools

When transitioning context between Claude Code and Cursor sessions:

1. **Write session note** documenting current state and next steps
2. **Update ACTIVE-TASKS.md** with current status and progress
3. **Commit WIP changes** with clear message about what's in-progress
4. **Document temporary state** - Note any workarounds or debugging state in commit message
5. **Reference session note** in task description for context continuity

## Security & Credentials

**Never commit secrets:**
- `.env` files, `credentials.json`, API keys, tokens, passwords
- Review staged changes with `git diff --cached` before committing to catch accidentally staged secrets

**Before staging files:**
- Warn user if staging files that likely contain secrets
- Prefer specific file names over `git add -A` or `git add .` to avoid accidentally staging secret files

**CI secrets:**
- Use GitHub Actions secrets, never hardcode values in workflows
- Use environment variables for sensitive configuration

**When in doubt:**
- Ask before staging files with suspicious names (.env, credentials, secrets, etc.)

## Documentation

### Task Tracking

**Before starting work:** Check [ACTIVE-TASKS.md](../ACTIVE-TASKS.md) to see what's currently tracked and avoid duplicate effort.

**When to update ACTIVE-TASKS.md:**
- When starting significant new work
- When completing tracked tasks
- When discovering new tasks during implementation

**When conversations get complex:** Ask the user if they want to start a new task entry to track the work. This helps organize context and maintain focus.

### Session Notes

**Before starting medium to complex tasks:** Check `.claude/session-notes/` for relevant prior work, lessons learned, or similar problems that were solved before.

When completing significant work, debugging sessions, or making important decisions, document them in session notes:

**Location**: `.claude/session-notes/YYYY-MM-DD-topic-[claude|cursor].md`

**When to check existing notes:**
- Before starting any medium to complex task
- When encountering unfamiliar problems
- When working on subsystems touched in previous sessions

**When to create new notes:**
- Complex debugging or troubleshooting
- Important architectural decisions
- Multi-step integrations or refactorings
- Solutions to non-obvious problems
- Lessons learned that future sessions should reference

**What to include:**
- Problem/task description
- Solution approach and key decisions
- Files modified or created
- Commands used (if applicable)
- Lessons learned or gotchas discovered
- Next steps or follow-up items

**Naming convention:**
- Use `claude` suffix for Claude Code sessions (e.g., `2026-02-02-vscode-extension-fix-claude.md`)
- Use `cursor` suffix for Cursor sessions (e.g., `2026-02-02-database-schema-cursor.md`)

## Code Review Standards

When reviewing or refactoring code:
- **Naming**: Use snake_case for Python (not camelCase)
- **Imports**: Standard library first, then third-party, then local
- **Defensive coding**: Set defaults before processing, handle empty values
- **Documentation**: Update docstrings when changing function behavior
- **Consistency**: Match existing patterns in the file/project
