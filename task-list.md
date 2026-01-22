# Potential Contribution Tasks

- [ ] Validate the pinned `glslang` tag on macOS/Linux/Windows and document any extra flags needed.
- [ ] Add a CMake option to select a `glslang` tag/commit without editing `CMakeLists.txt`.
- [ ] Update the Vulkan build docs to mention `ENABLE_OPT=0` vs. SPIRV-Tools setup.
- [ ] Add a small smoke-test target that runs `Vulkan_FFT -devices` in CI.
- [ ] Consider switching `FetchContent_Populate` to `FetchContent_MakeAvailable` to address CMake policy warnings.
- [ ] Audit `vkFFT.h` resource limits initialization for compatibility with newer `glslang` headers.
- [ ] Add a short CONTRIBUTING section in `README.md` that points to `AGENTS.md`.
- [ ] Add a minimal benchmark result regression check (e.g., parse output for expected sample IDs).
