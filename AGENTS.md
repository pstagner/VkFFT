# Repository Guidelines

## Project Structure & Module Organization
- `vkFFT/` holds the core header-only library (`vkFFT.h`).
- `Vulkan_FFT.cpp` is the main sample/benchmark entry point used by the CMake target.
- `benchmark_scripts/` contains VkFFT/cuFFT/rocFFT benchmark and precision sample sources.
- `half_lib/` provides the bundled half-precision helper (`half.hpp`).
- `documentation/` contains the API guide (`VkFFT_API_guide.pdf`/`.tex`).
- `benchmark_plot/` and `precision_results/` store published result artifacts.

## Build, Test, and Development Commands
- Configure (Vulkan backend by default):
  - `cmake -S . -B build -D VKFFT_BACKEND=0`
- Build (Release is forced in `CMakeLists.txt`):
  - `cmake --build build`
- Run benchmarks/samples:
  - `./build/Vulkan_FFT -devices`
  - `./build/Vulkan_FFT -d 0 -vkfft 0 -cufft 0`
- Enable optional components:
  - FFTW precision: `-D build_VkFFT_FFTW_precision=ON`
  - cuFFT/rocFFT benchmarks are toggled by backend and CMake options.

## Coding Style & Naming Conventions
- C/C++ with C++11 (`target_compile_features` sets `cxx_std_11`).
- Tabs are used for indentation in existing sources; follow that style.
- Naming favors descriptive, sample-oriented filenames (e.g., `sample_0_benchmark_VkFFT_single.cpp`).
- No formatter or linter is configured; keep changes minimal and consistent with nearby code.

## Testing Guidelines
- There are no unit tests; validation is done through benchmarks and precision comparisons.
- Use CLI samples in `Vulkan_FFT.cpp` (`-test`, `-vkfft X`, `-cufft X`, `-rocfft X`).
- FFTW-based precision checks require FFTW include/lib paths and `build_VkFFT_FFTW_precision=ON`.

## Commit & Pull Request Guidelines
- The history shows short, descriptive subject lines (often sentence case) and occasional issue/PR references like `(#53)`.
- Keep commit subjects concise and focused; mention backend or sample IDs when relevant.
- PRs should describe the backend tested (Vulkan/CUDA/HIP/OpenCL), GPU/driver used, and include benchmark/precision output when touching kernels or performance-sensitive paths.

## Configuration Notes
- Backend selection is controlled by `VKFFT_BACKEND` (0 Vulkan, 1 CUDA, 2 HIP, 3 OpenCL).
- Vulkan builds fetch `glslang` via CMake `FetchContent`, which requires network access during configure.
