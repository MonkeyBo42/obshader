# Obshader

This repository is used only to distribute Obshader release binaries and changelogs. Source code is not hosted here.

Download release files from the Releases page. Each release includes `SHA256SUMS.txt` for verifying downloaded JARs.

CurseForge: https://www.curseforge.com/minecraft/mc-mods/obshader

## Supported Versions

- Minecraft: `1.20.1` - `26.4.1`
- Loaders: Fabric, NeoForge, Forge (73 builds per release)

## Stability and Compatibility Notes

- Minecraft `26.2` uses Minecraft's native Vulkan rendering backend and is currently the most likely version to run stably.
- Minecraft versions below `26.2` (`1.20.1` - `26.1.2`) use Obshader's standalone Vulkan 1.2 renderer. That renderer is currently in a bug-fixing and stabilization phase, so visual artifacts, performance variance, or runtime bugs may still occur.
- This mod is still under active development and is not yet complete across all versions.
- AMD GPU Vulkan rendering and AMD RDNA2/3/4 hardware ray queries (`VK_KHR_ray_query`) are supported and prepared across Vulkan targets (all vendor locks removed, mandatory vertex formats enforced, spec-compliant barriers and memory selection enabled). However, local development and live testing are still performed on NVIDIA GPUs, so physical AMD GPU behavior has not yet been live-tested by the author.

## Bundled Compiler Runtime

- Built-in Advanced shaders are precompiled inside each release JAR as debug-stripped Khronos SPIR-V modules (`assets/obshader/builtin/advanced/manifest.json` and `.spv` files).
- GitHub release JARs also bundle unmodified Windows x64 shared libraries from Shader-Slang `v2026.17` (`slang-compiler.dll`, `slang-glslang.dll`, `slang-glsl-module.dll`) so custom Slang shader packs can be compiled at runtime.
- On CurseForge releases (https://www.curseforge.com/minecraft/mc-mods/obshader), those compiler binaries are omitted and custom Slang shader packs require a separately installed `slangc`.

## License and Third-Party Notices

See [LICENSE](LICENSE) for the full terms.

- Obshader mod and built-in precompiled Advanced shaders (`assets/obshader/builtin/advanced/`): **All Rights Reserved**.
  - Personal gameplay use and inclusion of unmodified official releases in modpacks via CurseForge's dependency system are permitted.
  - Redistribution to third-party sites, modification, and decompiling/extracting/reusing the precompiled shader binaries are not permitted without prior written permission.
- Public Addon API (`com.obshader.api.*`), Slang SDK headers (`assets/obshader/sdk/*.slang`), and starter shader pack (`assets/obshader/example/*`): **MIT License**.
- Bundled Shader-Slang compiler (`v2026.17`, https://github.com/shader-slang/slang): **Apache-2.0 WITH LLVM-exception** (unmodified upstream Windows x64 binaries), along with its permissive subcomponent licenses (`glslang`, `SPIRV-Tools`, `SPIRV-Headers`, `miniz`, `lz4`, `unordered_dense`, `fast_float`, `cmark`, `mimalloc`).
  - Full notices and license texts are included inside each with-compiler JAR under `META-INF/NOTICE.txt`, `META-INF/THIRD_PARTY_LICENSES/SLANG_LICENSE.txt`, and `META-INF/THIRD_PARTY_LICENSES/SLANG_LICENSES/`.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).
