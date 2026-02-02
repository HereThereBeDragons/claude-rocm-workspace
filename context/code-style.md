# Code Style Guidelines

## Python

- Follow PEP 8, but practicality beats purity
- Type hints for public APIs
- Docstrings for non-obvious functions
- Prefer standard library over dependencies when reasonable

**See [PYTHON-STYLE-GUIDE.md](../PYTHON-STYLE-GUIDE.md) for comprehensive Python coding standards.**

Key principles from style guide:
- **Fail-fast**: Never silently continue on errors - raise exceptions immediately
- **No tuples for structured data**: Use `@dataclass` for multi-field return values
- **Specific type hints**: Never use `Any` - import and use concrete types
- **No timeouts on binutils**: Never add timeouts to readelf, objcopy, etc.
- **Validate output**: Check that files exist and are non-empty after creation
- **No magic numbers**: Especially not for size estimates or fake calculations

## CMake

- Follow TheRock's existing conventions
- Clear variable names with project prefix
- Comments for non-obvious logic
- Modular with proper function/macro separation

See [TheRock3/docs/development/style_guides/cmake_style_guide.md](/home/lpromber/TheRock3/docs/development/style_guides/cmake_style_guide.md)

## YAML (GitHub Actions)

- Clear job and step names
- Comments for complex logic
- Efficient matrix strategies
- Reusable workflows when appropriate
- **Use underscores in property names** (e.g., `runs_on`, not `runs-on`)

See [TheRock3/docs/development/style_guides/github_actions_style_guide.md](/home/lpromber/TheRock3/docs/development/style_guides/github_actions_style_guide.md)

### GitHub Actions Expression Patterns

- **Matrix variables**: Already parsed → use directly: `matrix.config.test.runs_on`
- **String inputs**: Need parsing → use `fromJSON()`: `fromJSON(inputs.config).test.runs_on`
- **Conversions**: `toJSON()` when passing objects as string inputs between workflows
- **Property access**: Use dot notation for underscores, bracket notation for hyphens: `.runs_on` vs `['runs-on']`
- **Prefer underscores over hyphens** in property names for cleaner expressions

### YAML Conventions

- Set default values early in functions to prevent KeyError
- Clean up extra keys in `runs_on` dict (only `test` and `benchmark` allowed)
- Empty test/benchmark runners should be empty strings, not omitted

## Bash

See [TheRock3/docs/development/style_guides/bash_style_guide.md](/home/lpromber/TheRock3/docs/development/style_guides/bash_style_guide.md)

## Code Quality Tools

```bash
pip install pre-commit
pre-commit run              # staged files
pre-commit run --all-files  # all files
pre-commit install          # auto-run on commit
```

Hooks: Black (Python), clang-format (C++), mdformat (Markdown), actionlint (GitHub Actions).

**Always run pre-commit when working on TheRock files**
