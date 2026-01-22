# VkFFT macOS M4 Pro Attempt Summary

## Goal
Build and run VkFFT (Vulkan backend) on macOS using the LunarG SDK, then verify GPU enumeration and a basic sample run.

## Environment Snapshot
- Hardware: Apple M4 Pro (20-core GPU), 48 GB RAM
- Metal: Supported (per `system_profiler`)
- Vulkan SDK installed: `/Users/paul.stagner/VulkanSDK/1.4.335.1`

## What Was Done
### 1) Baseline Configure / Build
- Initial `cmake` was not on PATH; used `/opt/homebrew/bin/cmake`.
- Vulkan headers/libs missing; installed via Homebrew:
  - `brew install vulkan-volk` (pulled `vulkan-headers`, `vulkan-loader`)
- Configure failed due to `glslang` fetch using removed `master` branch.

### 2) Pinned glslang to a Compatible Tag
- `glslang` API mismatch caused compile errors in `vkFFT.h` (resource struct layout).
- Pin set to `11.10.0` to match VkFFT’s expected C interface.
- Older `glslang` CMake required `-D CMAKE_POLICY_VERSION_MINIMUM=3.5`.
- `ENABLE_OPT=0` used to avoid missing SPIRV-Tools.

### 3) Build Completed (Warnings Only)
- `cmake --build build` succeeded.
- Warnings about `sprintf` deprecation in `vkFFT.h` (no functional change required).

### 4) Installed Full LunarG SDK (macOS)
- Downloaded: `https://sdk.lunarg.com/sdk/download/latest/mac/vulkan-sdk.tar.gz`
- Installed headless to `/Users/paul.stagner/VulkanSDK/1.4.335.1`.
- Environment setup:
  ```sh
  source /Users/paul.stagner/VulkanSDK/1.4.335.1/setup-env.sh
  ```

### 5) Vulkan Enumeration on macOS (MoltenVK)
- `VK_LOADER_DEBUG=all ./build/Vulkan_FFT -devices` initially reported:
  - “Found drivers that contain devices which support the portability subset...”
- Added portability enumeration on macOS:
  - Enabled `VK_KHR_portability_enumeration` extension
  - Set `VK_INSTANCE_CREATE_ENUMERATE_PORTABILITY_BIT_KHR`
  - Added same handling for the `-devices` path
- After patch, loader enumerated portability drivers, but MoltenVK failed with:
  - `VK_ERROR_INCOMPATIBLE_DRIVER: Vulkan is not supported on this device. MoltenVK requires Metal, which is not available on this device.`

**Conclusion:** The chat environment is headless/restricted and does not expose Metal to MoltenVK, even though the host hardware supports Metal.

## Files Changed
- `CMakeLists.txt`
  - Pin `glslang` to `11.10.0` (compatible with VkFFT’s C interface)
- `benchmark_scripts/vkFFT_scripts/src/utils_VkFFT.cpp`
  - Add macOS portability enumeration for instance creation and device listing
- `AGENTS.md`
  - Repository contributor guide
- `task-list.md`
  - Potential contribution tasks list
- `docs/vkfft-mac-m4-max-attempt/` (this folder)

## Commands Used (Key)
```sh
/opt/homebrew/bin/cmake -S . -B build -D VKFFT_BACKEND=0 -D ENABLE_OPT=0 -D CMAKE_POLICY_VERSION_MINIMUM=3.5
/opt/homebrew/bin/cmake --build build

source /Users/paul.stagner/VulkanSDK/1.4.335.1/setup-env.sh
VK_LOADER_DEBUG=all ./build/Vulkan_FFT -devices
./build/Vulkan_FFT -d 0 -vkfft 0
```

## Current Blocker
MoltenVK cannot access Metal in this environment, so Vulkan instance creation fails with `VK_ERROR_INCOMPATIBLE_DRIVER`. This is a runtime/host environment limitation, not a code issue.

## Next Steps (Run Locally on Host)
In a normal macOS terminal session (not in this chat runtime):
```sh
source /Users/paul.stagner/VulkanSDK/1.4.335.1/setup-env.sh
./build/Vulkan_FFT -devices
./build/Vulkan_FFT -d 0 -vkfft 0
```

## Notes
- Branch creation failed in this environment due to `.git` lock permissions.
- No commits were made.
