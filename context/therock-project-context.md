# TheRock Project Context

## What is TheRock?

TheRock (The HIP Environment and ROCm Kit) is a unified build system that consolidates ROCm components into a single repository using git submodules. It provides:

- Single CMake-based build system for all ROCm components
- Unified testing infrastructure
- Streamlined dependency management
- Modern C++/HIP development environment

**Repository**: https://github.com/ROCm/TheRock
**License**: MIT
**Primary Language**: Python (72.7%), CMake (23.6%), C++ (0.5%)

## Key Components

1. **Build System** (`build_tools/`, CMake files)
   - Python-based build orchestration
   - CMake configuration and toolchains
   - Ccache integration (`setup_ccache.py`)
   - Cross-platform support (Linux, Windows)

2. **CI/CD** (`.github/workflows/`)
   - GitHub Actions workflows
   - Build matrix configurations
   - Test automation
   - Container-based builds

3. **Components** (via git submodules)
   - HIP Runtime
   - ROCm libraries (rocBLAS, rocFFT, etc.)
   - ROCm systems (llvm, etc.)
   - Compilers and tools

4. **Testing** (`test/`, `lit.cfg.py`)
   - LIT-based testing framework
   - Integration tests
   - GPU testing infrastructure
   - GTest
   - PyTest

5. **PyTorch**
   - External build
   - Needs ROCm to be built
   - Contains torch, torchvision, torchaudio and triton with aotriton

## RFC Awareness

**Critical**: When working on TheRock, read and familiarize yourself with all RFCs in `docs/rfcs/`. These RFCs describe architectural decisions, planned features, and system designs. **Assume RFCs are already implemented** when reasoning about the codebase.

**RFC0008: Multi-Architecture Packaging** is particularly critical. This RFC describes:
- Architecture-separated packaging using kpack
- Build sharding and parallelization strategies
- How device kernels are separated from host code
- Support for multiple GPU architectures without binary bloat

Always consider the multi-arch design when working on packaging, builds, or architecture-specific code.

**Available RFCs** in `docs/rfcs/`:
- RFC0001: BLAS Stack Build Improvements
- RFC0002: MonoRepo Gardener Rotations
- RFC0003: Build Tree Normalization
- RFC0004: Fusilli IREE Kernel Provider hipDNN
- RFC0005: hipDNN Project Integration
- RFC0006: libhipcxx ROCm Core Inclusion
- RFC0007: RDC TheRock Integration
- RFC0008: Multi-Arch Packaging
- RFC0009: OS Packaging Requirements

## Project Structure

```
base/           # rocm-systems (driver, runtime foundations)
compiler/       # LLVM/Clang/LLD, device libraries
core/           # HIP, CLR, ROCr
math-libs/      # rocBLAS, rocFFT, etc.
ml-libs/        # MIOpen, composable_kernel
comm-libs/      # RCCL
profiler/       # rocprofiler, roctracer
build_tools/    # Python build scripts
cmake/          # CMake infrastructure
docs/           # Documentation
```

## CI/CD Focus Areas

**Current Priorities**:
1. **Workflow optimization** - Reduce build times, improve caching
2. **Test reliability** - Flaky test detection and fixing
3. **Container updates** - Keep build environments current
4. **Matrix expansion** - Support more OS/compiler combinations
5. **Artifact management** - Release builds and distribution

**Tools in Use**:
- GitHub Actions for CI/CD
- Docker for build containers
- Ninja for fast builds
- Ccache for compilation caching
- Python for build orchestration
- LIT for testing
