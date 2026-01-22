# Transfer Summary

## Purpose
Package the work completed on this machine so it can be committed and continued on another machine.

## Environment
- Host: macOS (Apple M4 Pro, Metal supported)
- Vulkan SDK: LunarG 1.4.335.1 installed at `/Users/paul.stagner/VulkanSDK/1.4.335.1`
- Build tools: CMake from Homebrew (`/opt/homebrew/bin/cmake`)

## Key Changes Made
1) **Pinned glslang** to a compatible tag to fix build errors from resource struct layout changes.
2) **Enabled Vulkan portability enumeration** on macOS (MoltenVK) for both normal init and `-devices` path.
3) Added **contributor guide** (`AGENTS.md`) and a **task list** (`task-list.md`).
4) Added attempt documentation under `docs/vkfft-mac-m4-max-attempt/`.

## Files Modified/Added
- `CMakeLists.txt`
  - `glslang` pin: `GIT_TAG 11.10.0`
- `benchmark_scripts/vkFFT_scripts/src/utils_VkFFT.cpp`
  - Add `VK_KHR_portability_enumeration` extension and `VK_INSTANCE_CREATE_ENUMERATE_PORTABILITY_BIT_KHR` flag on macOS
  - Apply same in `devices_list()` path
- `AGENTS.md`
- `task-list.md`
- `docs/vkfft-mac-m4-max-attempt/README.md`
- `docs/vkfft-mac-m4-max-attempt/summary.md` (this file)

## Configure / Build Commands
```sh
/opt/homebrew/bin/cmake -S . -B build -D VKFFT_BACKEND=0 -D ENABLE_OPT=0 -D CMAKE_POLICY_VERSION_MINIMUM=3.5
/opt/homebrew/bin/cmake --build build
```

## SDK Setup Commands (macOS)
```sh
source /Users/paul.stagner/VulkanSDK/1.4.335.1/setup-env.sh
```

## Runtime Verification Commands
```sh
./build/Vulkan_FFT -devices
./build/Vulkan_FFT -d 0 -vkfft 0
VK_LOADER_DEBUG=all ./build/Vulkan_FFT -devices
```

## Known Issue / Blocker
In this environment, MoltenVK reports:
```
VK_ERROR_INCOMPATIBLE_DRIVER: Vulkan is not supported on this device. MoltenVK requires Metal, which is not available on this device.
```
This is a **runtime environment limitation** (no Metal device access) rather than a build/config issue. Running in a normal local macOS session should allow MoltenVK to enumerate devices.

## Notes for Next Machine
- Re-run the configure/build with the same CMake flags.
- Ensure Vulkan SDK environment is loaded before running samples.
- If Metal is accessible, `-devices` should list the GPU and `-vkfft 0` should run.
