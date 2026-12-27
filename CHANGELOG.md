# Changelog

## 2.4.1

### Stability & RT / Crash Fixes
- Fixed a crash in RT / block shadow rendering when block shadow geometry exceeded texture capacity; regions exceeding capacity now safely fall back to voxel shadows across all supported versions (including the standalone Vulkan renderer).
- Fixed whole-screen black flickering in Minecraft 26.3 caused by duplicate item `RenderPipeline` vertex stride collisions, and added strict vertex-format/stride invariants across Minecraft 26.3, 26.2, and the standalone Vulkan renderer.

### Standalone Vulkan Renderer Fixes (Minecraft 1.20.1 - 26.1.2)
- Fixed rain and thunderstorm ground puddles, rain ripples, and world-space puddle reflections across all pre-26.2 versions and mod loaders (Fabric, Forge, NeoForge), including `grass_block` surfaces rendered in the `cutout_mipped` layer.
- Fixed thin vertical blue vanilla rain columns appearing when standing in a snowy biome and looking toward an adjacent rainy biome, while keeping vanilla snowfall translucent and intact.
- Restored block selection outline rendering when hovering over blocks.
- Restored enchanted item and armor glint rendering, masked glint strictly to opaque texture pixels (no longer bleeding into transparent alpha margins), and reduced excessive bloom on enchantment glint.

### Underwater & Snell's Window Improvements (All Versions)
- Softened the underwater Snell's window effect (lower intensity and smoother edge transition) for a more natural appearance, and added a **Snell's Window** On/Off toggle in Shader Settings -> Optics.
- Prevented Snell's window from falsely appearing on air pockets beneath underwater blocks.
- Improved underwater air-pocket optics (such as doors and dead coral): looking out through water from an air pocket now applies natural underwater fog and light absorption instead of appearing overly transparent.
- Fixed underwater black shadow flickering and transparent seam artifacts along water boundaries across all supported versions.
- Synced all updated underwater, Snell's window, lighting, and sun-shaft shaders into the pre-26.2 standalone Vulkan renderer across every version.

### Minecraft 26.3 Support Fixes
- Fixed Minecraft 26.3 shader pipeline integration and terrain/shadow buffer ordering across Fabric, Forge, and NeoForge.
- Fixed default keybind migration on 26.3 (`F6` reload shader, `F7` toggle shader, `F8` color grading) while preserving custom user bindings.

### Distribution
- Built-in Advanced shaders are precompiled, and GitHub release archives bundle the Slang compiler runtime (`slang-compiler.dll`, `slang-glslang.dll`, `slang-glsl-module.dll`) for compiling custom Slang shader packs.

## 2.4

- Introduced a standalone Vulkan world renderer for Minecraft versions below 26.2 across Fabric, Forge, and NeoForge. Previously, versions below 26.2 lacked a Vulkan renderer and were effectively unusable with Obshader's world shader pipeline.
- Note: The standalone Vulkan renderer for pre-26.2 versions is newly introduced, still stabilizing, and may contain remaining minor bugs or edge-case issues.
- Added realistic glass-like optical refraction and surface reflections to the Nether Portal while preserving the vanilla animated texture.
- Unified the Video Settings shader menu button position, size, and flat styling with 26.2, and enabled menu-screen shader preloading with the 26.2-style progress indicator.
- Built-in Advanced shaders are precompiled, and GitHub release archives bundle the Slang compiler runtime for custom Slang shader packs.
