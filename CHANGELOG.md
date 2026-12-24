# Changelog

## 2.4

- Introduced a standalone Vulkan world renderer for Minecraft versions below 26.2 across Fabric, Forge, and NeoForge. Previously, versions below 26.2 lacked a Vulkan renderer and were effectively unusable with Obshader's world shader pipeline.
- Note: The standalone Vulkan renderer for pre-26.2 versions is newly introduced, still stabilizing, and may contain remaining minor bugs or edge-case issues.
- Added realistic glass-like optical refraction and surface reflections to the Nether Portal while preserving the vanilla animated texture.
- Unified the Video Settings shader menu button position, size, and flat styling with 26.2, and enabled menu-screen shader preloading with the 26.2-style progress indicator.
- Built-in Advanced shaders are precompiled, and GitHub release archives bundle the Slang compiler runtime for custom Slang shader packs.
