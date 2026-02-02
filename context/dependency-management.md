# Dependency Management

## Python Dependencies

**Python Environment:** 
Claude Code is launched with the project venv already active (symlinked as `venv/` in this workspace).
If it is not activated yet, use the venv from the specific TheRock repo found at <TheRock repo>/.venv

### requirements.txt Management

- Keep versions aligned with container images (see `dockerfiles/build_manylinux_x86_64.Dockerfile`)
- **Known conflict**: DVC 3.62.0 (installed in container) includes `aiobotocore 2.26.0`, which requires `botocore<1.41.6`
  - `boto3` in `requirements.txt` must be `>=1.41.0,<1.42.0` to avoid version conflicts
  - If updating `boto3`, check compatibility with container's DVC version
- Use `pip show <package>` to trace transitive dependencies
- Use `pipdeptree` to visualize full dependency tree

### Container Dependencies

- Container images define base environment with system packages and pinned Python packages
- When updating `requirements.txt`, verify compatibility with container-installed packages
- Container updates require rebuilding and pushing new images (see `docs/development/build_containers.md`)

## CMake/Build Dependencies

Dependencies are managed at super-project level. See:
- [TheRock3/docs/development/dependencies.md](/home/lpromber/TheRock3/docs/development/dependencies.md)
- [adding-third-party-dep.md](../adding-third-party-dep.md) - Guide for integrating third-party libraries

For example, CLR and ROCR-Runtime dependencies are defined in `core/CMakeLists.txt` (documented in `docs/development/build_system.md`).

## Git Submodules

- Components are git submodules - use normal git within each
- `./build_tools/fetch_sources.py` resets all submodules and reapplies patches (**destructive** - commit first!)
- When updating submodules, check for ABI/API compatibility

## Common Dependency Tasks

1. **Updating CI workflows**: `.github/workflows/*.yml`
2. **Build script maintenance**: `build_tools/*.py`
3. **CMake configuration**: Root `CMakeLists.txt`, `cmake/` directory
4. **Testing infrastructure**: `test/` directory, test CMake files
5. **Container definitions**: `dockerfiles/` or build container scripts
6. **Dependency management**: Submodule updates, version pins, Python dependencies
