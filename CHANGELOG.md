# Changelog

## 2.4.7

### Snow & Night Weather Visibility
- Fixed volumetric snowfall fading out and disappearing in dark and moonless night environments by calibrating the night ambient floor, moonlight scatter response, and physical snowflake opacity modulation.
- Added Dark Brightness compatibility for snowfall while keeping night snow naturally dim and responsive to moonlight, block lights, lightning flashes, and daylight.

### Standalone Vulkan (<26.2) Weather Parity
- Fixed vanilla rain and snow curtains rendering in the pre-26.2 standalone Vulkan 1.2 renderer (resolving overloaded addWeatherPass mixin misses on NeoForge 1.21.2 - 26.1.2 by filtering directly via WeatherEffectRendererMixin).
- Added independent rain/snow suppression with cloud-ceiling visibility fade, suppressed vanilla ParticleTypes.RAIN splash particles while preserving rain audio, fixed fallback vanilla weather blending (RenderTypeMixin), and synchronized thunderstorm lightning flashes ahead of thunder sound.

### Water, Shadows & Underwater Optics
- Improved door and trapdoor shadow consistency for both sunlight and block-light sources.
- Enhanced water surface readability in shaded and dark areas.
- Added underwater biome-transition fog and color blending (e.g., looking from clear water into swamp water).
- Fixed underwater water-surface visibility beneath tree canopies and block overhangs.

### Distribution
- Built-in shaders are precompiled as debug-stripped Khronos SPIR-V modules, and GitHub release JARs bundle the Slang compiler runtime (slang-compiler.dll, slang-glslang.dll, slang-glsl-module.dll) for custom Slang shader packs.

## 2.4.6

### Hardware Ray Tracing (VK_KHR_ray_query)
- Enabled full hardware ray-query acceleration across NVIDIA RTX and AMD RDNA 2/3/4 GPUs on all supported Minecraft versions (1.20.1 - 26.4.1), including the pre-26.2 standalone Vulkan 1.2 renderer.

### Water, Underwater & Reflections
- Overhauled underwater optics with a physical wave-refracted Snell's window and underwater seabed reflection.
- Refined low-profile 3D water surface waves and multi-scale ripples for more natural shorelines and water detail.
- Fixed underwater artifacts, dark water-surface streaks, and water reflection striping; improved oblique-angle glass character reflections and expanded Shader Settings options.

### Standalone Vulkan (<26.2) Nether & Stability Fixes
- Eliminated Nether frame-pacing stutters (bounded light selection, persistent Nether cluster queue, air-section rescan fix, scrolling Nether fog, and fire-age tick filtering).
- Restored 26.2-parity Magma Block incandescence and dark-area PBR lighting/IBL, and fixed the spreading black water-reflection artifact.

### Distribution
- Hardened 26.2 - 26.4.1 JARs by removing TinyFileDialogs, unnecessary java.lang.reflect calls, and direct stdout calls.
- Built-in shaders are precompiled as debug-stripped Khronos SPIR-V modules, and GitHub release JARs bundle the Slang compiler runtime (slang-compiler.dll, slang-glslang.dll, slang-glsl-module.dll) for custom Slang shader packs.

## 2.4.5

### PBR & POM Improvements
- Upgraded terrain PBR and Parallax Occlusion Mapping (POM) across all supported versions (`1.20.1` - `26.4.1`) with LabPBR 1.3 support, seamless borderless POM edge handling, and connected-texture material map compatibility.
- Fixed close-up texture and normal-map blur on PBR blocks via texel-aware normal filtering and native height-texel gradient sampling.
- Added live PBR & POM settings (applied immediately without shader recompilation): POM interpolation mode (`Smooth` / `Crisp Bevel` / `Hard Stepped`), normal map filter (`Crisp` / `Smooth` / `Sharp Nearest`), POM quality, edge mode, self-shadowing strength, and wall bevel strength.
- Added an experimental **POM Rain Puddles** option (Off by default): during rain, water pools inside recessed POM grooves and seams first with reflections and wet shorelines while raised surfaces remain above water.

### Lighting, Shadow, God Ray & Version Updates
- Added full Minecraft `26.4` and `26.4.1` support across Fabric, NeoForge, and Forge (73 builds per release) with Auto PBR coverage for new blocks.
- Fixed sunlight leakage through caves, mountains at grazing sunset angles, and half-slabs across shadow cascades.
- Overhauled overworld and underwater volumetric god rays, preventing false light shafts inside enclosed caves/mountains and calibrating underwater shaft intensity.
- Improved entity shadow shading and fixed lush cave foliage shadow flickering and 1-block shallow water visibility.
- GitHub release JARs bundle the Slang compiler runtime for custom Slang shader packs.

## 2.4.3

### Bug Fixes
- Fixed End Portal and End Gateway rendering across all supported Minecraft versions (`1.20.1` - `26.3`, Fabric / NeoForge / Forge, Advanced & Lite), resolving portals disappearing over solid terrain on `26.2` / `26.3`, correcting portal layer parallax transforms and vanilla `GameTime` pacing on the pre-26.2 standalone Vulkan renderer, and preventing TAA smearing.
- Fixed volumetric snow appearing overly bright in unlit dark night areas so snowfall now responds naturally to scene lighting (dim in unlit night air, warmly illuminated near lanterns/torches/lightning, and crisp in daylight).
- Fixed vanilla snow tiling artifacts and improved modded rendering compatibility (including Cobblemon nametag contrast/readability, emissives, and Create/modded blocks and effects) across native and standalone Vulkan renderers.

### New Features & Visual Updates
- Upgraded snowfall to multi-layer 3D volumetric snow with realistic depth and lighting response, plus an **On/Off** toggle in Shader Settings.
- Added realistic thunderstorm lightning flashes with cloud/sky illumination and flash-lit volumetric weather, synchronized to fire ahead of thunder audio.

### Distribution
- Built-in Advanced shaders are precompiled, and GitHub release archives bundle the Slang compiler runtime (`slang-compiler.dll`, `slang-glslang.dll`, `slang-glsl-module.dll`) for custom Slang shader packs.

## 2.4.2

### Persistent Puddles & Natural Evaporation (All Versions: 1.20.1 - 26.3)
- Separated persistent surface moisture (`OpticsOptions.y`) from active falling rainfall (`Environment.z`) so standing puddles and damp surfaces no longer vanish the instant rain stops.
- After rain ends, active raindrop ripples and wall runoff streaks stop smoothly, lingering puddles settle into calm mirror-like reflections, hold briefly, and gradually evaporate and shrink inward from shallow edges toward deeper basins (modulated by sunlight).
- Kept rain shelter heightfield/biome tracking active while surfaces remain wet across Minecraft 26.2, 26.3, and the pre-26.2 standalone Vulkan renderer.

### Distant Terrain LOD & Hardware RT Stability Fixes
- Fixed a camera-turn artifact on Minecraft 26.2 and 26.3 where frustum-culled nearby chunks briefly lost native coverage and triggered forward-pulled 520ms dither fades (appearing as reddish block regions briefly fading in and out over real terrain). Native coverage now uses 360° loaded sections, and handoff fades are restricted to horizon chunks.
- Fixed hanging vines, glow lichen, spore blossoms, and other thin non-solid plants being baked into solid full-height columns in Distant Terrain LOD captures across all versions.
- Fixed Vulkan hardware ray-query synchronization and async race conditions: ring-buffered acceleration structure scratch memory across 3 slots, added `AS_BUILD` -> `AS_BUILD` scratch barriers, zero-initialized TLAS instance buffers, tracked per-section invalidation generations to reject stale async meshes, and matched 8-block anchor rounding to GPU float precision.

### AMD GPU Vulkan & Ray Accelerator (`VK_KHR_ray_query`) Readiness
- Removed the NVIDIA-only vendor lock on Minecraft 26.2 Forge and NeoForge so AMD (and Intel) Vulkan GPUs can run Obshader.
- Removed unnecessary `shaderFloat16` and `shaderInt16` requirements from `VulkanRayQueryDevice`, requiring only `VK_KHR_ray_query`, `VK_KHR_acceleration_structure`, `VK_KHR_deferred_host_operations`, `bufferDeviceAddress`, and `shaderInt64`.
- Added finite-ray and `TMax > TMin` safety guards in ray-query shaders (`solar_visibility`, `blocklight`, `water_caustics`).
- Replaced unsupported 24-bit `VK_FORMAT_R8G8B8_SNORM` vertex attributes with mandatory 32-bit `VK_FORMAT_R8G8B8A8_SNORM` in the pre-26.2 standalone Vulkan renderer.
- Added AMD-safe non-ReBAR BAR memory selection, spec-valid `BOTTOM_OF_PIPE` interop barrier transitions, `GL_OPTIMAL_TILING_EXT`, and Vulkan/OpenGL device UUID matching with automatic staging fallback on multi-GPU setups.
- Note: Local development and live testing are still performed on NVIDIA GPUs; physical AMD GPU behavior has not yet been live-tested by the author.

### Visual & Lighting Improvements Included Since 2.4.1
- Overhauled rain streaks, refractive splashes, raindrop ripples, and shallow puddle reflections/refraction for a more realistic look without isolated ring artifacts.
- Fixed white outline artifacts on cutout grass, ferns, and flowers across resolutions, and fixed excessive bloom on glowing signs.
- Added a **Light Sources & Colors** customization menu covering 16 light channels (sunlight, moonlight, skylight, block emitters, and held lights) with per-channel intensity and custom color tinting.

### Distribution
- Built-in Advanced shaders are precompiled, and GitHub release archives bundle the Slang compiler runtime (`slang-compiler.dll`, `slang-glslang.dll`, `slang-glsl-module.dll`) for compiling custom Slang shader packs.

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
