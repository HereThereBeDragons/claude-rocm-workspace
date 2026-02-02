# ROCm Build Infrastructure Project

## Overview

This workspace is for build infrastructure work on ROCm (Radeon Open Compute) via the TheRock repository and related projects.

Project repository: https://github.com/ROCm/TheRock

## Working Environment

**Important:** See `directory-map.md` for all directory locations.

This is a meta-workspace. Actual source and build directories are scattered across the filesystem and referenced by absolute paths.

**Python Environment:** Claude Code is launched with the project venv already active (symlinked as `venv/` in this workspace).

## Context Documentation

Detailed context is organized into focused files.

**IMPORTANT: Always read [context/communication-preferences.md](context/communication-preferences.md) first** - This defines working style, implementation policy, and what to do/avoid.

### Core Reference Files

- **[context/communication-preferences.md](context/communication-preferences.md)** - Working style, implementation policy, what to do/avoid (READ THIS FIRST)
- **[context/therock-project-context.md](context/therock-project-context.md)** - What is TheRock, key components, RFCs, CI/CD focus
- **[context/therock-build-guide.md](context/therock-build-guide.md)** - Build commands, targets, directory layout, development patterns
- **[context/code-style.md](context/code-style.md)** - Python, CMake, YAML, GitHub Actions coding standards
- **[context/git-workflow.md](context/git-workflow.md)** - Branch naming, commits, review process, VSCode integration
- **[context/dependency-management.md](context/dependency-management.md)** - Python packages, containers, CMake dependencies

### Additional Resources

- **[PYTHON-STYLE-GUIDE.md](PYTHON-STYLE-GUIDE.md)** - Comprehensive Python coding standards
- **[adding-third-party-dep.md](adding-third-party-dep.md)** - Guide for integrating third-party libraries
- **[directory-map.md](directory-map.md)** - Map of all ROCm-related directories on this system
- **[ACTIVE-TASKS.md](ACTIVE-TASKS.md)** - Track current and background tasks

### TheRock Repository Documentation

For the latest build guide and style guides, see:
- [TheRock3/CLAUDE.md](/home/lpromber/TheRock3/CLAUDE.md)
- [TheRock3/docs/development/style_guides/](/home/lpromber/TheRock3/docs/development/style_guides/)

## What is ROCm?

ROCm is AMD's open-source platform for GPU computing. It includes:
- HIP (Heterogeneous-Interface for Portability) - CUDA alternative
- ROCm runtime and drivers
- Math libraries (rocBLAS, rocFFT, etc.)
- Developer tools and compilers

### Build Infrastructure Focus

As a build infra team member, typical work involves:
- CMake build system configuration
- CI/CD pipeline maintenance
- Build dependency management
- Cross-platform build support
- Build performance optimization
- Package generation and distribution

## Common Tasks

### Building

Builds typically happen in separate build trees (see directory-map.md). Out-of-tree builds are standard practice.

**For detailed build commands, see [context/therock-build-guide.md](context/therock-build-guide.md)**

#### Quick Reference

**Developing Build Infra:**
```bash
# Configure
cmake -B /develop/therock-build -S /develop/therock -GNinja \
  -DTHEROCK_AMDGPU_FAMILIES=gfx1201 \
  -DCMAKE_C_COMPILER_LAUNCHER=ccache \
  -DCMAKE_CXX_COMPILER_LAUNCHER=ccache

# Build entire project (time consuming)
cd /develop/therock-build && ninja
```

**Working on specific components:**
```bash
cd /develop/therock-build
ninja clr+expunge && ninja clr+dist
```

Configuring the project is often tricky. Rely on task-specific instructions for configuration and incremental builds.

### Source Navigation

- Source code is across multiple repositories and worktrees
- Git submodules are used extensively
- When editing build configs, check both source tree CMakeLists.txt and build tree caches

### Testing

- Unit tests, integration tests, and packaging tests
- Tests may run on different GPU architectures (gfx906, gfx908, gfx90a, etc.)

## Conventions & Gotchas

### Python Coding Standards

**When writing Python code, follow the [PYTHON-STYLE-GUIDE.md](PYTHON-STYLE-GUIDE.md).**

Key principles:
- **Fail-fast**: Never silently continue on errors - raise exceptions immediately
- **No tuples for structured data**: Use `@dataclass` for multi-field return values
- **Specific type hints**: Never use `Any` - import and use concrete types
- **No timeouts on binutils**: Never add timeouts to readelf, objcopy, etc.
- **Validate output**: Check that files exist and are non-empty after creation
- **No magic numbers**: Especially not for size estimates or fake calculations

See [PYTHON-STYLE-GUIDE.md](PYTHON-STYLE-GUIDE.md) for detailed guidelines, examples, and code review checklist.

### Build System

Note that TheRock is a super-project. The builds under the submodules (like rocm-systems) are sub-projects. Since dependency management is handled by the super-project, refer to those build rules. For example, in the case of ROCR-Runtime and clr, see the `core/CMakeLists.txt` file. This is documented in docs/development/build_system.md.

### Git Workflow

See [context/git-workflow.md](context/git-workflow.md) for complete workflow, including:
- Branch naming conventions
- Commit message format
- Review workflow with RVW comments
- VSCode integration

### Review Workflow

We work in commit stacks. Claude commits incrementally with WIP commits, user reviews, we iterate, then squash to PR at milestones.

**Commands:**
- `/stage-review [repo]` - Stage changes and open in VSCode
- `/vscode-diff [repo] [N]` - Open diffs in VSCode
- `/process-review [repo]` - Find and fix RVW comments
- `/prep-pr [repo]` - Full milestone review before PR

See [context/git-workflow.md](context/git-workflow.md) for details.

## Reference

- [ROCm Documentation](https://rocm.docs.amd.com/)
- [TheRock repository](https://github.com/ROCm/TheRock)
- [Adding Third-Party Dependencies](adding-third-party-dep.md)

## Notes

- Never do `git push` without explicit authorization.
- Do not amend commits without explicit authorization. Stage changes and ask for reviews before committing.
- Note for future: GitHub issue references should use short form #NNNN instead of full URLs in commit messages.
- When writing design docs, always include an "Alternatives Considered" section to list major, rejected options. Don't include nit-picky differences, just major architectural alternatives.
