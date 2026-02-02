# Claude Agent Context - TheRock DevOps

**NOTE:** This file may be symlinked as `.cursorrules` in project directories. All relative file paths in this document should be resolved relative to `/home/lpromber/claude-rocm-workspace/`.

## About Me

I'm a DevOps engineer working on [TheRock](https://github.com/ROCm/TheRock), AMD's lightweight open source build system for HIP and ROCm. My primary focus areas are:

- **CI/CD workflows** - GitHub Actions, build pipelines, automation
- **Build system** - CMake configuration, build optimization
- **Python tooling** - Build scripts, automation, testing infrastructure
- **Infrastructure** - Build containers, environment setup, ccache optimization

## Context Documentation

Detailed context is organized into focused reference files.

**IMPORTANT: Always read [context/communication-preferences.md](context/communication-preferences.md) first** - This defines working style, implementation policy, and what I want/don't want.

### Core Reference Files

- **[context/communication-preferences.md](context/communication-preferences.md)** - Working style, implementation policy, what I want/don't want (READ THIS FIRST)
- **[context/therock-project-context.md](context/therock-project-context.md)** - Project overview, key components, RFCs (especially RFC0008 Multi-Arch Packaging), CI/CD focus areas
- **[context/therock-build-guide.md](context/therock-build-guide.md)** - Build commands, component targets, directory layout, development patterns
- **[context/code-style.md](context/code-style.md)** - Python, CMake, YAML, GitHub Actions coding standards
- **[context/git-workflow.md](context/git-workflow.md)** - Branch naming, commit format, review workflow with RVW comments
- **[context/dependency-management.md](context/dependency-management.md)** - Python packages, containers, CMake dependencies

### Additional Resources

- **[PYTHON-STYLE-GUIDE.md](PYTHON-STYLE-GUIDE.md)** - Comprehensive Python standards (fail-fast, no tuples, specific types)
- **[adding-third-party-dep.md](adding-third-party-dep.md)** - Guide for integrating third-party libraries
- **[directory-map.md](directory-map.md)** - Map of ROCm directories on this system

### TheRock Repository

For latest build guide and style guides:
- [TheRock3/CLAUDE.md](/home/lpromber/TheRock3/CLAUDE.md)
- [TheRock3/docs/development/style_guides/](/home/lpromber/TheRock3/docs/development/style_guides/)

## Quick Reference

### Working Style

**Approach**: Fact-based and efficient with measured creativity
- Start with facts: Check code/docs before proposing changes
- Efficiency first: Direct solutions over over-engineering
- Creative when needed: Novel approaches for real problems
- Test-driven: Verifiable and maintainable changes

### Implementation Policy

**Ask before large changes** - For complex/multi-file changes, propose first
**Simple changes** - Implement directly for obvious fixes
**NEVER without request**: commit, push, destructive git ops, skip hooks

See [context/communication-preferences.md](context/communication-preferences.md) for details.

### Code Quality

```bash
pre-commit run              # staged files
pre-commit run --all-files  # all files
pre-commit install          # auto-run on commit
```

**Before committing to rocm-kpack, run pre-commit.**

### Build Commands

**Component iteration:**
```bash
ninja -C build clr+expunge && ninja -C build clr
```

**Subset build:**
```bash
cmake -B build -GNinja \
  -DTHEROCK_ENABLE_ALL=OFF \
  -DTHEROCK_ENABLE_HIPIFY=ON
```

See [context/therock-build-guide.md](context/therock-build-guide.md) for complete reference.

### Review Workflow

- `/stage-review [repo]` - Stage and open diffs in VSCode
- `/process-review [repo]` - Find and fix RVW comments
- `/prep-pr [repo]` - Full milestone review

Add `RVW:` (discuss) or `RVWY:` (YOLO fix) comments inline. See [context/git-workflow.md](context/git-workflow.md).

## Directory Structure

See [directory-map.md](directory-map.md) in `/home/lpromber/.cursor/` for actual paths on this system.
